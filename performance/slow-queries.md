# Slow Queries

## What Interviewers Are Testing
- Ability to diagnose database bottlenecks
- Understanding of query plans and indexes
- Judgment on when to cache vs redesign
- Awareness of production impacts and rollout risk

## Core Laravel and System Concepts
- Eloquent query builder and scopes
- Indexes, covering indexes, and composite keys
- Pagination and cursor-based pagination
- Connection pooling and read replicas
- Database query logging and slow log analysis

## Senior Mental Model
- Fix the access pattern, not the symptom
- Treat the database as the shared bottleneck
- Use measured evidence before changing schema

## Common Mistakes and Misconceptions
- Adding indexes without verifying usage
- Using offset pagination on large tables
- Caching whole pages without invalidation
- Ignoring row count growth and hot partitions

## Production Perspective
- Use read replicas and protect writes with timeouts
- Avoid long-running migrations in peak hours
- Coordinate index changes with lock impact

## Trade-offs and Alternatives
- Index vs denormalization vs caching
- Offset pagination vs cursor pagination
- Raw SQL for critical paths vs maintainability

## Scenario-Based Interview Questions

### Scenario 1
**Question:** An endpoint is slow only for large accounts.
**Strong answer:** Capture the slow query, inspect row estimates and filters, add a selective composite index, and consider cursor pagination for large offsets.

### Scenario 2
**Question:** A report query times out during business hours.
**Strong answer:** Move heavy reports to async jobs, use read replicas, pre-aggregate into summary tables, and cap execution time.

### Scenario 3
**Question:** Adding an index improved one query but hurt writes.
**Strong answer:** Re-evaluate index selectivity, drop unused indexes, and consider partial indexes or data partitioning if supported.

## Code Snippets

```php
// Inspect the query plan for a critical query
$sql = "EXPLAIN SELECT * FROM orders WHERE account_id = ? AND status = ?";
$plan = DB::select($sql, [$accountId, 'open']);
```

```php
// Cursor pagination for large datasets
$orders = Order::where('account_id', $accountId)
    ->orderBy('id')
    ->cursorPaginate(100);
```

## Quick Revision Checklist
- Capture and read the query plan
- Verify indexes match the filter order
- Avoid large offset pagination
- Move heavy reads off the primary
- Measure before and after changes