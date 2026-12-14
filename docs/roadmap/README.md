# Roadmap

## Objetivo

Este roadmap organiza a evolução do Gestão Aprovada OS em fases claras, priorizando fundação técnica, núcleo de produto, omnichannel, IA e expansão para uma plataforma operacional completa.

## Princípios de evolução

- cada fase deve gerar valor isolado e verificável;
- nenhuma fase deve depender de supostos futuros não documentados;
- a fundação técnica vem antes de escala e automação avançada;
- documentação, contratos e testes acompanham a implementação;
- mudanças de contrato devem ser versionadas antes de produção.

## Fase 0 — Fundação

A fase 0 consolida a base que permite ao produto existir com segurança e previsibilidade.

Entregas principais:

- visão do produto;
- arquitetura base;
- padrões de engenharia;
- infraestrutura Cloudflare;
- identidade;
- autorização;
- tenant;
- event bus;
- communication hub.

## Fase 1 — Núcleo do produto

A fase 1 concentra as capacidades centrais que fazem o GA OS funcionar como sistema operacional de negócios.

Entregas principais:

- CRM;
- contatos;
- empresas;
- leads;
- pipeline;
- oportunidades;
- tarefas;
- calendário;
- atividades;
- histórico de relacionamento.

## Fase 2 — Omnichannel

A fase 2 integra os canais de comunicação em tempo real, sem quebrar o modelo de conversa central.

Entregas principais:

- WhatsApp;
- Instagram;
- e-mail;
- push;
- SMS;
- webhooks;
- roteamento de atendimento;
- filas;
- supervisão operacional.

## Fase 3 — IA e Renderer

A fase 3 transforma a plataforma em uma experiência conversacional e declarativa.

Entregas principais:

- copiloto;
- memória;
- contexto;
- RAG;
- tool calling;
- model router;
- dashboards declarativos;
- tabelas, cards, gráficos e kanban;
- respostas estruturadas para o Renderer.

## Fase 4 — Automação e operações avançadas

A fase 4 amplia a orquestração do sistema e reduz operação manual.

Entregas principais:

- workflow engine;
- automações multi-etapa;
- aprovações;
- notificações encadeadas;
- sincronizações;
- pós-venda;
- retenção;
- rotinas administrativas.

## Fase 5 — Expansão da plataforma

A fase 5 leva o produto a um ecossistema completo de operações e integrações.

Entregas principais:

- financeiro;
- analytics;
- relatórios avançados;
- marketplace;
- SDK;
- plugins;
- APIs públicas;
- extensões;
- integração MCP.

## Critério de prioridade

Sempre priorizar o que reduz incerteza estrutural e destrava o restante da plataforma:

1. identidade e autorização;
2. isolamento multi-tenant;
3. eventos e comunicação;
4. CRM e conversa;
5. IA e renderização;
6. automação e expansão.

## Regra de implantação por fase

Nenhuma fase entra em produção antes de:

- documentação mínima publicada;
- contratos definidos;
- testes essenciais criados;
- critérios de rollback descritos.

## Estado atual

O repositório já contém a base de visão, Cloudflare, identidade, autorização, tenant, event bus, communication hub, CRM, IA, Renderer e roadmap inicial. O próximo trabalho é detalhar os subdomínios de CRM, AI, contracts, prompts, diagrams e decisions.
