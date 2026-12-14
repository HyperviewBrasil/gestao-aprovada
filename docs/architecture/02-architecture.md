# Arquitetura

A plataforma será organizada em camadas e domínios independentes, com comunicação orientada a eventos.

## Camadas principais

### 1. Experience Layer
Inclui PWA, Android, web e componentes de renderização conversacional.

### 2. Application Layer
Orquestra casos de uso, valida permissões e coordena chamadas entre serviços internos.

### 3. Domain Layer
Contém regras de negócio, entidades, serviços de domínio, eventos e políticas.

### 4. Infrastructure Layer
Contém integrações externas, banco de dados, fila, storage, auth provider e mensageria.

## Serviços fundamentais

- Identity Service
- Authorization Service
- Tenant Service
- Event Bus
- Communication Hub
- AI Platform
- Renderer Engine
- CRM Core
- Analytics Engine
- Workflow Engine

## Regras arquiteturais

- nenhum módulo deve acessar outro módulo por importação direta de infraestrutura compartilhada sem contrato
- toda integração externa deve passar por uma interface ou adaptador
- todo fluxo assíncrono deve ser representado por evento
- todo dado crítico deve ser auditável
- todo tenant deve ser resolvido antes de qualquer consulta de negócio

## Decisão de plataforma

Cloudflare será o backend principal no MVP, usando:

- Workers
- D1
- R2
- Durable Objects
- Queues
- AI Gateway

## Resultado esperado

O sistema deve poder crescer sem reescrita estrutural, preservando contratos e isolamento de responsabilidades.
