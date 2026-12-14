# Coding Standards

## Objetivo

Definir o padrão mínimo de qualidade para todo o código produzido no repositório `gestao-aprovada`.

## Regras gerais

- Todo código deve ser escrito em TypeScript com tipagem estrita quando aplicável.
- Toda funcionalidade deve ser isolada por domínio e por responsabilidade.
- Nenhum módulo deve acessar o banco diretamente fora da camada de repositório ou acesso a dados.
- Todo endpoint deve validar entrada, autenticar a requisição e verificar autorização.
- Todo fluxo relevante deve gerar eventos de domínio quando fizer sentido.
- Toda integração externa deve passar por uma camada adaptadora.
- Nenhum componente deve assumir estrutura interna de outro módulo.
- Código reutilizável deve viver em `packages/` ou em um módulo compartilhado claramente identificado.

## Estrutura recomendada

- `apps/` para aplicações cliente e admin.
- `workers/` para backend e orquestração Cloudflare.
- `packages/` para utilitários compartilhados, contratos e componentes comuns.
- `docs/` para documentação viva.
- `contracts/` para payloads e schemas estáveis.
- `decisions/` para ADRs.
- `prompts/` para instruções do Codex e agentes.

## Convenções de implementação

### Funções

- Preferir funções pequenas e previsíveis.
- Evitar funções que fazem múltiplas coisas não relacionadas.
- Evitar efeitos colaterais implícitos.

### Nomes

- Usar nomes orientados ao domínio.
- Evitar siglas sem significado claro.
- Evitar nomes genéricos como `data`, `item`, `temp` quando houver contexto suficiente.

### Erros

- Nunca engolir erros silenciosamente.
- Erros devem ser explícitos e observáveis.
- Mensagens de erro devem ser úteis para diagnóstico.
- Falhas esperadas devem ter tratamento controlado.

### Logs

- Logs estruturados sempre que possível.
- Não registrar dados sensíveis em texto puro.
- Logs devem incluir contexto suficiente para rastreabilidade.

### Repositórios e serviços

- Repositórios acessam persistência.
- Serviços orquestram regras de negócio.
- Controllers ou handlers coordenam entrada e saída.
- Mapeadores convertem entre modelos de domínio e contratos externos.

## Testes

Todo módulo deve ter pelo menos:

- testes unitários de regras críticas;
- testes de integração para fluxos principais;
- testes de contrato para eventos e APIs estáveis.

## Revisão de código

Antes de aceitar qualquer implementação, verificar:

- aderência ao domínio;
- ausência de acoplamento desnecessário;
- cobertura de testes adequada;
- compatibilidade com contratos existentes;
- impacto em performance e observabilidade.
