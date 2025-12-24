# Frequently Asked Questions

## Question Taxonomy
- Recall Questions: test knowledge recall, example "What is Laravel's request lifecycle?"
- Diagnostic Questions: test debugging and issue isolation, example "A request is slow in production. How do you investigate?"
- Decision Questions: test trade-off reasoning and judgment, example "Would you cache this response? Why or why not?"
- Design Questions: test system and architecture design thinking, example "Design a notification system using Laravel."
- Failure and Recovery Questions: test resilience and incident handling, example "Queue backlog is growing. What steps do you take?"
- Leadership and Communication Questions: test ownership, influence, and explanation skills, example "How do you explain a risky technical decision to stakeholders?"

## Debugging

### [Taxonomy: Recall] [Depth: Senior]
**Question:** What is Laravel's request lifecycle at a high level?
**Why interviewers ask this:** Ensures you can trace where issues occur.
**Junior answer sounds like:** "Routes go to controllers and return a response."
**Senior/Staff/Principal answer sounds like:** "Describe kernel, middleware, routing, controller, services, model, response, and exception handling, with where auth and session occur."
**Model answer:** "HTTP kernel runs global middleware, routes match, route middleware executes, controller dispatches services and models, exceptions are handled by the handler, and a response is rendered with auth and session middleware shaping the context."
**Follow-ups:** "Where would you add logging?" "Where does policy authorization run?"

### [Taxonomy: Diagnostic] [Depth: Senior]
**Question:** A 500 spike appeared after deploy. How do you isolate the cause?
**Why interviewers ask this:** Tests incident triage and evidence-based debugging.
**Junior answer sounds like:** "Check logs and fix the bug."
**Senior/Staff/Principal answer sounds like:** "Compare error rate by version, check logs with correlation IDs, inspect recent changes, and decide between rollback and hotfix."
**Model answer:** "Stop the rollout, verify error rate by version, check logs and traces for the failing path, and roll back if impact is high and confidence is low."
**Follow-ups:** "When would you hotfix?" "How do you validate the fix?"

### [Taxonomy: Diagnostic] [Depth: Senior]
**Question:** Queue jobs are timing out intermittently. What do you check?
**Why interviewers ask this:** Tests async debugging and dependency awareness.
**Junior answer sounds like:** "Increase the timeout."
**Senior/Staff/Principal answer sounds like:** "Check downstream dependency latency, job payload size, retry settings, and worker capacity."
**Model answer:** "Inspect job duration distribution, confirm timeouts vs dependencies, and fix the root cause or split the job."
**Follow-ups:** "How do you make jobs idempotent?" "When do you fail fast?"

### [Taxonomy: Decision] [Depth: Staff]
**Question:** A bug is in production. Rollback or hotfix?
**Why interviewers ask this:** Evaluates judgment under pressure.
**Junior answer sounds like:** "Hotfix to be fast."
**Senior/Staff/Principal answer sounds like:** "Consider impact, rollback risk, and confidence in the fix, then choose the lowest-risk path."
**Model answer:** "If impact is high and rollback is safe, roll back. Hotfix only when rollback is risky or the fix is isolated and verified."
**Follow-ups:** "What if the bug affects data integrity?"

### [Taxonomy: Failure and Recovery] [Depth: Staff]
**Question:** Redis is down and requests are failing. What steps do you take?
**Why interviewers ask this:** Tests resilience planning and mitigation.
**Junior answer sounds like:** "Restart Redis."
**Senior/Staff/Principal answer sounds like:** "Fail open or degrade, bypass cache, limit traffic, and restore service."
**Model answer:** "Switch to a safe degraded mode, bypass cache reads, reduce load, and restore Redis while monitoring error rate."
**Follow-ups:** "How do you avoid a cache stampede?"

### [Taxonomy: Design] [Depth: Staff]
**Question:** Design a logging strategy for a multi-service Laravel app.
**Why interviewers ask this:** Tests observability design.
**Junior answer sounds like:** "Log errors to a file."
**Senior/Staff/Principal answer sounds like:** "Use structured logs with correlation IDs, separate channels, and retention."
**Model answer:** "Standardize structured logs with correlation IDs, centralize ingestion, and define error budgets and alerts."
**Follow-ups:** "What should be in log context?"

### [Taxonomy: Leadership and Communication] [Depth: Staff]
**Question:** How do you summarize a postmortem to executives?
**Why interviewers ask this:** Tests communication and ownership.
**Junior answer sounds like:** "Explain the bug and fix."
**Senior/Staff/Principal answer sounds like:** "State impact, root cause, remediation, and prevention in business terms."
**Model answer:** "Lead with impact and resolution time, then root cause, fixes applied, and prevention plan with owners and dates."
**Follow-ups:** "How do you keep it blameless?"

## Performance

### [Taxonomy: Recall] [Depth: Senior]
**Question:** What is the difference between lazy and eager loading in Eloquent?
**Why interviewers ask this:** Tests understanding of query count and data access.
**Junior answer sounds like:** "Eager loading is faster."
**Senior/Staff/Principal answer sounds like:** "Eager loading reduces N+1 by fetching relations in fewer queries; lazy loads per access."
**Model answer:** "Eager loading prefetches relationships to avoid per-row queries; lazy loading fetches on access and can cause N+1."
**Follow-ups:** "How do you constrain eager loads?"

### [Taxonomy: Diagnostic] [Depth: Senior]
**Question:** A list endpoint is slow for large accounts. What do you do?
**Why interviewers ask this:** Tests query analysis and data size awareness.
**Junior answer sounds like:** "Add caching."
**Senior/Staff/Principal answer sounds like:** "Review query plan, indexes, pagination strategy, and payload size."
**Model answer:** "Capture the slow query, inspect EXPLAIN, add selective indexes, and move to cursor pagination if needed."
**Follow-ups:** "When do you denormalize?"

### [Taxonomy: Decision] [Depth: Senior]
**Question:** Would you cache this endpoint response?
**Why interviewers ask this:** Tests trade-off reasoning and invalidation skills.
**Junior answer sounds like:** "Yes, caching is fast."
**Senior/Staff/Principal answer sounds like:** "Cache only if data is stable, invalidation is clear, and it reduces load."
**Model answer:** "Cache the minimal response with a clear TTL and invalidation path, and verify it does not break freshness requirements."
**Follow-ups:** "How do you handle cache busting?"

### [Taxonomy: Design] [Depth: Staff]
**Question:** Design an async reporting system.
**Why interviewers ask this:** Tests system design and performance trade-offs.
**Junior answer sounds like:** "Run it in the background."
**Senior/Staff/Principal answer sounds like:** "Queue job, store status, notify on completion, and use read replicas or aggregates."
**Model answer:** "Offload report generation to a queue, store status in DB, use pre-aggregated tables, and expose download links."
**Follow-ups:** "How do you handle retries and timeouts?"

### [Taxonomy: Failure and Recovery] [Depth: Staff]
**Question:** The database is saturated at peak hours. What is your plan?
**Why interviewers ask this:** Tests mitigation and scalability planning.
**Junior answer sounds like:** "Add more DB resources."
**Senior/Staff/Principal answer sounds like:** "Identify top queries, add caching, optimize indexes, and reduce write load."
**Model answer:** "Measure top offenders, optimize queries, add caching and read replicas, and enforce timeouts to protect the primary."
**Follow-ups:** "When do you shard?"

### [Taxonomy: Diagnostic] [Depth: Senior]
**Question:** How do you detect an N+1 problem in production?
**Why interviewers ask this:** Tests tooling awareness.
**Junior answer sounds like:** "Look at the code."
**Senior/Staff/Principal answer sounds like:** "Use query logs, tracing spans, and query counts per request."
**Model answer:** "Instrument query counts per request and inspect traces for repeated queries tied to list endpoints."
**Follow-ups:** "How do you measure improvement?"

### [Taxonomy: Leadership and Communication] [Depth: Staff]
**Question:** How do you justify an index change that requires a brief write lock?
**Why interviewers ask this:** Tests stakeholder communication.
**Junior answer sounds like:** "We need performance."
**Senior/Staff/Principal answer sounds like:** "Explain impact window, risk, and fallback with data."
**Model answer:** "Present measured gains, schedule off-peak, provide rollback, and set expectations on brief write impact."
**Follow-ups:** "What if product refuses downtime?"

## Security

### [Taxonomy: Recall] [Depth: Senior]
**Question:** What is the difference between authentication and authorization?
**Why interviewers ask this:** Tests security fundamentals without basics.
**Junior answer sounds like:** "Auth is login."
**Senior/Staff/Principal answer sounds like:** "Auth verifies identity; authorization controls access based on policies and abilities."
**Model answer:** "Authentication establishes identity, authorization enforces permissions and resource access."
**Follow-ups:** "Where do you enforce authorization in Laravel?"

### [Taxonomy: Diagnostic] [Depth: Senior]
**Question:** A user can see another tenant's data. How do you respond?
**Why interviewers ask this:** Tests data isolation and incident response.
**Junior answer sounds like:** "Fix the query."
**Senior/Staff/Principal answer sounds like:** "Contain, audit access, fix query scoping and policies, and add tests."
**Model answer:** "Immediately disable the affected endpoint or add a guard, audit access, fix tenant scoping, and add regression tests."
**Follow-ups:** "How do you notify affected customers?"

### [Taxonomy: Decision] [Depth: Staff]
**Question:** Session auth or token auth for a public API?
**Why interviewers ask this:** Tests trade-off reasoning.
**Junior answer sounds like:** "Tokens are better."
**Senior/Staff/Principal answer sounds like:** "Tokens fit APIs, sessions fit web; consider revocation, device mgmt, and TTLs."
**Model answer:** "Use token auth for APIs with short TTLs and revocation; keep sessions for browser-based apps."
**Follow-ups:** "When would you use both?"

### [Taxonomy: Design] [Depth: Staff]
**Question:** Design role-based access control for an admin area.
**Why interviewers ask this:** Tests authorization architecture.
**Junior answer sounds like:** "Store roles on users."
**Senior/Staff/Principal answer sounds like:** "Use policies, abilities, and role scopes with audit logging."
**Model answer:** "Define roles and permissions, implement policies, and log sensitive actions with approval workflows."
**Follow-ups:** "How do you handle temporary access?"

### [Taxonomy: Failure and Recovery] [Depth: Staff]
**Question:** A token leak is discovered. What is your recovery plan?
**Why interviewers ask this:** Tests incident response and risk mitigation.
**Junior answer sounds like:** "Rotate tokens."
**Senior/Staff/Principal answer sounds like:** "Revoke tokens, rotate secrets, notify users, and add detection."
**Model answer:** "Revoke affected tokens, rotate keys, audit access, notify customers, and add monitoring for anomalies."
**Follow-ups:** "How do you prevent recurrence?"

### [Taxonomy: Diagnostic] [Depth: Senior]
**Question:** CSRF errors are spiking after a frontend change. Why?
**Why interviewers ask this:** Tests understanding of session and CSRF flow.
**Junior answer sounds like:** "CSRF is broken."
**Senior/Staff/Principal answer sounds like:** "Check cookie domain, SameSite, session driver, and request headers."
**Model answer:** "Validate CSRF token propagation, cookie settings, and domain changes introduced by the deploy."
**Follow-ups:** "How do you handle APIs that do not use cookies?"

### [Taxonomy: Leadership and Communication] [Depth: Principal]
**Question:** How do you explain a security risk to non-technical stakeholders?
**Why interviewers ask this:** Tests clarity and influence.
**Junior answer sounds like:** "It's insecure."
**Senior/Staff/Principal answer sounds like:** "Translate risk into business impact and timelines."
**Model answer:** "Describe the risk in terms of data exposure, potential cost, and provide options with timelines and risk reduction."
**Follow-ups:** "How do you gain buy-in for security work?"

## System Design

### [Taxonomy: Design] [Depth: Staff]
**Question:** Design a notification system using Laravel.
**Why interviewers ask this:** Tests system design and reliability thinking.
**Junior answer sounds like:** "Use notifications."
**Senior/Staff/Principal answer sounds like:** "Use queues, provider adapters, preferences, and delivery audits."
**Model answer:** "Queue notifications, isolate channels, store preferences, and track delivery with retries and idempotency."
**Follow-ups:** "How do you handle provider failures?"

### [Taxonomy: Design] [Depth: Senior]
**Question:** Design API rate limiting for a public product.
**Why interviewers ask this:** Tests scalability and abuse prevention.
**Junior answer sounds like:** "Add limits."
**Senior/Staff/Principal answer sounds like:** "Define quotas, keys, and shared store with monitoring."
**Model answer:** "Use a distributed rate limiter keyed by API token with per-tier limits and alerts."
**Follow-ups:** "How do you handle burst traffic?"

### [Taxonomy: Decision] [Depth: Senior]
**Question:** Would you cache user dashboards? Why or why not?
**Why interviewers ask this:** Tests cache trade-offs.
**Junior answer sounds like:** "Yes, it is faster."
**Senior/Staff/Principal answer sounds like:** "Depends on freshness, invalidation, and per-user variance."
**Model answer:** "Cache if data is stable and invalidation is clear; otherwise cache subcomponents with shorter TTL."
**Follow-ups:** "How do you avoid cache stampedes?"

### [Taxonomy: Failure and Recovery] [Depth: Staff]
**Question:** Queue backlog is growing. What steps do you take?
**Why interviewers ask this:** Tests operational response.
**Junior answer sounds like:** "Add more workers."
**Senior/Staff/Principal answer sounds like:** "Check job duration, dependencies, retries, and split queues by priority."
**Model answer:** "Identify slow jobs, improve throughput, isolate critical queues, and set backpressure."
**Follow-ups:** "How do you keep it from recurring?"

### [Taxonomy: Diagnostic] [Depth: Staff]
**Question:** Latency spikes occur only under peak traffic. How do you investigate?
**Why interviewers ask this:** Tests performance diagnosis at scale.
**Junior answer sounds like:** "Add servers."
**Senior/Staff/Principal answer sounds like:** "Review metrics, identify bottleneck, and correlate with traffic and query counts."
**Model answer:** "Use traces to find the slowest dependency, then optimize or offload it."
**Follow-ups:** "How do you separate network from DB latency?"

### [Taxonomy: Recall] [Depth: Senior]
**Question:** What is the difference between SLO and SLA?
**Why interviewers ask this:** Tests operational understanding.
**Junior answer sounds like:** "They are the same."
**Senior/Staff/Principal answer sounds like:** "SLO is an internal target; SLA is a customer commitment."
**Model answer:** "SLO is the internal reliability target; SLA is the external contract with penalties."
**Follow-ups:** "Who sets the SLO and why?"

### [Taxonomy: Leadership and Communication] [Depth: Staff]
**Question:** Product wants more features than the timeline allows. How do you respond?
**Why interviewers ask this:** Tests scope negotiation.
**Junior answer sounds like:** "Say no."
**Senior/Staff/Principal answer sounds like:** "Align on goals, propose a phased scope, and document risks."
**Model answer:** "Reframe around outcomes, propose a minimal phase, and agree on metrics for the next phase."
**Follow-ups:** "How do you keep the team aligned?"

## Architecture

### [Taxonomy: Design] [Depth: Principal]
**Question:** Design a multi-tenant SaaS architecture in Laravel.
**Why interviewers ask this:** Tests high-level architecture and isolation.
**Junior answer sounds like:** "Use a tenant_id column."
**Senior/Staff/Principal answer sounds like:** "Choose isolation level, enforce tenant boundaries, and plan for noisy neighbors."
**Model answer:** "Start with row-level isolation, enforce tenant scoping in policies, and plan for data partitioning at scale."
**Follow-ups:** "When do you move to schema-per-tenant?"

### [Taxonomy: Decision] [Depth: Principal]
**Question:** Monolith or services for a growing Laravel platform?
**Why interviewers ask this:** Tests architectural judgment.
**Junior answer sounds like:** "Services are better."
**Senior/Staff/Principal answer sounds like:** "Prefer monolith until clear service boundaries and operational need exist."
**Model answer:** "Start with a modular monolith, extract services based on scaling, team autonomy, or failure isolation needs."
**Follow-ups:** "What signals tell you to split?"

### [Taxonomy: Failure and Recovery] [Depth: Staff]
**Question:** A migration partially fails in production. What next?
**Why interviewers ask this:** Tests data safety and recovery planning.
**Junior answer sounds like:** "Fix it and rerun."
**Senior/Staff/Principal answer sounds like:** "Stop writes, assess partial state, and execute rollback or forward fix."
**Model answer:** "Pause dependent writes, verify schema state, choose rollback or forward migration, and communicate impact."
**Follow-ups:** "How do you design reversible migrations?"

### [Taxonomy: Diagnostic] [Depth: Staff]
**Question:** Read replica lag causes stale data in the UI. How do you fix it?
**Why interviewers ask this:** Tests consistency reasoning.
**Junior answer sounds like:** "Use the primary."
**Senior/Staff/Principal answer sounds like:** "Use read-after-write on primary and route other reads to replica."
**Model answer:** "Implement read-your-writes for affected flows and adjust replica lag thresholds."
**Follow-ups:** "How do you detect lag?"

### [Taxonomy: Recall] [Depth: Senior]
**Question:** What is CQRS and when is it useful?
**Why interviewers ask this:** Tests architecture vocabulary and use cases.
**Junior answer sounds like:** "Separate reads and writes."
**Senior/Staff/Principal answer sounds like:** "Use when read and write models diverge and scale needs differ."
**Model answer:** "CQRS separates read and write models to scale and optimize them independently."
**Follow-ups:** "What are the operational costs?"

### [Taxonomy: Design] [Depth: Principal]
**Question:** Design an analytics pipeline for high-volume events.
**Why interviewers ask this:** Tests large-scale system thinking.
**Junior answer sounds like:** "Store events and query them."
**Senior/Staff/Principal answer sounds like:** "Use ingestion, processing, aggregates, and freshness guarantees."
**Model answer:** "Ingest to durable storage, process into aggregates, and serve dashboards from precomputed data with freshness SLAs."
**Follow-ups:** "How do you backfill data?"

### [Taxonomy: Leadership and Communication] [Depth: Principal]
**Question:** How do you run an architecture review with multiple teams?
**Why interviewers ask this:** Tests influence and alignment.
**Junior answer sounds like:** "Present my design."
**Senior/Staff/Principal answer sounds like:** "Collect concerns, align on constraints, and document decisions and trade-offs."
**Model answer:** "Facilitate a review that surfaces constraints, records decisions, and assigns owners for follow-ups."
**Follow-ups:** "How do you handle dissent?"

## Leadership

### [Taxonomy: Leadership and Communication] [Depth: Staff]
**Question:** Two teams disagree on the API contract. What do you do?
**Why interviewers ask this:** Tests conflict resolution.
**Junior answer sounds like:** "Pick one."
**Senior/Staff/Principal answer sounds like:** "Align on outcomes, document trade-offs, and pick a reversible path."
**Model answer:** "Facilitate a shared review, pick the minimal contract, and schedule future improvements."
**Follow-ups:** "How do you prevent future conflicts?"

### [Taxonomy: Decision] [Depth: Staff]
**Question:** How do you decide which tech debt to pay down?
**Why interviewers ask this:** Tests prioritization.
**Junior answer sounds like:** "Pay the worst debt."
**Senior/Staff/Principal answer sounds like:** "Rank by risk, user impact, and team cost."
**Model answer:** "Prioritize debt that threatens reliability or delivery, and bundle fixes with feature work."
**Follow-ups:** "How do you make the case to product?"

### [Taxonomy: Failure and Recovery] [Depth: Staff]
**Question:** You are leading a sev-1 incident. What is your approach?
**Why interviewers ask this:** Tests incident leadership.
**Junior answer sounds like:** "Fix it quickly."
**Senior/Staff/Principal answer sounds like:** "Declare roles, stabilize, communicate, and capture a timeline."
**Model answer:** "Stabilize first, assign roles, communicate status, then drive root cause and prevention."
**Follow-ups:** "How do you keep communication clear?"

### [Taxonomy: Recall] [Depth: Senior]
**Question:** What is the STAR method in interviews?
**Why interviewers ask this:** Tests communication structure.
**Junior answer sounds like:** "Tell a story."
**Senior/Staff/Principal answer sounds like:** "Situation, Task, Action, Result with concise framing."
**Model answer:** "Use Situation, Task, Action, Result to structure examples and focus on outcomes."
**Follow-ups:** "How do you keep it brief?"

### [Taxonomy: Diagnostic] [Depth: Staff]
**Question:** Team quality is slipping. How do you diagnose it?
**Why interviewers ask this:** Tests leadership diagnosis.
**Junior answer sounds like:** "People are not working hard."
**Senior/Staff/Principal answer sounds like:** "Look at feedback cycles, testing gaps, and unclear ownership."
**Model answer:** "Assess process, clarity, and tooling, then pick the smallest change that improves feedback speed."
**Follow-ups:** "How do you measure improvement?"

### [Taxonomy: Design] [Depth: Staff]
**Question:** Design an onboarding program for new engineers.
**Why interviewers ask this:** Tests system thinking for teams.
**Junior answer sounds like:** "Give docs."
**Senior/Staff/Principal answer sounds like:** "Define milestones, mentors, and real tasks with feedback loops."
**Model answer:** "Create a 30-60-90 plan with ownership, pairing, and small scoped tasks."
**Follow-ups:** "How do you keep documentation current?"

### [Taxonomy: Leadership and Communication] [Depth: Principal]
**Question:** How do you explain a risky technical decision to executives?
**Why interviewers ask this:** Tests executive communication.
**Junior answer sounds like:** "Explain the details."
**Senior/Staff/Principal answer sounds like:** "Translate to impact, risk, cost, and timeline options."
**Model answer:** "Present options with trade-offs, quantify risk, and recommend a path aligned to business goals."
**Follow-ups:** "How do you handle pushback?"