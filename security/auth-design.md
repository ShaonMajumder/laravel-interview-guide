# Auth Design

## What Interviewers Are Testing
- Understanding of authentication vs authorization
- Ability to design secure access boundaries
- Knowledge of session and token trade-offs
- Risk awareness for data exposure

## Core Laravel and System Concepts
- Guards, providers, and auth drivers
- Policies, gates, and abilities
- Sanctum and Passport token models
- Session security and cookie settings
- Rate limiting and abuse prevention

## Senior Mental Model
- Auth defines identity; authorization defines access
- Treat every boundary as untrusted by default
- Design for revocation, audit, and least privilege

## Common Mistakes and Misconceptions
- Putting authorization checks only in controllers
- Using long-lived tokens without rotation
- Exposing sensitive fields in resources
- Ignoring rate limits on auth endpoints

## Production Perspective
- Enforce secure cookie flags and session lifetimes
- Track auth events for incident response
- Plan token revocation and device management

## Trade-offs and Alternatives
- Session vs token auth for web vs API
- Centralized auth service vs app-local auth
- Strict policies vs developer velocity

## Scenario-Based Interview Questions

### Scenario 1
**Question:** You need to secure an internal API used by mobile and web.
**Strong answer:** Use token-based auth with scoped abilities, short TTLs, and device revocation, plus rate limits and audit logging.

### Scenario 2
**Question:** A user can access another tenant's data.
**Strong answer:** Add tenant scoping at the query layer, enforce policies, and add tests to prevent cross-tenant access.

### Scenario 3
**Question:** An admin action must be audited and confirmed.
**Strong answer:** Require re-auth, log the action with context, and add a confirmation flow with policy checks.

## Code Snippets

```php
// Policy check in a controller for explicit authorization
public function update(Request $request, Order $order)
{
    $this->authorize('update', $order);
    // ...
}
```

```php
// Rate limit login attempts
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('login', function (Request $request) {
    return Limit::perMinute(5)->by($request->ip());
});
```

## Quick Revision Checklist
- Separate authentication from authorization
- Use policies and scopes for access
- Secure sessions and tokens with TTLs
- Add rate limits to auth endpoints
- Log and audit sensitive actions