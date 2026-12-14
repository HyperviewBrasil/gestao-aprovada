# Decisions / ADRs

Este diretório registra as decisões arquiteturais do Gestão Aprovada OS.

## Objetivo

Manter um histórico claro de escolhas técnicas, alternativas avaliadas e consequências aceitas para que o projeto evolua sem perder contexto.

## Quando registrar uma decisão

Registrar um ADR quando a escolha afetar pelo menos um destes pontos:

- arquitetura do sistema;
- modelo de dados;
- contratos de API ou eventos;
- segurança;
- desempenho;
- escalabilidade;
- experiência de desenvolvimento;
- custo operacional;
- compatibilidade entre versões.

## Estrutura sugerida de um ADR

Cada decisão deve documentar:

- contexto do problema;
- alternativas consideradas;
- decisão tomada;
- justificativa;
- consequências positivas;
- consequências negativas ou trade-offs;
- data;
- status;
- referências para arquivos relacionados.

## Convenções

- Usar numeração sequencial (`ADR-0001`, `ADR-0002`, ...).
- Manter cada ADR pequeno, objetivo e rastreável.
- Se uma decisão mudar, registrar novo ADR em vez de reescrever silenciosamente o histórico.
- Vincular ADRs aos contratos, diagramas e documentação impactados.

## Exemplos de temas que merecem ADR

- escolha do Cloudflare como infraestrutura principal;
- adoção de Better Auth;
- estratégia de multi-tenant;
- uso de Event Bus;
- contratos de Renderer declarativo;
- estratégia de IA com tool calling;
- particionamento entre D1, R2, KV e Durable Objects.

## Relação com o projeto

Os ADRs são a memória técnica do produto. Eles reduzem ambiguidade, ajudam o Codex a seguir a direção certa e permitem que novas pessoas entendam rapidamente por que certas decisões foram tomadas.

## Critério de adoção

Qualquer decisão que altere uma dependência arquitetural, um contrato central ou uma escolha irreversível deve virar ADR antes da implementação ou no mesmo momento da mudança.