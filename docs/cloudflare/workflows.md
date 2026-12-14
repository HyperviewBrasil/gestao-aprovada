# Workflows

## Objetivo

Definir o uso de Cloudflare Workflows como mecanismo de automação durável para fluxos de longa execução, com etapas sequenciais, tolerância a falhas e retomada controlada.

## Papel no sistema

Workflows será usado no Gestão Aprovada OS para fluxos que não devem depender de uma única requisição síncrona e que podem atravessar múltiplos eventos e integrações.

Exemplos:

- criação assistida de onboarding por tenant;
- envio de sequência de notificações;
- preparação e processamento de relatórios;
- rotinas de aprovação;
- sincronização de dados entre serviços;
- fluxos de follow-up comercial;
- automações pós-evento.

## Quando usar

Usar Workflows quando o processo precisar de:

- múltiplas etapas;
- persistência de estado entre passos;
- retry controlado;
- espera por condição externa;
- execução assíncrona com rastreabilidade;
- orquestração entre serviços e eventos.

## Quando não usar

Não usar Workflows para lógica simples que pode ser executada diretamente por um Worker ou por uma Queue.

Evitar Workflows quando:

- o problema for apenas uma operação pontual;
- a automação não exigir continuidade;
- o estado puder ser resolvido de forma mais simples em um serviço de aplicação;
- o fluxo for de baixa complexidade e sem espera.

## Regras de design

- Cada workflow deve ter um propósito claro e um contrato explícito.
- Passos devem ser pequenos, rastreáveis e idempotentes quando possível.
- O workflow deve coordenar serviços, não concentrar toda a regra de negócio.
- Entradas, saídas e falhas devem ser observáveis.
- O estado do workflow precisa ser recuperável e auditável.

## Integração com a plataforma

- **Workers**: iniciam workflows a partir de requisições ou eventos.
- **Queues**: alimentam etapas assíncronas de maior volume.
- **D1**: armazena metadados persistentes do fluxo quando necessário.
- **Event Bus**: dispara workflows a partir de eventos de domínio.
- **Communication Hub**: utiliza workflows para sequências de mensagens, confirmações e follow-up.
- **AI Platform**: pode acionar workflows para tarefas de análise, resumo ou geração de ações.

## Padrões recomendados

### Orquestração, não core business

Workflows deve coordenar a sequência de atividades. A lógica central de domínio continua em serviços próprios.

### Idempotência

Cada etapa precisa ser segura para reexecução sempre que possível.

### Retomada

O fluxo deve poder ser retomado após falha, timeout ou interrupção externa.

### Rastreabilidade

Toda execução deve ter identificador, estado, timestamps e histórico de transições.

## Uso no Gestão Aprovada OS

Os principais casos de uso incluem:

- onboarding de empresa nova;
- sequências comerciais automatizadas;
- processos de notificação multi-canal;
- etapas de aprovação interna;
- rotinas de sincronização e enriquecimento;
- automação de pós-venda e retenção.

## Observabilidade

Toda execução deve registrar:

- workflow id;
- tenant;
- gatilho de início;
- etapa atual;
- etapa concluída;
- falha, retry ou compensação;
- duração total.

## Critério de adoção

Adotar Workflows apenas quando houver um processo com estado durável, múltiplas etapas e necessidade real de orquestração. Para tarefas simples ou de curta duração, prefira Workers, Queues ou serviços de aplicação mais diretos.
