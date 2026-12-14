# Domains

## Platform Domains

The platform is organized around capabilities rather than isolated screens.

### Identity
Responsible for authentication, sessions, password recovery, verification, and MFA.

### Authorization
Responsible for roles, permissions, policies, scopes, and resource-level access control.

### Tenant
Responsible for company isolation, branding, custom domains, plans, and workspace boundaries.

### Event Bus
Responsible for domain events, integration events, retries, ordering, and idempotency.

### Communication Hub
Responsible for all outgoing and incoming communication channels.

### CRM
Responsible for contacts, companies, leads, deals, tasks, notes, activities, and pipeline management.

### Conversations
Responsible for omnichannel message threads, assignment, routing, and live context.

### Renderer
Responsible for turning AI output and domain state into rich UI components.

### AI Platform
Responsible for model routing, memory, RAG, tool calling, and agent orchestration.

### Workflow Engine
Responsible for automations, approvals, triggers, timers, and retries.

### Analytics
Responsible for KPIs, dashboards, forecasting, and reporting.

## Domain Boundaries

- Each domain owns its own model and rules.
- Domains communicate through events or explicit service contracts.
- Shared utilities must stay small and generic.
- No domain may directly depend on another domain's internals.

## First implementation sequence

1. Identity
2. Authorization
3. Tenant
4. Event Bus
5. Communication Hub
6. CRM
7. Conversations
8. Renderer
9. AI Platform
10. Workflow Engine
11. Analytics
