# API Contracts

Este diretório define contratos estáveis para as APIs da plataforma Gestão Aprovada OS.

## Objetivo

Garantir que cada endpoint e cada operação exposta pela plataforma tenha:

- propósito claro;
- entrada e saída bem definidas;
- regras explícitas de autenticação e autorização;
- compatibilidade entre versões;
- comportamento observável, testável e documentado.

## Princípios

- API-first.
- Contratos explícitos antes de implementação.
- Mudanças incompatíveis exigem nova versão ou estratégia de migração.
- Nenhum cliente deve depender de comportamento implícito.
- O contrato é a fonte de verdade para frontend, mobile, automações e integrações.

## Estrutura de um contrato

Cada contrato deve documentar:

- nome do endpoint ou operação;
- método HTTP ou tipo de operação;
- descrição funcional;
- autenticação e autorização necessárias;
- parâmetros de entrada;
- payload de resposta;
- erros possíveis;
- eventos produzidos;
- exemplos reais;
- compatibilidade e versão;
- considerações de observabilidade.

## Áreas cobertas

- autenticação e sessão;
- tenant e organização;
- CRM;
- conversas e mensagens;
- comunicação externa;
- IA e ações assistidas;
- dashboards e visualizações;
- workflow e automações;
- auditoria e rastreabilidade;
- configuração e preferências.

## Regras de versão

- Evitar quebrar contratos existentes.
- Se a mudança for incompatível, criar nova versão do contrato.
- Documentar sempre a versão atual e a anterior quando relevante.
- Mudanças de contrato devem ter impacto refletido em testes.

## Relação com o sistema

Os contratos de API servem como base para:

- Workers;
- frontend web;
- PWA;
- mobile;
- integrações externas;
- automações;
- agentes de IA;
- contratos de evento;
- testes de integração.

## Critério de adoção

Todo recurso que expuser interação externa deve passar por este padrão de documentação antes da implementação. Se uma funcionalidade não cabe em um contrato claro, ela ainda não está pronta para entrar na plataforma.
