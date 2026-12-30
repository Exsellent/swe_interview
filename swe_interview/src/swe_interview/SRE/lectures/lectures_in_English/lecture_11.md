### Lecture 11: Logging and Tracing

## About This Lecture

This lecture covers logging systems, their cost and optimization, structured logs, logging levels, sampling, and distributed tracing for debugging microservices architectures.

## Key Questions

- What are logs and why are they expensive?
- How to properly structure logs for effective processing?
- What logging levels exist and when to use them?
- How to avoid being overwhelmed by logs during failures?
- What is distributed tracing and how does it help with debugging?
- How to track hanging requests in microservices?

---

## Main Part

### What Is a Log?

**Definition**: A log is **information about an event** that occurred at some point in time.

**Structure**:
```
Timestamp + Event + Context
```

**Example**:
```
2024-01-15T14:23:45.123Z [INFO] User 12345 successfully logged in from IP 192.168.1.100
```

**Components**:
- **Timestamp** — when the event happened
- **Level** — importance level (INFO, ERROR, WARNING)
- **Message** — what happened
- **Context** — additional data (user_id, IP, etc.)

---

### Structured Logs

**Problem**: Unstructured logs are hard to parse and analyze.

**Unstructured log** (bad):
```
User john_doe logged in from 192.168.1.100 at 14:23:45
```

**Structured log** (good):
```json
{
  "timestamp": "2024-01-15T14:23:45.123Z",
  "level": "INFO",
  "event": "user_login",
  "user_id": "12345",
  "username": "john_doe",
  "ip_address": "192.168.1.100",
  "request_id": "abc-123-def"
}
```

#### Structured Log Formats

| Format       | Description                  | Advantages                  | Disadvantages             |
|--------------|------------------------------|-----------------------------|---------------------------|
| **JSON**     | One JSON object per line     | Readable, flexible          | Larger size, slower       |
| **TSV**      | Tab-separated values         | Compact, fast parsing       | Less flexible             |
| **Protobuf** | Binary format                | Most compact, fastest       | Not human-readable        |

**Best practice**: Use **JSON** in most cases (good balance of readability and performance).

**JSON Logging Example**:
```python
import json
import logging
from datetime import datetime

logger = logging.getLogger()

def log_event(event_type, **context):
    log_entry = {
        "timestamp": datetime.utcnow().isoformat() + "Z",
        "level": "INFO",
        "event": event_type,
        **context
    }
    logger.info(json.dumps(log_entry))

# Usage
log_event("user_login", user_id=12345, ip="192.168.1.100")
```

---

### Log Storage and Processing

#### Logging Architecture

```
[Application] → Writes logs to file/stdout
      ↓
[Sidecar Agent] → Collects logs (Filebeat, Fluentd)
      ↓
[Enrichment] → Adds metadata (Logstash)
      ↓
[Storage + Search] → Elasticsearch, Loki, CloudWatch
      ↓
[Visualization] → Kibana, Grafana
```

**Components**:

1. **Log Collection**: Filebeat, Fluentd, Vector
2. **Processing & Enrichment**: Logstash, Vector
3. **Storage**: Elasticsearch, Loki, S3 + Athena
4. **Search & Visualization**: Kibana, Grafana

**Popular Stacks**:
- **ELK**: Elasticsearch + Logstash + Kibana
- **PLG**: Promtail + Loki + Grafana
- **Cloud**: CloudWatch Logs, Stackdriver

---

### Logs Are Expensive!

**Problem**: Log processing can consume **up to 70% of system resources**.

#### Where Resources Are Spent

| Stage                    | Cost        | Description                                      |
|--------------------------|-------------|--------------------------------------------------|
| **Serialization**        | CPU         | Converting objects to JSON/Protobuf              |
| **Deserialization**      | CPU         | Parsing logs in the aggregator                   |
| **Collection (Sidecar)** | CPU, Memory | Agent reads files and sends logs                 |
| **Enrichment**           | CPU, Memory | Adding context (hostname, pod, etc.)             |
| **Transmission**         | Network     | Sending logs to storage                          |
| **Storage**              | Disk, $$    | Elasticsearch, S3 — expensive at scale           |
| **Indexing**             | CPU, Disk   | Building indexes for search                      |

**Example**:
```
1000 RPS × 1 KB log × 86400 seconds = 86.4 GB logs per day
86.4 GB × 30 days = 2.6 TB per month
2.6 TB in Elasticsearch ≈ $500–1000/month 💸
```

**Optimization**:
- Log only what matters
- Use sampling
- Compress logs (gzip)
- Use cheaper storage for old logs (S3)

---

### Logs as an API

**Idea**: Logs are not only for debugging but also as a **business data source**.

#### Use Cases

**1. Analytics**:
```python
# User event logs
log_event("product_viewed", user_id=123, product_id=456)
log_event("add_to_cart", user_id=123, product_id=456)
log_event("purchase", user_id=123, product_id=456, price=99.99)

# Analytics built on these logs
```

**2. Customer Support**:
```python
# User action log
log_event("button_clicked", user_id=123, button="submit_form")
log_event("form_submitted", user_id=123, form_data={...})

# Support agent sees the full sequence of actions
```

**3. Audit**:
```python
log_event("admin_action", user_id=789, action="delete_user", target_id=123)
# For compliance and investigations
```

**4. Monitoring & Alerting**:
```python
log_event("payment_failed", user_id=123, error_code="insufficient_funds")
# Alert: if > 10 payment_failed in a minute → incident
```

#### Requirements for "Logs as API"

✅ **Stable schema**: Don’t break log format  
✅ **Backward compatibility**: Add fields, don’t remove old ones  
✅ **Documentation**: Describe all events and their fields  
✅ **Versioning**: `"schema_version": "2.0"`

**Event Schema Example**:
```json
{
  "schema_version": "2.0",
  "event": "user_login",
  "required_fields": ["user_id", "timestamp"],
  "optional_fields": ["ip_address", "user_agent", "country"]
}
```

---

### Logging Levels

#### ERROR — Requires Human Intervention

**When to use**:
- ❌ Critical error affecting business
- ❌ Operation cannot be completed
- ❌ SLA violation

**Examples**:
```python
logger.error("Payment gateway timeout", extra={
    "user_id": 123,
    "order_id": 456,
    "gateway": "stripe",
    "timeout_ms": 30000
})
```

**You can set alerts on ERROR** → engineer gets notified.

#### WARNING — Warning, No Immediate Action Needed

**When to use**:
- ⚠️ Something unusual but not critical
- ⚠️ Service degradation (using fallback)
- ⚠️ Approaching limits

**Examples**:
```python
logger.warning("High memory usage", extra={
    "memory_percent": 85,
    "threshold": 80
})
```

**WARNING should NOT trigger alerts**, but should be monitored.

#### INFO, DEBUG, TRACE

| Level     | Purpose                                              |
|-----------|------------------------------------------------------|
| **INFO**  | Normal events (user logged in, order created)        |
| **DEBUG** | Details for debugging (usually disabled in prod)     |
| **TRACE** | Very detailed tracing (rarely used)                  |

---

### Logs During Failures

**Problem**: During outages, applications generate **much more logs**.

**Scenario**:
```
Normal operation: 1000 logs/sec
Database down: 50,000 logs/sec (ERROR on every request)
```

**Consequences**:
- Log processing system gets overwhelmed
- Logs start to be lost
- Storage fills up
- Makes the problem even worse

**Bad Example**:
```python
# ❌ Bad: logging every error
def process_request():
    try:
        db.query()
    except DBError as e:
        logger.error(f"DB error: {e}")  # 50k logs/sec!
        raise
```

#### Solutions

**1. Rate Limiting Logs**:
```python
from functools import lru_cache
from time import time

@lru_cache(maxsize=1024)
def should_log(key, window=60):
    # Max 1 log per minute per key
    last_logged = getattr(should_log, f'last_{key}', 0)
    now = time()
    if now - last_logged > window:
        setattr(should_log, f'last_{key}', now)
        return True
    return False
```

**2. Backpressure**:
- When log queue is full → drop less important logs
- Priority: ERROR > WARNING > INFO > DEBUG

**3. Dedicated Error Aggregation**:
- Use Sentry, Rollbar for error aggregation
- Don’t log every stack trace to regular logs

---

### Log Sampling

**Idea**: Log only a **subset** of events instead of everything.

#### Sampling Strategies

**1. Percentage Sampling**:
```python
import random

def log_with_sampling(message, sample_rate=0.1, **kwargs):
    """Log only 10% of events"""
    if random.random() < sample_rate:
        logger.info(message, extra=kwargs)
```

**2. Adaptive Sampling**:
- Lower rate for very frequent events

**3. Trace-Based Sampling**:
- If a request is sampled for tracing → log everything for it

**4. Log All Errors, Sample Successes**:
```python
def smart_log(success, message, **kwargs):
    if not success:
        logger.error(message, extra=kwargs)  # All errors
    else:
        log_with_sampling(message, sample_rate=0.01, **kwargs)  # 1% of successes
```

**Important**: Plan sampling in advance at the logging library level.

---

### Distributed Tracing

**Problem**: In a microservices architecture, one request goes through **many services**. How do you track its full path?

#### Trace ID Propagation

**Principle**: Pass a unique **Trace ID** through all services and logs.

```
Client → API Gateway → Auth Service → User Service → DB
           |              |              |
        [trace: abc-123-def]
```

**All logs contain `trace_id`** — search by Trace ID to see the entire request path!

#### Trace Structure

**OpenTelemetry / OpenTracing Standard**:
```
Trace
  └─ Span (API Gateway) [100ms]
       └─ Span (Auth) [20ms]
       └─ Span (User Service) [50ms]
            └─ Span (DB Query) [40ms]
```

**Example Span**:
```json
{
  "trace_id": "abc-123-def",
  "span_id": "span-456",
  "parent_span_id": "span-789",
  "service": "user-service",
  "operation": "get_user",
  "start_time": "2024-01-15T14:23:45.000Z",
  "end_time": "2024-01-15T14:23:45.050Z",
  "duration_ms": 50,
  "tags": {
    "user_id": 12345,
    "db.type": "postgres"
  }
}
```

---

### Tracing Tools

#### Jaeger

**Purpose**: Visualization of distributed traces.

**Capabilities**:
- Waterfall diagram of the request
- Shows where time was spent
- Service dependency graph

**Example UI**:
```
Request: GET /api/users/123 [Total: 250ms]
├─ API Gateway [10ms]
├─ Auth Service [30ms]
│  └─ Redis (check token) [25ms]
└─ User Service [210ms]
   ├─ DB Query (user) [150ms] ⚠️ Slow!
   └─ DB Query (preferences) [50ms]
```

#### Zipkin

Similar functionality, strong focus on span start/end.

**Detecting Hanging Requests**:
- Look for spans that have a start but no end after N minutes.

---

### Integrating Tracing and Logs

**Best Practice**: Link logs with traces via `trace_id`.

**In Kibana/Grafana**:
1. Find the trace in Jaeger
2. Copy the `trace_id`
3. Search all logs with that `trace_id` in Kibana
4. Get full context!

---

## Conclusions and Insights

- **Logs are expensive**: Can consume up to 70% of resources — log only what matters
- **Structured logs are mandatory**: JSON per line is the modern standard
- **ERROR ≠ WARNING**: ERROR requires intervention (alerts), WARNING does not (monitoring)
- **Logs as API**: If business logic is built on logs, you need schema, versioning, and backward compatibility
- **Failures → Log Storm**: Logging system must handle spikes (rate limiting, backpressure)
- **Sampling is critical**: At high load, log selectively (0.1–10% of events)
- **Trace ID across all services**: Mandatory in microservices — the only way to track a request
- **Jaeger/Zipkin for waterfall**: Visualization finds bottlenecks faster than logs
- **Detecting hanging requests**: Log operation start, search for those without end after N minutes
- **Logs + Traces = Power**: `trace_id` in logs combines log detail with trace visualization
- **Aggregate errors separately**: Use Sentry/Rollbar for errors, logs for events
- **Retention policy**: Detailed logs 7–30 days, aggregated longer
- **Start simple**: Structured JSON logs + Elasticsearch/Loki + basic tracing covers 90% of needs
- **Monitor logging cost**: If logging costs more than the product — revisit the strategy

---

