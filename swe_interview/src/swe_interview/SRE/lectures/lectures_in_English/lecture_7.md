### Lecture 7: Data Storage Approaches and Database Trade-offs

## About This Lecture

This lecture covers different approaches to data storage, types of databases, and the trade-offs between performance, scalability, and data consistency.

## Key Questions

- What types of storage and databases exist?
- What are ACID and BASE, and what is the fundamental difference between them?
- How do replication and sharding affect performance?
- What trade-offs must be made when choosing a storage solution?

---

## Main Part

### Data Storage Options

**Basic storage levels**:
- **On disk** — persistent storage
- **In memory (RAM)** — fast but volatile storage
- **In a database** — structured storage with additional guarantees

---

### Types of Databases

| Database Type              | Description                                      | Examples                        |
|----------------------------|--------------------------------------------------|---------------------------------|
| **Relational**             | Tables with relationships, SQL                   | PostgreSQL, MySQL, Oracle       |
| **Non-relational (NoSQL)** | Flexible schema, horizontal scaling              | MongoDB, Cassandra              |
| **Vector**                 | Storage and search of vector embeddings          | Pinecone, Milvus, Weaviate      |
| **Key-Value**              | Simple model: key → value                        | Redis, Memcached, DynamoDB      |
| **File**                   | File storage                                     | S3, HDFS, MinIO                 |

---

### Database Characteristics

#### Data Schema

**Schema-based**:
- Rigid table structure and data types
- Migrations required when changing structure
- Examples: PostgreSQL, MySQL

**Schema-less**:
- Flexible document structure
- Easy to change structure
- Examples: MongoDB, Elasticsearch

#### Query Language

- **SQL** — declarative language for relational databases
- **NoSQL-specific** — MongoDB Query Language, Cypher (Neo4j), etc.
- **API-based** — REST or gRPC interfaces

---

### Data Locality

**Row-oriented storage**:
```
[ID | Name | Age | City]
[1  | Alice| 25  | NYC ]
[2  | Bob  | 30  | LA  ]
```
- Optimal for OLTP (frequent inserts/updates)
- Examples: PostgreSQL, MySQL

**Column-oriented storage**:
```
ID:   [1, 2, 3, ...]
Name: [Alice, Bob, Charlie, ...]
Age:  [25, 30, 35, ...]
```
- Optimal for OLAP (analytical queries)
- Better compression for homogeneous data
- Examples: ClickHouse, Apache Parquet

---

### Backups

| Type                  | Backups Available | Examples                  |
|-----------------------|-------------------|---------------------------|
| **Persistent DBs**    | Yes (to disk)     | PostgreSQL, MongoDB       |
| **In-Memory DBs**     | No (or optional)  | Redis, Memcached          |

---

### Replication

**Purpose**: Store multiple copies of data for fault tolerance and read scaling.

**Performance Impact**:
- ✅ Speeds up reads (load can be distributed)
- ⚠️ Slows down writes (replicas must be synchronized)

**Support**:
- Built-in: PostgreSQL, MySQL, MongoDB
- Requires extra setup: some NoSQL solutions

**Replication Scheme**:
```
        [Master]
         /  |  \
        /   |   \
   [Replica] [Replica] [Replica]
   
   Writes → Master
   Reads  → Any replica
```

---

### Sharding (Partitioning)

**Principle**: Splitting data into parts and storing them on different servers.

**Partitioning Variants**:
- **By value range**: users with ID 1-1000 on server 1, 1001-2000 on server 2
- **By hash**: `hash(user_id) % N_servers`
- **By geography**: European user data in EU, US data in US

**Examples**:
```
Vertical (by columns):
Server 1: [user_id, name, email]
Server 2: [user_id, profile_data, settings]

Horizontal (by rows):
Server 1: users 1-10000
Server 2: users 10001-20000
```

**Nuances**:
- Generally difficult to implement universally
- Requires a custom approach for each specific task
- JOINs across shards become very expensive

---

### Optimization for Writes vs Reads

| Characteristic     | Write-Optimized       | Read-Optimized             |
|--------------------|-----------------------|----------------------------|
| **Write latency**  | Low                   | High                       |
| **Read latency**   | High                  | Low                        |
| **Examples**       | Cassandra, ScyllaDB   | Elasticsearch, ClickHouse  |
| **Use case**       | Logs, metrics, IoT    | Analytics, reports         |

**Cold Storage**:
- Data stored “just in case”
- Very slow reads
- Low storage cost
- Examples: AWS Glacier, Google Coldline

---

### ACID vs BASE

#### ACID — Strict Consistency Guarantees

**A — Atomicity**
- A transaction either completes fully or not at all
- No partial states
- Example: Money transfer (debit + credit as one operation)

**C — Consistency**
- The database is always in a valid state
- All constraints are enforced:
  - Foreign keys
  - Uniqueness
  - Value checks
- No operation can violate the rules

**I — Isolation**
- Concurrent transactions are isolated from each other
- You don’t see partial results of other transactions
- Example: During a long read, you don’t see changes made by a parallel transaction

**D — Durability**
- Committed transactions are preserved forever
- Even a system restart won’t cause data loss
- Data is guaranteed to be written to disk

**ACID Database Examples**: PostgreSQL, MySQL, Oracle

---

#### BASE — Flexibility Instead of Strict Consistency

**BA — Basically Available**
- The system remains available even during partial failures
- Priority on availability over consistency

**S — Soft State**
- State can be imprecise
- Effects of changes are not immediately visible
- You can read “stale” data

**E — Eventual Consistency**
- The system eventually becomes consistent
- Consistency is guaranteed in the future, but not immediately
- Analogy: Banks reconcile daily totals by evening

**BASE Database Examples**: Cassandra, DynamoDB, Riak

---

### NoSQL and NewSQL

**NoSQL**
- All databases that sacrifice some ACID guarantees
- Priority: scalability and performance
- Often follow BASE principles

**NewSQL**
- Attempt to combine SQL and NoSQL
- Goal: ACID guarantees + horizontal scalability
- Examples: CockroachDB, Google Spanner, VoltDB

**Trade-off**:
- ACID guarantees slow things down
- NoSQL is faster but with weaker guarantees
- There is no silver bullet — choice depends on the task

---

## Conclusions and Insights

- **No universal solution**: The choice of storage depends on specific requirements — consistency vs performance, read vs write, structure vs flexibility

- **CAP theorem in action**: You cannot simultaneously guarantee Consistency, Availability, and Partition tolerance — you have to choose

- **ACID for critical data**: Payments, orders, finance require strict guarantees — use ACID databases

- **BASE for high-load systems**: Logs, metrics, analytics can sacrifice immediate consistency for speed

- **Replication ≠ Sharding**:
  - Replication — for fault tolerance and read scaling
  - Sharding — for data and write scaling

- **Data locality matters**: Row-oriented for OLTP, column-oriented for OLAP

- **NewSQL is a compromise**: It tries to solve the ACID scaling problem, but at the cost of added complexity

- **Start simple**: Use PostgreSQL until you have a clear need for something else

---

