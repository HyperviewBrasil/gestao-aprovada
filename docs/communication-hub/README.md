# Communication Hub

Serviço central para envio e recebimento de comunicações.

## Papel

Nenhum módulo deve chamar provedores externos diretamente. Todos os módulos usam o Communication Hub para enviar notificações e mensagens.

## Canais

- e-mail
- WhatsApp
- Instagram
- SMS
- push
- webhooks
- telegram
- discord

## Provedores

Cada canal pode ter múltiplos provedores implementando a mesma interface.
