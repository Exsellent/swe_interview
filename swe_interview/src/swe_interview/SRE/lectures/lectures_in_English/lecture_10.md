### Lecture 10: Monitoring Systems and Observability

## About This Lecture

This lecture covers the goals and principles of building monitoring systems, types of metrics, methods of collecting them, and working with high-frequency data to ensure system observability.

## Key Questions

- Why do we need monitoring and what problems does it solve?
- What types of metrics exist and when should they be used?
- What is the difference between Push and Pull metric collection models?
- How to work with high-frequency metrics without overloading the system?
- How to scale a monitoring system?

---

## Main Part

### Goals of Monitoring

Monitoring is not just collecting metrics. It has **specific goals**, and each requires its own approach.

#### 1. Failure Detection

**Task**: Detect problems before users start complaining.

**What we monitor**:
- **SLA (Service Level Agreement)** — whether we meet the agreed service level
- **SLO (Service Level Objectives)** — target indicators
- **SLI (Service Level Indicators)** — metrics used to measure them

**Example**:
```
SLA: 99.9% uptime
SLO: 95% of requests faster than 200ms
SLI: p95 Latency, Error Rate

Alert: if Error Rate > 1% for 5 minutes → incident
```

**Challenge**: We need to **automatically** determine from the data whether we are meeting the SLA.

#### 2. Root Cause Analysis During Incident Resolution

**Task**: Quickly understand **exactly what** broke.

**Tools**:
- **Informative dashboards** — system state graphs
- **Metric correlation** — comparing changes across subsystems
- **Drill-down** — going from high-level metrics to details

**Dashboard example**:
```
[CPU Usage] [Memory Usage] [Disk I/O]
[Request Rate] [Error Rate] [Latency]
[Database Connections] [Cache Hit Rate]
```

During an incident:
1. Look at high-level metrics → Error Rate spiked
2. Drill-down → errors in Payment Service
3. Drill-down → Database connection pool exhausted
4. **Root cause found**: DB is overloaded

#### 3. Gathering Information for Debugging

**Task**: Detailed data for analyzing specific problems.

**Tools**:
- **Detailed contextual logs**
- **Traces** (distributed tracing)
- **High-granularity metrics**

**Example**:
```
Request ID: abc-123-def
Timestamp: 2024-01-15 14:23:45
Latency breakdown:
  - Auth: 15ms
  - DB Query: 450ms ⚠️
  - External API: 30ms
  - Serialization: 5ms
Total: 500ms
```

#### 4. Trend Identification

**Task**: Forecasting and capacity planning.

**Examples**:
- **CPU usage growth** → hardware procurement forecast
- **Infrastructure cost increase** → cost optimization
- **User growth** → scaling planning
- **Performance degradation** → technical debt accumulation

**Trend graphs**:
```
CPU Usage (30 days):
50% → 55% → 60% → 65% → ...

Forecast: in 2 months we’ll hit 80% → need to scale
```

---

### Metrics: Time Series of Values

**Definition**: A metric is a numerical value measured at a specific point in time.

```
Example metric:
http_requests_total{service="api", method="GET", status="200"}

Time series:
2024-01-15 14:00:00 → 1000
2024-01-15 14:01:00 → 1050
2024-01-15 14:02:00 → 1120
2024-01-15 14:03:00 → 1095
```

---

### Types of Metrics

#### 1. Counter

**Characteristic**: The value **only increases**, never decreases (or resets to 0).

**Examples**:
- Total number of HTTP requests
- Number of processed messages
- Total number of errors

```python
http_requests_total = 0

@app.route('/api/users')
def get_users():
    http_requests_total += 1  # Only increment!
    return users
```

**Why it’s great**:
- ✅ Easy to calculate **rate of change**
- ✅ Monotonic growth — simple to analyze
- ✅ Restart-safe: if the app restarts, we see the reset to 0

**PromQL queries**:
```promql
# Requests per second over last 5 minutes
rate(http_requests_total[5m])

# Total increase over 1 hour
increase(http_requests_total[1h])
```

#### 2. Gauge

**Characteristic**: Value can **increase and decrease**.

**Examples**:
- Current CPU usage (%)
- Free disk space (GB)
- Number of active connections
- Server temperature

```python
disk_free_bytes = 50_000_000_000  # 50 GB

# Can go both ways
disk_free_bytes -= 1_000_000  # File written
disk_free_bytes += 5_000_000  # File deleted
```

**When to use**:
- Current system state
- Values that change unpredictably

**Important**: If the metric **doesn’t change drastically**, Gauge is ideal (e.g., free disk space changes gradually).

#### 3. Histogram (with Buckets)

**Characteristic**: Distribution of values across **ranges** (buckets).

**Example**: Request latency
```
Buckets:
≤ 5ms:   1000 requests
≤ 10ms:  2500 requests
≤ 20ms:  4000 requests
≤ 50ms:  4800 requests
≤ 100ms: 5000 requests
```

**Visualization**:
```
    │     ████
    │     ████
4000│ ████████
    │ ████████
2000│ ████████
    │ ████████ ██
    └─────────────────
      5  10 20 50 100 (ms)
```

**Advantages**:
- ✅ Shows **distribution** of values
- ✅ Allows calculation of **percentiles**
- ✅ Aggregates well (buckets can be summed)

**PromQL**:
```promql
# 95th percentile latency
histogram_quantile(0.95, rate(http_request_duration_bucket[5m]))
```

#### 4. Quantiles / Percentiles

**Characteristic**: Stores **pre-computed percentiles**.

**Example**:
```
http_request_duration_seconds{quantile="0.5"}  = 0.015  # median
http_request_duration_seconds{quantile="0.95"} = 0.045  # 95%
http_request_duration_seconds{quantile="0.99"} = 0.120  # 99%
```

**Difference from Buckets**:

| Buckets                          | Quantiles                                  |
|----------------------------------|--------------------------------------------|
| Can be aggregated across servers | Cannot be aggregated correctly             |
| Approximate percentiles          | Exact percentiles                          |
| Flexible queries                 | Fixed percentiles                          |

**Best practice**: Use **buckets** in distributed systems.

---

### Metric Collection Methods

#### Push Model

**Principle**: The application **itself sends** metrics to the monitoring system.

```
[Application] --push--> [Pushgateway] --> [Prometheus]
```

**Examples**: StatsD, Graphite, CloudWatch

**Advantages**:
- ✅ Works for **short-lived processes** (batch jobs, lambdas)
- ✅ Application controls when to send
- ✅ Easier behind NAT/Firewall

**Disadvantages**:
- ⚠️ Monitoring system doesn’t know if the service is **alive** (if it dies, metrics just stop coming)
- ⚠️ Extra load on the application
- ⚠️ Requires an intermediate system (Pushgateway)

#### Pull Model

**Principle**: The monitoring system **itself requests** metrics from the application.

```
[Prometheus] --pull--> [App1:9090/metrics]
                    [App2:9090/metrics]
                    [App3:9090/metrics]
```

**Examples**: Prometheus

**Advantages**:
- ✅ Monitoring system **knows service health** (no response → dead)
- ✅ Easier to control load (rate limiting on Prometheus side)
- ✅ Service discovery (automatic detection of new instances)

**Disadvantages**:
- ⚠️ Can create **DDoS** on the application if scrape interval is too frequent
- ⚠️ Not suitable for short-lived processes
- ⚠️ Firewall issues (application must be reachable)

**DDoS Protection**:
```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'my-app'
    scrape_interval: 15s     # No more often than every 15 seconds
    scrape_timeout: 10s      # Request timeout
```

---

### Working with High-Frequency Metrics

**Problem**: Metrics that change very frequently (CPU, connection pools) can create huge load.

#### Example 1: CPU Usage

**Wrong approach** (Gauge of current value):
```python
cpu_usage_percent = get_current_cpu()  # 45.3%
```

**Problem**: Value jumps constantly, hard to analyze.

**Correct approach** (Counter of total time):
```python
# Metrics:
cpu_seconds_total = 12345.67  # Total CPU busy time (seconds)
cpu_seconds_idle  = 5678.90   # Total CPU idle time (seconds)
```

**Usage calculation**:
```promql
# CPU usage % over last minute
rate(cpu_seconds_total[1m]) / 
  (rate(cpu_seconds_total[1m]) + rate(cpu_seconds_idle[1m])) * 100
```

**Why better**:
- ✅ Counter grows monotonically
- ✅ Can calculate **average over period**
- ✅ Aggregates correctly

#### Example 2: Connection Pools

**Metrics**:
```python
# Per pool
connection_pool_active_time_seconds{pool="db_main"}
connection_pool_idle_time_seconds{pool="db_main"}
connection_pool_size{pool="db_main"}  # Gauge
```

**Average usage calculation**:
```promql
# Average % of busy connections over last 5 minutes
rate(connection_pool_active_time_seconds[5m]) / 
  connection_pool_size * 100
```

---

### Prometheus Scaling Challenges

#### Problem: Cardinality

**What it is**: Number of unique label combinations.

**Example**:
```python
http_requests_total{
    service="api",
    method="GET",
    endpoint="/users",
    status="200",
    user_id="12345"  # ⚠️ Problem!
}
```

**Cardinality explosion**:
```
10 services × 7 methods × 100 endpoints × 5 statuses × 1,000,000 user_ids
= 35 billion time series! 💥
```

**Solution 1: Limit cardinality**
- Avoid high-cardinality labels (user_id, request_id)

**Solution 2: Time-based aggregation (downsampling)**
- Raw (15s): store 7 days
- 1m aggregated: store 30 days
- 1h aggregated: store 1 year
- 1d aggregated: store forever

**Solution 3: Federation / Sharding**
- Local Prometheus instances per service group
- Global Prometheus aggregates only important metrics

---

## Conclusions and Insights

- **Monitoring ≠ Logs**: Metrics help find problems, logs help understand why
- **Different goals → Different approaches**:
  - SLA monitoring → alerts on violations
  - Debugging → detailed metrics and traces
  - Trends → long-term storage of aggregated data
- **Counter > Gauge in most cases**: Counter grows monotonically, easier to analyze and aggregate
- **High-frequency metrics → Track cumulative time**: Don’t track current value, track accumulated time
- **Pull is better than Push for long-lived services**: Prometheus knows if the service is alive
- **Push for batch jobs**: Short-lived processes can’t wait for scraping
- **Cardinality will kill Prometheus**: Avoid high-cardinality labels
- **Aggregate over time**: Keep detailed data for short periods, aggregated for longer
- **Histogram buckets > quantiles**: Prefer buckets in distributed systems
- **Monitoring should be cheaper than the system**: If monitoring consumes 30% of resources — something is wrong
- **SLO-based alerting**: Alert on SLO violations, not arbitrary thresholds
- **Start simple**: Basic metrics (latency, error rate, throughput) cover 80% of problems
- **Watch trends**: Performance degrades gradually — notice it early

---

