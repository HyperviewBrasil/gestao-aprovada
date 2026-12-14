# Calendar

## Objetivo

Definir o calendário comercial e operacional da plataforma Gestão Aprovada OS, responsável por organizar compromissos, reuniões, lembretes, follow-ups e disponibilidade de agenda dentro do contexto do CRM.

## Papel no sistema

O calendário não é um módulo isolado. Ele conecta o contexto comercial com tempo, disponibilidade e rotina, recebendo informações de:

- Identity, para identificar quem agenda e participa;
- Authorization, para controlar leitura e edição;
- Tenant, para garantir isolamento;
- Event Bus, para reagir a mudanças de reunião e compromisso;
- Communication Hub, para enviar convites e lembretes;
- AI Platform, para sugerir horários, resumir reuniões e propor follow-ups;
- Renderer, para exibir agenda, slots e visões de calendário.

## Entidades principais

- compromissos;
- reuniões;
- eventos;
- lembretes;
- participantes;
- disponibilidade;
- recorrências;
- confirmações;
- cancelamentos;
- reagendamentos.

## Responsabilidades

- organizar compromissos ligados ao relacionamento comercial;
- registrar reuniões e follow-ups;
- exibir disponibilidade por usuário, time ou tenant;
- sincronizar com eventos de negócio;
- alimentar tarefas e atividades associadas;
- refletir mudanças de agenda em tempo real.

## Regras de design

- Todo evento relevante precisa ter vínculo com tenant e participante.
- O calendário deve ser orientado a eventos e atualizado em tempo real quando possível.
- Lembretes e confirmações devem ser auditáveis.
- Recorrências devem ser previsíveis e fáceis de consultar.
- O calendário deve coexistir com tarefas e atividades sem duplicar responsabilidade.

## Fluxo esperado

1. Um compromisso é criado a partir de uma oportunidade, contato ou ação interna.
2. O sistema registra participantes, horário e contexto.
3. O Communication Hub envia convites ou notificações.
4. A AI Platform pode sugerir melhor horário ou gerar resumo posterior.
5. O Event Bus publica os fatos relevantes.
6. O Renderer mostra agenda, visão semanal e próximos compromissos.

## Integração com outros módulos

- **Identity**: valida usuário e sessão.
- **Authorization**: limita leitura e edição.
- **Tenant**: garante isolamento por empresa.
- **Event Bus**: propaga MeetingScheduled, MeetingRescheduled, MeetingCancelled e eventos similares.
- **Communication Hub**: envia lembretes, convites e confirmações.
- **AI Platform**: sugere horários e gera resumo de reuniões.
- **Renderer**: apresenta agenda, dia, semana, mês e recursos de detalhe.

## Critério de adoção

O calendário é um subdomínio importante do CRM e deve ser tratado como base para reuniões, follow-ups e disponibilidade, porque ele conecta relacionamento comercial com execução no tempo.
