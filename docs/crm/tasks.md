# Tasks

## Objetivo

Definir o subdomínio de tarefas do CRM como a camada operacional que organiza ações individuais, próximos passos e compromissos vinculados a contatos, empresas, leads e oportunidades.

## Papel no sistema

As tarefas conectam o contexto comercial ao trabalho diário da equipe. Elas ajudam a transformar intenção em execução e evitam que oportunidades fiquem sem acompanhamento.

## Entidades principais

- tarefa;
- responsável;
- prazo;
- prioridade;
- status;
- vínculo com contato, empresa, lead ou oportunidade;
- lembretes;
- comentários;
- histórico de conclusão.

## Responsabilidades

- registrar próximos passos;
- atribuir responsabilidades;
- garantir acompanhamento de follow-up;
- apoiar disciplina comercial;
- refletir progresso de ações em tempo real.

## Regras de design

- Toda tarefa deve ter dono claro.
- Tarefas sem prazo ou contexto devem ser evitadas.
- A tarefa deve ser rastreável no histórico comercial.
- O estado deve ser simples e observável.
- Tarefas podem ser sugeridas pela AI Platform, mas a atribuição final deve ser controlada pelo usuário ou política de automação.

## Fluxo esperado

1. Um lead ou oportunidade gera uma ação necessária.
2. O sistema cria uma tarefa manualmente ou por automação.
3. O responsável é notificado via Communication Hub.
4. O progresso da tarefa é atualizado no CRM e no Renderer.
5. O Event Bus publica fatos relevantes para métricas e automações.

## Integração com outros módulos

- **Identity**: identifica o autor e o executor.
- **Authorization**: controla criação, edição, visualização e conclusão.
- **Tenant**: isola tarefas por empresa.
- **Event Bus**: propaga TaskCreated, TaskCompleted e eventos similares.
- **Communication Hub**: envia lembretes e notificações.
- **AI Platform**: sugere tarefas a partir de contexto e conversas.
- **Renderer**: exibe listas, quadros, alertas e blocos de produtividade.

## Critério de adoção

O subdomínio de tarefas é essencial para um CRM operacional, porque evita perda de follow-up e ajuda a transformar conversas e oportunidades em ações concretas.
