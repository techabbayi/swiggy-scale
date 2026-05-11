# Redesigned Architecture

## 1) Current Architecture Diagram

```text
10M Users
   |
   v
┌──────────────────────────────────────────────┐
│ Single Node.js Express Server                │
│ 1 process · 1 CPU · 4 GB RAM                 │
│                                              │
│ - Menu API                                   │
│ - Order placement                            │
│ - Payment processing (synchronous)           │
│ - Delivery tracking                           │
│ - Promo validation                            │
│                                              │
│ Weaknesses:                                  │
│ <- Failure 2: event loop saturates           │
│ <- Failure 3: payment calls hold DB slots    │
│ <- Failure 5: static assets hit Node         │
└──────────────────────────────────────────────┘
   |
   v
┌──────────────────────────────────────────────┐
│ Single PostgreSQL Database                   │
│ max_connections = 100                        │
│ no replicas                                  │
│ no useful index on orders.user_id            │
│                                              │
│ Weaknesses:                                  │
│ <- Failure 1: pool exhausts at ~394 RPS      │
│ <- Failure 4: promo race condition           │
└──────────────────────────────────────────────┘
```

## 2) New Architecture Diagram

```text
10M Users
   |
   v
┌──────────────────────────────────────────────┐
│ CloudFront CDN                               │
│ Caches images, JS, CSS, static menus         │
│ TTL: 5 minutes for menus, long TTL for assets│
│ Prevents Failure 5                           │
└──────────────────────────────────────────────┘
   |
   v
┌──────────────────────────────────────────────┐
│ Application Load Balancer                    │
│ SSL termination, health checks, rate limits  │
│ Sends only dynamic traffic to app tier       │
│ Prevents single-instance failure             │
└──────────────────────────────────────────────┘
   |
   v
┌──────────────────────────────────────────────┐
│ Auto-scaled Node.js instances                │
│ 4 to 20 stateless app servers                │
│ Scale trigger: CPU > 70% or p99 > 2s         │
│ Prevents Failure 2                            │
└──────────────────────────────────────────────┘
   |
   +---------------------------+
   |                           |
   v                           v
┌──────────────────────────────┐  ┌──────────────────────────────┐
│ Redis Cluster                │  │ SQS Payment Queue            │
│ Caches menus, promo counters │  │ Asynchronous payment jobs    │
│ TTL: 5 minutes               │  │ DLQ for failed payments      │
│ SETNX for promo lock         │  │ Prevents Failure 3           │
│ Prevents Failure 1 and 4     │  └──────────────────────────────┘
└──────────────────────────────┘             |
   |                                          v
   |                            ┌──────────────────────────────┐
   |                            │ Payment Worker Service        │
   |                            │ Reads SQS, calls gateway      │
   |                            │ Updates order state async     │
   |                            └──────────────────────────────┘
   |
   v
┌──────────────────────────────────────────────┐
│ PgBouncer                                    │
│ Multiplexes many app requests onto few DB    │
│ connections                                  │
│ Prevents Failure 1 at the database layer     │
└──────────────────────────────────────────────┘
   |
   v
┌──────────────────────────────────────────────┐
│ PostgreSQL Primary                            │
│ Writes only                                  │
│ Works with read replicas                     │
└──────────────────────────────────────────────┘
   |
   +---------------------------+
   |                           |
   v                           v
┌──────────────────────────────┐  ┌──────────────────────────────┐
│ Read Replica 1               │  │ Read Replica 2               │
│ Restaurant queries           │  │ Order history queries        │
│ Prevents read contention     │  │ Prevents read contention     │
└──────────────────────────────┘  └──────────────────────────────┘
```

## 3) Component Justification Table

| Component | Failure It Prevents | How It Prevents It |
| --- | --- | --- |
| CloudFront CDN | Failure 5: static asset NIC saturation | Serves images and static files from edge locations so Node never handles the bulk transfer |
| Application Load Balancer | Single-point crash amplification | Spreads traffic across healthy instances, terminates SSL, and stops routing to failed nodes |
| Auto-scaled Node.js fleet | Failure 2: event loop saturation | Adds stateless capacity when CPU or p99 latency rises |
| Redis Cache | Failure 1: DB pool exhaustion | Returns menu reads from memory so most browse traffic never reaches PostgreSQL |
| Redis SETNX promo lock | Failure 4: promo race condition | Makes promo allocation atomic so only one request can consume the remaining budget slot |
| PgBouncer | Failure 1: physical DB connection exhaustion | Multiplexes many app sessions over a small, stable number of PostgreSQL connections |
| PostgreSQL read replicas | Read/write contention | Moves browse-heavy read traffic off the primary so writes stay available |
| SQS payment queue | Failure 3: synchronous payment amplification | Decouples checkout from payment gateway latency so the DB connection is released quickly |
| Payment worker service | Failure 3: synchronous payment amplification | Processes payments asynchronously outside the hot request path |
