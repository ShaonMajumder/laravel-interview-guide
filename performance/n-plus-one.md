# N+1 Queries

## What Interviewers Are Testing
- Ability to detect inefficient data access patterns
- Knowledge of eager loading and batching strategies
- Impact awareness on latency and DB load

## Core Laravel and System Concepts
- Eager loading with `with` and `load`
- Relationship constraints and nested eager loads
- Selective column loading
- Query logging and debug tools

## Senior Mental Model
- Count queries per request, not per model
- Load data in the shape needed by the response
- Prefer batch operations for predictable cost

## Common Mistakes and Misconceptions
- Using eager loading but still selecting too many columns
- Loading relations in loops
- Assuming caching fixes N+1 without invalidation

## Production Perspective
- N+1 issues scale with traffic and data size
- Identify top offenders and fix them first
- Verify changes with query counts and timing

## Trade-offs and Alternatives
- Eager loading vs explicit joins
- Denormalization vs extra queries
- Response shape changes vs backwards compatibility

## Scenario-Based Interview Questions

### Scenario 1
**Question:** A list page is slow with 100 items.
**Strong answer:** Identify N+1 from query logs, add eager loading with constraints, and limit columns to reduce payload size.

### Scenario 2
**Question:** Adding eager loading increased memory usage.
**Strong answer:** Use constrained eager loads, paginate, and select only required columns to control memory.

### Scenario 3
**Question:** You need counts for a relation per row.
**Strong answer:** Use `withCount` instead of loading full relations and measure the change.

## Code Snippets

```php
// Constrained eager loading with selected columns
$orders = Order::query()
    ->with(['items' => function ($q) {
        $q->select('id', 'order_id', 'sku', 'qty');
    }])
    ->select('id', 'account_id', 'status')
    ->where('account_id', $accountId)
    ->paginate(50);
```

```php
// Avoid N+1 counts
$accounts = Account::query()
    ->withCount('orders')
    ->orderByDesc('orders_count')
    ->get();
```

## Quick Revision Checklist
- Check query count for list endpoints
- Use eager loading with constraints
- Select only needed columns
- Prefer `withCount` for aggregates
- Validate memory and latency impact