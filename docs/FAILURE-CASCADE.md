# Failure Cascade Analysis

## 1) Traffic Simulation Math

Scenario inputs:

- Users reached by push: 180,000,000
- Click-through rate: 8%
- Users opening the app: 180,000,000 x 0.08 = 14,400,000
- Concentrated spike window: 60 seconds
- Calls per user in first minute: 3

Peak demand:

```text
14,400,000 users x 3 calls / 60 seconds = 720,000 RPS
```

If you assume only the 10,000,000 most active users hammer the core APIs, the load is still:

```text
10,000,000 x 3 / 60 = 500,000 RPS
```

Either way, the monolith is far beyond its safe operating range.

## 2) Component Capacity Numbers

Monolith limits:

- PostgreSQL `max_connections = 100`
- Node.js event loop saturation: about 12,000 to 15,000 RPS on one small instance before the callback queue backs up
- Payment gateway latency: 200 to 2,000 ms while the DB connection stays occupied
- Node heap limit on the app box: about 4 GB, which means queued requests eventually trigger OOM around 15,000 pending requests

### DB Pool Exhaustion Math

Given:

- Total incoming RPS = `x`
- Payment requests = 30% of traffic
- Non-payment requests = 70% of traffic
- Query time = 20 ms = 0.02 s
- Payment hold time = 800 ms = 0.8 s

Connections held at any moment:

```text
0.7x * 0.02 + 0.3x * 0.8 = 0.014x + 0.24x = 0.254x
```

Pool exhaustion when held connections = 100:

```text
0.254x = 100
x = 100 / 0.254
x = 393.7 RPS
```

So the PostgreSQL pool exhausts at about **394 RPS** under this traffic mix.

## 3) The Cascade

### Failure 1: PostgreSQL Connection Pool Exhaustion

- Severity: CRITICAL
- Trigger: about 394 RPS with 30% payment traffic
- User impact: new requests hang, then return 500s or time out
- Cascade effect: Node starts queueing requests waiting for DB slots

### Failure 2: Node.js Event Loop Saturation

- Severity: CRITICAL
- Trigger: about 12,000 to 15,000 RPS or earlier if the DB pool is already jammed
- User impact: response times climb from tens of ms to seconds
- Cascade effect: pending requests accumulate, memory rises, process becomes unstable

### Failure 3: Synchronous Payment Call Amplification

- Severity: HIGH
- Trigger: concurrent with pool exhaustion; every payment request holds a DB connection for 200 to 2,000 ms
- User impact: orders appear to stall after checkout, then fail
- Cascade effect: connection hold time is multiplied by 10x to 100x, which accelerates pool exhaustion

### Failure 4: Promo Code Race Condition

- Severity: HIGH
- Trigger: within seconds of the promo launch under concurrent load
- User impact: some users see the promo as valid, then receive conflicting outcomes or oversold discounts
- Cascade effect: budget is consumed faster than intended, and support traffic spikes

### Failure 5: Static Asset NIC Saturation

- Severity: HIGH
- Trigger: the first burst of image-heavy browsing without a CDN
- User impact: images and static files slow down or stop loading entirely
- Cascade effect: the Node process wastes network and CPU on bytes that should have come from edge cache

### Failure 6: Monitoring Blindness

- Severity: MEDIUM becoming CRITICAL during the incident
- Trigger: when logs are unstructured and traces are missing
- User impact: users see outages longer because operators cannot isolate the root cause quickly
- Cascade effect: MTTD and MTTR rise sharply because the team guesses instead of diagnosing

## 4) Incident Timeline

- T+0s: Push notification sent to 180M users
- T+3s: PostgreSQL pool reaches 100/100 occupied connections
- T+5s: Node request queue begins backing up; latency climbs fast
- T+8s: New DB work is rejected or stuck waiting; 5xx rate spikes
- T+10s: Payment gateway calls start timing out while holding connections open
- T+12s: Promo budget is consumed; race condition causes inconsistent promo outcomes
- T+15s: Static asset traffic saturates the Node network path
- T+18s: Node heap pressure rises and the process crashes or is killed by OOM
- T+20s: Load balancer or client retries amplify the storm
- T+45m: On-call engineer identifies the root cause set from logs and metrics
- T+2h: Service is restored after restart, traffic shaping, and DB connection recovery
