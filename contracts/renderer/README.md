# Renderer Contracts

Este diretório define os contratos estáveis para a interface declarativa da plataforma Gestão Aprovada OS.

## Objetivo

Garantir que toda resposta estruturada consumida pelo Renderer tenha:

- formato previsível;
- componentes bem definidos;
- compatibilidade entre versões;
- comportamento observável e testável;
- independência entre lógica de negócio e camada visual.

## Princípios

- O Renderer consome estruturas declarativas, não HTML livre.
- A IA pode sugerir a interface, mas não controla diretamente o DOM.
- Componentes devem ser explicitamente versionados quando houver risco de quebra.
- O contrato precisa funcionar em web, PWA e mobile com a mesma semântica.
- O contrato visual deve ser estável o suficiente para suportar evolução sem quebrar telas antigas.

## Estrutura de um contrato

Cada contrato deve documentar:

- nome do componente ou payload;
- tipo de componente;
- propriedades obrigatórias e opcionais;
- variantes visuais;
- eventos disparados pelo usuário;
- dados necessários para renderização;
- fallback quando dados não estiverem disponíveis;
- compatibilidade e versão;
- limitações de layout ou responsividade;
- observabilidade da interação.

## Áreas cobertas

- chat e rich text;
- cartões e KPIs;
- tabelas e listas;
- gráficos e dashboards;
- calendário e agenda;
- kanban e pipelines;
- formulários e ações;
- painéis pessoais e compartilháveis;
- modais, drawers e componentes de ação;
- estados vazios, loading e erro;
- composição de layouts responsivos.

## Regras de versão

- Evitar remover propriedades existentes sem versão nova.
- Mudanças de componente devem respeitar consumidores antigos.
- Componentes novos devem nascer com documentação de fallback.
- Atualizações visuais não podem quebrar o contrato sem migração planejada.
- Mudanças de semântica visual exigem compatibilidade controlada.

## Relação com o sistema

Os contratos do Renderer servem como base para:

- respostas da AI Platform;
- dashboards do CRM;
- visualizações de conversas;
- páginas do tenant;
- automações assistidas;
- web, PWA e mobile;
- previews e componentes de design system.

## Critério de adoção

Qualquer interface que dependa de composição dinâmica deve ser descrita primeiro aqui, antes de virar implementação concreta.

## Exemplo de responsabilidade contratual

Se a IA precisar exibir uma lista de clientes atrasados, o contrato deve informar:

- qual componente será usado;
- quais campos a lista precisa;
- qual comportamento esperar em caso de dado ausente;
- como a ação do usuário volta para o sistema;
- como essa interação é auditada.
