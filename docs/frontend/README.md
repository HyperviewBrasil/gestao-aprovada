# Frontend

## Objetivo

Definir a camada oficial de interface do Gestão Aprovada OS com foco em altíssima performance, consistência visual e experiência desktop e mobile-first.

## Stack oficial

A interface principal da plataforma deve ser construída exclusivamente com:

- Nuxt 4
- Vue 3
- Nuxt UI
- Tailwind CSS v4
- TypeScript
- Nitro
- Vite

## Regra obrigatória

Toda geração, alteração ou sugestão de layout, componente ou tela deve seguir primeiro os MCPs oficiais do Nuxt e do Nuxt UI antes de produzir código ou estrutura visual.

## Princípios de layout

- Desktop first para a experiência principal do CRM e dos painéis operacionais.
- Mobile first para todos os componentes, garantindo adaptação real em telas pequenas.
- Interface declarativa e consistente entre web, PWA e mobile.
- Nenhum layout deve depender de HTML livre quando houver componente oficial equivalente.
- A performance deve ser tratada como requisito arquitetural, não como otimização posterior.

## Regras de performance

A implementação deve priorizar:

- SSR quando fizer sentido;
- streaming;
- islands quando aplicável;
- lazy loading;
- suspense;
- code splitting;
- tree shaking;
- auto imports;
- cache no Nitro;
- virtualização de listas;
- imagens e fontes otimizadas.

## Design system

Todo layout deve usar:

- tokens de design;
- CSS variables;
- dark mode;
- light mode;
- escala de espaçamento;
- escala tipográfica;
- estados de interação previsíveis.

## Componentes preferenciais

O projeto deve privilegiar componentes oficiais do Nuxt UI sempre que existirem equivalentes para a necessidade visual e funcional.

## Responsividade

Todo componente deve nascer responsivo e touch-friendly.

A interface deve prever:

- navegação simplificada no mobile;
- drawers e bottom sheets quando apropriado;
- atalhos de teclado no desktop;
- command palette e busca universal;
- painéis laterais e múltiplas colunas no desktop.

## Critério de adoção

Nenhum novo padrão de interface deve ser criado sem antes verificar o MCP do Nuxt e o MCP do Nuxt UI. A regra padrão do projeto é reutilizar componentes oficiais, manter a interface leve e preservar máxima performance.
