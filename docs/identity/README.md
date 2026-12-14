# Identity Service

O Identity Service é responsável por autenticação, cadastro, recuperação de senha, sessões, MFA e integração com provedores externos. Ele é a porta de entrada segura do Gestão Aprovada OS e a base de toda autorização posterior.

## Objetivos

- autenticar usuários com segurança;
- manter sessões consistentes por dispositivo;
- permitir revogação remota e auditoria;
- suportar recuperação de conta;
- integrar login social e corporativo;
- preparar a plataforma para passkeys;
- fornecer contexto seguro para autorização e tenant resolution.

## Escopo

O serviço cobre:

- login por e-mail e senha;
- cadastro e confirmação de conta;
- recuperação de senha;
- verificação de e-mail;
- refresh token e rotação;
- sessões por dispositivo;
- MFA/TOTP;
- OAuth social e corporativo;
- dispositivos confiáveis;
- auditoria de autenticação;
- logout local e remoto.

## Não escopo

- autorização de negócio detalhada;
- regras de permissões por recurso;
- roteamento de tenant em nível de domínio;
- comunicação por canais externos;
- armazenamento de arquivos e mídia;
- lógica de negócio do CRM.

## Princípios

- o frontend nunca decide acesso sensível;
- toda sessão precisa ser validada no backend;
- tokens de curta duração devem ser preferidos;
- segredos e refresh tokens não podem ser expostos ao cliente;
- cada sessão deve ser rastreável por dispositivo e tenant;
- falhas de autenticação devem ser observáveis e auditáveis.

## Funções centrais

- autenticar credenciais;
- criar sessão;
- validar sessão;
- renovar acesso;
- revogar sessão;
- iniciar recuperação;
- confirmar recuperação;
- verificar e-mail;
- registrar MFA;
- validar MFA;
- conectar OAuth;
- desconectar provedor;
- listar dispositivos confiáveis.

## Relação com a plataforma

- **Cloudflare Workers**: expõem endpoints de auth e orquestram requests;
- **D1**: armazena usuários, sessões, fatores e auditoria;
- **Durable Objects**: podem coordenar sessões de curta duração e serialização de eventos de login;
- **Queues**: tratam notificações e eventos assíncronos de autenticação;
- **Communication Hub**: envia e-mails de confirmação, reset e alertas;
- **Authorization**: consome o contexto autenticado e aplica políticas.

## Critério de adoção

Identity deve ser implementado como serviço próprio desde o início, porque todo o restante da plataforma depende dele. Qualquer atalho aqui compromete segurança, rastreabilidade e escalabilidade do sistema.
