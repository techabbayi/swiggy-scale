# Incident Runbook

This runbook is for a junior engineer who has never seen the system before. Follow it in order.

## STEP 1 - DETECT

These CloudWatch alarms must exist:

| Metric | Threshold | Alert Type |
| --- | --- | --- |
| ALB `HTTPCode_Target_5XX_Count` | > 5% for 2 minutes | Critical |
| RDS `DatabaseConnections` | > 80% of max_connections | Warning |
| EC2 `CPUUtilization` | > 80% for 3 minutes | Warning |
| ElastiCache `DatabaseMemoryUsagePercentage` | > 75% | Warning |
| SQS `ApproximateNumberOfMessagesVisible` | > 10,000 | Warning |
| API `p99 latency` | > 2 seconds | Critical |
| Redis `CacheMissRate` | > 50% | Warning |
| Promo `budget_remaining` | < 10% | Warning |

## STEP 2 - TRIAGE

Use this order. Stop at the first red signal.

1. Check RDS `DatabaseConnections`.
   - If red, the root cause is DB pool exhaustion. Go to Step 3a.
2. Check EC2 `CPUUtilization` on all app instances.
   - If red on all nodes, the root cause is compute saturation. Go to Step 3b.
3. Check Redis `CacheMissRate`.
   - If above 50%, the cache layer is failing or cold. Go to Step 3c.
4. Check SQS `ApproximateNumberOfMessagesVisible`.
   - If above 10,000, payment workers are lagging. Go to Step 3d.
5. Check ALB `HTTPCode_Target_5XX_Count` and API p99 latency.
   - If both are high but infra metrics are not red, suspect a code-level regression or upstream dependency.

The goal is to map symptom to root cause in 30 seconds, not to fully explain the incident.

## STEP 3 - RESPOND

### 3a. DB Pool Exhaustion

- Check: RDS connections are near max and request latency is climbing.
- Action:
  - Scale out the Node.js service:
    ```bash
    aws ecs update-service --cluster swiggy-prod --service api --desired-count 12
    ```
  - Reduce pressure on the primary by confirming Redis is serving menu reads.
  - If PgBouncer is healthy, verify it still has spare pool capacity.
- Success looks like: `DatabaseConnections` falls below 70% within 5 to 10 minutes and 5xx rate drops below 1%.
- Responsible team: Platform on-call in `#platform-oncall`.

### 3b. Compute Saturation

- Check: all app instances show CPU above 80% and p99 latency is rising.
- Action:
  - Increase service count:
    ```bash
    aws ecs update-service --cluster swiggy-prod --service api --desired-count 20
    ```
  - Confirm autoscaling policy is active.
  - Shed non-critical traffic if the ALB supports rate limiting.
- Success looks like: average CPU drops below 70% and p99 latency returns under 500 ms.
- Responsible team: SRE on-call in `#sre-incidents`.

### 3c. Redis Cache Miss Spike

- Check: miss rate is above 50% and DB reads are rising with browse traffic.
- Action:
  - Warm the cache for hot menus.
  - Verify Redis memory is not evicting keys.
  - Increase TTL only if the data is truly slow-changing.
- Success looks like: cache hit rate recovers above 80% and RDS read load drops.
- Responsible team: Platform + application owner in `#backend-oncall`.

### 3d. Payment Queue Backlog

- Check: SQS visible messages are growing and payment status updates are delayed.
- Action:
  - Scale payment workers:
    ```bash
    aws ecs update-service --cluster swiggy-prod --service payment-worker --desired-count 10
    ```
  - Verify the worker can reach the payment gateway.
  - Inspect the DLQ for repeated failures.
- Success looks like: queue depth falls below 2,000 within 15 minutes and payment completion latency normalizes.
- Responsible team: Payments on-call in `#payments-oncall`.

## STEP 4 - ROLLBACK

Roll back the application if all of these are true for more than 5 minutes:

- 5xx rate is above 20%
- Error rate is not improving after scaling
- No active deploy happened in the last 2 hours
- The issue is not clearly caused by an external dependency outage

Rollback command:

```bash
aws ecs update-service \
  --cluster swiggy-prod \
  --service api \
  --task-definition swiggy-api:PREVIOUS_STABLE_VERSION
```

Warning: never roll back the database schema during a live incident. Roll back application code only unless the database change is proven safe and reversible.

## STEP 5 - POSTMORTEM

Use this template within 24 hours.

### Timeline

- Record each event with CloudWatch timestamps.
- Include when the alert fired, when triage started, when mitigation began, and when recovery was complete.

### Root Cause

- State the single deepest technical cause.
- Example: PgBouncer pool size was not updated after a DB upgrade, which caused exhaustion at 394 RPS.

### Impact

- State duration, affected users, failed requests, and estimated revenue loss.

### What Worked

- Write the mitigations that helped.
- Include what reduced the blast radius and what recovered the service fastest.

### Action Items

- List each action as: owner, due date, and exact follow-up.
- Make every action measurable.
