# Communication Hub

## Objetivo

Definir o Communication Hub como a camada central de envio e recebimento de mensagens e notificações da plataforma.

## Papel no sistema

Nenhum módulo da plataforma deve chamar provedores externos diretamente. Todo envio ou recebimento de comunicação deve passar pelo Communication Hub, que abstrai canais, provedores, preferências, auditoria, retries e roteamento.

## Escopo

O Communication Hub cobre, no mínimo:

- e-mail transacional;
- WhatsApp;
- Instagram;
- SMS;
- push notifications;
- webhooks;
- Telegram;
- Discord;
- outros canais integráveis no futuro.

## Quando usar

Usar o Communication Hub sempre que o sistema precisar:

- enviar notificações;
- receber eventos externos de comunicação;
- aplicar regras por canal, tenant ou usuário;
- escolher entre múltiplos provedores;
- registrar auditoria de entrega;
- gerenciar retries e fallback;
- respeitar preferências de comunicação.

## Quando não usar

Não usar o Communication Hub para lógica de negócio que não envolva comunicação.

Evitar usá-lo como substituto de regras de domínio, processamento de eventos ou persistência de dados.

## Responsabilidades

O Communication Hub é responsável por:

- normalizar mensagens e notificações;
- mapear intenção de envio para canal adequado;
- selecionar provedor com base em regras e disponibilidade;
- aplicar preferências do tenant e do usuário;
- registrar tentativas, sucesso, falha e reenvio;
- manter rastreabilidade de ponta a ponta;
- expor contratos estáveis para os demais módulos.

## Entidades principais

- `communication_request`
- `communication_delivery`
- `communication_channel`
- `communication_provider`
- `communication_preference`
- `communication_template`
- `communication_audit`

## Regras de design

- O hub não deve conter regras centrais do CRM ou da IA.
- Cada canal deve ser modelado como uma implementação de interface comum.
- O roteamento entre canais deve ser explícito e auditável.
- O estado de envio precisa ser observável.
- Mensagens críticas devem suportar idempotência e replay seguro.

## Canais suportados

### E-mail

Usado para confirmações, convites, recuperação de senha, notificações e relatórios.

### WhatsApp

Usado para comunicação operacional e comercial em tempo real.

### Instagram

Usado para atendimento e relacionamento com leads e clientes.

### SMS

Usado como fallback ou canal de alta prioridade.

### Push

Usado para alertas de aplicativo e eventos em tempo real.

### Webhooks

Usado para integração com sistemas externos e automações.

### Telegram e Discord

Usados como canais complementares quando houver necessidade operacional.

## Provedores

Cada canal pode ter múltiplos provedores implementando a mesma interface.

Exemplos:

- e-mail: Resend, SES, Postmark;
- WhatsApp: Cloud API, BSP compatível;
- push: FCM ou equivalente;
- SMS: provedor regional ou global;
- webhooks: endpoints internos ou externos controlados pela aplicação.

## Fluxo de envio

1. Um módulo de negócio solicita uma comunicação.
2. O Communication Hub valida tenant, canal e preferência.
3. O hub escolhe o provedor apropriado.
4. A mensagem é enviada.
5. O resultado é registrado.
6. Eventos de sucesso ou falha são publicados.
7. Retries ou fallback podem ser acionados quando necessário.

## Fluxo de recebimento

Quando o provedor enviar callback, webhook ou evento externo:

1. O Hub valida origem e assinatura.
2. O payload é normalizado.
3. O evento é persistido ou publicado no Event Bus.
4. O módulo consumidor reage ao evento.
5. O histórico de comunicação é atualizado.

## Integração com a plataforma

- **Identity**: recuperação de senha, verificação de e-mail e convites.
- **CRM**: notificações de leads, oportunidades e tarefas.
- **Event Bus**: eventos de origem e eventos derivados.
- **AI Platform**: resumos, alertas e follow-ups gerados por IA.
- **Tenant**: branding, domínios e regras por empresa.
- **Renderer**: pode exibir estado de entrega e histórico de comunicação.

## Preferências de comunicação

O sistema deve permitir preferências por:

- tenant;
- usuário;
- canal;
- tipo de evento;
- prioridade;
- janela de horário.

## Observabilidade

Toda comunicação deve registrar:

- tenant;
- canal;
- provedor;
- template ou payload;
- destinatário lógico;
- status;
- retries;
- latência;
- causa de falha quando aplicável.

## Segurança

- Validar assinatura de webhooks.
- Evitar expor segredos do provedor.
- Respeitar limites de envio e políticas por tenant.
- Proteger dados sensíveis em logs e auditoria.

## Critério de adoção

O Communication Hub deve ser a única porta de saída e entrada de comunicação da plataforma desde o início, porque centraliza rastreabilidade, substituição de provedores e governança de canais.