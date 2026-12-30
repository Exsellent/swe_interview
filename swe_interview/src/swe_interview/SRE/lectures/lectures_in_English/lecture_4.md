### Lecture 4: Handling Unreliable Dependencies

## About This Lecture

This lecture focuses on designing systems with unreliable dependencies in mind: how to handle failures, use timeouts and retries correctly, avoid self-DDoS, and recover from overloads.

## Key Questions

- What to do if a dependency is not responding?
- How to retry requests safely without killing the system?
- What is deduplication and why is it needed?
- What resources can be exhausted and how to prepare for it?
- How should the system behave under 10x load?

---

## Main Part

### Working with Dependencies: 4 Types of Failures

**What can go wrong with a dependency**:

```
1. ❌ Cannot connect (connection refused)
2. ❌ Connected but no response (timeout)
3. ❌ Error response (500, 503, etc.)
4. ⚠️ Responding, but slower than usual
```

**The most difficult case**: #4 — slow responses.

#### Why Slow Responses Are Dangerous

**Problem**: One slow node can consume all connections.

```
[Your Service] → [DB Cluster]
                   ├─ Node 1 (fast)
                   ├─ Node 2 (fast)
                   └─ Node 3 (slow) ← Problem

What happens:
1. Requests to Node 3 hang for a long time
2. Connection pool fills up with waiting requests
3. New requests cannot get a connection
4. The entire system stalls
```

**Real causes of slowness**:
- Query plan changed (DB chose a bad index)
- Vacuum / garbage collection started
- One process began heavy disk writes
- Network degradation (packet loss)

**Solution**: Circuit breaker + timeouts.

### Timeouts Are Critical

**Problem**: Default timeouts are usually not suitable for you.

**Types of timeouts** (from Marina Kulturina):
- Timeout for establishing TCP connection
- Timeout for receiving the first byte
- Timeout for the full response
- Socket read timeout

**Principle**: You must have **explicitly set** timeouts for every type of operation.

**Configuration example**:
```python
# ❌ Bad: default timeout (can be infinite)
response = requests.get('http://api.example.com/data')

# ✅ Good: explicit timeouts
response = requests.get(
    'http://api.example.com/data',
    timeout=(3.0, 10.0)  # (connect timeout, read timeout)
)
```

### Circuit Breakers

**Idea**: Temporarily disable a problematic dependency.

**States**:
```
CLOSED (normal operation):
  → Requests go to the dependency
  → If errors > threshold → OPEN

OPEN (dependency disabled):
  → Requests do NOT go through (immediately return error)
  → Periodically test (e.g., once per minute) → HALF-OPEN

HALF-OPEN (recovery check):
  → Test request
  → Success → CLOSED
  → Failure → OPEN
```

**Why you need it**:
- Prevent DDoSing a failing dependency with reconnection attempts
- Give it time to recover
- Quickly restore operation when it comes back

### Real Case: ATMs and Self-DDoS

**What happened**:
```
1. ATM server blinked (brief failure)
2. All ATMs lost connection
3. All tried to reconnect at the same time
4. Server couldn’t handle the mass reconnection
5. Server crashed again
6. Infinite loop: up → down
```

**Problem**: Reconnection is more expensive than processing requests.

**How they fixed it** (lucky architecture):
```
1. ATMs were on different telecom operators
2. Temporarily disabled 2/3 of the operators
3. Left only 1/3 of the ATMs
4. Server handled their connections
5. Gradually re-enabled the rest (in thirds)
```

**Conclusion**: Reconnection must include **jitter** (random delay).

---

## Request Retries (Retry Logic)

### When Retries Are Useful

**Scenario**: One node in a cluster is down, but others are working.

```
[Client] → [Load Balancer]
              ├─ Node 1 ❌ Down
              ├─ Node 2 ✅
              └─ Node 3 ✅

First request → Node 1 → Error
Retry → Node 2 → Success
```

**Effect**: User barely notices (slightly slower, but works).

### When Retries Are Dangerous

**Problem**: Retries create **exponential load**.

```
Normal load: 1000 RPS
All requests retry once: 2000 RPS (x2)
Those retries also retry: 4000 RPS (x4)

→ Server dies from self-DDoS
```

**Cascading effect**:
```
[Client] → [Service A] → [Service B] → [Service C]

If retries at every level:
  Service A retries 2x → x2
  Service B retries each → x4
  Service C receives x8 load
  
→ System death
```

### Safe Retry Rules

**Rule 1**: Maximum **2 attempts** (no more!).

```
1st attempt → Error
2nd attempt (quick, ~1 sec) → Error
→ Circuit breaker trips, slower retries for recovery
```

**Rule 2**: Jitter (random delay)

```python
# ❌ Bad: everyone retries exactly after 3 seconds
time.sleep(3)

# ✅ Good: random delay
import random
time.sleep(random.uniform(2, 4))
```

**Why**: Prevents synchronized request storms during recovery.

**Rule 3**: Retry only **idempotent operations**.

### Idempotency

**Definition**:
> An operation is idempotent if executing it multiple times produces the same result.

**Examples**:

```
✅ Idempotent:
  - GET /user/123 (read)
  - PUT /user/123 {"name": "Alice"} (set value)
  - DELETE /user/123 (repeated delete = no-op)

❌ Non-idempotent (without deduplication):
  - POST /transfer {"amount": 500} (money transfer)
  - POST /message {"text": "Hello"} (send message)
  - PUT /counter/increment (increment counter)
```

**Why it matters for retries**:
```
Client sends: "Transfer 500₽"
Server executes
Response lost in network
Client retries: "Transfer 500₽"

Without deduplication: Transfers 1000₽ ❌
With deduplication: Returns result of first operation ✅
```

---

## Request Deduplication

### How It Works

**Deduplication Key (Idempotency Key)**:

```
Request with key:
{
  "idempotency_key": "17",
  "amount": 500,
  "from": "Vasya",
  "to": "Petya"
}
```

**Server**:
```
1. Received request with key "17"
2. Check: Did we already process key "17"?
   - No → Execute and save key + result
   - Yes → Return the saved result (do not re-execute)
```

### Two Scenarios

**Scenario 1: Two different transfers**
```
Request 1: {key: "17", amount: 500} → Executed
Request 2: {key: "18", amount: 500} → Executed (new key)

Result: 1000₽ transferred ✅ (as intended)
```

**Scenario 2: Retry due to network failure**
```
Request 1: {key: "17", amount: 500} → Executed
Response lost ❌
Request 2: {key: "17", amount: 500} → Returns previous result

Result: 500₽ transferred ✅ (deduplication worked)
```

### Requirements for the Deduplication Key

**Just an ID is not enough**:
```
❌ Dangerous:
  idempotency_key: "17"
  
  Attacker could guess and replay someone else’s transfer
```

**Correct approach**:
```
✅ Safe:
  idempotency_key: "17"
  + Request must be strictly identical
  + From the same user
  + With the same parameters
  + Signature/HMAC for protection
```

---

## Resource Exhaustion

### What Can Be Exhausted

**Infrastructure**:
- Disk (easiest to monitor)
- RAM
- CPU
- Network bandwidth

**Application**:
- Connection pool (to DB)
- Thread pool
- Internal queues (Node.js event loop)
- Cache (if size-limited)

**Data**:
- 32-bit identifiers (~4 billion)
- Slots in data structures
- API rate limits

### Real Cases

#### Case 1: Report with 4000 Cards

**Problem**:
```
Big client → 4000 cards
Report request → Server tries to process all 4000
For each card → request to another service
→ 4000 requests to another service
→ That service: for each request fetches data for ALL cards
→ Database dies
```

**Two bugs at once**:
1. No limit on number of cards in report
2. Service performed O(N²) operations instead of O(N)

**Conclusion**: Need **limits on maximum values**.

#### Case 2: 32-bit ID Exhaustion

**What happened**:
```
Multiple tables ran out of IDs at the same time
(reached ~4 billion)

Reason: IDs were consumed at the same rate
→ Ran out roughly simultaneously
→ Series of failures in different places
```

**Solution**: Migrated to 64-bit IDs.

### How to Handle Limits

**During design**:
```
Questions to ask:
1. What’s the maximum number of employees in the company?
2. Maximum items in a cart?
3. Maximum participants in a chat?
4. Maximum cards per client?

Answers:
- NOT “unlimited” ❌
- Specific number (1000, 10000, 1M) ✅
```

**Testing**:
```
Test at maximum values:
  - Does it work at all?
  - How much memory/CPU does it consume?
  - How long does processing take?
  
If it doesn’t work → lower the limit or optimize
```

---

## Behavior Under Anomalous Load

### Typical (Insufficient) Testing

```
Load testing:
  Normal:   1000 RPS ✅
  x1.5:     1500 RPS ✅
  x2:       2000 RPS ✅
  x3:       3000 RPS ✅
  
→ “We handle up to x3, great!”
```

**Problem**: Never tested x10.

### What You MUST Test

**The test should include**:

```
1. Normal (1000 RPS)
   → Stable ✅
   
2. x2 (2000 RPS) — planned headroom
   → Works ✅
   
3. x10 (10000 RPS) — anomalous load
   → What happens?
   
4. Return to normal (1000 RPS)
   → Does it recover automatically?
```

### Recovery Problem

**Typical (bad) behavior**:

```
Load: Normal → x10 → Normal

What happens:
1. x10: queues fill up, memory exhausted
2. Back to normal
3. System does NOT recover ❌
   (queues still clogged, memory leak)
   
→ Only works after restart
```

**Correct behavior**:

```
Load: Normal → x10 → x1.8 → Recovery

1. x10: Rate limiting, reject some requests
2. Queues do NOT overflow
3. x1.8: Gradually process backlog
4. Automatic recovery to normal ✅
```

**Google example**:
> Mandatory test before putting a Search cluster into production: “Overload recovery test.” They checked that after x10 load the cluster recovers automatically.

### Rate Limiting

**What to do at x10 load**:

```
Options:
1. ✅ Return 429 Too Many Requests (honest)
2. ✅ Process only part (priority)
3. ❌ Try to handle everything → die
```

**Built-in rate limiter example**:
```python
from ratelimit import limits

@limits(calls=1000, period=60)  # Max 1000 requests per minute
def handle_request():
    # If limit exceeded → automatically 429
    ...
```

---

## Practical Idempotency Key Implementation

### Key Generation (Client Side)

```python
def create_transfer(amount, recipient):
    idempotency_key = str(uuid.uuid4())  # Unique per operation
    
    try:
        response = api.post('/transfer', {
            'idempotency_key': idempotency_key,
            'amount': amount,
            'recipient': recipient
        })
        return response
    except NetworkError:
        # Retry with THE SAME key
        response = api.post('/transfer', {
            'idempotency_key': idempotency_key,  # Same!
            'amount': amount,
            'recipient': recipient
        })
        return response
```

### Server-Side Handling

```python
# Storage for completed operations
completed_operations = {}  # {key: result}

def handle_transfer(request):
    key = request['idempotency_key']
    
    # Check for deduplication
    if key in completed_operations:
        # This is a retry → return saved result
        return completed_operations[key]
    
    # New operation → execute
    result = execute_transfer(
        amount=request['amount'],
        recipient=request['recipient']
    )
    
    # Save for future deduplication
    completed_operations[key] = result
    
    return result
```

**TTL for keys**: Don’t store forever (usually 7-30 days is enough).

---

## Monitoring System State

### What You Need to See

**Critical information**:
- State of all circuit breakers
- When they tripped (timestamp)
- Current number of retries
- Which dependencies are responding slowly
- Utilization of exhaustible resources

**Google example**:
> Every serious application had a built-in dashboard where you could see the application state with color coding (green = OK, red = problem).

### How to Monitor Exhaustion

**Naive approach** (wrong):
```python
# ❌ Monitoring absolute value is useless
current_connections = db_pool.active_count()
# 50 connections — is that a lot or a little?
```

**Correct approach**:
```python
# ✅ Monitor percentage utilization
utilization = db_pool.active_count() / db_pool.max_size * 100
# 90% full → problem soon
```

**Why**:
- Pool size 10 → 5 active = 50% (normal)
- Pool size 100 → 5 active = 5% (plenty free)

---

## Conclusions and Insights

- **Always know the answer to “What if the dependency doesn’t respond?”**: For every dependency there should be **designed** behavior, not “hopefully it won’t break”
- **Slow responses are more dangerous than failures**: They eat connection pools, hard to detect, difficult to test
- **Timeouts must be explicit**: Default timeout = Russian roulette
- **Maximum 2 retries**: More → exponential load and self-DDoS
- **Jitter is critical**: Prevents synchronized storms during recovery
- **Retries only for idempotent operations**: Otherwise you need deduplication
- **Deduplication = idempotency key**: UUID generated on client, server remembers completed operations
- **Circuit breakers are mandatory**: Don’t DDoS failing dependencies
- **Limits on everything**: There is no “unlimited” — everything must have a maximum
- **Test x10 load**: And check recovery after it
- **Most applications do NOT recover**: After overload they only work after restart (if not designed properly)
- **Monitor exhaustible resources**: Disk, memory, connection pools, rate limits
- **Reconnection is more expensive than work**: Especially for databases — limit attempts
- **Architecture must be observable**: State of breakers, retries, and dependencies should be visible
- **Are optional dependencies really optional?**: Test that the system works without them

---
