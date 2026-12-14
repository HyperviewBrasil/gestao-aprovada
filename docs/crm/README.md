# CRM

## Objetivo

Definir o CRM como o núcleo comercial da plataforma Gestão Aprovada OS, responsável por organizar contatos, empresas, leads, oportunidades, atividades e o histórico de relacionamento com cada cliente.

## Papel no sistema

O CRM não é um produto isolado. Ele faz parte do Business Operating System e recebe contexto de:

- Identity, para saber quem está operando;
- Authorization, para limitar o que cada usuário pode ver e fazer;
- Tenant, para garantir isolamento entre empresas;
- Event Bus, para reagir a eventos do negócio;
- Communication Hub, para conversar com clientes;
- AI Platform, para resumir, sugerir e automatizar;
- Renderer, para exibir pipeline, listas, cards e relatórios.

## Entidades principais

- contatos;
- empresas;
- leads;
- oportunidades;
- atividades;
- tarefas;
- notas;
- arquivos;
- reuniões;
- pipelines;
- tags;
- históricos de conversa.

## Responsabilidades

- registrar e atualizar contatos;
- organizar empresas e relacionamentos;
- acompanhar oportunidades e previsões;
- centralizar histórico comercial;
- refletir conversas omnichannel no contexto do cliente;
- apoiar vendas, pós-venda e retenção;
- alimentar dashboards e análises.

## Regras de design

- O CRM deve ser orientado a eventos.
- Todo dado comercial importante deve ter rastreabilidade.
- O histórico precisa ser legível e consultável.
- O CRM deve aceitar automação assistida por IA sem perder controle humano.
- Todo registro precisa estar associado ao tenant correto.

## Fluxo esperado

1. Um lead entra pelo WhatsApp, Instagram, formulário ou ação interna.
2. O sistema cria ou atualiza o registro comercial.
3. O pipeline reflete o estado da oportunidade.
4. O histórico da conversa é associado ao contato ou empresa.
5. O Event Bus publica os fatos relevantes.
6. A AI Platform pode sugerir próximas ações.
7. O Renderer mostra cards, funis, listas e dashboards atualizados.

## Integração com outros módulos

- **Identity**: valida usuário e sessão.
- **Authorization**: limita visibilidade e ações.
- **Tenant**: garante isolamento por empresa.
- **Event Bus**: propaga LeadCreated, DealWon, ActivityLogged e eventos similares.
- **Communication Hub**: envia mensagens, respostas e follow-ups.
- **AI Platform**: resume contexto, sugere resposta e classifica intenção.
- **Renderer**: apresenta pipeline, tabela, calendário, gráficos e kanban.

## Critério de adoção

O CRM é um dos módulos centrais do MVP e deve ser detalhado antes de automatizações avançadas, porque ele concentra o relacionamento comercial que alimenta os demais domínios da plataforma.
