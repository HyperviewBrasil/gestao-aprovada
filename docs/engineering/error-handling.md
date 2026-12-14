# Error Handling

## Objetivo

Padronizar como erros são representados, tratados, observados e propagados em toda a plataforma.

## Princípios

- Erros devem ser explícitos.
- Erros devem ser classificados por tipo e por severidade.
- Nenhum erro crítico deve ser silenciado.
- Erros esperados devem ser tratados de forma controlada.
- Erros de infraestrutura devem ser separados de erros de negócio.

## Categorias

### 1. Business Error

Erros esperados pela regra de negócio, por exemplo:

- lead já existente;
- convite expirado;
- sessão revogada;
- permissão negada;
- tenant inválido.

### 2. Validation Error

Erros de entrada inválida, por exemplo:

- campo obrigatório ausente;
- formato de e-mail inválido;
- payload incompatível com o contrato.

### 3. Infrastructure Error

Erros de sistema, por exemplo:

- falha de rede;
- indisponibilidade de banco;
- timeout de provedor externo;
- erro de fila.

### 4. Unexpected Error

Erros não previstos que precisam ser capturados, observados e reportados.

## Estrutura padrão de erro

Todo erro retornado pela plataforma deve, quando possível, carregar:

- `code`
- `message`
- `category`
- `traceId`
- `tenantId`
- `actorId`
- `details`

## Regras de implementação

- Não expor stack traces em respostas públicas.
- Registrar stack trace apenas em observabilidade interna.
- Converter erros externos em erros do domínio.
- Manter códigos estáveis para integração entre frontend, backend e eventos.
- Não reutilizar mensagens de erro como contrato principal; o contrato deve ser o `code`.

## Tratamento por camada

### Domain Layer

- lança erros de negócio;
- não conhece detalhes de HTTP.

### Application Layer

- traduz erros de domínio para respostas de caso de uso;
- aplica políticas de retry quando aplicável.

### Delivery Layer

- traduz erros em respostas HTTP, WebSocket ou UI apropriadas.

## Observabilidade

Todo erro relevante deve registrar:

- contexto da operação;
- tenant;
- usuário ou sistema originador;
- correlation id;
- timestamp;
- fingerprint do erro.

## Testes

Cada fluxo crítico deve ter testes para:

- erro esperado;
- erro de validação;
- erro de integração;
- falha inesperada.
