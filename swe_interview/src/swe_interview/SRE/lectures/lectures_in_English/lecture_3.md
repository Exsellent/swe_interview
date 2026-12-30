### Lecture 3: Distributed Systems Fundamentals

## About This Lecture

This lecture covers the fundamental problems of distributed systems, the consensus problem, the CAP and PACELC theorems, and practical ways to trade consistency for availability and speed.

## Key Questions

- What counts as a distributed system?
- What is the consensus problem and why do we need to solve it?
- What does the CAP theorem state and how should we understand it?
- When should we prefer availability over consistency?
- How does caching change system properties?

---

## Main Part

### Definition of a Distributed System

**Practical definition for this course**:

> A distributed system is **anything outside the computer case**.

**Why such a broad definition**:

```
Inside the computer case:
  - CPU, RAM, disks in one machine
  - Reliable communication
  - Failures are rare
  
Outside the case (the network):
  - Between servers in a datacenter
  - Between a mobile app and a server
  - Between microservices
  - Unreliable communication
  - Failures are common
```

**What we include in a distributed system**:

```
[Mobile Apps] ← Part of the system!
        ↕ (network)
[Web Apps in Browser] ← Part of the system!
        ↕ (network)
[Servers in Datacenter]
  ├─ Microservice 1
  ├─ Microservice 2
  ├─ Database (multiple nodes)
  └─ Message Queues
        ↕ (network)
[Other Datacenters]
```

**Why a mobile app is part of the system**:
- The user might go into the forest (no signal)
- Go down into the subway (poor connection)
- Switch between WiFi and mobile data
- Laptops connect/disconnect
- Travel abroad (roaming, different networks)

**Conclusion**: The network between client and server is **extremely unreliable**.

---

## The Consensus Problem

### What Is It?

**Definition**: 
> The consensus problem is when a distributed system needs to **agree on a single value**.

**Real-life examples**:
- Parents agreeing on a child’s name
- 10 people on a team choosing a common goal
- An orchestra synchronizing to start playing together

**IT examples**:
- Agreeing on an object identifier
- Master election
- Agreeing on the order of events
- Deciding who processes a task

### Why Is It Hard to Agree?

**Problems in a team of 10 people**:
- Someone missed the meeting (sick, on vacation)
- Someone was on their phone
- Someone was on a business trip
- It was written in Jira, but not everyone read it
- → Someone always doesn’t know something

**Problems in IT systems**:
- Network connections can drop
- Messages can be lost
- Nodes can fail
- Network delays
- → Guaranteeing synchronization is very difficult

### Ways to Solve Consensus

#### 1. Avoid Consensus (The Best Approach)

**Example**: UUID/ULID for identifiers

```
Problem:
  Two servers want to create an object
  Need a unique ID
  How to avoid conflicts?

Bad solution (requires consensus):
  ID = counter (1, 2, 3, ...)
  Need to agree on who takes which number

Good solution (no consensus needed):
  ID = UUID (generated locally)
  Collisions are practically impossible
  No need to coordinate
```

**Algorithms for unique IDs without coordination**:
- UUID (128-bit random)
- ULID (time + randomness)
- Snowflake ID (timestamp + worker_id + sequence)

#### 2. Choose One Leader (Master)

**Real-life analogy**: Conductor in an orchestra

```
Without a conductor:
  Musicians must constantly synchronize
  Hard to start playing at the same time
  
With a conductor:
  Everyone looks at one person
  He gives the signal → everyone starts
  Simpler and faster
```

**In IT**:
```
[Master Server] ← Everyone asks it
  - Issues IDs
  - Resolves conflicts
  - Source of truth
```

**Problem**: The master can fail → need a new master

**Solution**: Periodically elect a new master (master election)

#### 3. Use Distributed Consensus Algorithms

**Algorithms** (ready-made, don’t implement yourself):
- Paxos
- Raft
- Zab (used in ZooKeeper)

**Systems that solve consensus**:
- ZooKeeper
- etcd
- Consul

**When to use**: When you need high fault tolerance and cannot afford a single master.

### Visible Examples of Consensus

#### Git (Version Control)

**Problem**: Many developers changing the same code

**Git’s solution**:
- No central master (unlike Jira)
- Everyone works locally
- Synchronization when needed
- Conflicts resolved during merge

**Property**: Eventual consistency

#### Blockchain

**Problem**: Agree on transactions without a trusted central party

**Solution**: Consensus algorithms (Proof of Work, Proof of Stake)

**Use case**: Financial transactions without a trusted intermediary

---

## CAP Theorem

### Three Properties

#### C — Consistency

**What it means**:

> If a client writes to the system and receives confirmation, then **any subsequent read** from any node will return that write (including all its effects).

**Consistent system example**:
```
1. Client writes to Node 1: "balance = 100"
2. Receives confirmation: "OK"
3. Node 1 fails
4. Client reads from Node 2
5. Sees: "balance = 100" ✅

→ Consistent
```

**Non-consistent example**:
```
1. User sent money to a friend
2. Got: "Sent"
3. Looks at transaction history: transaction is there ✅
4. Looks at balance: amount hasn’t changed ❌

→ Not consistent (different parts of the system are out of sync)
```

#### A — Availability

**What it means**:

> The system **responds to the request** without an error (does not return “service unavailable”).

**Important**: Returning “invalid request” still counts as availability (it responded correctly).

**Not availability**: Errors like “database unavailable” or “no connection”.

#### P — Partition Tolerance

**What it means**:

> The system continues to work even if communication between some nodes is broken.

**Example**:
```
[Node 1] ─╳─ [Node 2]  ← Connection lost

Partition Tolerance = system works despite the partition
```

### CAP Theorem Statement

**CAP Theorem**:

> In the presence of network problems (Partition), you can guarantee **only one** of the following:
> - **C** (Consistency)
> - **A** (Availability)

**Impossible**: C + A + P at the same time

**When the network is fine**: C + A is possible

### Visualization

```
No network issues:
  ✅ Consistency + Availability → Possible

Network issues:
  ✅ Consistency + Partition Tolerance (CP)
     OR
  ✅ Availability + Partition Tolerance (AP)
  
  ❌ C + A + P → Impossible
```

---

## PACELC Theorem (CAP Extension)

### Formulation

**PACELC** reads as:

> **P**artition:
>   - Either **A** (Availability)
>   - Or **C** (Consistency)
>
> **E**lse (when network is fine):
>   - Either **L** (Latency — speed)
>   - Or **C** (Consistency)

### What PACELC Adds

**Insight**: Even when the network is fine, **consistency slows things down**.

**Why**:
```
Consistent system:
  1. Write goes to multiple nodes
  2. Wait for confirmation from all
  3. Only then respond to client
  → Slow

Fast system:
  1. Write to one node
  2. Respond to client immediately
  3. Sync with others later
  → Fast, but not consistent (yet)
```

**Real-life example**:
```
10 friends working consistently:
  - Constantly on calls
  - Coordinate every step
  - Everyone always knows everything
  → Slow

10 friends working fast:
  - Work independently most of the time
  - Sync periodically
  - Some moments of desynchronization
  → Fast
```

---

## Practical Trade-off Examples

### Mobile Apps: Unreliable Network

**Scenario**: Note-taking mobile app

**Option 1: Consistency (CP)**:
```
1. User creates a note
2. App sends to server
3. No connection → "Error. Try later"
4. User cannot work

→ Consistent, but unavailable without connection
```

**Option 2: Availability (AP)**:
```
1. User creates a note
2. Saved locally (cache)
3. "Note created" (even offline)
4. Sync when connection returns

→ Always available, temporarily inconsistent
```

**What users prefer**: Option 2 (AP)

**Why**: Better to work offline with local data than not work at all.

### Banking Apps: Balance vs Transfers

**Lecturer’s real experience**:
```
Moscow Metro:
  1. Tapped the card
  2. Passed through the turnstile (availability ✅)
  3. Notification: "60₽ deducted"
  4. Check app: transaction missing ❌
  5. After a few hours: transaction appears ✅
  
→ Availability > Consistency
```

**Why it’s acceptable**:
- Passing through the metro is critical (right now)
- Showing the transaction in history is non-critical (you’ll see it later)
- Users don’t mind

**Another example**:
```
Transfer to a friend:
  1. Clicked "Send 1000₽"
  2. "Sent" ✅
  3. Check history: transaction is there ✅
  4. Check balance: not updated ❌
  5. After a minute: balance updates ✅
  
→ Temporary inconsistency, but it works
```

**Lecturer’s conclusion**:
> Even in banking, people often prefer availability over consistency — they want it to work *now*.

---

## Caching: The Main Trade-off Tool

### Basic Architecture Without Cache

```
[Client] → [Server] → [SQL Database]
                         ↓
                    Consistent
                    But slow under load
```

### With Cache (Typical Solution)

```
[Client] → [Server] → [Memcached/Redis] ← Fast, but possibly stale
                  ↘
                   [SQL Database] ← Slow, but accurate
```

**Effect**:
```
Write:
  1. Client writes to DB
  2. DB confirms
  3. Cache invalidation (optional)
  
Read (if DB is down):
  → Read from cache
  → System is available ✅
  → Data may be stale ❌
```

**Trade-off**:
- ✅ Higher availability (works even if DB is down)
- ✅ Better performance (cache is faster)
- ❌ Lower consistency (cache may be outdated)

### Caching Variants

#### Option 1: Cache First, Consistency Later

```
Read:
  → Always from cache
  → Fast ✅
  → Possibly stale data

Write:
  → To DB
  → Invalidate cache in background
  → Asynchronous
```

**Use case**: Social feeds, news, non-critical data

#### Option 2: Cache with Validation (Consistent Cache)

```
Read:
  1. Check cache
  2. Validate with master (freshness)
  3. If stale → read from DB, update cache
  
Write:
  4. Write to DB (master)
  5. Invalidate ALL caches
  6. Only then → client confirmation
  → Slower, but consistent
```

**Use case**: Critical data (account balance, inventory)

---

## Historical Examples: Plastic Cards

### Swiping a Card Through a Terminal

**How it worked (long ago)**:
```
1. Embossed card with raised numbers and name
2. Placed on a plate (not iPad)
3. Covered with carbon paper
4. Rolled a special handle over it
5. Numbers imprinted on paper
6. Manually wrote the amount
7. Client signed
8. Evening → accountant took papers to the bank
9. Bank processed transactions
```

**Properties**:
- ✅ Availability: Very high (worked everywhere, no connection)
- ❌ Consistency: Very low (bank learned about transaction the next day)
- ✅ Latency: Instant for the client

**Why it was progress**:
> No need to carry cash. The bank guaranteed payment upon card presentation.

### Why Raised Numbers on Cards?

**Question**: Why were the numbers embossed?

**Answer**: To make mechanical imprints on paper.

**Why it lasted so long**: Backward compatibility — old terminals still worked.

**Today**: Numbers still exist on some cards, but not raised.

### Terminals on Airplanes

**Scenario**: Paying by card on a plane (before widespread WiFi)

**How it worked**:
```
1. Terminal stored transaction locally
2. Plane landed
3. Terminal connected to network
4. Sent all transactions to the bank
5. Bank processed them
```

**Trade-off**: Availability during flight, consistency later.

### Card Verification by Phone

**Extra protection** (for suspicious amounts):
```
1. Merchant accepted the card
2. Called the bank using the number on the card
3. Gave card number
4. Bank checked: “Sufficient funds? Not stolen?”
5. Bank approved or declined
```

**Effect**: 
- Higher consistency (checked actual balance)
- Lower transaction speed (waiting for the call)

---

## What Do Users Prefer?

### General Pattern: Availability > Consistency

**Banking apps**:
```
“I’ll check the balance later, just make the transfer now”
```

**Messengers**:
```
Better to show cached messages than:
  - Show nothing
  - Load slowly from the server
```

**Online stores**:
```
Ideal:
  - If item is in catalog → definitely in stock (consistency)
  
Reality:
  - Item in catalog, added to cart
  - At checkout: “Sorry, item is out of stock” ❌
  - → Not consistent, but high availability
```

**Why they do this**: Checking stock on every view is slow and expensive.

### Latency vs Consistency

**Even when the network is fine**, users choose speed:

**Social networks (VK, Instagram)**:
```
Ideal:
  - See ALL the freshest posts from friends (consistent)
  
Reality:
  - Show quickly
  - Posts may appear with delay
  - Eventual consistency
  
→ Speed > Consistency
```

---

## Architectural Implications

### Engineers Often Think Differently

**Lecturer’s observation**:
> Engineers often start by designing consistent systems, then rewrite them for availability and speed.

**Why**:
- Influence of SQL databases (ACID guarantees)
- Many books about transactions
- Taught the importance of consistency

**History**: Popularity of MySQL, PostgreSQL → mindset “everything must be in a transaction”

**Recommendation**:
> **By default**, design the system to be available and fast.
> Add **consistency** only where it is truly critical.

### Reliability-Driven Architecture

**If architecture thinks about reliability**, ask during design:

- How will this work **during network problems**?
- What is more important: consistency or availability?
- Do we need consistency **everywhere** or only in critical places?
- How quickly will we detect the problem?
- Can we avoid distributed consensus?

---

## Practical Advice

### Where Consistency Is Needed

**Critical areas**:
- Financial transactions (debit/credit)
- Inventory (stock at checkout)
- Reservations (tickets, hotels)
- Auctions

### Where You Can Sacrifice It

**Non-critical areas**:
- Transaction history (eventual consistency)
- News feed
- Comments and likes
- Message history
- Statistics and analytics

### Conscious Choice

**When designing every feature, ask**:
```
1. What is more important: availability or consistency?
2. What is more important: speed or consistency?
3. What happens if data is temporarily inconsistent?
4. Is this acceptable for the user?
```

---

## Conclusions and Insights

- **Distributed system = anything outside the computer case**: Mobile apps, microservices, DB replicas — all are distributed systems
- **The network is extremely unreliable**: Especially between client and server (mobile, WiFi)
- **Consensus is hard**: Avoid it whenever possible (UUID instead of counters)
- **CAP**: During network partitions choose either consistency or availability
- **PACELC**: Even without partitions, consistency slows you down
- **Users choose A and L**: Availability and speed matter more than consistency in most cases
- **Cache is the main tool**: Simplest way to increase availability and speed (at the cost of consistency)
- **Design for AP by default**: Add consistency only where it’s critical
- **Historical example works**: Plastic cards — 50 years of success with eventual consistency
- **Even banks sacrifice consistency**: Metro, transfers, balance — temporary inconsistency is acceptable
- **Engineers bias toward C**: Influenced by SQL databases, they over-design for consistency
- **Eventual consistency is normal**: In modern systems most data is not instantly synchronized
- **Master election is a special case of consensus**: Choose one leader, everyone talks to it
- **Ready-made algorithms exist**: Paxos, Raft, ZooKeeper — don’t reinvent the wheel
- **Consistency only where critical**: Payments, stock, reservations — everything else can be eventual

---
