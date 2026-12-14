# Renderer

## Objetivo

Definir o Renderer como a camada de apresentação declarativa do Gestão Aprovada OS, responsável por transformar estruturas estruturadas em interface visual rica, consistente e em tempo real.

## Papel no sistema

O Renderer é a ponte entre a intenção da IA, os dados do sistema e a experiência visual do usuário.

Ele deve:

- exibir conversas com rich text;
- renderizar tabelas, gráficos, cards, calendários e dashboards;
- suportar atualizações em tempo real;
- manter consistência visual entre web, PWA e mobile;
- permitir composição por componentes reutilizáveis.

## Princípio fundamental

A IA nunca deve produzir HTML livre como saída de interface.

Ela deve devolver uma estrutura declarativa, validada e previsível, consumida pelo Renderer.

## Responsabilidades

- interpretar a estrutura declarativa produzida pela IA ou pela aplicação;
- renderizar componentes visuais de acordo com contratos estáveis;
- adaptar a apresentação ao contexto do dispositivo;
- suportar estados de carregamento, erro, vazio e atualização;
- respeitar permissões e escopos do usuário;
- sincronizar alterações relevantes em tempo real.

## Não escopo

O Renderer não é responsável por:

- tomar decisões de negócio;
- acessar banco diretamente;
- produzir lógica de domínio;
- decidir permissões;
- gerar conteúdo não autorizado;
- fazer inferências fora do contrato recebido.

## Componentes principais

- chat rich text;
- table;
- chart;
- card;
- dashboard;
- kanban;
- calendar;
- timeline;
- form;
- modal;
- drawer;
- notification panel;
- activity feed;
- summary block.

## Fluxo de trabalho

1. A IA ou a aplicação gera uma estrutura declarativa.
2. O Renderer valida essa estrutura.
3. O componente apropriado é selecionado.
4. A interface é montada com base em tema, contexto e permissões.
5. O estado pode ser atualizado em tempo real conforme novos eventos chegam.

## Regras de design

- Componentes devem ser pequenos, previsíveis e reutilizáveis.
- Estruturas inválidas devem falhar de forma clara.
- O Renderer deve ser extensível sem quebrar contratos antigos.
- A mesma intenção deve renderizar da mesma forma em todos os clientes suportados.
- A interface deve ser consistente com o modelo de permissões e tenant.

## Integração com a plataforma

- **AI Platform**: fornece a estrutura declarativa a ser renderizada.
- **CRM**: entrega dados visuais como leads, pipeline e atividades.
- **Communication Hub**: abastece conversas, notificações e estados de atendimento.
- **Event Bus**: atualiza widgets e painéis conforme eventos chegam.
- **Tenant**: define branding, tema e escopo visual.
- **Identity / Authorization**: controlam o que pode ou não ser mostrado.

## Estados de renderização

Todo componente importante deve prever, no mínimo:

- loading;
- empty;
- success;
- partial;
- error;
- unauthorized.

## Observabilidade

Cada renderização relevante deve permitir rastrear:

- tenant;
- usuário;
- componente exibido;
- origem da estrutura;
- tempo de montagem;
- falhas de validação;
- fallback utilizado.

## Critério de adoção

O Renderer é central para o GA OS porque a principal interface do sistema é conversacional e orientada a dados visuais. Ele deve existir desde o início, mesmo que o conjunto inicial de componentes seja enxuto.

## Layouts e blocos visuais

O Renderer deve ser capaz de compor telas a partir de blocos reutilizáveis:

- cabeçalho com ações;
- painel lateral;
- área principal;
- blocos de resumo;
- listas e coleções;
- grades analíticas;
- painéis de atividade;
- painéis de IA assistida;
- regiões de detalhe contextual.

## Widgets padrão

### Chat rich text

Usado para conversas, respostas da IA e mensagens operacionais. Deve suportar texto formatado, links, listas, menções, trechos estruturados e anexos visuais permitidos.

### Table

Usada para listas, registros e operações tabulares. Deve suportar ordenação, filtros, paginação, seleção e ações por linha.

### Chart

Usado para métricas, tendências e comparativos. Deve aceitar séries, eixos, agregações e legendas simples.

### Card

Usado para resumos rápidos, indicadores e itens selecionáveis.

### Dashboard

Usado para composições ricas com múltiplos blocos visuais, filtros e métricas.

### Kanban

Usado para pipeline, etapas e estados arrastáveis quando o contrato permitir.

### Calendar

Usado para agenda, eventos e compromissos com estados e interações contextualizadas.

### Timeline

Usado para histórico, auditoria visual e sequência de eventos.

### Form

Usado para entrada assistida de dados com validação declarativa.

### Modal e drawer

Usados para detalhes, confirmação e ações contextuais sem sair da tela principal.

### Notification panel

Usado para alertas, eventos e feedback operacional em tempo real.

### Activity feed

Usado para acompanhar eventos recentes, mudanças de estado e interações relevantes.

### Summary block

Usado para resumos gerados pela IA, contexto operacional e visão executiva.

## Estados e variações

Cada widget deve considerar, quando aplicável:

- estado vazio;
- estado carregando;
- estado com erro;
- estado parcial;
- estado sem permissão;
- estado com fallback.

## Contratos do Renderer

Todo widget deve ter contrato explícito para:

- nome;
- versão;
- propriedades obrigatórias;
- propriedades opcionais;
- dados mínimos necessários;
- ações permitidas;
- eventos emitidos;
- comportamento em fallback.

## Regras de extensibilidade

- Novos widgets devem nascer documentados.
- Mudanças em widgets existentes devem preservar compatibilidade sempre que possível.
- O contrato visual deve ser estável para não quebrar automações e respostas da IA.
- A composição visual deve continuar consistente entre web, PWA e mobile.

## Experiência por dispositivo

### Web

Deve priorizar riqueza visual, produtividade e múltiplos painéis.

### PWA

Deve priorizar rapidez, responsividade e uso prático em campo.

### Mobile

Deve priorizar densidade de informação, leitura rápida e ações essenciais.

## Integração com o restante da plataforma

O Renderer deve consumir dados e intenções vindas de:

- AI Platform;
- CRM;
- Event Bus;
- Communication Hub;
- Tenant branding;
- Identity e Authorization;
- automações e workflows.

## Operação e qualidade

O Renderer deve ter:

- validação de payload;
- rastreabilidade por tenant e usuário;
- fallback de componente;
- testes visuais e de contrato;
- observabilidade de falhas e latência.

## Evolução

O Renderer deve começar simples, mas com arquitetura preparada para widgets adicionais, layouts mais ricos, componentes especializados e integração estreita com a AI Platform.
