# Architecture Case Studies

## Case Study 1: Multi-Tenant Billing Platform (Startup Scale)

### Interview-Style Problem Statement
- Build a billing platform for SaaS tenants with invoices, payments, and usage tracking.

### Functional and Non-Functional Requirements
- Generate monthly invoices, track payment status, export CSV
- Support 1k tenants, 100k invoices per month
- p95 latency under 300ms for invoice views

### Constraints and Assumptions
- Single region, shared database initially
- Stripe as payment processor

### High-Level Architecture
- Laravel API + web app
- Background workers for invoice generation and payment reconciliation
- Redis for caching invoice summaries

### Laravel-Specific Design Decisions
- Use scheduled commands for billing cycles
- Use queues for invoice generation and webhook handling
- Policies for tenant access control

### Data Model and Storage Choices
- Tenants, invoices, invoice_items, payments
- Composite indexes on tenant_id and period

### Caching and Queue Strategy
- Cache invoice summaries per tenant with TTL
- Queue webhook handling and reconciliation jobs

### Failure Modes and Mitigations
- Payment webhooks delayed -> retry with backoff
- Invoice job failures -> dead letter queue and alerts

### Scaling Strategy (Traffic, Data, Teams)
- Add read replica for invoice views
- Split billing workers from webhook workers

### Observability and Metrics
- Invoice generation time, webhook failure rate
- Stripe webhook latency and retries

### Trade-offs and Alternative Designs
- Single DB vs schema-per-tenant
- Real-time invoice updates vs nightly batch

### How to Explain This Case Clearly in Interviews
- Emphasize tenant isolation, billing correctness, and retry safety

---

## Case Study 2: Order Tracking and Status Timeline (Growth Scale)

### Interview-Style Problem Statement
- Provide real-time order status updates and tracking for users.

### Functional and Non-Functional Requirements
- Show timeline updates within 5 seconds
- Handle 5M orders and bursty traffic

### Constraints and Assumptions
- External shipping providers with webhooks
- Mobile and web clients

### High-Level Architecture
- Webhooks -> queue -> status service -> DB
- Read-optimized timeline API with caching

### Laravel-Specific Design Decisions
- Use signed routes for webhook endpoints
- Use events and listeners for status changes

### Data Model and Storage Choices
- Orders, order_status_events
- Partition events by month if supported

### Caching and Queue Strategy
- Cache latest status per order
- Use queue retries with idempotency keys

### Failure Modes and Mitigations
- Duplicate webhook events -> idempotent upserts
- Provider outage -> store events and backfill

### Scaling Strategy (Traffic, Data, Teams)
- Isolate webhook ingestion workers
- Read replicas for timeline views

### Observability and Metrics
- Event ingestion lag, queue depth
- Timeline cache hit rate

### Trade-offs and Alternative Designs
- Polling vs webhooks for status updates
- Event sourcing vs simple status table

### How to Explain This Case Clearly in Interviews
- Highlight idempotency, ingestion lag, and read optimization

---

## Case Study 3: Notification System (Mid-Scale)

### Interview-Style Problem Statement
- Send email, SMS, and in-app notifications with templates and preferences.

### Functional and Non-Functional Requirements
- 99.9 percent delivery success within 1 minute
- User preferences and quiet hours

### Constraints and Assumptions
- Multiple providers with different APIs
- Auditable delivery logs

### High-Level Architecture
- Notification API -> queue -> provider adapters
- Preference service and template store

### Laravel-Specific Design Decisions
- Use Notification channels with custom drivers
- Use queueable notifications and rate limits

### Data Model and Storage Choices
- Notifications, deliveries, preferences
- Store provider responses for audits

### Caching and Queue Strategy
- Cache user preferences by user_id
- Separate queues per channel

### Failure Modes and Mitigations
- Provider outages -> failover routing
- Template errors -> validation and preview tools

### Scaling Strategy (Traffic, Data, Teams)
- Horizontal scale for workers by channel
- Split notification service ownership

### Observability and Metrics
- Delivery success rate by channel
- Provider latency and error rate

### Trade-offs and Alternative Designs
- Single queue vs per-channel queues
- Centralized templates vs app-owned templates

### How to Explain This Case Clearly in Interviews
- Focus on preferences, channel isolation, and failure handling

---

## Case Study 4: Analytics Dashboard (Enterprise Scale)

### Interview-Style Problem Statement
- Provide near-real-time analytics dashboards for enterprise accounts.

### Functional and Non-Functional Requirements
- Data freshness within 10 minutes
- Support 50k dashboards and 1B events per month

### Constraints and Assumptions
- Events are immutable and high volume
- Data must be exportable

### High-Level Architecture
- Event ingestion -> stream/batch processing -> aggregates
- Laravel serves dashboards from aggregates

### Laravel-Specific Design Decisions
- Use jobs to trigger aggregate refresh
- Use API resources to standardize response

### Data Model and Storage Choices
- Raw events in object storage
- Aggregates in relational tables

### Caching and Queue Strategy
- Cache dashboard tiles per tenant
- Queue refresh jobs with priority

### Failure Modes and Mitigations
- Aggregate job lag -> partial data with watermark
- Cache stampede -> request coalescing

### Scaling Strategy (Traffic, Data, Teams)
- Dedicated analytics DB
- Separate teams for ingestion and dashboards

### Observability and Metrics
- Freshness lag, job throughput
- Cache hit rate per tile

### Trade-offs and Alternative Designs
- Pre-aggregation vs on-demand queries
- Relational vs columnar storage

### How to Explain This Case Clearly in Interviews
- Emphasize freshness SLA and aggregate correctness

---

## Case Study 5: Media Processing Pipeline (Scale-Up)

### Interview-Style Problem Statement
- Process user-uploaded videos into multiple formats with thumbnails.

### Functional and Non-Functional Requirements
- Processing within 5 minutes for 90 percent of uploads
- Support 500k uploads per month

### Constraints and Assumptions
- Large files and expensive compute
- Storage on object store

### High-Level Architecture
- Upload -> enqueue -> processing workers -> store outputs
- Status API for progress

### Laravel-Specific Design Decisions
- Use signed upload URLs
- Use queued jobs for transcode steps

### Data Model and Storage Choices
- Media, media_jobs, renditions
- Store metadata for each rendition

### Caching and Queue Strategy
- Cache status responses
- Split queues by media size

### Failure Modes and Mitigations
- Worker crash -> retry with idempotency
- Partial output -> cleanup and retry

### Scaling Strategy (Traffic, Data, Teams)
- Autoscale worker pools
- Separate pipeline stages by queue

### Observability and Metrics
- Processing time, failure rate, queue depth
- Storage usage and egress

### Trade-offs and Alternative Designs
- Serverless processing vs worker fleet
- Single-step job vs staged pipeline

### How to Explain This Case Clearly in Interviews
- Focus on async pipeline and status tracking

---

## Case Study 6: Admin and Compliance Audit System (Enterprise)

### Interview-Style Problem Statement
- Build an internal admin system with strict audit trails and approvals.

### Functional and Non-Functional Requirements
- All changes must be auditable and reversible
- Role-based access with approvals

### Constraints and Assumptions
- Multiple business units
- Compliance reporting required

### High-Level Architecture
- Admin UI -> API -> audit log -> approval workflow
- Background jobs for compliance exports

### Laravel-Specific Design Decisions
- Use policies and gates for role checks
- Use events for audit log writes

### Data Model and Storage Choices
- Admin_actions, approvals, audit_entries
- Immutable audit tables

### Caching and Queue Strategy
- Cache role permissions by user
- Queue exports and notifications

### Failure Modes and Mitigations
- Missing audit entry -> enforce write in middleware
- Approval backlog -> SLA alerts

### Scaling Strategy (Traffic, Data, Teams)
- Read replicas for audit queries
- Ownership by platform team

### Observability and Metrics
- Approval cycle time, audit write success
- Admin error rate

### Trade-offs and Alternative Designs
- Hard deletes vs soft deletes with audit
- Central admin vs app-local admin

### How to Explain This Case Clearly in Interviews
- Stress compliance guarantees and irreversible logs

## Code Snippet

```php
// Outbox pattern for reliable event publishing
DB::transaction(function () use ($event) {
    EventOutbox::create(['type' => $event->type, 'payload' => $event->payload]);
    $event->model->save();
});
```

## Quick Revision Checklist
- State requirements and constraints clearly
- Outline architecture and data model
- Identify cache, queue, and failure paths
- Explain scaling and observability choices
- Present trade-offs and alternatives
