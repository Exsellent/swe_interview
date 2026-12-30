### Lecture 2: Decomposing Reliability

## About This Lecture

This lecture focuses on breaking down the concept of reliability into its components, understanding what affects recovery speed, the problems of asynchronous architectures, and the basic principles of working with system reliability.

## Key Questions

- What does system reliability consist of?
- What does “fix it quickly” actually mean, and what stages does it include?
- Why are IT systems inherently fragile?
- What problems do asynchronous queues create?
- What principles should everyone working with reliability know?

---

## Decomposition of Reliability

### The Reliability Formula

**A reliable system** = Rarely breaks + Can be fixed quickly

```
Reliability
    ├─ 1. Rarely breaks
    │     ├─ Not for all users
    │     └─ Not the entire functionality
    │
    └─ 2. Can be fixed quickly
          ├─ 2.1. Detect quickly
          ├─ 2.2. Find the root cause quickly
          ├─ 2.3. Fix quickly
          └─ 2.4. Eliminate the consequences
```

---

## 1. Rarely Breaks

### What Affects Failure Frequency

**Factors** (from the previous lecture):
- Architecture
- Code quality
- Configuration
- Hardware choices
- Team processes
- People’s qualifications

**Important nuance**: “Rarely” and “not completely”.

**“Not completely” means**:
```
✅ Works for 99.9% of users
✅ Only the web interface is down, but mobile apps still work
✅ Only 1 out of 100 endpoints is broken
```

**Real example**:
> Recently the web interface stopped working, but mobile apps continued to function. There were almost no calls to the call center — the mobile apps saved the situation.

---

## 2. Fix It Quickly

### 2.1. Detect Quickly

**Why it matters**: The sooner you know about a problem, the sooner you can start fixing it.

**Tools**:
- Monitoring
- Alerting
- User reports to the call center

**Anti-example**:
> The problem was discovered after 2 hours → fixing started after 2 hours → total downtime increased by 2 hours.

### 2.2. Find the Root Cause Quickly

**Important**: You don’t always need to find the cause to fix the issue!

**Universal quick fixes** (without knowing the cause):
- Simple reboot
- Switch traffic to a replica
- Drain traffic from problematic nodes

**But**: After the quick fix, you **must** find the root cause to prevent recurrence.

### 2.3. Fix Quickly

**Temporary workaround ≠ Root cause elimination**

**Examples of temporary fixes**:
```
Node failed → Rerouted traffic → “Fixed” (system is working)
BUT: The node is still broken → Need to investigate why
```

**Common mistake**: “We rerouted the traffic and think everything is fine” 🚨

### 2.4. Eliminate the Consequences

**Problem**: Engineers often forget this step.

**Example: SMS Queue**

#### SMS System Architecture

```
[Various services] → [Kafka queue] → [SMS sender] → [Mobile networks]
```

**Types of SMS**:
1. **Transaction notifications** (non-urgent)
2. **One-time passwords (OTPs)** (urgent, TTL ~5 minutes)

#### Problem Scenario

**What happened**:
```
1. SMS sender went down for 2 hours
2. 2 million messages accumulated in Kafka
3. System was restored
4. Started processing the backlog
```

**Issues**:

**Problem 1**: Clearing the queue takes another 30-60 minutes
```
System is “restored”, but:
- Old SMS messages are still being sent
- New OTPs will only be delivered in an hour
- For the user, the system is still not working
```

**Problem 2**: OTPs have expired
```
User requested a password 2 hours ago
Receives it now (after 2.5 hours)
The password is no longer valid → useless
```

**Conclusion**:
> Restoring operability ≠ Eliminating consequences

#### Solutions for the SMS Queue

**Option 1**: Clean up expired messages
```python
# On recovery: delete all OTPs older than 5 minutes
def cleanup_expired_otp():
    messages = kafka.read_all()
    for msg in messages:
        if msg.type == "OTP" and msg.age > 300:  # 5 minutes
            kafka.delete(msg)
```

**Option 2**: Two separate queues (much better!)
```
[Kafka: Notifications] ← Long queue (keep for a long time)
        ↓
[SMS sender]

[Kafka: OTP] ← Short queue (TTL=5 minutes, auto-drop old ones)
        ↓
[Priority processing]
```

**Advantages of two queues**:
- ✅ OTPs are processed with priority
- ✅ Old OTPs are automatically dropped
- ✅ After recovery, new OTPs are sent immediately
- ✅ Notifications don’t block urgent messages

---

## Why IT Systems Are Inherently Fragile

### Poll: Are IT systems stable or unstable?

**Results**:
- **Unstable**: ~70%
- **Stable**: ~30%

### Concept from Nassim Taleb (*Antifragile*)

**Two types of systems based on how they react to stress**:

#### Fragile (Unstable) Systems
- Any impact → **gets worse**
- Cannot adapt
- Accumulate damage

**Examples**: Wooden furniture, glass, non-living objects

#### Antifragile (Resilient) Systems
- Moderate stress → **gets stronger**
- Can adapt
- Improve under pressure

**Examples**: Muscles (get stronger after the gym), immune system

### IT Systems Are Extremely Fragile

**Why**:
```
Traffic increases → System crashes (doesn’t “grow new processors”)
One processor fails → Performance drops (doesn’t “grow a new one”)
Time passes → Software becomes outdated, vulnerabilities appear
```

**Conclusion**:
> IT systems do not adapt on their own. Any impact carries hidden danger. Making them reliable is an extremely difficult task.

---

## Problems of Asynchronous Architectures

### Typical Kafka-Based Architecture

```
[Mobile App]
        ↓
[BFF (Backend for Frontend)]
        ↓
[Kafka Queue 1]
        ↓
[Anti-fraud System]
        ↓
[Kafka Queue 2]
        ↓
[Scoring System]
        ↓
[Kafka Queue 3]
        ↓
[Decision Engine]
        ↓
[Kafka Queue 4]
        ↓
[User Notification (SMS)]
        ↓
[Mobile Networks]
```

**At first glance**: The architecture looks fault-tolerant
- ✅ If Scoring is down, BFF can still accept applications
- ✅ Kafka persists messages to disk
- ✅ Processing continues after recovery

### Reliability Perspective Problems

#### What’s hard to understand in such architecture:

**1. Did we lose the application?**
```
Application reached BFF
Written to Kafka 1
Did Anti-fraud read it? Or is it stuck?
Did Scoring process it?
→ Unclear
```

**2. What status should we show the user?**
```
User: “Where is my application?”
System: “Umm... it’s somewhere in progress...”
```

**3. Is the application stuck at some step?**
```
Application has been in Kafka 2 for 3 hours
Is this normal? Is the system overloaded? Or broken?
```

**4. How do we detect a failure quickly?**
```
Scoring failed an hour ago
Symptoms:
  - Kafka 2 is accumulating messages ← Not immediately obvious
  - Users aren’t getting responses ← But they’re waiting quietly
  - Everything fills up after 2 hours → Too late
```

### Why This Is Bad for Reliability

It breaks point **2.1** (Detect quickly):
```
❌ Failure becomes visible only after 1-2 hours (when backlog grows)
❌ Or when users finally start complaining
❌ Unclear exactly which stage has the problem
```

### Reliability-Driven Architecture

If architecture is designed with reliability in mind from the start, you need to plan:

**1. How do we know nothing is stuck?**
```
Every application has:
  - Timestamps for each stage
  - Timeout detection (if older than N minutes at a stage → alert)
```

**2. How do we understand the current status?**
```
Single state table:
  application_id | stage          | timestamp           | status
  123           | antifraud      | 2024-09-11 10:00   | processing
  123           | scoring        | 2024-09-11 10:05   | processing
  456           | decision       | 2024-09-11 10:10   | completed
```

**3. How do we guarantee we didn’t lose an application?**
```
End-to-end monitoring:
  - Incoming applications counter
  - Counter at each stage
  - Successfully completed counter
  
  If incoming ≠ completed + in_progress → problem
```

**4. How do we quickly detect stuck applications?**
```sql
SELECT COUNT(*) FROM applications
WHERE stage = 'scoring'
  AND timestamp < NOW() - INTERVAL '10 minutes'

If > 0 → Alert: applications are stuck at scoring
```

---

## Core Principles of Working with Reliability

### Principle 1: Hope Is Not a Strategy

**“Hope is not a strategy”** (Google SRE motto)

**Anti-pattern**:
```
“Maybe it’ll be fine”
“It probably won’t happen”
“We’ve been stable for 2 years, so everything is good”
```

**Correct approach**:
```
If the consequences are unacceptable → prepare in advance
Even if the probability seems low
```

**Real example** (7 years ago):
> The lecturer insisted on building their own alerting tools instead of buying foreign ones.
>
> Question: “Why?”
>
> Answer: “They already tried to block Telegram. We don’t know what will happen with foreign software.”
>
> Result: Today the in-house tools are saving the company — foreign ones are blocked.

### Principle 2: Production Issue = Highest Priority

Seems obvious? Apparently not.

**Things the lecturer has seen**:
- ❌ People hesitate to leave a meeting
- ❌ They finish their call first
- ❌ They complete a candidate interview
- ❌ **Worst**: Went to lunch while fixing a production issue 🤦

**Correct behavior**:
```
1. Get a call/alert about a production problem
2. Apologize and immediately step away
3. Start working on the issue
4. Food, sleep, meetings — AFTER
```

This requires a company culture where it’s acceptable.

### Principle 3: Prepare for Incidents in Advance

**What to prepare**:
- Good, detailed logs
- Monitoring
- Automated recovery
- Team training
- Chaos engineering rehearsals
- Backups
- Runbooks
- Thoughtful architecture

**Architecture is also preparation**:
> When you design a fault-tolerant architecture, you are preparing for failures in advance.

**Conclusion**: A prepared engineer fixes things faster and better.

### Principle 4 (Anti-pattern): “If It Ain’t Broke, Don’t Fix It”

**Why this is dangerous**:

❌ Violates Principle 1 (Hope is not a strategy)  
❌ Violates Principle 3 (Lack of preparation)

**Paradox**:
```
More changes → More incidents → But we fix them quickly (we know the system)
Fewer changes → Fewer incidents → But when something breaks, recovery takes forever
```

**Modern solution**: Frequent releases + automation (DevOps/Continuous Deployment).

**Google Cloud example**:
> If a service has had no new commits for 6 months → a bot starts spamming developers: “Please rebuild to make sure it still builds and deploys.”

### Principle 5: Simple but Working > Complex but Ideal

**Context**: Debates about whether reliability is needed.

**Rule**:
> A simple working service is better than an unimplemented complex one with tons of features.

**But**:
- For a startup: features matter more than reliability
- For a mature business: reliability is critical

**Law**: Complexity increases the number of failures.

**Conclusion**: Don’t add complexity unless necessary.

### Principle 6: Every Incident Is Learning Material

**The only way** to live with fragile systems:

```
Incident → Analysis → Learning → Improvement → Fewer incidents
```

**Nassim Taleb (*Antifragile*)**:
> If something doesn’t kill you and you learn from it → you become stronger.

**In SRE terms**: Incidents are necessary. They show us weak spots.

---

## The Human Factor and Mistakes

### The Biggest Source of Failures

**Question**: What is the main source of incidents?  
**Answer**: **People. Everyone makes mistakes.**

### Real Stories

#### Story 1: Experienced Engineer and Firmware Bug

**What happened**:
```
Task: Reconfigure a router (change 1 command)
Procedure: Create a ticket, write a plan, do it at night
Engineer: Very experienced, “It’s a simple command, I’ll do it quickly during the day”

Result:
  1. Entered the correct command
  2. On the correct router
  3. But this firmware version had a bug
  4. Command caused complete router failure
  5. Major daytime outage (instead of a small nighttime one)
```

**Conclusion**: Even experienced engineers make mistakes. Procedures exist for a reason.

#### Story 2: Intern and Production Database

**What happened**:
```
Intern ran tests
Tests do: DROP ALL TABLES for cleanup
Problem: Ran them against the production database (it was accessible to everyone)

Result: All data deleted → restored from backups
```

**Two mistakes**:
1. Intern didn’t check the target database
2. **Systemic**: Production DB was accessible to all developers

### Why “Human Factor” Is a Useless Term

**Why the lecturer dislikes it**:
```
“Failure due to human factor” = “Someone made a mistake”

Question: What should we do?
Answer: ???
```

It gives no actionable information.

**Correct approach** — be specific:
- “QA missed this edge case”
- “Tests weren’t run to save time”
- “Production DB was accessible to everyone”
- “No confirmation before destructive action in UI”

### Blameless Culture

**What NOT to do**:
- Blame emotionally
- “How could you?!”
- Punish or fire for the first mistake

**What TO do**:
- Understand the exact moment the error occurred
- Understand how others could make the same mistake
- Change processes/tools to reduce probability
- Train the team

**Principle**:
> If a reasonable, trained, experienced person made a mistake — it’s not their fault. People make mistakes. We must fix the system, not blame the person.

**However**: This is not “forgive everything” — repeated errors or ignoring procedures require different handling.

---

## Conclusions and Insights

- **Reliability = Rarely breaks + Fix quickly**: Work on either reducing breakage or speeding up recovery
- **“Quickly” includes detection, diagnosis, fix, AND consequence elimination**
- **IT systems are extremely fragile**: They don’t adapt automatically
- **Recovery ≠ Eliminating consequences** (classic SMS queue example)
- **Two queues are better than one**: Separate urgent and non-urgent — a fundamental reliability pattern
- **Asynchrony hurts observability**: Kafka is convenient but makes it hard to know “Where is my request now?”
- **Reliability-Driven Architecture**: Design monitoring and visibility from day one
- **“Hope is not a strategy”**: Prepare for low-probability but high-impact events
- **“If it ain’t broke, don’t fix it” is an anti-pattern**
- **Everyone makes mistakes**: The system must account for that
- **“Human factor” is useless** — look for concrete, actionable causes
- **Blameless culture ≠ impunity**: Analyze and improve the system
- **Every incident is learning material**: The only sustainable way to live with fragile systems
- **Simple > Complex**: A working simple service beats an unimplemented perfect one

---

