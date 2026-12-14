# Event Bus

A plataforma será orientada a eventos.

## Objetivo

Definir o papel do Event Bus como a espinha dorsal de desacoplamento entre módulos, permitindo reações assíncronas, rastreabilidade e evolução segura da plataforma.

## Papel no sistema

O Event Bus recebe fatos do domínio e os distribui para consumidores interessados, sem impor dependência síncrona entre serviços.

Ele existe para:

- desacoplar módulos;
- evitar chamadas em cadeia;
- permitir reprocessamento seguro;
- suportar auditoria e observabilidade;
- facilitar integração entre CRM, IA, Communication Hub, Workflow e Analytics.

## Conceitos fundamentais

- **evento**: fato imutável que já aconteceu no sistema.
- **consumidor**: módulo que reage ao evento.
- **publicador**: componente que emite o evento após uma mudança válida.
- **idempotência**: capacidade de processar o mesmo evento sem efeitos duplicados.
- **retry**: nova tentativa controlada após falha temporária.
- **dead letter queue**: destino para mensagens que falharam repetidamente.

## Quando usar

Usar Event Bus sempre que uma mudança de domínio precisar ser observável por outros módulos ou por rotinas assíncronas.

Casos típicos:

- criação de usuário;
- mudança de tenant;
- novo lead;
- conversa recebida;
- tarefa concluída;
- contrato assinado;
- pagamento confirmado;
- reunião encerrada;
- workflow disparado;
- ação de IA concluída.

## Quando não usar

Não usar Event Bus para lógica puramente local que não precisa sair do contexto da operação corrente.

Evitar uso quando:

- a operação for interna e imediata;
- o resultado não precisar ser consumido por outros módulos;
- a complexidade do evento superar o benefício;
- houver risco de transformar todo fluxo em mensageria desnecessária.

## Regras de design

- Eventos devem representar fatos, não intenções vagas.
- O payload precisa ser mínimo, estável e documentado.
- Eventos de domínio não devem depender de detalhes de UI.
- Mudanças importantes devem gerar eventos explícitos.
- O mesmo evento deve poder ser reprocessado sem inconsistência.
- O consumo deve ser tolerante a falhas e atrasos.

## Tipos de eventos

### Eventos de domínio

Representam fatos centrais do negócio.

Exemplos:

- `TenantCreated`
- `UserInvited`
- `ConversationReceived`
- `LeadCreated`
- `DealWon`
- `TaskCompleted`
- `InvoicePaid`

### Eventos de integração

São gerados para sincronização entre serviços ou sistemas externos.

Exemplos:

- `WhatsAppMessageSynced`
- `InstagramThreadUpdated`
- `NotificationQueued`
- `ReportGenerated`

### Eventos de sistema

Tratam de infraestrutura, auditoria e observabilidade.

Exemplos:

- `JobRetried`
- `QueueFailed`
- `WorkflowPaused`
- `AuditRecorded`

## Integração com a plataforma

- **Workers**: publicam eventos e consomem comandos de borda.
- **Queues**: executam processamento assíncrono com retry e DLQ.
- **D1**: guarda metadados e estado persistente quando necessário.
- **Durable Objects**: coordenam concorrência e estado de curta duração.
- **Communication Hub**: reage para enviar notificações e mensagens.
- **AI Platform**: usa eventos para atualizar memória, sumarizar contexto e sugerir ações.
- **Analytics**: consome eventos para métricas, relatórios e projeções.

## Padrões recomendados

### Idempotência

Cada consumidor deve registrar o que já processou ou derivar esse controle do identificador do evento.

### Outbox

Quando uma transação precisar publicar evento com confiabilidade, a documentação deve prever padrão outbox ou equivalente.

### Versionamento

Eventos relevantes devem evoluir por versão, evitando quebra silenciosa de consumidores.

### Ordenação

Quando a ordem importar, isso deve ser declarado no contrato do evento.

### Reprocessamento

O sistema deve suportar replay controlado quando for necessário reconstruir projeções ou corrigir falhas.

## Observabilidade

Todo evento relevante deve carregar ou referenciar:

- tenant;
- correlation id;
- causation id;
- timestamp;
- origem;
- versão;
- consumidor afetado;
- resultado do processamento.

## Contratos de evento

Cada evento crítico deve ter documentação própria contendo:

- nome;
- descrição;
- produtor;
- consumidores;
- schema do payload;
- versão;
- estratégia de retry;
- critérios de idempotência;
- comportamento de falha.

## Critério de adoção

O Event Bus é obrigatório como base da arquitetura. Sempre que uma funcionalidade gerar efeito em outro módulo, a comunicação deve preferir eventos em vez de acoplamento direto.
