# Checklists

## Debugging Checklist
- Confirm blast radius and user impact
- Reproduce and narrow inputs that trigger failure
- Check logs, traces, and recent deploys
- Validate config, env, and feature flags
- Add temporary instrumentation with minimal risk
- Fix, test, and verify rollback path

## Performance Checklist
- Identify top bottleneck: DB, cache, queue, external API
- Capture slow query log and query plans
- Confirm indexes match access patterns
- Reduce N+1 with eager loading and batching
- Cache the smallest safe unit with clear TTL
- Measure before and after, then document

## Security Checklist
- Validate auth and authorization boundaries
- Confirm session, token, and cookie settings
- Check for mass assignment or policy gaps
- Verify data exposure in responses and logs
- Review rate limits and abuse controls
- Confirm secrets handling and rotation plan

## System Design Checklist
- Restate problem and clarify constraints
- Define data model and core workflows
- Identify read/write paths and hot spots
- Plan caching, queues, and async work
- Plan observability and failure handling
- Present trade-offs and alternative designs

## Leadership and Decision-Making Checklist
- Align on goals, risks, and time horizon
- State the decision criteria and uncertainty
- Choose the smallest reversible step first
- Communicate impact to stakeholders clearly
- Capture lessons learned and follow-ups
- Improve team systems, not just code