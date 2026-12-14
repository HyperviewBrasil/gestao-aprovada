# Event Bus

A plataforma será orientada a eventos.

## Objetivos

- desacoplar módulos
- evitar chamadas síncronas em cadeia
- permitir reprocessamento e retries
- suportar observabilidade e auditoria

## Conceitos

- evento: fato imutável ocorrido no sistema
- consumidor: módulo que reage ao evento
- idempotência: processar o mesmo evento sem efeitos duplicados
- dead letter queue: destino para eventos que falharam repetidamente
