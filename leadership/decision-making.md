# Decision Making

## What Interviewers Are Testing
- Ability to make choices under uncertainty
- Risk awareness and mitigation planning
- Clear articulation of trade-offs
- Ownership of outcomes and follow-ups

## Core Laravel and System Concepts
- Release strategies: feature flags, canaries, rollbacks
- Data migrations and compatibility windows
- Incident response and postmortems
- Cost vs reliability trade-offs

## Senior Mental Model
- Start with goals and constraints, then evaluate options
- Prefer reversible decisions when data is limited
- Make impact visible to stakeholders early

## Common Mistakes and Misconceptions
- Optimizing for elegance over reliability
- Failing to document assumptions and risks
- Waiting for perfect data before acting

## Production Perspective
- Decisions affect on-call load and customer trust
- Operational cost is part of the design
- Rollback and mitigation plans are part of the decision

## Trade-offs and Alternatives
- Speed vs quality vs risk
- Centralized services vs team autonomy
- Build vs buy for shared capabilities

## Scenario-Based Interview Questions

### Scenario 1
**Question:** A feature is late and leadership wants to ship now.
**Strong answer:** Propose a phased release with a feature flag, clear metrics, and a rollback plan, while documenting risk acceptance.

### Scenario 2
**Question:** Two teams need conflicting data models.
**Strong answer:** Align on shared domain boundaries, accept a compatibility layer, and schedule a migration plan with owners.

### Scenario 3
**Question:** You suspect a design will not scale but need to deliver.
**Strong answer:** Ship the simplest approach with explicit scalability limits and a follow-up plan, while adding observability to detect when to scale.

## Code Snippets

```php
// Feature flag via config to control rollout
if (config('features.new_billing_flow')) {
    return $this->newFlow($request);
}

return $this->legacyFlow($request);
```

## Quick Revision Checklist
- State goals, constraints, and assumptions
- Prefer reversible steps when uncertain
- Make risk and mitigation explicit
- Communicate impact and follow-up plans
- Own outcomes and learnings