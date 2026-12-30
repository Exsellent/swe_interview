### Lecture 5: Architecture Design Principles

## About This Lecture

This lecture covers practical aspects of architecture design: system diagnostics, ensuring reliability, and choosing between monolithic and microservices architectures.

## Key Questions

- How to properly design a system for fast problem diagnostics?
- What mechanisms help track and resolve incidents?
- When to choose a monolith and when to choose microservices?
- What trade-offs exist between different architectural approaches?

---

## Main Part

### Principles of Designing Reliable Systems

**End-to-End Identifiers (Trace ID)**
- Allow tracking a request across the entire system
- Critically important for quickly finding issues in distributed systems

**Restart Readiness**
- Design services with the ability to be restarted in mind
- Plan graceful shutdown and recovery procedures in advance

**Working with Time**
- Log time in UTC or with explicit timezone indication
- Avoid problems with time zones and daylight saving time transitions

**Impact on the User**
- Always consider how errors and service degradation affect the user experience
- Design the system with graceful degradation in mind

**Diagnostic Port**
- Main port — for production workload
- Separate port — for a diagnostics page with system state information
- Diagnostics work much faster than searching through logs

**Deep Request Diagnostics**
- In the API, you can provide a special flag for detailed logging of a specific request
- Example: Google used a similar approach for debugging Search

---

### Monolith vs Microservices

#### Advantages of a Monolith

| Aspect                        | Advantage                                                      |
|-------------------------------|----------------------------------------------------------------|
| **Debugging**                 | Easier to find problems and bugs in a single codebase          |
| **Maintenance**               | Simpler to update and maintain the system                      |
| **Reliability**               | More resilient to network failures (no inter-service calls)    |
| **Compatibility**             | Fewer issues with backward compatibility of internal APIs      |
| **Performance (Latency)**     | Better due to absence of network calls                         |
| **Performance (CPU)**         | Lower CPU overhead (no serialization/deserialization)          |
| **Architecture**              | Generally simpler architecture                                 |
| **Logging**                   | Smaller log volume (logs consume significant resources)        |

#### Advantages of Microservices

| Aspect                        | Advantage                                                      |
|-------------------------------|----------------------------------------------------------------|
| **Deployment**                | Can update individual components independently                 |
| **Fault Tolerance**           | Failure of one service does not affect others                  |
| **Release Speed**             | Can release components more frequently and independently       |
| **Resource Isolation**        | Ability to guarantee resources for critical services           |
| **Technology Freedom**        | Different services can be written in different programming languages |
| **Team Organization**         | Easier team structure: one team = one service                  |

---

## Conclusions and Insights

- **Diagnostics is part of design**: Build debugging mechanisms at the design stage, not after problems arise
- **There is no universal solution**: The choice between monolith and microservices depends on context — team size, scaling requirements, and release speed
- **Performance vs Flexibility**: Monolith wins on performance; microservices win on flexibility and resilience
- **Start with a monolith**: For most projects, it makes sense to begin with a monolith and move to microservices as the system grows and real needs appear

---

