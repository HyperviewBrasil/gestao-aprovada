# Cloudflare Platform

Esta pasta documenta a plataforma Cloudflare como base de infraestrutura do Gestão Aprovada OS.

## Objetivo

Definir como usar os serviços da Cloudflare para backend, dados, eventos, armazenamento, autenticação periférica e execução distribuída.

## Tópicos

- `workers.md`
- `durable-objects.md`
- `queues.md`
- `d1.md`
- `r2.md`
- `kv.md`
- `hyperdrive.md`
- `ai-gateway.md`
- `workflows.md`
- `deployment.md`

## Diretriz

O MVP deve priorizar simplicidade operacional, baixo custo e arquitetura orientada a eventos.

## Padrões de uso

- Workers para API, autenticação leve, orquestração e endpoints públicos.
- Durable Objects para estado consistente por conversa, sessão ou sala em tempo real.
- Queues para processamento assíncrono e desacoplado.
- D1 para metadados operacionais e dados transacionais do MVP.
- R2 para anexos, gravações, imagens e arquivos grandes.
- KV para cache distribuído e leituras rápidas sem consistência forte.
- Hyperdrive quando for necessário acessar PostgreSQL externo com eficiência.
- AI Gateway para observabilidade, roteamento e controle de custo de modelos.
- Workflows para automações duráveis e fluxos de negócio de longa execução.

## Decisão prática para o MVP

Começar com o menor conjunto funcional possível:

1. Workers
2. D1
3. Durable Objects
4. Queues
5. R2

Os demais serviços entram por necessidade real, não por antecipação teórica.

## Critério de evolução

Cada novo serviço só deve ser adotado quando houver pelo menos um caso de uso real, um contrato documentado e um impacto claro em custo, latência ou confiabilidade.
