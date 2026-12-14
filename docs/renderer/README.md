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
