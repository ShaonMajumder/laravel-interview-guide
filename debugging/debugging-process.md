# Debugging Process

## What Interviewers Are Testing
- Structured isolation of issues under pressure
- Ability to use observability signals, not guesswork
- Risk management during live incidents
- Clear communication of hypotheses and verification

## Core Laravel and System Concepts
- Request lifecycle stages and middleware ordering
- Exception handling and reporting channels
- Logging channels, context, and correlation IDs
- Queue jobs, retries, and failed job handling
- Configuration caching and environment parity

## Senior Mental Model
- Treat every symptom as a hypothesis until verified
- Minimize blast radius, then collect evidence
- Prefer reversible changes and narrow experiments
- Separate user impact from root cause analysis

## Common Mistakes and Misconceptions
- Restarting services without evidence
- Editing production data to mask a bug
- Ignoring config cache and stale env values
- Assuming errors are in code instead of infra

## Production Perspective
- Use feature flags and traffic sampling to validate fixes
- Correlate logs with traces and metrics before coding
- Avoid heavy instrumentation that worsens latency
- Capture a timeline and rollback plan early

## Trade-offs and Alternatives
- Quick mitigation vs full root cause fix
- Hotfix vs rollback vs feature disable
- Adding logs vs adding tracing
- More aggressive retries vs backpressure

## Scenario-Based Interview Questions

### Scenario 1
**Question:** A 500 error spikes after deploy. What do you do first?
**Strong answer:** Pause rollout, check health metrics, compare error rate by version, inspect logs with correlation IDs, and decide between rollback or hotfix based on impact and confidence.

### Scenario 2
**Question:** A queue worker is retrying a job endlessly and timing out.
**Strong answer:** Inspect the failed job payload and timeout, check downstream dependencies, cap retries, add idempotency, and quarantine the job to prevent backlog growth.

### Scenario 3
**Question:** A config value change is not taking effect in production.
**Strong answer:** Confirm config cache state, clear and rebuild config cache, verify env propagation, and add a startup check to detect mismatched config.

## Code Snippets

```php
// Add correlation ID to logs for a request
use Illuminate\Support\Str;
use Illuminate\Support\Facades\Log;

app()->singleton('correlation_id', function () {
    return (string) Str::uuid();
});

Log::withContext(['cid' => app('correlation_id')]);
```

```php
// Fail a job fast and move to failed_jobs with context
public $timeout = 60;
public $tries = 3;

public function handle(): void
{
    // ... work ...
    if ($this->shouldAbort()) {
        $this->fail(new \RuntimeException('Invalid payload'));
    }
}
```

## Quick Revision Checklist
- Reproduce and narrow the trigger
- Use logs, metrics, and traces together
- Make a reversible change first
- Verify the fix with a targeted test
- Document timeline, root cause, and follow-ups