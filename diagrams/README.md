# Diagramas

Este diretório reúne os diagramas arquiteturais e de fluxo do Gestão Aprovada OS.

## Objetivo

Manter uma representação visual consistente da plataforma para apoiar:

- entendimento da arquitetura;
- comunicação entre times;
- revisão técnica;
- onboarding de novos desenvolvedores;
- documentação de decisões críticas;
- alinhamento entre documentação e implementação.

## Tipos de diagramas

- contexto do sistema;
- containers;
- componentes;
- sequência;
- fluxo de eventos;
- integração com serviços externos;
- implantação;
- estados de processo;
- jornadas de usuário;
- contratos visuais do Renderer quando necessário.

## Princípios

- Diagramas devem ser simples o suficiente para ler rápido.
- Cada diagrama deve responder a uma pergunta específica.
- Evitar misturar muitos domínios no mesmo desenho.
- Sempre manter o diagrama alinhado com a documentação escrita.
- Se o comportamento mudar, o diagrama também deve mudar.
- Quando houver conflito entre texto e diagrama, o diagrama deve ser corrigido ou o texto deve ser atualizado.

## Padrão recomendado

Cada diagrama deve documentar:

- objetivo;
- escopo;
- entidades envolvidas;
- fluxos principais;
- dependências;
- observações relevantes;
- data ou referência de versão quando útil;
- relação com contratos e decisões associadas.

## Relação com o sistema

Os diagramas servem de apoio para:

- arquitetura base;
- Cloudflare;
- identidade;
- autorização;
- tenant;
- event bus;
- communication hub;
- CRM;
- IA;
- renderer;
- workflows;
- deployment;
- contratos e ADRs.

## Critério de adoção

Sempre que uma explicação textual ficar ambígua, o diagrama correspondente deve existir ou ser atualizado.
