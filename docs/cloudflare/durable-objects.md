# Durable Objects

## Objetivo

Definir o uso de Durable Objects como unidade de estado consistente para fluxos que exigem coordenação forte, serialização de eventos e concorrência controlada.

## Quando usar

Usar Durable Objects quando o sistema precisar de:

- estado por conversa;
- sessão com consistência forte;
- presença em tempo real;
- fila de serialização por recurso;
- coordenação de eventos concorrentes;
- lock lógico por entidade;
- contadores e agregações com escrita sequencial;
- coordenação de WebSocket ou salas em tempo real.

## Quando não usar

Não usar Durable Objects como substituto genérico de banco de dados.

Evitar Durable Objects quando:

- o dado for puramente transacional e melhor resolvido por D1;
- houver necessidade de consultas complexas ou relatórios históricos;
- o problema for apenas cache ou leitura rápida;
- o fluxo não exigir estado forte entre requisições.

## Responsabilidade principal

Cada Durable Object deve representar uma unidade de consistência pequena e bem definida.

Exemplos:

- uma conversa de atendimento;
- uma sessão autenticada;
- uma sala de presença;
- uma fila de roteamento por cliente;
- um agregador por entidade.

## Regras de design

- Um Durable Object não deve concentrar responsabilidade excessiva.
- O estado deve ser mínimo, previsível e fácil de reconstruir.
- A lógica de domínio deve permanecer preferencialmente fora do objeto, em serviços de aplicação.
- O objeto deve coordenar, não dominar toda a regra de negócio.
- Sempre que possível, publicar eventos após mudanças significativas.

## Padrões recomendados

### Serialização de acesso

Quando múltiplas mensagens ou comandos concorrem sobre a mesma entidade, o Durable Object atua como ponto único de serialização.

### Encapsulamento de estado

O estado do objeto deve ser tratado como interno e não como mecanismo de persistência primária do sistema inteiro.

### Idempotência

Comandos enviados ao objeto devem ser idempotentes ou ao menos reconhecíveis por chave de correlação.

### Reconstrução

Dados relevantes devem ter origem em eventos ou em persistência durável complementar, para que o sistema possa se recuperar após falhas.

## Uso no Gestão Aprovada OS

No projeto, Durable Objects serão aplicados principalmente para:

- coordenar conversas omnichannel em tempo real;
- representar estado de atendimento por cliente;
- controlar presença e roteamento de operadores;
- manter contexto de interação por sessão;
- evitar dupla escrita em threads críticas.

## Integração com outros serviços

- **Workers**: recebem requisições e encaminham comandos ao objeto.
- **Queues**: processam tarefas assíncronas derivadas de eventos do objeto.
- **D1**: armazena dados transacionais persistentes e pesquisáveis.
- **R2**: armazena anexos e arquivos pesados relacionados ao fluxo.
- **Event Bus**: recebe eventos de negócio produzidos pelo objeto.

## Observabilidade

Cada operação relevante deve registrar:

- identificador da entidade;
- identificador da sessão ou conversa;
- tipo de comando;
- latência;
- resultado;
- erros e retries quando aplicável.

## Critério de adoção

Só adotar Durable Objects quando houver necessidade explícita de consistência forte, coordenação concorrente ou estado de curta duração em tempo real.
