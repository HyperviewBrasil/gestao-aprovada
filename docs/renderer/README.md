# Renderer

O Renderer transforma respostas estruturadas da plataforma em interface visual.

## Responsabilidade

- exibir chat com rich text
- renderizar tabelas, gráficos, cards e dashboards
- suportar estados em tempo real
- padronizar a UI entre web, PWA e mobile

## Regra

A IA não deve gerar HTML livre. Ela deve devolver uma estrutura declarativa consumida pelo Renderer.
