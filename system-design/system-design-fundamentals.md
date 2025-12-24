# System Design Fundamentals

## What Interviewers Are Testing
- Ability to frame problems and clarify constraints
- Skill in decomposing systems into components
- Judgment on trade-offs, risks, and failure modes
- Communication clarity under open-ended prompts

## Core Laravel and System Concepts
- Service boundaries and data ownership
- Read vs write paths and data consistency
- Caching, queues, and async processing
- Observability: metrics, logs, tracing
- SLOs, SLIs, and operational constraints

## Senior Mental Model
- Start with requirements, not solutions
- Optimize for correctness and operability first
- Design the smallest viable architecture, then scale

## Common Mistakes and Misconceptions
- Jumping into tech choices before requirements
- Ignoring failure modes and recovery paths
- Over-indexing on throughput without latency goals
- Missing data lifecycle and retention needs

## Production Perspective
- Assume partial failures and degraded modes
- Design with deploys, rollbacks, and migrations in mind
- Document ownership and on-call responsibilities

## Trade-offs and Alternatives
- Strong consistency vs availability
- Simplicity vs flexibility for future change
- Build vs buy for shared services

## Scenario-Based Interview Questions

### Scenario 1
**Question:** Design a rate-limited API for a public product.
**Strong answer:** Clarify quota policies, define keys, use distributed rate limits, and plan for abuse detection and observability.

### Scenario 2
**Question:** Design a system to send notifications reliably.
**Strong answer:** Use an outbox pattern, queues, retries with backoff, idempotency keys, and dead letter handling.

### Scenario 3
**Question:** Design a reporting system for large datasets.
**Strong answer:** Use async generation, pre-aggregation, and read replicas, with clear freshness expectations.

## Code Snippets

```php
// Enqueue async work to keep the request path fast
ReportJob::dispatch($reportId)->onQueue('reports');
```

## Quick Revision Checklist
- Restate requirements and constraints
- Define data model and core workflows
- Plan caches, queues, and failure modes
- Specify observability and SLOs
- Present trade-offs and alternatives