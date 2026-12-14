# Contacts

## Objetivo

Definir o subdomínio de contatos do CRM da plataforma Gestão Aprovada OS, responsável por representar pessoas com as quais a empresa se relaciona comercialmente, operacionalmente ou em suporte.

## Papel no sistema

Contacts é a unidade básica de relacionamento humano dentro do CRM. Ele conecta interações de canais, oportunidades, tarefas e histórico comercial a uma pessoa identificável.

## Responsabilidades

- cadastrar e manter contatos;
- consolidar múltiplas interações no mesmo registro;
- associar contatos a empresas, leads e oportunidades;
- registrar canais de comunicação;
- manter histórico de atividades e notas;
- alimentar automações e sugestões da AI Platform.

## Entidades principais

- contato;
- meios de comunicação;
- tags;
- preferências;
- vínculo com empresa;
- vínculo com oportunidades;
- histórico de interações.

## Regras de design

- Um contato deve ter um identificador estável dentro do tenant.
- O mesmo contato pode receber atualizações de múltiplos canais.
- Duplicidade deve ser minimizada por regras claras de merge.
- Contatos devem ser sempre acessíveis apenas dentro do tenant correto.
- Alterações relevantes devem gerar eventos de domínio.

## Dados esperados

- nome;
- e-mail;
- telefones;
- canais ativos;
- empresa vinculada;
- origem;
- tags;
- cargo/função;
- observações;
- status de relacionamento.

## Fluxo esperado

1. Um canal externo ou ação interna cria ou atualiza um contato.
2. O sistema normaliza os dados.
3. O contato é associado à empresa ou oportunidade quando aplicável.
4. O histórico é atualizado.
5. O Event Bus publica o fato relevante.
6. A AI Platform pode sugerir próximos passos.
7. O Renderer exibe o perfil do contato e seu histórico.

## Integração com outros módulos

- **Identity**: identifica o operador que realizou a ação.
- **Authorization**: define o que cada usuário pode ver ou editar.
- **Tenant**: isola os dados por empresa.
- **Event Bus**: propaga ContactCreated, ContactUpdated, ContactMerged e eventos correlatos.
- **Communication Hub**: traz mensagens de WhatsApp, Instagram, e-mail e outros canais.
- **AI Platform**: resume histórico, sugere contexto e identifica padrões.
- **Renderer**: exibe cards, listas, timeline, notas e histórico.

## Critério de adoção

Contacts é um subdomínio central do CRM e deve ser detalhado desde o início, porque é a base para conversas, oportunidades e relacionamento comercial.
