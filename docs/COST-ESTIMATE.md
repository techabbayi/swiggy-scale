# AWS Cost Estimate

All prices below use the 2024-style rates provided in the assignment prompt and are shown as explicit formulas.

## Baseline Architecture Cost

### EC2 for Node.js

- Instance: t3.medium
- Quantity: 4
- Hourly rate: $0.0416
- Formula: `$0.0416 x 4 x 720 = $119.81 / month`

### RDS PostgreSQL Primary

- Instance: db.r6g.large
- Quantity: 1
- Hourly rate: $0.182
- Formula: `$0.182 x 720 = $131.04 / month`

### RDS Read Replicas

- Instance: db.r6g.large
- Quantity: 2
- Hourly rate: $0.182
- Formula: `$0.182 x 2 x 720 = $262.08 / month`

### ElastiCache Redis Cluster

- Instance: cache.r6g.large
- Quantity: 3
- Hourly rate: $0.166
- Formula: `$0.166 x 3 x 720 = $358.56 / month`

### Application Load Balancer

- Base monthly cost: $16.20
- Estimated LCU cost: about $40.00
- Formula: `$16.20 + $40.00 = $56.20 / month`

### CloudFront

- Data transfer: 10,000 GB / month
- Rate: $0.0085 / GB
- Formula: `$0.0085 x 10,000 = $85.00 / month`

### SQS

- Volume: 1,000,000 messages / day x 30 days = 30,000,000 messages / month
- Rate: $0.40 per million messages
- Formula: `$0.40 x 30 = $12.00 / month`

### Baseline Total

```text
$119.81 + $131.04 + $262.08 + $358.56 + $56.20 + $85.00 + $12.00 = $1,024.69 / month
```

Rounded baseline cost: **about $1,025 / month**

## Peak Event Cost for the 4-Hour World Cup Window

### Additional EC2 Capacity

- Additional instances: t3.2xlarge x 20
- Hourly rate: $0.3328
- Peak duration: 4 hours
- Formula: `$0.3328 x 20 x 4 = $26.62`

### Temporary RDS Scale-Up

- Temporary primary: db.r6g.4xlarge
- Hourly rate: $1.027
- Peak duration: 4 hours
- Formula: `$1.027 x 4 = $4.11`

### CloudFront Surge Transfer

- Extra transfer: 50,000 GB
- Rate: $0.0085 / GB
- Formula: `$0.0085 x 50,000 = $425.00`

### Peak Night Extra Cost

```text
$26.62 + $4.11 + $425.00 = $455.73
```

Rounded peak extra cost: **about $456 for the 4-hour window**

## Business Justification

A 45-minute outage at a loss rate of ₹4.2 crore per minute costs about ₹189 crore. Against that, a steady-state infrastructure bill of roughly $1,025 per month plus a peak-event burst cost of about $456 is negligible. The ROI is obvious: the infrastructure is materially cheaper than even a single major incident.
