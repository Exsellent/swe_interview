### Lecture 1: Introduction to Reliability and SRE

## About This Lecture

The first lecture of the SRE course introduces the course itself, the concepts of system reliability and availability, the factors that affect reliability, and the philosophy of approaching the topic.

## Key Questions

- What is reliability and how does it differ from availability?
- What factors influence system reliability?
- Can reliability be measured?
- How to study this course effectively?
- What is the difference between SRE and DevOps?

## Reliability vs Availability

### The Problem of Definition

**Question**: What counts as a failure?

**Philosophical dilemmas**:

- The system slowed down 2x — is that a failure or not?
- Slow performance leads to user churn, but there are no complaints yet.
- A UI bug affecting one product — is it a system failure or a product failure?
- Data is being written to Kafka, but nobody is reading it — technically everything works, but the business function is broken.

**Conclusion**: Defining a failure requires a holistic view of the service, not just technical metrics.

### Terms Used in This Course

**Reliability**:

- About the **future** and the **current state** of the system.
- Evaluation: "How likely is it that the system will continue to work without failures?"
- A characteristic of the system **as it exists right now**.

**Availability**:

- About the **past**.
- Measured as: What percentage of time the system was working without failures.
- A historical metric.

**Important**: A system can be reliable, but availability can drop due to external factors (earthquake, DDoS, etc.).

### Examples of Availability Measurement

**99% uptime in a month**:

```
30 days × 24 hours = 720 hours
1% downtime = 7.2 hours of unavailability

If this happens at night → acceptable for some systems
If this happens during the day → bad result
```

**99.9% vs 99.99%**:

```
99.9%  = ~43 minutes of downtime per month
99.99% = ~4.3 minutes of downtime per month
```

**Context matters**:

- For an entertainment service, 99% may be acceptable.
- For a payment system, 99.9% is a disaster.

---

## Factors Affecting Reliability

### What Influences System Reliability

#### 1. Architecture

**The most important factor**:

- Monolith vs Microservices
- Component coupling
- Presence of single points of failure (SPOF)
- Geo-replication

**Impact**: Maximum — architecture sets the ceiling for reliability.

#### 2. Hardware

**Characteristics**:

- Hardware reliability
- Geographic distribution
- Quality of Service from providers

**Impact**: Limited — we don’t design the hardware, we only choose it.

#### 3. Load

**Nuance**: We don’t control the actual load.

**What we do control**:

- What load the system was designed for
- How accurate our forecasts are
- How the system behaves when the load is exceeded

#### 4. Team Processes

**Impact**:

- How quickly changes are introduced
- Testing practices
- Code review
- Release process

**Real-world statistic**:
> **~70% of failures** occur due to changes. During New Year holidays (when almost no one deploys), there are almost no failures.

#### 5. People and Qualifications

**Factors**:

- Team experience
- System knowledge
- Speed of onboarding new hires
- Staff turnover

#### 6. Code Quality and Structure

**Patterns**:

- How code is typically written
- Presence/absence of comments
- Readability

**The Documentation Paradox**:

```
Too many comments:
  → Slows down development
  → Nobody reads them
  → Doesn’t help

Too few comments:
  → Unclear code
  → Errors during changes
  → Long debugging during incidents

The right approach:
  → Comment what helps you NOT MAKE MISTAKES during changes
  → Comment what helps you understand the system DURING AN INCIDENT
```

#### 7. Reliability of Partners / Dependencies

**Dependencies**:

- External APIs
- Open-source libraries
- Third-party software
- Cloud providers

**Same story**:

- Their architecture
- Their team
- Their processes
- How much can we influence? Very little.

---

## How to Measure Reliability?

### The Measurement Problem

**What we can measure accurately**:

- ✅ Past availability (% uptime)
- ✅ Number of failures in a period
- ✅ Correctness of a specific algorithm

**What we cannot measure accurately**:

- ❌ Architecture quality (only expert assessment)
- ❌ Code quality (linters give only an approximate picture)
- ❌ Engineers’ qualifications (exams are not a good indicator)
- ❌ Process effectiveness

### The Only Real Way — Expert Assessment

**Problems**:

- Experts often disagree
- Everyone focuses on their own area
- It’s hard for a manager to know whom to trust

**Conclusion**: There is no precise, objective metric for reliability.

### What to Do in Practice?

**Principle**:
> Look at **historical failures** and apply the practices that would have helped prevent them.

**Algorithm**:

```
1. Analyze our own fuck-ups
2. Identify which principles/practices would have helped
3. Apply only those practices
4. Don’t try to apply EVERYTHING at once
```

**Life Analogy**:

```
Reading 100 self-development books
→ It’s impossible to apply everything
→ Analyze your own failures
→ Choose only what protects you from YOUR weaknesses
```

---

## Continuum: Past → Future

### Continuity of System State

**Why past availability → future reliability forecast**:

✅ **What doesn’t change abruptly**:

- Architecture
- Most of the code
- The team (completely)
- Processes

✅ **There is continuity**:

```
Yesterday: 99.9% uptime
Today: The system is roughly the same
Tomorrow: We expect roughly 99.9%
```

❌ **When continuity breaks**:

- Key team member leaves
- Major refactoring
- New architecture
- Process changes

**Real-life example**:
> "This store is reliable" — you judge based on past experience, without seeing their code.

---

## SRE vs DevOps

### Historical Context

**Old Model (pre-DevOps)**:

```
[Development Team]
    ↓ Writes software
    ↓ Documents it
    ↓ "Sells" it internally
[Operations Team]
    ↓ Receives the software
    ↓ Reads the documentation
    ↓ Operates it

Problems:
- No communication between teams
- Long development cycles
- Software not adapted for operations
```

### Original DevOps Idea

**Core**: **Dev**elopers + **Op**eration**s** work **together**.

**Principles**:

- Sit in the same office
- Joint meetings
- Development considers operations
- Operations influence development

**Important**: DevOps is not a job title — it’s an **approach** to how two professions work together.

### Modern Understanding of DevOps

**Today "DevOps engineer" usually means**:

- Setting up CI/CD
- Infrastructure as Code
- Deployment automation
- Monitoring and alerting
- Often — first-line incident response

**DevOps Practices**:

- Continuous Integration
- Continuous Delivery/Deployment
- Infrastructure as Code
- Fast releases

**Focus**: Speed of delivering changes.

### SRE — Google’s Approach

**Site Reliability Engineering**:

- Engineers responsible for service **reliability** (availability)
- Work **with** developers, but not necessarily in the same location
- Often deeply understand the code and architecture

**Focus**: System reliability.

**Real Example** (the lecturer worked as SRE for Google Search):

```
SRE team in one country
Developers — in other countries
They didn’t sit together physically
But collaborated closely
```

### Key Differences

| Aspect                | DevOps                                  | SRE                              |
|-----------------------|-----------------------------------------|----------------------------------|
| **Main Goal**         | Delivery speed                          | Reliability                      |
| **Focus**             | CI/CD, automation                       | Incident handling, architecture  |
| **Work with Code**    | Rarely touch the application code       | Often influence architecture     |
| **Metrics**           | Release frequency, lead time            | Uptime, MTTR, error budget       |

### What Matters for This Course

**Lecturer’s Position**:
> A reliable system comes only from good architecture and good code. Therefore, SREs **must** influence development.

**Difference from Classic DevOps**:

- DevOps engineers often don’t dive deep into application code
- SREs must understand architecture and influence it

**This course is about SRE, but**:

- We will touch on DevOps practices (CI/CD)
- The main emphasis: **how to make systems more reliable**, not just faster
- (Though you can achieve both at the same time)

---

## Real Incident Example: UI Failure

### Case: Two "Delete" Buttons

**System**: Disk array management interface

**Interface Problem**:

```
[List of disk partitions]

☑ Partition 1
☑ Partition 2
☑ Partition 3
☐ Partition 4

[Delete Selected] ← Button 1 (left)



                      [Delete ALL] ← Button 2 (right)
```

**What Happened**:

1. Engineer wanted to delete selected partitions
2. Accidentally clicked "Delete ALL"
3. Confirmation dialog appeared: "Are you sure?"
4. He was used to confirming (did it often)
5. Deleted **ALL** partitions on the array
6. Outage → restored from backups

**Design Issues**:

- Two similar buttons with very different consequences
- Same confirmation text for both
- Critical action button not visually highlighted
- Easy to click by mistake

**Manufacturer’s Solution**: After a firmware update, one of the buttons disappeared (the company ran into the same problem).

**Conclusion**:
> Even UX affects the number of incidents. A convenient admin interface = fewer operator errors.

---

## Principles of Applying Knowledge

### Don’t Try to Apply Everything

**Problem**:

```
The course will give you 100+ practices
Applying all of them → impossible
Trying to apply all → nothing works
```

**Solution**:

```
1. Study all approaches
2. Analyze YOUR own failures
3. Apply only what would have prevented THEM
4. Gradually expand your toolkit
```

**Analogy**: Self-development books — impossible to apply everything. Choose what fixes **your** weaknesses.

### Context Is Everything

**Context Factors**:

- Organization size (startup vs corporation)
- System criticality (Mars rover vs chat)
- Reliability requirements (99% vs 99.999%)
- Business model (B2C vs B2B)
- Development stage (MVP vs mature product)

**Context Examples**:

**Mars Rover**:
- Requirements: 99.99999% reliability
- Few attempts, cannot fix remotely
- → Apply everything possible

**Startup**:
- Speed is more important than reliability
- Can skip many practices
- → Minimal set

**Large Bank** (lecturer’s context):
- High reliability requirements
- But not space-level
- Many services
- → Balanced approach

---

## Conclusions and Insights

- **Reliability ≠ Availability**: The former is about the future/present, the latter about the past
- **No single reliability metric**: Only expert assessment or historical judgment
- **~70% of failures come from changes**: Stop deploying and you’ll have fewer incidents (but this is an anti-pattern)
- **Architecture is the main factor**: It sets the reliability ceiling
- **Apply what you need, not everything**: Look at your own failures
- **Context is critical**: Startup, bank, and Mars rover need different approaches
- **Principles outlive technologies**: That’s why the course focuses on principles, not Kubernetes
- **Analysis > Skepticism**: Critical thinking means asking “why?”, not “this is wrong”
- **UI affects failures**: Even admin interfaces can cause disasters
- **DevOps ≠ SRE**: DevOps is about speed, SRE is about reliability (though they can be combined)
- **Notes are for structuring thoughts**, not re-reading
- **Principles apply everywhere** — not just in IT, but in life
- **Systems are constantly changing**: Past availability is no guarantee for the future
- **Experts disagree**: In fuzzy areas there is no single right answer
- **Start small**: Better to apply 3 practices well than 30 poorly

---

