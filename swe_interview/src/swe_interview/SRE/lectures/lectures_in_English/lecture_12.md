## Lecture 12: Incident Detection Methods

### About this Lecture
This lecture is dedicated to methods for detecting failures in systems, classifying detection approaches, the RED metrics and 4 Golden Signals, as well as the practical complexities of defining what constitutes a failure.

### Key Questions
- How do we determine that a failure has occurred in the system?
- When can a failure be considered resolved?
- What are the existing approaches to problem detection?
- Why is it not enough to simply count errors?
- How do we account for seasonality and trends in anomaly detection?

---

### Main Content

#### The Philosophy of Defining a Failure

**Key Question**: What do we consider a failure?

**This is difficult**, because:
- ⚠️ The system slowed down by 2 times – is this a failure or not?
- ⚠️ Slowness leads to user churn, but there are no complaints yet.
- ⚠️ A UI bug for a product with incorrect data – is this a failure for that product or the entire system?
- ⚠️ Data is being written to Kafka, but no one is reading it – technically everything works, but the business function is broken.

**Examples of non-obvious failures**:

```
Scenario 1: Slow Performance
- Response time increased from 100ms to 500ms
- Technically everything works (HTTP 200)
- But users are leaving → revenue loss
Is this a failure? 🤔

Scenario 2: Kafka producer works, consumer is down
- Producer metrics: all good, publish rate is stable
- But data is not being processed → business doesn't work
Is this a failure? ✅ Yes!

Scenario 3: UI button disappeared on iOS
- Android, Web – work fine
- iOS – button doesn't show → no requests
- Success metric didn't drop (just fewer requests)
Is this a failure? ✅ Yes!
```

**Conclusion**: Defining a failure requires a **holistic view of the service**, not just technical metrics.

---

## Classes of Detection Systems

### Class 1: Direct Failure Detection

**Principle**: Active checking of system health.

#### 1.1. User Calls to the Call Center

**How it works**: Users report problems themselves.

**Example from Tinkoff Bank**:
```
13:45 - First request: "I can't log into the app"
13:47 - Second request: "The app won't open"
13:48 - Third request: "The app is not working"

→ Trigger: >3 requests in 5 minutes for the same problem
→ Alert to support/engineers
```

**Advantages**:
- ✅ Real user feedback
- ✅ Detects problems not visible in metrics

**Disadvantages**:
- ⚠️ Reactive approach (users are already affected)
- ⚠️ Delay (until the user contacts support)

**Automation**:
```python
# Monitoring the call center
def monitor_support_tickets():
    recent_tickets = get_tickets_last_5_minutes()

    # Group by issue
    issues = group_by_issue(recent_tickets)

    for issue, count in issues.items():
        if count >= 3:
            alert(f"Spike in user reports: {issue} ({count} tickets)")
```

#### 1.2. Automated Tests (Probes / Prober / Synthetic Monitoring)

**What it is**: Automated tests that **run continuously in production**.

**Difference from integration tests**:
| Integration Tests | Probes |
|-------------------|---------|
| Run before release | Run continuously (every minute) |
| On staging | In production |
| Check new code | Check the running system |

**What probes verify**:
- ✅ Critical user flows (login, payment, checkout)
- ✅ Integrations with external systems
- ✅ Service availability
- ✅ Latency of critical operations

**Best practices**:
- Use **dedicated test accounts** (don't affect real data).
- Tag test transactions (flag `is_test=true`).
- Run from different geographic locations.
- Test not only the happy path but also error handling.

#### 1.3. Self-diagnostics

**Principle**: The software diagnoses its own state and reports problems.

**Health check endpoint**:
```python
@app.route('/health')
def health_check():
    """Detailed self-diagnostics"""
    checks = {
        "database": check_database(),
        "redis": check_redis(),
        "kafka": check_kafka(),
        "disk_space": check_disk_space(),
        "memory": check_memory()
    }

    all_healthy = all(check["status"] == "ok" for check in checks.values())

    return jsonify({
        "status": "healthy" if all_healthy else "degraded",
        "checks": checks,
        "timestamp": datetime.utcnow().isoformat()
    }), 200 if all_healthy else 503

def check_database():
    """Check DB connection"""
    try:
        db.execute("SELECT 1")
        return {"status": "ok", "latency_ms": 5}
    except Exception as e:
        return {"status": "error", "error": str(e)}

def check_kafka():
    """Check Kafka consumer lag"""
    try:
        lag = get_consumer_lag()
        if lag > 10000:
            return {"status": "warning", "lag": lag}
        return {"status": "ok", "lag": lag}
    except Exception as e:
        return {"status": "error", "error": str(e)}

def check_disk_space():
    """Check free disk space"""
    free_percent = psutil.disk_usage('/').percent
    if free_percent < 10:
        return {"status": "critical", "free_percent": free_percent}
    elif free_percent < 20:
        return {"status": "warning", "free_percent": free_percent}
    return {"status": "ok", "free_percent": free_percent}
```

**Monitoring health checks**:
```yaml
# Prometheus scrape config
- job_name: 'health-checks'
  scrape_interval: 30s
  metrics_path: '/health'
  static_configs:
    - targets: ['service1:8080', 'service2:8080']
```

**Alerts based on self-diagnostics**:
```promql
# Alert if health check is not OK
health_check_status{status!="ok"} > 0
```

---

### Class 2: Indirect Failure Detection

**Principle**: Analyzing system behavior and searching for anomalies.

#### 2.1. Anomaly Detection in User Statistics

**What we analyze**:
- Sharp drop in load
- Sharp increase in load
- Changes in behavioral patterns

**ML Approach**:
```python
# Anomaly: sharp drop in requests
def detect_request_drop(current_rps, historical_data):
    """
    Train a model on historical data,
    check the current value
    """
    # 1. Get data for the last 7 days (accounting for the day of the week)
    same_weekday_data = get_historical_data(days=7, same_weekday=True)

    # 2. Predict the "normal" value
    expected_rps = predict_normal_rps(same_weekday_data, current_time)

    # 3. Calculate deviation
    deviation = (current_rps - expected_rps) / expected_rps

    # 4. Alert if drop > 30%
    if deviation < -0.3:
        alert(f"Request rate drop: {current_rps} (expected {expected_rps})")
```

**Example anomalies**:
```
Normal load: 10,000 RPS
Current load: 2,000 RPS
→ Drop of 80% → Alert! 🚨

Possible causes:
- One of the regional servers is down
- DDoS protection blocked legitimate traffic
- Problem with the CDN provider
```

#### 2.2. Accounting for Seasonality and Trends

**Time series have patterns**:
- **Seasonality**: day of the week, time of day, holidays
- **Trends**: gradual increase/decrease
- **Cycles**: weekly, monthly

**Models for analysis**:
```python
from prophet import Prophet  # Facebook Prophet

def predict_normal_behavior(historical_metrics):
    """Predict "normal" behavior"""

    # Prepare data (timestamp + value)
    df = pd.DataFrame({
        'ds': timestamps,
        'y': values
    })

    # Train the model considering seasonality
    model = Prophet(
        yearly_seasonality=True,
        weekly_seasonality=True,
        daily_seasonality=True
    )
    model.add_country_holidays(country_name='RU')
    model.fit(df)

    # Forecast for the next hour
    future = model.make_future_dataframe(periods=60, freq='min')
    forecast = model.predict(future)

    return forecast

def detect_anomaly(current_value, forecast, threshold=0.95):
    """Check if the current value falls within the confidence interval"""
    lower_bound = forecast['yhat_lower'].iloc[-1]
    upper_bound = forecast['yhat_upper'].iloc[-1]

    if current_value < lower_bound or current_value > upper_bound:
        return True  # Anomaly!
    return False
```

**Visualization**:
```
Requests Per Second
    │
15k │           ╱╲              ╱╲         (forecast)
    │          ╱  ╲            ╱  ╲
10k │    ╱╲  ╱    ╲      ╱╲  ╱    ╲  ╱╲
    │   ╱  ╲╱      ╲    ╱  ╲╱      ╲╱  ╲
 5k │  ╱            ╲  ╱                 ╲
    │ ╱              ╲╱
  0 └──────────────────────────────────────
    Mon  Tue  Wed  Thu  Fri  Sat  Sun

❌ Anomaly: on Wednesday RPS = 2k (expected 12k)
```

---

## RED Metrics

**Key metrics for monitoring services**:

### R — Request Rate

**What we measure**: The number of requests per unit of time.

```promql
# Requests per second
rate(http_requests_total[5m])
```

**Why**:
- Understand system load
- Detect anomalies (sharp rise/fall)

### E — Error Rate

**What we measure**: Percentage of erroneous requests.

```promql
# % of errors
sum(rate(http_requests_total{status=~"5.."}[5m])) / 
sum(rate(http_requests_total[5m])) * 100
```

**Why**:
- Detect service degradation
- SLA control (< 1% errors)

### D — Duration

**What we measure**: Request latency (median, p95, p99).

```promql
# p95 latency
histogram_quantile(0.95, rate(http_request_duration_bucket[5m]))
```

**Why**:
- Detect slowdowns
- SLA control (p95 < 200ms)

---

## 4 Golden Signals

**Extension of RED metrics by Google SRE**:

### 1. Traffic
= Request Rate from RED

### 2. Errors
= Error Rate from RED

### 3. Latency
= Duration from RED

### 4. Saturation

**What it is**: How close the system is to its capacity limit.

**Examples of saturation metrics**:
```promql
# CPU usage
avg(rate(cpu_seconds_total[5m])) * 100

# Memory usage
memory_used_bytes / memory_total_bytes * 100

# Database connections
db_connections_active / db_connections_max * 100

# Queue depth
kafka_consumer_lag
```

**When to alert**:
```
CPU > 80%         → Warning
CPU > 90%         → Critical
Memory > 85%      → Warning
DB connections > 90% → Critical
```

---

## Practical Experience: Detection Nuances

### 1. Count Success, Not Just Errors

**Problem with Errors**:
```python
# ❌ Bad: count only errors
errors = count_errors()

# Problem: what if errors aren't logged?
# Problem: what if the entire service is down? errors = 0
```

**Solution — Count Success**:
```python
# ✅ Good: count successful operations
success = count_successful_requests()

# If success drops → definitely a problem
# Even if errors don't increase (because they aren't being logged)
```

**Metrics**:
```promql
# Success rate
sum(rate(http_requests_total{status="200"}[5m]))

# If success drops → incident
success_rate < 0.95 * normal_rate → Alert!
```

**Advantages**:
- ✅ Reduces False Negatives (missed failures)
- ✅ Reduces False Positives (false alarms)
- ✅ Clear understanding: the request **definitely succeeded**

### 2. Count Metrics at Request Start Time Interval

**Problem**:
```
Request started:   14:00:58
Request ended:     14:01:03 (lasted 5 seconds)

We collect metrics once a minute.

Which interval should record success/error?
- In interval 14:00-14:01? (when it started)
- In interval 14:01-14:02? (when it ended)
```

**Correct Approach**:
```python
# ✅ Record in the interval of the REQUEST START
def record_request_metric(start_time, end_time, status):
    # Determine the minute bucket by the START time
    bucket = floor(start_time, resolution='1min')

    metrics.record(
        name="http_requests",
        value=1,
        timestamp=bucket,  # Start time!
        labels={"status": status}
    )
```

**Why this matters**:
- If requests last > 1 minute, metrics get spread across buckets.
- It becomes difficult to understand the real load at a specific moment.

### 3. Saturation is Difficult to Define

**Problem**: How to understand that the system is saturated?

**Solution**: Load testing.

```python
# Load test: find the saturation point
def load_test():
    rps = 100
    while True:
        latency_p95 = send_requests(rps, duration=60)

        # If latency starts to increase → found saturation point
        if latency_p95 > baseline_latency * 1.5:
            print(f"Saturation at {rps} RPS")
            break

        rps += 100

# Example result:
# Baseline latency: 50ms
# At 5000 RPS: latency = 55ms ✓
# At 8000 RPS: latency = 75ms ⚠️ Degradation starts
# At 10000 RPS: latency = 150ms 🚨 Saturation!

# Set alert: if RPS > 8000 → Warning
```

### 4. Defining Operation Success is a Complex Task

**Business definition of success**:
```
The "Purchase product" operation is successful if:
1. ✅ Payment went through
2. ✅ Order created in DB
3. ✅ Inventory updated
4. ✅ Email confirmation sent
5. ✅ Event recorded in analytics

If at least one is NOT done → operation is NOT successful
(even if HTTP returned 200!)
```

**How to guarantee success registration**:
```python
@transaction
def process_order(order_id):
    try:
        # 1. Payment
        payment = charge_payment(order.id)

        # 2. Create order
        order = create_order(payment.id)

        # 3. Update inventory
        update_inventory(order.items)

        # 4. Send email (asynchronously, but check queue addition)
        queue_email_confirmation(order.id)

        # 5. Record in analytics
        track_event("order_completed", order.id)

        # ✅ ONLY IF EVERYTHING PASSED → record success
        metrics.record("order.success", 1, order_id=order.id)

        # Commit transaction
        db.commit()

        return {"status": "success", "order_id": order.id}

    except Exception as e:
        # ❌ Rollback and record failure
        db.rollback()
        metrics.record("order.failure", 1, error=str(e))
        # Don't return 200! Return 500
        raise
```

---

## Real-world Detection Problems

### Problem 1: Success Spiked

**Scenario**:
```
Normal load: 10,000 success/min
Suddenly:    50,000 success/min
```

**Reasons (not necessarily bad)**:
- 🎉 Viral news mentioned your product
- 📺 TV advertisement
- 🤖 Legitimate scraper (Google bot)
- 🚀 Successful marketing campaign

**How to differentiate**:
```python
# Check correlation with other metrics
if success_rate_up and error_rate_normal and latency_normal:
    # Most likely organic growth → OK
    pass
else:
    # Something is wrong
    alert("Suspicious spike in success rate")
```

### Problem 2: Success Unchanged, But Errors Exist

**Scenario**:
```
Success: stable at 10,000/min
Errors:  suddenly 2,000/min

Total requests = 12,000/min (was 10,000)
```

**What happened**:
- Increase in the number of requests
- But some of them are erroneous
- Success didn't drop (it even increased!)

**Detection**:
```promql
# Need to look at error rate, not success
error_rate = errors / total_requests

# Alert
error_rate > 0.05 → Alert!  # > 5% errors
```

### Problem 3: Success Dropped, But System Works

**Scenario**:
```
Success dropped from 10,000/min to 8,000/min
```

**Reasons (not a bug)**:
- 📱 Button missing on some devices (iOS bug)
- 🌐 Problem with CDN in one region
- 🏢 Large B2B client temporarily paused integration

**How to check**:
```python
# Segmentation by platform
success_by_platform = {
    "iOS": get_success_count(platform="iOS"),
    "Android": get_success_count(platform="Android"),
    "Web": get_success_count(platform="Web")
}

# iOS dropped by 90% → problem in iOS app
if success_by_platform["iOS"] < baseline_ios * 0.5:
    alert("iOS success rate dropped significantly")
```

### Problem 4: Load Dropped, But Everything Works

**Scenario**:
```
Success dropped from 10,000/min to 7,000/min
But: error_rate is stable, latency is normal
```

**Reason**:
```
A large B2B client (30% of traffic) encountered an issue
on their side and stopped sending requests
```

**Detection**:
```python
# Analysis by client
success_by_client = group_by_client(success_metrics)

largest_clients = top_10_clients(success_by_client)

for client in largest_clients:
    current = success_by_client[client]
    baseline = get_baseline(client)

    if current < baseline * 0.5:
        notify_account_manager(
            f"Major client {client} traffic dropped 50%"
        )
```

---

## Central Bank (CB) Recommendations

**Context**: The regulator requires incident reporting.

### Requirement: Seasonality Forecast

**What is needed**:
1. Build a forecast: what the load would have been **if everything was normal**
2. Compare actual load with the forecast
3. If **successful operations are less than the forecast** → this is a failure → report it.

**Implementation**:
```python
from prophet import Prophet

def build_seasonality_model(historical_data):
    """Train a model on historical data"""
    # Get the last 90 days
    df = get_historical_success_count(days=90)

    model = Prophet(
        yearly_seasonality=False,  # No year of data
        weekly_seasonality=True,   # Consider day of week
        daily_seasonality=True     # Consider time of day
    )

    # Add holidays
    model.add_country_holidays(country_name='RU')

    # Add external factors (if any)
    df['marketing_spend'] = get_marketing_spend()
    model.add_regressor('marketing_spend')

    model.fit(df)
    return model

def detect_incident_for_regulator():
    """Detection according to Central Bank requirements"""

    # 1. Forecast of "normal" number of operations
    forecast = model.predict(current_period)
    expected_success = forecast['yhat'].iloc[-1]
    expected_lower_bound = forecast['yhat_lower'].iloc[-1]

    # 2. Actual count
    actual_success = get_current_success_count()

    # 3. Comparison
    if actual_success < expected_lower_bound:
        # Actual operations less than forecast → FAILURE
        deviation_percent = (expected_success - actual_success) / expected_success * 100

        report_incident_to_regulator({
            "type": "service_degradation",
            "expected": expected_success,
            "actual": actual_success,
            "deviation": f"{deviation_percent:.1f}%",
            "timestamp": datetime.utcnow().isoformat()
        })

        return True  # Incident

    return False  # Everything OK
```

**Visualization**:
```
Successful Operations

30k │              ╱‾‾‾╲              ╱‾‾‾╲
    │            ╱╲    ╱╲            ╱     ╲    (forecast + confidence interval)
20k │          ╱╲  ╲  ╱  ╲          ╱       ╲
    │    ╱‾╲ ╱  ╲  ╲╱    ╲    ╱‾╲ ╱
10k │   ╱   ╲╱    ╲       ╲  ╱   ╲╱
    │  ╱              ✕✕✕✕✕✕✕✕             (actual)
  0 └──────────────────────────────────────
    Mon  Tue  Wed  Thu  Fri  Sat  Sun

✕✕✕ - actual value below the lower bound
→ FAILURE for CB → Report needed
```

### Complexity: Correct Forecast

**Problems**:
- 📊 Need high-quality historical data (at least 3 months)
- 🎯 Need to account for many factors (holidays, marketing, external events)
- ⚖️ Balance between sensitivity and false alarms
- 🔄 The model needs to be retrained regularly (every week)

**Best practices**:
```python
# 1. Multiple models for cross-verification
models = [
    ProphetModel(),
    ARIMAModel(),
    LSTMModel()
]

predictions = [model.predict(current_time) for model in models]

# Consensus: if 2+ models say "anomaly" → incident
if sum(p.is_anomaly for p in predictions) >= 2:
    report_incident()

# 2. Adaptive thresholds
threshold = adaptive_threshold(
    historical_false_positive_rate,
    target_false_positive_rate=0.01  # < 1% false alarms
)

# 3. Contextual checks
if is_anomaly and not is_known_event(current_time):
    # Not a holiday, not scheduled maintenance → real failure
    report_incident()
```

---

## Conclusions and Insights

- **Defining a failure is a philosophical question**: Need a **holistic view of the service**, not just technical metrics.

- **Direct Detection > Indirect**: Probes and health checks detect problems faster than ML analysis.

- **Call Center is a Valuable Source**: Users often report problems earlier than automated monitoring.

- **Test in Production**: Probes (synthetic monitoring) are the only way to know if the system is working **right now**.

- **Success > Errors**: Count successful operations, not errors – fewer False Negatives.

- **Kafka producer works ≠ system works**: Check end-to-end flow, not just parts.

- **Count metrics at request start time**: Otherwise, long requests will smear across time buckets.

- **Saturation requires Load Testing**: Without tests, the system's limit is unknown.

- **Segment your metrics**: By platform, region, client – for precise problem localization.

- **Seasonality is Critical**: Without accounting for trends and seasonality – a sea of false alerts.

- **ML for Anomalies, But Use Wisely**: Prophet, ARIMA work, but need adaptation to business specifics.

- **Regulatory Requirements are Serious**: The Central Bank requires forecasts and reporting – automate in advance.

- **4 Golden Signals cover 90%**: Traffic, Errors, Latency, Saturation – start with them.

- **Defining "Success" is Non-trivial**: For each operation, think about what "successfully executed" means.

- **Multiple Models for Important Metrics**: Consensus of multiple models → fewer detection errors.