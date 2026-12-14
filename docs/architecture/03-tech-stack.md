# Tech Stack

## Frontend

- Nuxt 4
- Vue 3
- TypeScript
- Tailwind CSS
- Nuxt UI

## Mobile

- PWA como interface principal
- Capacitor para empacotar Android quando necessário

## Backend

- Cloudflare Workers
- Durable Objects
- Queues
- Workflows
- D1
- R2
- KV
- AI Gateway
- Hyperdrive

## Identity

- Better Auth como base de autenticação
- OAuth social e corporativo
- Passkeys no roadmap inicial

## Data and Search

- D1 para dados transacionais
- R2 para arquivos, anexos e mídia
- Vector-based retrieval no roadmap para RAG

## Communication

- Notification Service desacoplado
- Communication Hub como camada única de envio
- Providers substituíveis por canal

## AI

- Model routing por tarefa
- Tool calling para operações no sistema
- Memory e RAG por domínio

## Observability

- Logs estruturados
- Métricas de integração
- Auditoria de eventos e segurança

## Principles for choosing the stack

1. Prioritize low operational overhead.
2. Keep the MVP deployable without Kubernetes.
3. Favor strong multi-tenant isolation.
4. Keep the UI reactive and declarative.
5. Make the architecture event-driven from day one.
