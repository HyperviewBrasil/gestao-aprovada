# Workers

## Objetivo

Documentar o papel do Cloudflare Workers como camada principal de orquestração do Gestão Aprovada OS.

## Papel no sistema

Workers executam a entrada HTTP principal da plataforma, validam contexto, autenticam a requisição, aplicam autorização e encaminham o trabalho para os serviços corretos.

## Diretrizes

- Workers devem permanecer leves e previsíveis.
- A lógica de negócio principal deve viver em serviços de domínio ou em módulos especializados.
- Processos longos ou não críticos devem ser movidos para Queues ou Workflows.
- Toda execução deve ser observável.

## Responsabilidades

- Receber requisições HTTP.
- Validar tokens e contexto do tenant.
- Roteamento de chamadas para serviços de domínio.
- Publicar eventos no Event Bus.
- Acionar processamentos assíncronos quando necessário.
- Integrar com Durable Objects quando houver estado persistente ou conexão WebSocket.

## Quando usar

Use Workers para:

- APIs públicas e privadas.
- BFF para PWA e Android.
- Webhooks de entrada.
- Edge routing.
- Orquestração simples e sem estado.

## Quando não usar

Não usar Workers como repositório de estado principal.
Não usar Workers para tarefas longas que podem ser desacopladas.
Não concentrar regras de domínio complexas no handler HTTP.

## Integração com outros serviços

- **Durable Objects** para estado persistente e WebSockets.
- **Queues** para tarefas assíncronas e fan-out.
- **D1** para dados relacionais leves do tenant.
- **R2** para arquivos, anexos e gravações.
- **KV** para cache e flags rápidas.
- **Hyperdrive** para acesso a banco externo, quando necessário.
- **Workflows** para processos multi-etapa.

## Requisitos de projeto

- Cada endpoint deve ter uma responsabilidade clara.
- Entrada e saída devem ser tipadas.
- Nenhum Worker deve conhecer detalhes internos de outro domínio sem contrato.
- Requisições devem falhar rápido com erros previsíveis.

## Observabilidade

- Logs estruturados.
- Métricas por rota.
- Correlação por request id e tenant id.
- Rastreamento de falhas críticas.

## Critério de sucesso

O Worker deve ser suficientemente simples para atuar como borda de entrada, sem virar o lugar onde a aplicação inteira é implementada.
