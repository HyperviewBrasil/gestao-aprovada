# Pipeline

## Objetivo

Definir o pipeline comercial da plataforma Gestão Aprovada OS como a estrutura que organiza o progresso de leads e oportunidades ao longo do ciclo de vendas.

## Papel no sistema

O pipeline é a visão operacional do funil comercial. Ele permite acompanhar o estágio de cada oportunidade, prever receita, identificar gargalos e orientar ações do time comercial.

## Responsabilidades

- representar etapas do ciclo comercial;
- mostrar progresso de cada oportunidade;
- permitir movimentação entre etapas;
- apoiar previsão de fechamento;
- refletir tarefas e atividades associadas;
- alimentar relatórios e dashboards.

## Entidades principais

- pipeline;
- etapa;
- oportunidade;
- movimento;
- previsão;
- motivo de perda;
- peso de etapa;
- SLA comercial.

## Regras de design

- O pipeline deve ser configurável por tenant.
- Cada etapa precisa ter significado claro e métrica útil.
- A movimentação entre etapas deve ser rastreável.
- O pipeline precisa suportar múltiplos times ou processos comerciais quando necessário.
- Mudanças de etapa devem gerar eventos de negócio.

## Fluxo esperado

1. Um lead é qualificado.
2. O lead vira oportunidade.
3. A oportunidade entra em uma etapa do pipeline.
4. O time registra contatos, reuniões e próximos passos.
5. O pipeline é atualizado conforme a negociação avança.
6. O sistema gera previsões e indicadores.
7. O Renderer exibe kanban, funil e métricas atualizadas.

## Integração com outros módulos

- **Identity**: valida o usuário que movimenta a oportunidade.
- **Authorization**: controla o acesso às etapas e oportunidades.
- **Tenant**: isola cada pipeline por empresa.
- **Event Bus**: publica eventos como DealMoved, DealWon e DealLost.
- **Communication Hub**: envia follow-ups, alertas e mensagens comerciais.
- **AI Platform**: sugere próxima etapa e probabilidade de fechamento.
- **Renderer**: apresenta kanban, métricas, listas e funil visual.

## Critério de adoção

O pipeline é um dos centros da operação comercial e deve ser modelado com clareza antes de automações mais avançadas, pois ele organiza a previsibilidade e o acompanhamento do negócio.
