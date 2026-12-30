### Lecture 8: Data Replication Mechanisms

## About This Lecture

This lecture covers data replication mechanisms, the differences between backups and replicas, the choice between synchronous and asynchronous replication, strategies for working with master nodes, and conflict resolution.

## Key Questions

- What is the difference between backups and replicas?
- How do synchronous and asynchronous replication work, and when should you use each?
- What to do when the master node fails?
- How to resolve conflicts in multi-master replication?
- What are the pitfalls of replication and how to avoid them?

---

## Main Part

### Backups vs Replicas

| Characteristic      | Backups                              | Replicas                                  |
|---------------------|--------------------------------------|-------------------------------------------|
| **Mut ability**     | Immutable, fixed snapshots           | Mutable, "live" copies of the data        |
| **Purpose**         | Disaster recovery                    | Fault tolerance and scaling               |
| **Risks**           | Safe from accidental deletion        | Can accidentally delete important data    |
| **Freshness**       | Snapshot at the moment of creation   | Continuously synchronized with the master |

**Important**: A replica can become corrupted or contain incorrect data if something went wrong on the master. Backups protect against such scenarios.

---

### Goals of Replication

#### 1. Read Fault Tolerance

**Main use case**: Distributing read load across multiple nodes.

```
       [Master] ← Writes
         /  |  \
        /   |   \
   [Read] [Read] [Read]
```

**Special case — immutable data**:
- Internet index (updated once a week)
- Archive data
- Static assets

**CDN (Content Delivery Network)**:
- A specialized form of replication
- Caching static data worldwide
- Geographic load distribution
- Examples: Cloudflare, Akamai, AWS CloudFront

#### 2. Reducing Latency

**Geographic proximity to the user**:
- Placing data closer to end users
- Reducing network request latency
- Saving on traffic (local traffic is cheaper than cross-region)

**Example**:
```
EU Users → [EU Replica]
US Users → [US Replica]    ← Synchronization → [Master Asia]
APAC Users → [APAC Replica]
```

---

### Replication and Change Propagation

#### Architecture: Single Master, Multiple Replicas

**Principle**:
- Choose **one node** for writes (the master)
- The master propagates changes to replicas
- Reads can be served from **any node**

```
Client (Write) → [Master] → Replication → [Replica 1]
                                      → [Replica 2]
                                      → [Replica 3]

Client (Read) → [Any node]
```

---

### Synchronous vs Asynchronous Replication

#### Asynchronous Replication

**How it works**:
1. Client sends write to master
2. Master **immediately responds "OK"**
3. Changes are propagated to replicas **in the background**

**Advantages**:
- ✅ Fast writes
- ✅ Resilient to replica failures (write succeeds even if a replica is down)
- ✅ Low latency for the client

**Disadvantages**:
- ⚠️ Data is **not immediately** distributed
- ⚠️ **Risk of data loss**: master wrote, crashed, replicas didn’t receive the data
- ⚠️ Eventual consistency — users may read stale data

**Problem Scenario**:
```
1. Client wrote data to master
2. Master confirmed the write
3. Master crashed before replication
4. Write is lost ❌
```

**Solution**: Reconciliation and data recovery procedures.

#### Synchronous Replication

**How it works**:
1. Client sends write to master
2. Master **waits for confirmation** from all (or a quorum of) replicas
3. Only then responds "OK" to the client

**Advantages**:
- ✅ Data durability guarantee
- ✅ All replicas are up-to-date
- ✅ Strong consistency

**Disadvantages**:
- ⚠️ **Slower writes** (waiting for replicas)
- ⚠️ **If one replica fails** → the entire write is blocked
- ⚠️ High latency for the client

**When to use**:
- Critical data (payments, transactions)
- When reliability is more important than speed

---

### Adding a New Replica

**Problem**: How to add a new replica to a running system?

**Process**:
1. Create a **snapshot** of the current master data
2. Copy the snapshot to the new node
3. Start applying the **change log** from the moment the snapshot was taken
4. When the replica "catches up" to the master — switch to normal replication mode

**Challenges**:
- Must be done **without downtime**
- Snapshot can be very large
- Data continues to change during copying

**Ready-made solutions**: Most modern databases have built-in mechanisms (e.g., PostgreSQL: `pg_basebackup`).

---

### Conditional Replication

**Option 1: Conditional replication (filtering)**
- Replicate only data that meets certain conditions
- Example: replicate only active users

**Option 2: Streaming replication**
- Replicate changes in real time as they occur
- Used in most modern DBMS

**Option 3: Caching**
- A special case of replication
- CDN — caching of static data

---

### What to Do When the Master Fails?

#### Strategy 1: Just Restart the Master

**Pros**: Keeps the existing configuration  
**Cons**: Can take a long time, system is unavailable for writes

#### Strategy 2: Promote a New Master (Failover)

**Process**:
1. Detect master failure
2. Choose one of the replicas as the new master
3. Redirect clients to the new master
4. Reconfigure old replicas to follow the new master

**Via Proxy**:
```
Clients → [Proxy] → [Current Master]
                  → [Replica 1]
                  → [Replica 2]
```

The proxy automatically determines the current master and routes requests.

**Proxy Requirements**:
- The proxy itself must be fault-tolerant (multiple instances)
- Proxies must be synchronized (consensus)
- Tools: HAProxy, ProxySQL, or built-in solutions (Patroni for PostgreSQL)

#### Problems When Promoting a New Master

**Problem 1: Data Loss**
```
Scenario:
1. Write to master
2. Master crashes BEFORE replication
3. Write existed only on the master
4. Promote a replica as new master
5. Write is lost ❌
```

**Problem 2: Split Brain (Two Masters)**
```
1. Master temporarily lost connection
2. System decided it was down
3. Promoted a new master
4. Old master "came back to life"
5. Now there are TWO masters! → Data conflicts 💥
```

**Solutions**:
- Use **quorum** when electing a master
- Use **fencing** (isolating the old master)
- Thorough testing of failover scenarios

**Important Insight**:
> The scariest part is that these scenarios are rarely fully thought through in most systems. It takes years of practice to properly handle all types of database failures. That’s why database upgrades are so feared.

---

### Replication Methods

#### Mainstream: Write-Ahead Log (WAL) Replication

**Principle**:
1. Master writes **a log of all operations** (WAL)
2. Sends the log to replicas
3. Replicas **apply the operations** from the log locally
4. Master **does not delete the log** until replicas confirm

```
[Master] → [WAL] → Send → [Replica WAL] → Apply
```

**Examples**: PostgreSQL, MySQL (binlog), MongoDB (oplog)

#### Custom Approaches

**Caching**:
- Store popular data in cache
- Example: Redis as cache in front of PostgreSQL

**Change Data Capture (CDC)**:
- Subscribe to data change events
- Stream processing of changes
- Examples: Kafka Connect, Debezium

---

### Eventual Consistency and Monotonic Reads

#### Problem: Asynchronous Replicas Lag Behind

```
Time T1: User wrote data
Time T2: User reads from Replica 1 → sees new data ✓
Time T3: User reads from Replica 2 → does NOT see data ✗
```

**Problem**: The user "un-sees" what they had already seen → bad UX.

#### Solution: Monotonic Reads

**Guarantee**: What the user has seen, they **will not un-see**.

**Implementation**:
- Pin the user to **one replica** (session affinity)
- Use **read-your-writes** guarantees
- Always read from master for critical data

**Session Affinity Example**:
```
User123 → always reads from Replica 2
User456 → always reads from Replica 1
```

---

### Multi-Master Replication

#### Why Is It Needed?

**Goal**: Increase **write throughput** and write availability.

**Scenarios**:
- Geographically distributed systems (each region has its own master)
- Offline work (each client can write locally, then sync)

```
[Master EU] ↔ Synchronization ↔ [Master US]
     ↓                              ↓
[Replicas EU]                  [Replicas US]
```

#### Problem: Write Conflicts

**Conflict Scenario**:
```
T1: Master EU: UPDATE users SET age=25 WHERE id=1
T1: Master US: UPDATE users SET age=30 WHERE id=1

Which value is correct? 🤔
```

---

### Conflict Resolution Strategies

#### 1. Conflict Avoidance

**Approach**: Make sure conflicts **do not occur**.

**How**:
- Shard data across masters
- Example: European users are only edited on the EU master

```
User ID 1-10000   → Master EU
User ID 10001-20000 → Master US
```

#### 2. Last Write Wins (LWW)

**Principle**: The latest write by timestamp wins.

```
T1 @ 10:00: age = 25
T2 @ 10:01: age = 30
Result: age = 30 ✓
```

**Problem**: Depends on clock synchronization (NTP); data can still be lost.

#### 3. Master Priority

**Principle**: Each master has a priority.

```
Master EU: priority = 1 (highest)
Master US: priority = 2

In conflict → Master EU wins
```

#### 4. Custom Resolution/Merge Algorithm

**Examples**:
- For counters: sum increments
- For lists: merge elements
- Business logic: apply domain rules

```javascript
function resolveConflict(value1, value2) {
  if (typeof value1 === 'number') {
    return value1 + value2; // Sum them
  }
  // Other logic...
}
```

#### 5. Versioning (like Git)

**Principle**: Store **both versions** in the database.

```
users:
  id: 1,
  age: [
    {version: "master-eu", value: 25},
    {version: "master-us", value: 30}
  ]
```

**Read Handling**:
1. Client receives **both versions**
2. Client (or service) decides which one to use
3. Can show the user a choice (like a Git merge conflict)

**Databases with versioning**: CouchDB, Riak

---

## Conclusions and Insights

- **Replicas ≠ Backups**: Replicas can break along with the master; backups protect against that
- **Asynchronous vs Synchronous** — an eternal trade-off:
  - Asynchronous: fast, but eventual consistency
  - Synchronous: slow, but strong durability guarantees
- **Failover is hard**: Master promotion requires careful design and testing. Split brain is a real threat.
- **CDN = Replication**: Content Delivery Networks are a specialized form of geographic replication
- **Monotonic reads are critical for UX**: Users should never "un-see" what they have already seen
- **Multi-master replication = Conflicts**: Without a solid conflict resolution strategy, multi-master will collapse
- **No silver bullet for conflicts**: Strategy depends on business logic and data type
- **Replication requires experience**: It takes years of practice to handle all edge cases properly. That’s why database migrations are rare and painful.
- **Start simple**: For most tasks, a single master with asynchronous replicas is enough. Add complexity only when there is a real need.
- **Test failure scenarios**: Regularly run chaos engineering and failover drills

---

