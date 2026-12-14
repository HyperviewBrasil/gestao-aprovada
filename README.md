# Gestão Aprovada

Plataforma operacional empresarial baseada em linguagem natural.

Este repositório é a fonte única de verdade para arquitetura, contratos, decisões técnicas, prompts e especificações do produto.

## Visão do produto

A plataforma será um Business Operating System multi-tenant com interface principal em chat, capaz de unificar CRM, atendimento omnichannel, automações, inteligência artificial, dashboards e comunicação em tempo real.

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

## Núcleos fundacionais

- `docs/architecture/` — visão, princípios e decisões estruturais
- `docs/engineering/` — padrões de código, erros, observabilidade e qualidade
- `docs/cloudflare/` — infraestrutura e serviços da plataforma Cloudflare
- `docs/identity/` — autenticação, sessões, recuperação de senha e MFA
- `docs/authorization/` — roles, policies, permissões e escopos
- `docs/tenant/` — multi-tenant, organizações, domínios e branding
- `docs/event-bus/` — eventos, filas, retry, idempotência e outbox
- `docs/communication-hub/` — notificações e canais externos
- `docs/ai/` — copiloto, memória, RAG, modelos e ferramentas
- `docs/crm/` — entidades e fluxos do CRM
- `docs/renderer/` — chat, dashboards e componentes ricos
- `docs/roadmap/` — fases e entregas planejadas

## Estratégia de implementação

1. Fechar a fundação técnica.
2. Especificar os serviços centrais.
3. Documentar os fluxos de negócio.
4. Implementar o backend e o renderer.
5. Evoluir para omnichannel e IA em tempo real.

## Próximo passo

Preencher cada domínio com especificações técnicas, contratos de dados, eventos e regras de negócio antes de iniciar a implementação.
