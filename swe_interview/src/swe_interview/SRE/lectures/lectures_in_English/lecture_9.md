### Lecture 9: Sharding Strategies and Large-Scale Data Distribution

## About This Lecture

This lecture covers strategies for splitting large volumes of data into shards, different sharding approaches (using Google as an example), managing virtual partitions, and ensuring even load distribution across servers.

## Key Questions

- When do data volumes become too large for a single database?
- How to distribute data across shards and servers?
- What sharding strategies exist for different types of queries?
- How to ensure even load distribution and avoid hotspots?
- How does sharding differ from replication?

---

## Main Part

### Sharding Fundamentals

**Problem**: There is too much data — it no longer fits in a single database.

**Solution**: Split (partition) the data and store it in different locations.

```
Original Database:
[1000 TB of data] → Doesn't fit!

After sharding:
[Server 1: 100 TB]
[Server 2: 100 TB]
[Server 3: 100 TB]
...
[Server 10: 100 TB]
```

**Example of row-based distribution**:
```sql
-- Shard 1
Users WHERE id % 10 = 0

-- Shard 2
Users WHERE id % 10 = 1

-- ... and so on
```

---

### Sharding Challenges

| Problem                    | Description                                                                 |
|----------------------------|-----------------------------------------------------------------------------|
| **Cross-shard queries**    | Queries touching multiple shards are slower due to network overhead         |
| **Data lookup**            | Harder to find data — you need to know which shard it lives on              |
| **JOINs**                  | JOINs between tables on different shards are very expensive                 |
| **Transactions**           | Distributed transactions across shards are complex to implement             |

**When to shard**:
- ✅ For **very large datasets** (hundreds of TB, PB)
- ✅ For **increased reliability** (loss of part of the data is acceptable)

---

### Sharding + Replication

**Best practice**: Combine sharding with replication.

```
Shard 1 → [Master] → [Replica 1] → [Replica 2]
Shard 2 → [Master] → [Replica 1] → [Replica 2]
Shard 3 → [Master] → [Replica 1] → [Replica 2]
```

**Advantages**:
- Improved read availability (read from replicas)
- Fault tolerance (if a shard master fails, replicas are available)
- Load distribution

---

### Virtual Partitions

**Problem**: Hard to redistribute data when adding new servers.

**Solution**: Create **many virtual partitions**, then distribute them across physical servers.

```
Virtual partitions: 1000 shards
Physical servers: 10 servers

Server 1 → [Partition 1, 11, 21, ..., 991]     (100 partitions)
Server 2 → [Partition 2, 12, 22, ..., 992]     (100 partitions)
...
Server 10 → [Partition 10, 20, 30, ..., 1000]  (100 partitions)
```

**Advantages**:
- When adding a new server — simply move some virtual partitions
- No need to rehash all data
- More flexible load management

**With replication**:
```
Partition 1:
  - Copy 1 on Server A
  - Copy 2 on Server B

Partition 2:
  - Copy 1 on Server B
  - Copy 2 on Server C
```

---

### Shard Keys

**Task**: Determine how to distribute documents across shards.

**Usually based on Primary Key**:
```python
shard_id = hash(primary_key) % num_shards
```

**Critically Important**:
- ⚠️ The key must be **unique** (otherwise conflicts)
- ⚠️ Avoid duplicates
- ⚠️ Distribution must be **even**

**Bad shard keys**:
- `country_code` — uneven distribution (more users in the US)
- `created_date` — new data always lands on the same shard

**Good shard keys**:
- `user_id` (UUID)
- `hash(email)`
- Composite key: `hash(user_id + timestamp)`

---

### Search Strategies in Sharded Systems

#### Scale Problem

**Scenario**: We have **12,000 servers** with replicas. How do we search?

#### Solution: Coordinator Server (Scatter-Gather)

```
[Client]
   ↓
[Coordinator Server]
   ↓
   ├→ [Shard 1] → Top 10 results
   ├→ [Shard 2] → Top 10 results
   ├→ [Shard 3] → Top 10 results
   ...
   └→ [Shard 12000] → Top 10 results
   ↓
[Merge 12,000 lists → Final Top 10]
   ↓
[Client]
```

**Algorithm**:
1. Coordinator sends the request to **all shards** in parallel
2. Each shard searches locally and returns **Top-N** results
3. Coordinator **merges** all results and selects the final Top-N

**Example** (search query):
```
Query: "machine learning"

Shard 1 → [doc123: score=0.95, doc456: score=0.89, ...]
Shard 2 → [doc789: score=0.92, doc234: score=0.87, ...]
...

Coordinator → Merge by score → [doc123, doc789, doc456, ...]
```

**This is how Google Search worked!**

---

### Sharding Strategies from Google

#### Strategy 1: DOC-SHARDED

**Principle**: Sharding by **documents** (as a whole).

```
Shard 1: [doc1, doc4, doc7, doc10, ...]
Shard 2: [doc2, doc5, doc8, doc11, ...]
Shard 3: [doc3, doc6, doc9, doc12, ...]
```

**Distribution**:
```python
shard_id = hash(document_id) % num_shards
```

**Search**:
```
Query: "how to feed a kitten"

1. Send request to ALL shards
2. Each shard searches its own documents
3. Each shard returns Top-10
4. Coordinator merges → final Top-10
```

**Pros**:
- ✅ Simple logic
- ✅ Even load distribution

**Cons**:
- ⚠️ Must query **all shards** for every request

---

#### Strategy 2: TERM-SHARDED (Inverted Index Sharding)

**Principle**: Sharding by **terms** (words).

```
Query: "how to feed a kitten"

Shard "how"      → [doc1, doc5, doc9, doc100, ...]
Shard "feed"     → [doc5, doc23, doc45, ...]
Shard "kitten"   → [doc5, doc89, doc234, ...]
```

**Search**:
```
1. Determine which shards contain the words "how", "feed", "kitten"
2. Query only those shards (not all 12,000!)
3. Get document lists for each word
4. Find intersection (documents containing all words)
5. Rank and return Top-N
```

**Pros**:
- ✅ Query only the **relevant shards** (not all of them!)
- ✅ Less network traffic

**Cons**:
- ⚠️ Complex merge logic (need to compute intersections)
- ⚠️ Uneven load (frequent words like "the", "a" create hotspots)

**Distribution example**:
```
hash("how")     % 1000 = 42  → Shard 42
hash("feed")    % 1000 = 157 → Shard 157
hash("kitten")  % 1000 = 893 → Shard 893
```

**This approach was also used at Google!**

---

### Practical Example: Event Analytics

**Task**: Store millions of events per day and run analytics.

**MySQL Solution**: Create **a table per day**.

```sql
CREATE TABLE events_2024_01_15 (
  id BIGINT,
  user_id INT,
  event_type VARCHAR(50),
  timestamp TIMESTAMP,
  ...
);

CREATE TABLE events_2024_01_16 (...);
-- and so on
```

**Query for one day**:
```sql
SELECT COUNT(*) FROM events_2024_01_15
WHERE event_type = 'click';
```

**Query for a date range**:
```sql
SELECT SUM(cnt) FROM (
  SELECT COUNT(*) as cnt FROM events_2024_01_15 WHERE event_type = 'click'
  UNION ALL
  SELECT COUNT(*) as cnt FROM events_2024_01_16 WHERE event_type = 'click'
  UNION ALL
  SELECT COUNT(*) as cnt FROM events_2024_01_17 WHERE event_type = 'click'
) t;
```

**Limitations**:
- ⚠️ Impossible to query more than a year (too heavy)
- ⚠️ Must explicitly list all tables

**Modern Solution**: Partitioning in PostgreSQL or columnar databases (ClickHouse).

---

### Columnar Databases

**Principle**: Data is stored by **columns** rather than rows.

**Traditional (row-oriented) DB**:
```
Row 1: [id=1, name=Alice, age=25, city=NYC]
Row 2: [id=2, name=Bob,   age=30, city=LA]
Row 3: [id=3, name=Carol, age=35, city=SF]
```

**Columnar DB**:
```
Column id:   [1, 2, 3]
Column name: [Alice, Bob, Carol]
Column age:  [25, 30, 35]
Column city: [NYC, LA, SF]
```

**Columnar Sharding**:
```
Server 1: [id, timestamp]
Server 2: [user_id, event_type]
Server 3: [payload, metadata]
```

**Query**:
```sql
SELECT user_id, event_type
FROM events
WHERE timestamp > '2024-01-01';
```

Only accesses:
- Server 1 (for `timestamp` filter)
- Server 2 (for `user_id`, `event_type`)

**Advantages**:
- ✅ High compression (homogeneous columns)
- ✅ Fast aggregations
- ✅ Read only needed columns

**Examples**: ClickHouse, Apache Druid, Vertica

---

### Shard Distribution Principles

**Task**: We have **4 documents** and **15 virtual shards**. How to distribute across servers?

#### Approach 1: Dynamic Splitting

**Algorithm**:
1. Set a **maximum number of shards per server** (e.g., 5)
2. When a server is full → **split** it in half
3. Move half the shards to a new server

#### Approach 2: Even Distribution

**Algorithm**:
1. Set total number of shards (N)
2. **Evenly** distribute across available servers

```
15 shards, 3 servers:

Server 1: [1, 4, 7, 10, 13]    (5 shards)
Server 2: [2, 5, 8, 11, 14]    (5 shards)
Server 3: [3, 6, 9, 12, 15]    (5 shards)
```

**Formula**:
```python
num_shards_per_server = total_shards // num_servers
server_id = shard_id % num_servers
```

**Goal**: Avoid situations where many servers are idle while a few are overloaded.

---

### Custom Sharding vs Built-in

| Aspect            | Sharding                          | Replication                       |
|-------------------|-----------------------------------|-----------------------------------|
| **Implementation**| ⚠️ Usually **custom-built**       | ✅ Usually **built into the DB**   |
| **Complexity**    | High, depends on business logic   | Lower, standard solutions         |
| **Flexibility**   | Full control                      | Limited by DB capabilities        |

**Why custom sharding is common**:
- Every business case is unique
- Query patterns heavily influence the strategy
- Built-in DB solutions are often not flexible enough

**Examples of custom sharding**:
- Google Search (DOC-SHARDED + TERM-SHARDED)
- Instagram (by `user_id`)
- Discord (by `guild_id`)

---

## Conclusions and Insights

- **Sharding ≠ Replication**:
  - Replication — for fault tolerance and read scaling
  - Sharding — for scaling data volume and writes

- **Virtual partitions are the key to flexibility**: They allow easy addition/removal of servers without rehashing everything

- **Scatter-Gather works**: Even with 12,000 servers, you can search efficiently by querying in parallel

- **Strategy depends on query patterns**:
  - DOC-SHARDED — when queries touch many documents
  - TERM-SHARDED — when queries are term-specific (keyword search)

- **Columnar databases are ideal for analytics**: Read only needed columns, excellent compression

- **Even distribution is critical**: Uneven shard distribution leads to hotspots and idle servers

- **Sharding requires customization**: There is no universal solution — it must be adapted to the specific task

- **Start with replication**: Sharding adds enormous complexity. Use it only when truly necessary (PB-scale data, millions of RPS)

- **Plan shard keys in advance**: Changing the sharding scheme on a live system is a nightmare

- **Monitor balance**: Regularly check that shards are evenly distributed and not overloaded

- **Google proved it**: Both strategies (DOC-SHARDED and TERM-SHARDED) work at massive scale — choose based on usage patterns

---
