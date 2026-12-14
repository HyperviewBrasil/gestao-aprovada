# Authorization

Este documento define o modelo de autorização da plataforma.

## Estrutura

- role: agrupamento funcional de permissões
- permission: ação autorizada sobre um recurso
- policy: regra condicional que libera ou bloqueia a ação
- resource: entidade protegida pelo sistema
- scope: contexto no qual a permissão vale

## Regras

- toda requisição deve ser validada por tenant e sessão
- permissões devem ser verificadas no backend
- papéis não substituem políticas
- acesso sensível deve gerar auditoria
