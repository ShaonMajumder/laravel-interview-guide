# Technical Leadership

## What Interviewers Are Testing
- Ability to lead through ambiguity and incidents
- Skill in mentoring and raising team quality
- Communication with non-technical stakeholders
- Capacity to drive architecture and ownership

## Core Laravel and System Concepts
- Incident response workflows and runbooks
- Dependency management and upgrade strategy
- Technical debt prioritization
- Cross-team integration contracts

## Senior Mental Model
- Lead by systems: standards, tooling, and shared context
- Favor outcomes over personal heroics
- Build trust through clarity and follow-through

## Common Mistakes and Misconceptions
- Solving everything personally instead of enabling others
- Over-optimizing for short-term delivery
- Leaving decisions undocumented

## Production Perspective
- Reliability is a team responsibility, not a hero task
- Runbooks and ownership reduce incident cost
- Clear escalation paths reduce downtime

## Trade-offs and Alternatives
- Central platform team vs embedded expertise
- Formal processes vs lightweight guidelines
- Standardization vs team autonomy

## Scenario-Based Interview Questions

### Scenario 1
**Question:** A critical incident occurs during a release.
**Strong answer:** Stabilize traffic, declare roles, roll back if needed, then communicate status and lead a blameless postmortem.

### Scenario 2
**Question:** A team is shipping fast but causing regressions.
**Strong answer:** Add guardrails: tests for critical paths, release checklists, and shared ownership of quality metrics.

### Scenario 3
**Question:** A stakeholder wants a risky change immediately.
**Strong answer:** Explain risks in business terms, propose a safer phased approach, and align on acceptable impact.

## Code Snippets

```php
// Structured logging for incident correlation
Log::info('billing.reconcile.start', [
    'account_id' => $accountId,
    'job_id' => $jobId,
]);
```

## Quick Revision Checklist
- Define roles and communication during incidents
- Build systems that scale team quality
- Make decisions and trade-offs explicit
- Communicate risk in business terms
- Capture learnings and improve tooling