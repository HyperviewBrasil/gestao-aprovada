# Tenant Service

## Objetivo

Definir como a plataforma isola empresas, domínios, branding, planos e membros em um modelo multi-tenant seguro e escalável.

## Papel no sistema

O Tenant Service é a raiz do isolamento do Gestão Aprovada OS. Ele define o contexto organizacional de cada cliente e garante que os dados, permissões e integrações sejam interpretados dentro do tenant correto.

## Responsabilidades

- representar organizações e empresas;
- manter vínculos entre usuários e tenants;
- controlar branding e white label;
- registrar domínios personalizados;
- manter plano, limites e quotas;
- suportar isolamento lógico por empresa;
- servir como base para segmentação de dados e permissões.

## Entidades principais

- tenant
- organization
- membership
- tenant_domain
- branding
- plan
- quota
- tenant_settings

## Regras de design

- Todo dado de negócio deve pertencer a um tenant claro.
- Nenhuma requisição sensível deve operar sem tenant resolvido.
- A resolução de tenant deve ser determinística e auditável.
- O tenant não deve ser confundido com usuário, papel ou sessão.
- O isolamento é um contrato arquitetural, não um detalhe de interface.

## Resolução de tenant

O sistema pode identificar o tenant por diferentes caminhos, conforme o contexto:

- subdomínio;
- domínio personalizado;
- membership autenticada;
- seleção explícita no login;
- contexto persistido da sessão.

A regra dominante deve ser documentada e previsível.

## Integração com outros serviços

- **Identity**: associa usuários a tenants e memberships.
- **Authorization**: aplica políticas no contexto do tenant.
- **CRM**: todos os clientes, contatos e negócios pertencem a um tenant.
- **Event Bus**: publica eventos no escopo do tenant.
- **Communication Hub**: usa preferências e branding do tenant para enviar mensagens.
- **Renderer**: adapta tema, layout e identidade visual ao tenant.
- **Billing**: usa plano, limites e consumo do tenant.

## White label

O Tenant Service suporta personalização por cliente, incluindo:

- nome da organização;
- logotipo;
- cores;
- domínios próprios;
- mensagem de marca;
- páginas públicas específicas.

## Isolamento

O isolamento deve ser aplicado em múltiplas camadas:

- identidade;
- autorização;
- persistência;
- eventos;
- cache;
- UI;
- integrações externas.

## Observabilidade

Toda operação importante deve registrar:

- tenant;
- origem da requisição;
- usuário associado;
- ação executada;
- resultado;
- mudança de contexto, se houver.

## Critério de adoção

O Tenant Service é obrigatório desde o início do projeto. Sem ele, a plataforma não pode ser considerada realmente multi-tenant.
