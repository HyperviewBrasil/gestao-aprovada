# Queues

## Objetivo

Documentar o uso de Cloudflare Queues como mecanismo de processamento assíncrono para eventos e tarefas desacopladas no Gestão Aprovada OS.

## Responsabilidade

Queues devem absorver trabalho que não precisa ser concluído dentro da requisição original.

Casos típicos:
- enriquecimento de conversas;
- indexação de conteúdo;
- envio de notificações;
- geração de resumos;
- atualização de projeções;
- sincronização com integrações externas;
- processamento de mídias e anexos.

## Diretriz de uso

- uma requisição síncrona deve persistir o estado mínimo e publicar um evento;
- o trabalho pesado deve ser executado por consumidores de fila;
- filas não devem conter lógica de negócio complexa;
- filas apenas transportam mensagens e coordenam execução assíncrona.

## Quando usar

Use Queues quando houver pelo menos uma destas necessidades:
- latência percebida no fluxo principal;
- risco de timeout;
- necessidade de retry;
- trabalho que pode ocorrer depois;
- integração externa instável;
- uso de IA, OCR, transcrição ou processamento pesado.

## Quando não usar

Não usar Queues para:
- validações simples;
- leitura direta de banco;
- decisões que o usuário precisa receber imediatamente;
- operações que dependem de resposta instantânea para prosseguir.

## Relação com o Event Bus

O Event Bus define o contrato do evento.
Queues executam o trabalho derivado desse contrato.

Exemplo:
- `ConversationMessageReceived` é emitido no domínio;
- a Queue consome esse evento e executa enriquecimento, classificação ou notificação.

## Confiabilidade

Todo consumidor deve ser idempotente.
Toda mensagem deve ser segura para reprocessamento.
Toda falha deve cair em retry controlado ou dead-letter.

## Observabilidade

Cada mensagem processada deve gerar métricas mínimas:
- tempo de processamento;
- sucesso/falha;
- número de tentativas;
- motivo de falha quando aplicável.

## MVP

No MVP, Queues devem ser usadas para:
- resumos de conversa;
- notificações internas;
- sincronização de eventos do CRM;
- tarefas que envolvem IA;
- indexação assíncrona de documentos.
