### Lecture 6: Distributed Transactions and the Saga Pattern

## About This Lecture

This lecture focuses on managing distributed transactions in a microservices architecture and the practical application of the Saga pattern in two variants: choreography and orchestration.

## Key Questions

- How to ensure data consistency in distributed systems?
- What approaches exist for coordinating long-running transactions across services?
- What is the difference between choreography and orchestration?
- How to properly implement an orchestrator and avoid data loss?

---

## Main Part

### Two-Phase Commit (2PC)

**Principle**: First agree, then execute the action.  
**Analogy**: 
- Day 1: You agree at the market to reserve underwear
- Day 2: You come and buy the reserved item

**Phases**:
1. **Prepare** — All participants confirm they are ready to perform the operation
2. **Commit** — All participants execute the operation

---

### Saga Pattern: Choreography

**Principle**: Distributed coordination — each service knows what to do next.

```
Service 1 → Service 2 → Service 3 → Service 4
                    ↘ Service 5
```

**Key Requirements**:
- Every operation must have a **compensating operation** (rollback action)
- When rolling back, a service notifies the previous step in the chain about the error
- Rollbacks propagate through the chain in reverse order

#### Challenges of Choreography

| Problem                  | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| **API Coordination**     | Too difficult to agree on APIs across multiple teams/organizations          |
| **Network Failures**     | If a service is isolated by the network, it cannot notify the previous step |
| **Error Handling**       | Extremely hard to handle all cases, especially when services crash or fail to report errors |

---

### Saga Pattern: Orchestration

**Principle**: Centralized coordination through an orchestrator.

```
Client → BFF → [Orchestrator] → Service 1
                             → Service 2
                             → Service 3
```

**Orchestrator responsibilities**:
- Coordinates the sequence of calls
- Manages successful outcomes and rollbacks
- Contains all transaction logic in one place

#### Advantages of Orchestration

✅ **Observability**: Easy to track the entire transaction process in logs  
✅ **Control**: Centralized management of all logic  
✅ **Simpler Code**: Writing orchestrator code is easier than distributed logic  
✅ **Scalability**: The orchestrator can be scaled, and SQL databases can be sharded  

#### Challenges of Orchestration

⚠️ **Complex Logic**: Many conditional branches and error handling variants  
⚠️ **Single Point of Failure**: The orchestrator becomes a critical component  
⚠️ **Error Proneness**: Easy to make mistakes in complex logic  

---

### Implementing the Orchestrator

#### Architecture with WAL (Write-Ahead Log)

**Components**:
1. **SQL Database** — stores the log of all orchestrator requests
2. **Write-Ahead Log** — before executing an operation, it is written to the log
3. **Recovery Mechanism** — if the orchestrator crashes, it can recover from the log

```
[Orchestrator] → [SQL WAL] → Save request state
       ↓
   Execute requests to services
       ↓
   Update status in WAL
```

#### Key Capabilities

**Reliability**:
- On crash, the orchestrator reads the log and continues from where it stopped
- All intermediate states are preserved

**Monitoring**:
- SQL database shows which transactions have not completed
- You can build tools to handle stuck requests

**Scaling**:
- The orchestrator can be scaled horizontally (more replicas)
- The SQL database can be sharded to distribute load

#### Example WAL Table Schema

| Field              | Type         | Description                                      |
|--------------------|--------------|--------------------------------------------------|
| `transaction_id`   | UUID         | Unique transaction identifier                    |
| `status`           | ENUM         | Status: PENDING, IN_PROGRESS, COMPLETED, FAILED |
| `current_step`     | INT          | Current execution step                           |
| `created_at`       | TIMESTAMP    | Transaction creation time                        |
| `updated_at`       | TIMESTAMP    | Last update time                                 |
| `payload`          | JSON         | Transaction data and steps                       |

---

## Conclusions and Insights

- **Choreography vs Orchestration**: Choreography works well for simple chains within one organization; orchestration is better for complex scenarios with many participants
- **WAL is the foundation of reliability**: Write-Ahead Log allows the orchestrator to survive failures and guarantees no transaction is lost
- **Compensating operations are mandatory**: For every operation in a Saga, you must design a rollback action
- **Observability is critical**: In distributed transactions, full visibility of the process is essential — orchestration helps with this better
- **Start with orchestration**: For most tasks, orchestration is simpler to implement and maintain than choreography
- **Scalability through sharding**: The orchestrator can be scaled both horizontally (replicas) and via database sharding

---

