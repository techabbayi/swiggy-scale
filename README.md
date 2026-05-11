# Swiggy is Down - Scale Simulation and Incident Architecture

This repository documents how a Swiggy-like monolith fails under a World Cup Final promo blast and how to rebuild it into a survivable multi-tier system.

## Scenario

India vs Pakistan World Cup Final, 8 PM IST. A 50% off promo reaches 180 million users. Around 14.4 million open the app, and the backend must survive a concentrated spike against a single Node.js server and a single PostgreSQL database.

## Document Summary

| Document | What it contains |
| --- | --- |
| [FAILURE-CASCADE.md](docs/FAILURE-CASCADE.md) | Peak RPS math, hard capacity numbers, the failure cascade, and the incident timeline |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | The redesigned multi-tier system and why each component exists |
| [COST-ESTIMATE.md](docs/COST-ESTIMATE.md) | Baseline and peak AWS costs with explicit instance types and formulas |
| [RUNBOOK.md](docs/RUNBOOK.md) | A 5-step incident runbook for a junior engineer on 2 AM on-call |

## Key Findings

- The PostgreSQL pool exhausts at about 394 RPS with the given payment mix, far below the incoming peak.
- The scenario can generate 500,000 to 720,000 RPS, depending on whether you use the 10M or 14.4M active-user estimate.
- Synchronous payment calls are the biggest amplifier because they hold DB connections while waiting on an external system.
- Without a CDN, static assets can consume enough network capacity to hurt API availability before the core app logic even finishes.
- Redis, PgBouncer, and SQS do not add complexity for its own sake; they remove the exact bottlenecks that cause the cascade.

## Architecture Overview

The redesigned system uses CloudFront, ALB, stateless Node.js services, Redis, PgBouncer, PostgreSQL read replicas, and an async payment queue. Each component is tied directly to a failure mode from the cascade analysis so the system can absorb the World Cup traffic spike instead of collapsing under it.

## Tech Stack Context

The analysis covers Node.js, PostgreSQL, Redis, and AWS infrastructure, including CloudFront, ALB, EC2, RDS, ElastiCache, ECS, and SQS.
# swiggy-scale