# Identity Service

Responsável por autenticação, cadastro, recuperação de senha, sessões, MFA e integração com provedores externos.

## Requisitos

- login por e-mail e senha
- recuperação de senha
- verificação de e-mail
- sessões por dispositivo
- revogação remota de sessão
- suporte a OAuth social e corporativo
- suporte a passkeys no roadmap

## Regra principal

O frontend nunca decide autorização. Toda sessão deve ser validada no backend antes de qualquer ação sensível.
