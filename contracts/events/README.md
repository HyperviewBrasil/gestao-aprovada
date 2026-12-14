# Event Contracts

Este diretório define os contratos estáveis dos eventos da plataforma Gestão Aprovada OS.

## Objetivo

Padronizar a comunicação entre módulos por meio de eventos versionados, explícitos e auditáveis.

## Princípios

- todo evento representa um fato ocorrido no sistema;
- eventos não devem carregar lógica de negócio;
- consumidores devem ser idempotentes sempre que possível;
- mudanças de contrato exigem versionamento;
- payloads devem ser pequenos, claros e rastreáveis.

## Estrutura esperada

Cada contrato de evento deve documentar:

- nome do evento;
- versão;
- descrição;
- produtor;
- consumidores esperados;
- payload;
- campos obrigatórios;
- campos opcionais;
- regras de compatibilidade;
- exemplos;
- critérios de validação.

## Categorias

- eventos de domínio;
- eventos de integração;
- eventos de infraestrutura;
- eventos de observabilidade.

## Relação com o sistema

Os contratos de eventos servem de base para:

- Event Bus;
- Queues;
- workflows;
- Communication Hub;
- AI Platform;
- CRM;
- auditoria;
- analytics.

## Regra de manutenção

Nenhum evento deve ser alterado sem atualização deste diretório e sem considerar compatibilidade com consumidores existentes.
