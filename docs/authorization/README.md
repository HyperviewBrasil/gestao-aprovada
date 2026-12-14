# Authorization

## Objetivo

Definir o modelo de autorização da plataforma Gestão Aprovada OS, separando autenticação de autorização e garantindo que cada ação seja validada no contexto correto de tenant, sessão, papel e política.

## Papel no sistema

A autorização responde à pergunta: **este usuário pode executar esta ação neste recurso, neste contexto e agora?**

Ela é uma camada transversal da plataforma e não pertence a um único módulo.

## Conceitos centrais

- **Role**: agrupamento funcional de permissões.
- **Permission**: ação autorizada sobre um recurso.
- **Policy**: regra condicional que libera ou bloqueia uma ação.
- **Resource**: entidade protegida pelo sistema.
- **Scope**: contexto no qual a permissão vale.

## Princípios

- Autenticação e autorização são problemas diferentes.
- Toda requisição sensível deve validar tenant e sessão antes da checagem de autorização.
- Papéis ajudam a organizar o sistema, mas não substituem políticas.
- A autorização deve ser feita no backend, nunca confiada ao frontend.
- Toda ação sensível deve poder ser auditada.

## Quando usar roles

Roles devem ser usadas para representar funções amplas como:

- administrador;
- operador;
- vendedor;
- supervisor;
- financeiro;
- suporte;
- leitor;
- auditor.

## Quando usar permissions

Permissions devem representar ações concretas como:

- `crm.contact.read`
- `crm.contact.write`
- `crm.deal.move`
- `communication.whatsapp.send`
- `communication.email.send`
- `ai.report.generate`
- `tenant.settings.update`
- `audit.logs.read`

## Quando usar policies

Policies devem ser usadas quando a decisão depender de condições como:

- ownership do recurso;
- relacionamento com o tenant;
- status da entidade;
- horário;
- plano contratado;
- limites de uso;
- contexto operacional específico.

## Modelo sugerido

A plataforma deve trabalhar com uma composição de:

1. sessão autenticada;
2. tenant ativo;
3. identidade do usuário;
4. roles atribuídas;
5. permissions derivadas;
6. policies avaliadas em runtime;
7. scope do recurso;
8. auditoria da decisão.

## Escopos típicos

- tenant;
- workspace;
- equipe;
- departamento;
- recurso próprio;
- recurso compartilhado;
- leitura apenas;
- ação total;
- período específico.

## Fluxo de autorização

1. O backend recebe a requisição.
2. O backend valida autenticação e tenant.
3. O recurso é identificado.
4. As roles do usuário são carregadas.
5. As permissions aplicáveis são derivadas.
6. As policies necessárias são avaliadas.
7. A decisão é permitida ou negada.
8. O resultado pode ser auditado quando sensível.

## Regras do sistema

- Nenhum módulo deve confiar em claims do cliente sem revalidação.
- Mudanças em permissões críticas devem ser rastreáveis.
- Escopos mais restritivos vencem escopos mais amplos.
- Deny explícito deve prevalecer quando houver conflito de política.
- A autorização deve ser previsível e testável.

## Integração com outros módulos

- **Identity**: fornece a sessão e a identidade autenticada.
- **Tenant**: define o contexto da organização ativa.
- **CRM**: usa regras para leitura, escrita e ação sobre clientes, leads e negócios.
- **Communication Hub**: controla quem pode enviar mensagens e por quais canais.
- **AI Platform**: restringe acesso a ferramentas, prompts e dados sensíveis.
- **Event Bus**: pode publicar eventos de autorização relevante.
- **Audit**: registra decisões importantes.

## Auditoria

A plataforma deve registrar decisões sensíveis com:

- usuário;
- tenant;
- recurso;
- ação;
- resultado;
- timestamp;
- política aplicada quando relevante.

## Observabilidade

A autorização deve ser observável para facilitar:

- diagnóstico de bloqueios incorretos;
- investigação de acessos indevidos;
- revisão de permissões por tenant;
- análise de permissões mais usadas ou mais negadas.

## Critério de adoção

Authorization deve existir desde o início do projeto, mas o modelo pode começar simples e evoluir com o amadurecimento do sistema. O importante é não misturar permissões com UI nem com autenticação.
