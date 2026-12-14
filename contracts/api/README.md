# API Contracts

Este diretório define contratos estáveis para APIs da plataforma Gestão Aprovada OS.

## Objetivo

Garantir que cada endpoint da plataforma tenha:

- propósito claro;
- entrada e saída bem definidas;
- regras de autenticação e autorização;
- compatibilidade entre versões;
- comportamento observável e testável.

## Princípios

- API-first.
- Contratos explícitos antes de implementação.
- Mudanças incompatíveis exigem nova versão ou estratégia de migração.
- Nenhum cliente deve depender de comportamento implícito.

## Estrutura de um contrato

Cada contrato deve documentar:

- nome do endpoint ou operação;
- método ou tipo de operação;
- parâmetros de entrada;
- payload de resposta;
- erros possíveis;
- autorização necessária;
- eventos produzidos;
- exemplos reais;
- compatibilidade e versão.

## Áreas cobertas

- autenticação e sessão;
- tenant e organização;
- CRM;
- conversas e mensagens;
- comunicação externa;
- IA e ações assistidas;
- dashboards e visualizações;
- workflow e automações.

## Regras de versão

- Evitar quebrar contratos existentes.
- Se a mudança for incompatível, criar nova versão do contrato.
- Documentar sempre a versão atual e a anterior quando relevante.

## Relação com o sistema

Os contratos de API servem como base para:

- Workers;
- frontend web;
- PWA;
- mobile;
- integrações externas;
- automações e agentes.
