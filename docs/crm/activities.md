# CRM Activities

## Objetivo

Definir o módulo de atividades do CRM como o registro operacional de tudo que aconteceu ou precisa acontecer no relacionamento com contatos, empresas e oportunidades.

## Papel no sistema

Atividades são a trilha operacional do CRM. Elas conectam a movimentação comercial com o histórico de relacionamento e dão visibilidade para venda, pós-venda e retenção.

## Responsabilidades

- registrar interações com clientes e leads;
- documentar ligações, mensagens, reuniões e follow-ups;
- associar a atividade ao contato, empresa e oportunidade corretos;
- manter rastreabilidade temporal do relacionamento;
- alimentar relatórios e dashboards;
- acionar eventos e automações quando necessário.

## Entidades principais

- tipo de atividade;
- responsável;
- data e horário;
- contexto comercial;
- relação com contato, empresa ou lead;
- resultado da atividade;
- próximo passo sugerido;
- anexos e observações.

## Regras de design

- Toda atividade precisa estar ligada a um tenant.
- Toda atividade relevante deve ser auditável.
- Atividades podem nascer manualmente ou por evento externo.
- O histórico deve ser legível e consultável sem depender de contexto oculto.
- Atividades podem alimentar IA e automações, mas não devem depender exclusivamente delas.

## Fluxo esperado

1. Um evento comercial ocorre ou é registrado manualmente.
2. O sistema cria a atividade correspondente.
3. A atividade é vinculada ao contexto comercial.
4. O Event Bus publica o fato relevante quando necessário.
5. A AI Platform pode sugerir próximo passo, resumo ou classificação.
6. O Renderer exibe a linha do tempo, lista ou painel atualizado.

## Integração com outros módulos

- **Identity**: identifica quem registrou ou executou a atividade.
- **Authorization**: define quem pode ver, editar ou apagar.
- **Tenant**: isola os registros por empresa.
- **Event Bus**: publica ActivityLogged e eventos correlatos.
- **Communication Hub**: pode gerar atividades a partir de mensagens enviadas ou recebidas.
- **AI Platform**: resume interações e sugere follow-up.
- **Renderer**: mostra timeline, cards, filtros e painéis.

## Critério de adoção

O módulo de atividades é essencial para transformar CRM em operação real e precisa ser tratado como parte central do domínio, não como detalhe auxiliar.
