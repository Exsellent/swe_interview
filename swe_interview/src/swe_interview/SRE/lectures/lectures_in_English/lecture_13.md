## Lecture 13: Monitoring, Alerting, and On‑Call Practices

### About this Lecture
This lecture is dedicated to practical aspects of failure detection, proper monitoring setup, the philosophy of alerting, and mechanisms for delivering critical notifications to engineers. The instructor reviews a real recent incident and shows how proper monitoring could have saved hours of time.

### Key Questions
- How should we properly record metrics so we don't miss a failure?
- Why is it not enough to just count the number of requests?
- Which alerts are actually needed, and which create noise?
- How should we organise alert delivery so engineers are guaranteed to respond?
- Who should be on call and how should the load be distributed?

---

### Main Content

#### Case Study: A Real Recent Incident
##### The Situation
**Problem**: A microservice is not working, users are complaining, but monitoring shows this:

```
Number of requests
    │
    │ ▬▬▬▬▬▬▬▬▬▬▬▬
    │
    │
    │ _______________  ← Dropped to zero
    └─────────────────→ Time
```

**The team's first hypothesis**: "Requests aren't reaching us → the problem is BEFORE our service."

**Actions taken**:
1. They called everyone upstream of the microservice:
   - DDoS protection
   - Load balancer
   - Network segments
2. Everyone checks: "We are definitely sending requests to you!"
3. **Time spent: 30 minutes**

#### What was wrong with the monitoring?
**Question**: At what point were these requests counted?
**The problem**: Requests were counted **after processing began**, not upon receipt.

```python
# ❌ WRONG – counted too late
@app.route('/api/users')
def get_users():
    # ... some logic ...
    
    # Somewhere in the middle/end
    metrics.record("requests_total", 1)  # Too late!
    
    return users
```

**What was actually happening**:
1. Requests were arriving at the application
2. The application tried to start processing
3. **It could not log in / initialise**
4. The main code was never reached
5. The request metric was never recorded

**The correct approach**:
```python
# ✅ CORRECT – count IMMEDIATELY
@app.route('/api/users')
def get_users():
    # Line #1: record the fact that a request was received
    metrics.record("requests_received", 1)
    log_request_start(request_id=gen_id())
    
    # Now process
    try:
        result = process_request()
        metrics.record("requests_success", 1)
        return result
    except Exception as e:
        metrics.record("requests_error", 1)
        raise
```

#### Why wasn't the graph completely empty?
**Microservice peculiarity**: Many different endpoints.
**What the graph showed**:
```
Total requests:     ▬▬▬▬▬______ (dropped almost to zero)
Login attempts:     ▬▬▬▬▬▬▬▬▬▬ (continued!)
```

**The problem**:
- Login attempts were coming in
- Login was failing
- Other endpoints were never reached
- The graph showed only partial traffic

**Solution**: Separate graph for critical operations (login, initialisation).

---
#### The Second Part of the Failure: Database Problem
**After 30 minutes** they figured out that requests were arriving, but the service wasn't working.
**The problem**: The database was not responding.

```
[Microservice] → [Database] ← ???
                      ↓
                No response
```

**Symptoms**:
- Either timeouts
- Or empty responses
- Or some errors

**What was missing in monitoring**: RED metrics for outgoing database requests!
**Time spent**: another 40 minutes to find the problem.
**Solution**: Restarted the database → everything started working.
**Total time wasted**: 30 + 40 = **70 minutes** 😱

---
### RED Metrics: Correct Recording
#### Inbound RED Metrics
**What we record**:

```python
# 1. Requests – upon RECEIPT of the request
@app.before_request
def log_request_start():
    request_id = generate_request_id()
    g.request_id = request_id
    g.start_time = time.time()
    
    # Line #1 – request received!
    metrics.record("http_requests_received", 1, labels={
        "method": request.method,
        "endpoint": request.endpoint
    })
    
    # In-memory tracking for timeouts
    active_requests[request_id] = {
        "start_time": g.start_time,
        "endpoint": request.endpoint
    }

# 2. Errors / Success – upon COMPLETION
@app.after_request
def log_request_end(response):
    duration = time.time() - g.start_time
    
    # Remove from active
    active_requests.pop(g.request_id, None)
    
    if response.status_code < 400:
        metrics.record("http_requests_success", 1)
    else:
        metrics.record("http_requests_error", 1, labels={
            "status": response.status_code
        })
    
    # 3. Duration
    metrics.record("http_request_duration", duration)
    
    return response

# Timeout detection
def check_timeouts():
    """Background process to detect hung requests"""
    while True:
        now = time.time()
        
        for request_id, info in active_requests.items():
            elapsed = now - info["start_time"]
            
            if elapsed > REQUEST_TIMEOUT:
                # Request hung!
                metrics.record("http_requests_timeout", 1, labels={
                    "endpoint": info["endpoint"]
                })
                
                # Optionally: try to respond to the client
                # (if the code allows it)
        
        time.sleep(10)  # Check every 10 seconds
```

**Two graphs for analysis**:

```
Graph 1: Requests Received (started)
    │ ▬▬▬▬▬
    │      ╲____
    └─────────────→

Graph 2: Requests Completed (finished)
    │   ▬▬▬▬▬
    │        ╲____  ← Shifted by duration
    └─────────────→
```

**Normal situation**: Graph 2 lags behind Graph 1 by the **average request duration**.

**Failure**:
- Graph 1 drops → requests stop arriving
- Graph 2 drops later → in‑flight requests finish
- Graph 2 does not drop → requests are hung (timeouts)

#### Outbound RED Metrics

**Critically important**: Monitor ALL outgoing requests!

```python
class DatabaseClient:
    def __init__(self, db_connection):
        self.db = db_connection
    
    def query(self, sql, params=None):
        request_id = generate_id()
        start_time = time.time()
        
        # 1. Record the attempt
        metrics.record("db_requests_sent", 1, labels={
            "operation": self._get_operation(sql),
            "table": self._get_table(sql)
        })
        
        # Add to tracker
        active_db_requests[request_id] = {
            "start_time": start_time,
            "query": sql
        }
        
        try:
            result = self.db.execute(sql, params, timeout=5.0)
            
            # Success!
            duration = time.time() - start_time
            active_db_requests.pop(request_id)
            
            metrics.record("db_requests_success", 1)
            metrics.record("db_request_duration", duration)
            
            # Special metric for empty results
            if not result:
                metrics.record("db_requests_empty_result", 1)
            
            return result
            
        except TimeoutError:
            active_db_requests.pop(request_id)
            metrics.record("db_requests_timeout", 1)
            raise
            
        except DatabaseError as e:
            active_db_requests.pop(request_id)
            metrics.record("db_requests_error", 1, labels={
                "error_type": type(e).__name__
            })
            raise
```

**Metrics for databases**:
- `db_requests_sent` — how many were sent
- `db_requests_success` — how many succeeded
- `db_requests_error` — how many returned with errors
- `db_requests_timeout` — how many did not reply in time
- `db_requests_empty_result` — how many returned empty (may be normal or a problem)
- `db_request_duration` — distribution of response times

**The dashboard will show**:
```
DB "users_db":
  Sent:    1000 req/s
  Success: 0 req/s     ⚠️ Problem!
  Timeout: 1000 req/s  🚨 DB not responding!
  
DB "cache_redis":
  Sent:    5000 req/s
  Success: 4500 req/s
  Empty:   500 req/s   ← Normal for cache
```

**Time saved**: With such monitoring, the problem would have been found in **2 minutes** instead of 70.

---

### Minimal Monitoring Hygiene

#### Checklist for each service

✅ **Inbound RED metrics**:
- [ ] Requests — recorded IMMEDIATELY on receipt
- [ ] Success/Error — recorded on completion
- [ ] Duration — measured from start to end
- [ ] Timeout detection — background process for hung requests

✅ **Outbound RED metrics** (for EVERY dependency):
- [ ] Database (all query types: SELECT, INSERT, UPDATE)
- [ ] External APIs
- [ ] Message queues (Kafka, RabbitMQ)
- [ ] Caches (Redis, Memcached)

✅ **Breakdown by method**:
- [ ] Separate metrics for each endpoint
- [ ] Separate metrics for critical operations (login, payment)

✅ **Dashboards**:
- [ ] Requests received vs completed (two graphs side by side)
- [ ] Error rate per endpoint
- [ ] Duration percentiles (p50, p95, p99)
- [ ] Outbound requests per dependency

**Principle**: If you spent a long time searching for a problem, ask yourself:
> "What **inexpensive** piece of monitoring was I missing that could have found this quickly?"

---

### The Philosophy of Alerting

#### The Golden Rule
**The essence of alerting**: To draw engineers' attention to **urgent and important** events.
**Eisenhower Matrix**:

|                | **Important**          | **Unimportant**        |
|----------------|------------------------|------------------------|
| **Urgent**     | 🔴 **ALERT**           | ⚠️ Can wait           |
| **Not urgent** | 📋 Task in tracker     | 🗑️ Ignore            |

#### What do we alert on?
**Class 1: Failure (right now)**
```
❌ Service is down
❌ Error rate > 5%
❌ p95 latency > 1s (SLA breached)
❌ Database unavailable
```

**Class 2: Failure soon (in minutes/hours)**
```
⚠️ Only 5% disk space left
⚠️ Memory usage > 90%
⚠️ Sustained CPU > 85% for 10 minutes
⚠️ Consumer lag growing (Kafka)
```

**Do NOT alert on**:
```
ℹ️ CPU spike for 2 seconds (not urgent, not important)
ℹ️ Single error (error rate < 1%)
ℹ️ Slow request from one user
ℹ️ Interesting patterns in logs (for analytics, not alerts)
```

#### Real‑World Statistics

**Alert range in the instructor's company (per quarter)**:
- Good team: **20 alerts**
- Bad team: **2000 alerts**

**The problem with 2000 alerts**:
- Impossible to read all of them
- Alerts are ignored
- "My mobile phone is overheating" (due to constant SMS)
- Engineer burnout

**A healthy situation**:
```
Weekly team meeting:
"This week we had 3 alerts:
 1. Disk filled up on prod-db-1 → cleaned logs
 2. Spike in error rate → rolled back the deployment
 3. Redis unavailable for 5 minutes → network issue, self‑recovered"
```

**Every alert** → review and improvement.

---

### Organising On‑Call

#### Anti‑pattern: Group Chat

**Bad**:
```
[#ops-alerts]
🚨 Production DB high CPU!
🚨 Service API error rate 10%!
🚨 Disk space critical!

[Everyone sees it, nobody responds]
```

**Problem**: Diffusion of responsibility.
- "Someone will respond"
- "Probably not me"
- "Someone is already fixing it, I won't interfere"

#### Correct: Specific Assignee

**On‑call rotation structure**:
```
Week 1: Ivan (primary), Maria (secondary)
Week 2: Maria (primary), Peter (secondary)
Week 3: Peter (primary), Ivan (secondary)
```

**Alert goes to**: Ivan (primary on‑call) → it's clear that **only he** is responsible.

#### Anti‑pattern: The Most Experienced Always on Call

**Problem**:
```
On‑call rotation:
Ivan (Senior):  ████████████████████ 90% of time
Maria (Middle): ██                   5% of time
Peter (Junior): ██                   5% of time
```

**Consequences**:
- Ivan becomes even more experienced (single point of knowledge)
- Maria and Peter do not grow
- Ivan goes on vacation → team is helpless
- Ivan quits → disaster

**Correct**: Even distribution, or bias toward **less experienced** engineers.

```
On‑call rotation:
Ivan (Senior):  ████              25% of time
Maria (Middle): ████████          40% of time
Peter (Junior):  ██████            35% of time
  ↑
  └─ Those who need it most get more experience
```

**Principle**: 
> If the most experienced is always on call, the rest will **never gain experience**.

**Applicable to tasks as well**: Complex tasks should be done by less experienced engineers (with support).

---

### Alert Delivery Mechanics

#### The Problem: People Sleep

**Reality**: Engineers sleep at night (usually 😅).

**The only reliable way to wake someone**: A phone call.

**Why SMS/push is not enough**:
- Spam filters block them
- Phone is on silent
- Person is in deep sleep

#### Solution: Phone Call + Acknowledgment

**Algorithm**:
```
1. Alert fires
2. Call the on‑call engineer (mobile phone)
3. Repeat call after 1 minute (if not answered)
4. Repeat call after 2 minutes
5. If still not answered → escalate
```

**Acknowledging the alert**:
```
On‑call wakes up →
  Logs into the system →
    Clicks "Acknowledged" →
      Calls stop
```

**Why this matters**:
- The person might be conscious but incapacitated (e.g., in an ambulance)
- They might dismiss the call in their sleep
- Need explicit confirmation: "I'm on it"

#### Anti‑pattern: Blocking the Number

**Real case**:
```
1. Engineer set up alerts
2. They started calling at night
3. Engineer didn't want to deal with it right away
4. "I'll fix it later, but for now, I'll add it to the blacklist"
5. Forgot to remove it from the blacklist
6. A month passed → alerts were being missed
```

**Solution**: A mobile app that cannot be blocked.

#### Repeated Calls

**Problem**: People may dismiss calls in their sleep.
**Solution**: Repeat calls until acknowledgment.

```python
def alert_oncall(alert):
    oncall = get_current_oncall()
    
    for attempt in range(5):  # Up to 5 attempts
        call(oncall.phone)
        
        # Wait for acknowledgment for 2 minutes
        acknowledged = wait_for_ack(timeout=120)
        
        if acknowledged:
            return True  # On‑call took it
        
        # Not acknowledged → call again
        time.sleep(60)  # 1‑minute pause
    
    # After 5 attempts → escalate
    escalate(alert)
```

---

### Escalation

#### What if the On‑Call Doesn't Answer?

**Reasons**:
- Sleeping too deeply
- Phone battery dead
- Pressed "I am incapacitated"
- Real‑life emergency (ambulance, appendicitis)

**Escalation scheme** (example from the instructor's company):

```
Level 1: Primary on‑call          [10 minutes]
           ↓ (did not answer)
Level 2: Secondary on‑call        [10 minutes]
           ↓ (did not answer)
Level 3: Entire team              [10 minutes]
           (call EVERYONE simultaneously)
           ↓ (nobody answered)
Level 4: Team lead                [10 minutes]
           ↓ (did not answer)
Level 5: 24/7 engineers           [∞]
           (on‑call round‑the‑clock,
            call the right people,
            find neighbouring teams)
```

**"I am incapacitated" button**:
```
[Acknowledge]  [I am incapacitated]
                      ↓
             Escalate immediately to Level 2
             (do not wait 10 minutes)
```

**Automating escalation**:
```yaml
escalation:
  - level: 1
    target: primary_oncall
    timeout: 10m
    
  - level: 2
    target: secondary_oncall
    timeout: 10m
    
  - level: 3
    target: team_group
    mode: simultaneous  # Everyone at once
    timeout: 10m
    
  - level: 4
    target: team_lead
    timeout: 10m
    
  - level: 5
    target: global_ops
    mode: always_available
```

---

### Alert Storm Suppression

#### The Problem: Cascading Failure

**Scenario**:
```
Database goes down
  ↓
All services cannot connect
  ↓
1000 alerts in a minute:
  - service-api: DB connection failed
  - service-payment: DB connection failed
  - service-user: DB connection failed
  - service-order: DB connection failed
  ...×1000
```

**Engineer**: Cannot physically handle 1000 alerts.

#### Solution 1: Delay and Grouping

**Algorithm**:
```python
def send_alerts(alerts):
    """Smart alert delivery"""
    
    # Delay by 1 minute
    time.sleep(60)
    
    # Group similar alerts
    grouped = group_similar_alerts(alerts)
    
    if len(grouped) > 10:
        # Many alerts → send a summary
        send_single_alert(
            f"🚨 Alert storm: {len(grouped)} alerts\n"
            f"Top issues:\n"
            f"  - DB connection failed: 500 alerts\n"
            f"  - High latency: 300 alerts\n"
            f"  - Error rate: 200 alerts\n"
            f"\n"
            f"Full list: https://alerts.example.com/storm/abc123"
        )
    else:
        # Few → send as usual
        for alert in grouped:
            send_alert(alert)
```

#### Solution 2: "Acknowledge All" Button

**UI**:
```
🚨 Active Alerts (47)

[Acknowledge All] [Suppress for 1h]

- DB connection failed (service-api)
- DB connection failed (service-payment)
- DB connection failed (service-user)
...
```

#### Solution 3: Correlation

**Intelligent system**:
```
Alerts:
1. ❌ Database prod-db-1 down
2. ⚠️ Service-api can't connect to DB
3. ⚠️ Service-payment can't connect to DB
4. ⚠️ Service-order can't connect to DB

Correlation:
  Root cause: Database prod-db-1 down
  Affected: service-api, service-payment, service-order
  
Send:
  "🚨 Database prod-db-1 down → 3 services affected"
  (one alert instead of 4)
```

---

### Additional Practices

#### "Recovered" Alert

**Debated practice**: Send a second message when the problem is resolved.

```
Alert 1: 🚨 Database connection failed
Alert 2: ✅ Database connection restored
```

**Instructor's opinion**: Not very necessary; you can check dashboards.

**In practice**: Engineers like such notifications (psychological relief).

**Implementation complexity**: Much harder than it seems.
- How to define "recovered"?
- Brief recovery → back down again?
- Partial recovery (50% of replicas)?

#### Links in Alerts

**Best practice**: Provide immediate context.

```
🚨 High error rate in service-api

Current: 15% errors (threshold: 5%)

📊 Dashboard: https://grafana.../service-api
📈 Error graph: https://grafana.../errors
📋 Runbook: https://wiki.../service-api-errors
🔍 Recent logs: https://kibana.../...
```

**Embedded graphs in the message** (modern messengers):
```
🚨 CPU usage critical

[Embedded graph showing spike]

Current: 95%
Previous hour average: 45%
```

---

### Non‑urgent but Important Tasks

#### The Problem

**Example**:
```
70% disk used
Standard: should have ≥50% free
Current pace: will reach limit in 2 weeks
```

**Characteristics**:
- ✅ Important (standard violation)
- ⚠️ Not urgent (2 weeks to go)

**No alert needed** (do not wake at night), but **action is required**.

#### Solution: Automatic Task Creation

**System**:
```python
def check_disk_usage():
    usage = get_disk_usage()
    
    if usage > 0.7:  # 70%
        # Not an alert, but a task in Jira/Linear
        task = create_task(
            title="Disk usage >70% on prod-db-1",
            description=f"Current: {usage*100}%\n"
                        f"Projected full in: 14 days",
            priority="High",
            assignee=random_team_member(),  # Distribute evenly
            labels=["operations", "maintenance"]
        )
        
        # Check for duplicates
        if task.already_exists():
            # Don't create again
            # Maybe add a comment once a day
            if task.last_comment > 24h_ago:
                task.add_comment("Disk usage still >70%")
        
        return task
```

**Task escalation**:
```
Day 0:  Task created (Priority: Medium)
Day 7:  Priority → High (if not resolved)
Day 10: Priority → Critical
Day 12: Task → Alert (fix urgently!)
```

**Advantages**:
- Don't wake people at night
- Distribute work evenly
- Automatic escalation when ignored

---

### Terms: Alert vs Page

**Alert** (broad term):
- Trigger (condition that fires)
- Message template
- Delivery rules
- The whole system

**Page** (specific event):
- The fact of delivering a specific message
- "I got a page at 3 AM"
- Comes from "pager" (devices before mobile phones)

**Example**:
```
Alert:   "CPU > 80% for 5 minutes"
         ↓ (fires)
Page:    Call + SMS to Ivan at 03:15
         "🚨 CPU 85% on prod-server-1"
```

---

### On‑Call Culture

#### Rule: On‑Call is Always Available

**On on‑call days**:
- ❌ Do not schedule external meetings
- ❌ Do not conduct interviews
- ❌ Do not go to places without reception
- ✅ Always have your phone and laptop with you
- ✅ Interrupt any activity when an alert fires

**During meetings**:
```
Colleagues know: the on‑call may suddenly run out
→ This is normal
→ Nobody takes offence
```

**External meetings**:
```
"Sorry, I'm on call this week,
 I may have to leave suddenly if something breaks"
```

#### Real Stories

**New Year's Eve**:
```
0:00 - The whole company is celebrating
0:15 - Critical failure
0:20 - The only sober person: one administrator
       (sitting under the Christmas tree with a laptop)
       Trying to fix things alone
6:00 - Post‑mortem: "What did I even do last night?"
```

**Lesson**: Special on‑call rotations are needed for holidays, or an external **NOC (24/7)**.

**The Stolen Servers**:
```
Manager: "Get 2 servers from somewhere"
Engineer: Took them from a neighbouring team
         (those were backup servers!)
         
Neighbours: Automatic failover not working
           Spent all night investigating
           Turns out: the servers are physically gone 🤦
```

---

## Conclusions and Insights

- **Inbound RED metrics**: Record requests IMMEDIATELY upon receipt, otherwise you'll miss failures.
- **Outbound RED metrics**: Monitor ALL outgoing requests (DB, APIs, queues) — that's where most problems hide.
- **70 minutes → 2 minutes**: Proper monitoring reduces problem‑finding time by a factor of **35**.
- **Alert only on urgent and important**: 20 alerts/quarter is healthy, 2000 is a disaster.
- **Specific assignee**: Group chat kills accountability.
- **Less experienced engineers on call**: The only way to grow the team.
- **Call + acknowledgment + escalation**: The only reliable delivery method.
- **Storm suppression**: Systems must group alerts during cascading failures.
- **Tasks for non‑urgent**: Not everything important needs to be an alert.
- **After every long investigation**: "What monitoring was I missing?"
- **On‑call culture**: The on‑call always interrupts any activity when an alert fires.
- **Page = call to action**: Historical term from pagers; it means delivery of a specific event.
- **Do not blame people for sleeping**: Engineers need sleep; the system must wake them correctly.
- **Automatic attendance bonus**: 100% lecture attendance → automatic pass (at the instructor's discretion).