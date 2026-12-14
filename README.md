# Gestão Aprovada

Plataforma operacional empresarial baseada em linguagem natural.

Este repositório será a fonte única de verdade para arquitetura, contratos, decisões técnicas, prompts e especificações do produto.

## Objetivo

Construir um sistema multi-tenant com:

- CRM
- atendimento omnichannel
- WhatsApp e Instagram em tempo real
- IA como copiloto principal
- dashboards ricos em tempo real
- renderização declarativa de componentes
- comunicação desacoplada
- autenticação e autorização seguras

## Estrutura inicial

- `docs/architecture/` — visão e princípios do sistema
- `docs/identity/` — autenticação, sessões e recuperação de senha
- `docs/authorization/` — roles, policies e permissões
- `docs/tenant/` — multi-tenant e isolamento de clientes
- `docs/event-bus/` — eventos, filas e idempotência
- `docs/communication-hub/` — notificações e canais externos
- `docs/ai/` — copiloto, memória, RAG e ferramentas
- `docs/crm/` — entidades e fluxos do CRM
- `docs/renderer/` — chat, dashboards e componentes ricos
- `docs/roadmap/` — fases e entregas planejadas

## Próximo passo

Preencher cada domínio com especificações técnicas, contratos de dados, eventos e regras de negócio antes de iniciar a implementação.
