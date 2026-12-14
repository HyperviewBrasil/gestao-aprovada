# Architecture

Este documento concentra a visão de alto nível da plataforma Gestão Aprovada.

## Princípios

- multi-tenant por padrão
- event-driven por padrão
- comunicação desacoplada
- IA como copiloto, não como atalho para lógica de negócio
- interfaces declarativas para chat e dashboards
- segurança por isolamento, auditoria e autorização explícita

## Domínios principais

- identidade
- autorização
- tenant
- event bus
- communication hub
- CRM
- IA
- renderer
- analytics
- workflow

## Decisão arquitetural central

A plataforma deve ser tratada como um Business Operating System (BOS), onde o CRM é apenas um módulo entre vários serviços de negócio.
