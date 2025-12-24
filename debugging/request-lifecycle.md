# Request Lifecycle

## What Interviewers Are Testing
- Ability to trace a request end to end
- Understanding of middleware ordering and side effects
- Capacity to reason about performance and security in the pipeline
- Debugging skill for request-specific issues

## Core Laravel and System Concepts
- Kernel, middleware stacks, and route middleware
- Service container resolution and provider boot order
- Route model binding and implicit bindings
- Exception handling and response rendering
- Session, auth, and CSRF flow

## Senior Mental Model
- Treat the lifecycle as a pipeline with guardrails and data contracts
- Understand where state is introduced and where it should be immutable
- Keep side effects out of middleware unless required

## Common Mistakes and Misconceptions
- Assuming middleware order is irrelevant
- Performing heavy work in service providers
- Mixing auth checks into controllers without policies
- Returning different response shapes for errors

## Production Perspective
- Middleware is a common source of latency and failure
- Provider boot logic can slow cold starts
- Global middleware should be lean and deterministic

## Trade-offs and Alternatives
- Global middleware vs route middleware for cost control
- Route model binding vs explicit queries for clarity
- Exception handler customization vs standardized error payloads

## Scenario-Based Interview Questions

### Scenario 1
**Question:** A request works locally but fails in production at middleware.
**Strong answer:** Compare middleware stacks, check environment-specific middleware, verify session driver and cookies, and inspect exceptions in the handler for the failing middleware.

### Scenario 2
**Question:** You need to add request-level authorization without cluttering controllers.
**Strong answer:** Add a policy and a route middleware that checks abilities, ensure consistent error responses, and test edge cases for guest users.

### Scenario 3
**Question:** Startup time is slow after deploy.
**Strong answer:** Audit service providers, remove heavy boot logic, cache config and routes, and move expensive work to deferred resolution.

## Code Snippets

```php
// Route middleware for a custom ability check
Route::middleware(['auth', 'can:view,order'])->group(function () {
    Route::get('/orders/{order}', [OrderController::class, 'show']);
});
```

```php
// Global exception rendering for API errors
public function render($request, Throwable $e)
{
    if ($request->expectsJson()) {
        return response()->json([
            'error' => class_basename($e),
            'message' => $e->getMessage(),
        ], 500);
    }

    return parent::render($request, $e);
}
```

## Quick Revision Checklist
- Walk the request path by middleware order
- Identify where auth, session, and CSRF apply
- Keep providers lean and cache routes/config
- Standardize error responses
- Validate lifecycle assumptions in production