# KV

## Objetivo

Definir o uso do Cloudflare KV como camada de leitura rápida, cache distribuído e armazenamento simples de dados não críticos para consistência forte.

## Papel no sistema

O KV será usado quando a plataforma precisar de:

- leitura rápida em múltiplas regiões;
- cache de configurações e preferências;
- dados derivados que podem ser reconstruídos;
- redução de latência para consultas repetidas;
- chaves de curta ou média duração com acesso simples.

## Quando usar

Usar KV quando o objetivo principal for acesso rápido e distribuição global.

Casos típicos:

- preferências do usuário;
- configurações por tenant;
- feature flags;
- cache de rotas, temas ou branding;
- chaves de sessão auxiliares;
- dados derivados para evitar recomputação.

## Quando não usar

Não usar KV como banco transacional principal.

Evitar KV quando:

- o dado precisar de consistência forte imediata;
- houver escrita concorrente frequente;
- o fluxo exigir consultas relacionais;
- a informação não puder ser eventualmente consistente;
- o volume de escrita for alto e crítico.

## Regras de design

- O KV deve ser tratado como cache ou armazenamento derivado.
- O estado principal deve continuar em D1, Durable Objects ou outro mecanismo apropriado.
- Dados críticos nunca devem depender exclusivamente do KV.
- Mudanças importantes em KV devem poder ser reconstruídas a partir de eventos ou fonte de verdade primária.

## Integração com o sistema

- **Workers**: leem e atualizam dados simples no edge.
- **D1**: permanece como fonte de verdade para dados transacionais.
- **Event Bus**: publica mudanças que podem invalidar ou reescrever entradas no KV.
- **Communication Hub**: pode usar KV para preferências de notificação e roteamento leve.
- **Renderer**: pode usar KV para temas, layouts e metadados de apresentação.

## Observabilidade

Toda leitura ou escrita importante deve ser rastreável com:

- tenant;
- chave lógica;
- origem da mudança;
- timestamp de atualização;
- motivo da invalidação ou preenchimento.

## Critério de adoção

Adotar KV somente quando a plataforma se beneficiar claramente de baixa latência e simplicidade operacional, sem comprometer o contrato de consistência do sistema.
