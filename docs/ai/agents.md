# Agents

## Objetivo

Definir como a AI Platform deve operar agentes especializados para executar tarefas, orientar fluxos e apoiar usuários de forma controlada, rastreável e segura dentro do Gestão Aprovada OS.

## Papel no sistema

Os agentes são extensões operacionais da AI Platform. Eles não substituem módulos de domínio; eles coordenam tarefas usando contexto, ferramentas, eventos e contratos bem definidos.

## Responsabilidades

- interpretar intenção do usuário;
- planejar passos para tarefas assistidas;
- acionar ferramentas controladas;
- consultar contexto relevante;
- produzir recomendações e rascunhos;
- colaborar com CRM, Communication Hub, Workflow e Renderer;
- registrar atividade para auditoria e melhoria contínua.

## Não escopo

Os agentes não devem:

- agir fora do tenant ou das permissões;
- acessar dados sem mediação;
- alterar contratos de domínio diretamente;
- improvisar ações sem ferramenta ou política;
- substituir fluxos críticos de backend;
- ocultar a origem das decisões assistidas.

## Tipos de agentes

- agente de atendimento;
- agente comercial;
- agente de resumo;
- agente de classificação;
- agente de automação assistida;
- agente de conhecimento;
- agente de suporte ao renderer.

## Regras de design

- Cada agente deve ter objetivo explícito.
- Agentes devem operar com ferramentas permitidas e limites claros.
- Prompts de sistema e instruções devem ser versionados.
- Saídas relevantes devem ser auditáveis e reprocessáveis.
- O comportamento do agente precisa ser previsível e testável.

## Estrutura sugerida

Cada agente pode definir:

- nome;
- propósito;
- escopo;
- ferramentas permitidas;
- entradas esperadas;
- saídas esperadas;
- limites de ação;
- critérios de fallback;
- métricas de qualidade.

## Integração com o sistema

- **Identity**: valida quem invocou o agente.
- **Authorization**: limita o que o agente pode fazer.
- **Tenant**: isola dados e comportamento.
- **Event Bus**: fornece sinais para o agente reagir.
- **CRM**: oferece contexto comercial e ações de follow-up.
- **Communication Hub**: permite enviar e acompanhar mensagens.
- **Workflow**: permite automações assistidas em etapas.
- **Renderer**: exibe respostas, rascunhos e dashboards gerados pelo agente.

## Uso no Gestão Aprovada OS

Os agentes devem ser usados para:

- responder perguntas com contexto;
- resumir conversas e reuniões;
- sugerir próximos passos;
- classificar mensagens e leads;
- gerar rascunhos de comunicação;
- apoiar automações com confirmação humana;
- produzir estruturas declarativas para UI.

## Observabilidade

Toda execução relevante de agente deve registrar:

- tenant;
- usuário solicitante;
- agente acionado;
- objetivo;
- ferramentas usadas;
- fontes consultadas;
- custo estimado;
- resultado;
- tempo de resposta.

## Critério de adoção

Os agentes devem ser introduzidos gradualmente, começando pelos casos com valor operacional claro e baixo risco. Sempre que um agente puder causar impacto em dados ou comunicação, a execução deve ser rastreável, aprovada e limitada por política.
