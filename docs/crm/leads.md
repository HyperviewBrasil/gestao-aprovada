# Leads

## Objetivo

Definir como o Gestão Aprovada OS captura, classifica, nutre e converte leads ao longo do ciclo comercial.

## Papel no sistema

Leads representam oportunidades em estágio inicial e recebem contexto de CRM, Communication Hub, Event Bus, AI Platform e Renderer para evoluir até virar oportunidade ou cliente.

## Responsabilidades

- registrar entrada de novos contatos interessados;
- classificar origem, canal e intenção;
- associar leads a contatos e empresas quando possível;
- apoiar qualificação comercial;
- manter histórico de interações e status;
- alimentar dashboards e automações.

## Entidades principais

- lead;
- origem;
- status;
- score;
- canal;
- responsável;
- contato associado;
- empresa associada;
- atividades relacionadas.

## Regras de design

- Cada lead deve possuir tenant, origem e status.
- Leads duplicados devem ser detectados ou sinalizados.
- A qualificação precisa ser rastreável.
- Alterações de status devem gerar eventos.
- O histórico do lead deve ser consultável e legível.

## Fluxo esperado

1. O lead entra por WhatsApp, Instagram, formulário, importação ou criação manual.
2. O sistema cria o registro inicial com origem e contexto.
3. O lead recebe qualificação, score e responsável.
4. Interações e notas são registradas.
5. O lead é convertido em oportunidade, nutrido ou descartado.
6. O Event Bus propaga os fatos relevantes.
7. A AI Platform pode sugerir próxima ação ou resumo.
8. O Renderer exibe listas, funis e cartões atualizados.

## Integração com outros módulos

- **Identity**: valida quem cria ou altera o lead.
- **Authorization**: limita leitura, edição e conversão.
- **Tenant**: isola os leads por empresa.
- **Event Bus**: publica LeadCreated, LeadQualified, LeadConverted e eventos correlatos.
- **Communication Hub**: liga o lead aos canais de contato.
- **AI Platform**: resume conversas, classifica intenção e sugere ação.
- **Renderer**: mostra cards, listas, funis e métricas.

## Critério de adoção

O subdomínio de leads é central para o GA OS porque alimenta o funil comercial e conecta aquisição, relacionamento e vendas.
