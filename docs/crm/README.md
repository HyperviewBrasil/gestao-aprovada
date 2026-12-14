# CRM

## Objetivo

Definir o CRM como o núcleo comercial da plataforma Gestão Aprovada OS, responsável por organizar contatos, empresas, leads, oportunidades, atividades, agenda, histórico de relacionamento e a visibilidade operacional do funil de vendas.

## Papel no sistema

O CRM não é um produto isolado. Ele faz parte do Business Operating System e recebe contexto de:

- Identity, para saber quem está operando;
- Authorization, para limitar o que cada usuário pode ver e fazer;
- Tenant, para garantir isolamento entre empresas;
- Event Bus, para reagir a eventos do negócio;
- Communication Hub, para conversar com clientes;
- AI Platform, para resumir, sugerir e automatizar;
- Renderer, para exibir pipeline, listas, cards, relatórios e dashboards;
- Workflow, para automatizar tarefas e follow-ups;
- Analytics, para medir conversão, produtividade e receita.

## Escopo do CRM

O CRM cobre o ciclo comercial completo, do primeiro contato até retenção e reativação.

### Entidades principais

- contatos;
- empresas;
- leads;
- oportunidades;
- atividades;
- tarefas;
- notas;
- arquivos;
- reuniões;
- compromissos;
- pipelines;
- estágios;
- tags;
- históricos de conversa;
- produtos e serviços;
- propostas;
- pedidos vinculados;
- metas comerciais;
- indicadores do funil.

### Responsabilidades

- registrar e atualizar contatos;
- organizar empresas e relacionamentos;
- acompanhar oportunidades e previsões;
- centralizar histórico comercial;
- refletir conversas omnichannel no contexto do cliente;
- apoiar vendas, pós-venda e retenção;
- alimentar dashboards e análises;
- manter o funil sempre consistente com os eventos do sistema;
- fornecer base para automação e sugestões da AI Platform.

## Não escopo

O CRM não deve assumir responsabilidades de:

- identidade e login;
- autorização;
- isolamento de tenant;
- infraestrutura de mensageria;
- armazenamento de arquivos grandes;
- renderização da interface;
- regras de modelos de IA;
- automações de longa execução;
- relatórios analíticos pesados fora do contexto operacional.

Essas capacidades pertencem a outros módulos da plataforma.

## Regras de design

- O CRM deve ser orientado a eventos.
- Todo dado comercial importante deve ter rastreabilidade.
- O histórico precisa ser legível e consultável.
- O CRM deve aceitar automação assistida por IA sem perder controle humano.
- Todo registro precisa estar associado ao tenant correto.
- Mudanças em um contato ou oportunidade devem gerar eventos claros.
- O estado do funil deve ser sempre explicável a partir de fatos registrados.

## Fluxo esperado

1. Um lead entra pelo WhatsApp, Instagram, formulário, importação ou ação interna.
2. O sistema cria ou atualiza o registro comercial.
3. O pipeline reflete o estado da oportunidade.
4. O histórico da conversa é associado ao contato ou empresa.
5. O Event Bus publica os fatos relevantes.
6. A AI Platform pode sugerir próximas ações.
7. O Renderer mostra cards, funis, listas, calendários e dashboards atualizados.
8. O Workflow pode disparar follow-up, lembrete, aprovação ou próxima etapa.
9. O Analytics consolida métricas comerciais.

## Estados típicos de uma oportunidade

- novo;
- contato iniciado;
- qualificado;
- proposta enviada;
- negociação;
- ganho;
- perdido;
- reativação;
- pós-venda.

Cada tenant pode adaptar nomenclaturas e etapas, desde que o contrato interno permaneça consistente.

## Integridade do dado comercial

- Um contato pode estar ligado a múltiplas empresas, quando fizer sentido.
- Uma empresa pode concentrar múltiplos contatos, oportunidades e interações.
- Um lead convertido deve preservar seu histórico.
- Uma oportunidade deve manter trilha de mudanças de estágio.
- Tarefas, notas e reuniões devem ficar ligadas ao contexto comercial correto.

## Integração com outros módulos

- **Identity**: valida usuário e sessão.
- **Authorization**: limita visibilidade e ações.
- **Tenant**: garante isolamento por empresa.
- **Event Bus**: propaga LeadCreated, DealWon, ActivityLogged e eventos similares.
- **Communication Hub**: envia mensagens, respostas e follow-ups.
- **AI Platform**: resume contexto, sugere resposta e classifica intenção.
- **Renderer**: apresenta pipeline, tabela, calendário, gráficos e kanban.
- **Workflow**: executa lembretes, cadências e aprovações.
- **Analytics**: consolida funil, conversão, tempo de resposta e receita.

## Observabilidade e auditoria

O CRM deve registrar, para ações relevantes:

- tenant;
- usuário;
- entidade afetada;
- operação executada;
- origem da mudança;
- timestamp;
- correlação com evento, workflow ou mensagem;
- resultado da operação.

## Critério de adoção

O CRM é um dos módulos centrais do MVP e deve ser detalhado antes de automatizações avançadas, porque ele concentra o relacionamento comercial que alimenta os demais domínios da plataforma.
