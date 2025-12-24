# Laravel at Scale

## What Interviewers Are Testing
- Knowledge of Laravel-specific scaling tactics
- Ability to reason about bottlenecks and resilience
- Understanding of operability and SLO thinking

## Core Laravel and System Concepts
- Database read/write splitting and replicas
- Caching layers: Redis, response cache, and model cache
- Queues, Horizon, and worker concurrency
- Async processing and idempotency
- Observability with logs, metrics, and traces

## Senior Mental Model
- Scale the simplest layer that relieves the bottleneck
- Prefer stateless web tiers with strong data contracts
- Design for failure, not perfect uptime

## Common Mistakes and Misconceptions
- Scaling web nodes before fixing DB hot spots
- Increasing worker count without rate control
- Ignoring cache invalidation and stale reads
- Treating retries as a fix for systemic errors

## Production Perspective
- Horizontal scale for web and workers, vertical scale for DB carefully
- Use circuit breakers for external dependencies
- Separate read-heavy and write-heavy workflows

## Trade-offs and Alternatives
- Redis cache vs database optimization
- Queue-based async vs synchronous processing
- Multi-tenant isolation strategies: schema vs row-level

## Scenario-Based Interview Questions

### Scenario 1
**Question:** Traffic doubles and p95 latency spikes.
**Strong answer:** Identify the top bottleneck with metrics, likely DB or cache, optimize queries or add caching, then scale web and workers.

### Scenario 2
**Question:** Queue backlog grows faster than workers can process.
**Strong answer:** Increase worker concurrency with backpressure, inspect job timeouts, and split queues by priority.

### Scenario 3
**Question:** A multi-tenant app has noisy neighbors.
**Strong answer:** Add tenant-aware throttles, isolate queues, and consider per-tenant caching and limits.

## Code Snippets

```php
// Split queues by priority to protect critical jobs
Horizon::auth(function ($request) {
    return $request->user() && $request->user()->is_admin;
});

// config/queue.php
'connections' => [
    'redis' => [
        'driver' => 'redis',
        'queue' => env('REDIS_QUEUE', 'default,critical'),
    ],
],
```

## Quick Revision Checklist
- Find the top bottleneck before scaling
- Use caching to reduce database load
- Split queues and tune concurrency
- Plan for partial failures and retries
- Measure impact with SLOs and metrics