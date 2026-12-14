# Agents

## Objetivo

Definir o papel dos agentes da AI Platform no Gestão Aprovada OS, incluindo sua capacidade de observar contexto, raciocinar sobre tarefas, acionar ferramentas e colaborar com o usuário sem ultrapassar limites de segurança e autorização.

## Papel no sistema

Agentes são componentes especializados da AI Platform. Eles não substituem o backend de domínio nem tomam posse de regras de negócio. Eles atuam como orquestradores assistidos para tarefas como:

- triagem de solicitações;
- resumos operacionais;
- classificação de intenções;
- recomendação de próximos passos;
- execução assistida de fluxos;
- interação com ferramentas controladas;
- geração de ações declarativas para o Renderer.

## Responsabilidades

- interpretar a intenção do usuário;
- selecionar ferramentas adequadas;
- manter o foco no objetivo atual;
- respeitar tenant, contexto e permissões;
- produzir saídas rastreáveis e auditáveis;
- pedir confirmação quando a ação for sensível;
- reduzir esforço manual sem perder controle humano.

## Não escopo

Agentes não devem:

- agir fora do tenant correto;
- ignorar autorização;
- executar ações destrutivas sem confirmação;
- consultar dados sem fonte verificável;
- substituir workflows críticos de negócio;
- inventar estado ou fatos.

## Tipos de agentes

A plataforma pode ter diferentes perfis de agentes, como:

- agente de atendimento;
- agente comercial;
- agente de análise;
- agente de resumo;
- agente de automação;
- agente de suporte interno;
- agente de criação declarativa para UI;
- agente de monitoramento e alerta.

## Regras de design

- Cada agente deve ter um propósito explícito.
- Cada agente deve ter ferramentas permitidas previamente definidas.
- Cada agente deve ter limites de contexto, custo e risco.
- Agentes sensíveis devem exigir confirmação humana em operações críticas.
- O agente deve registrar o motivo das ações executadas.
- O agente não deve improvisar ações sem contrato ou política.

## Estrutura sugerida

Cada agente deve considerar:

- nome;
- propósito;
- tenant ou escopo de atuação;
- ferramentas autorizadas;
- entradas aceitas;
- saídas esperadas;
- política de confirmação;
- limites de custo e latência;
- métricas de sucesso.

## Integração com o sistema

- **Identity**: identifica quem acionou o agente.
- **Authorization**: define o que o agente pode fazer.
- **Tenant**: delimita os dados e o contexto.
- **Event Bus**: alimenta o agente com sinais do sistema.
- **CRM**: fornece contexto comercial e histórico.
- **Communication Hub**: permite interagir com canais externos sob controle.
- **Workflow Engine**: executa etapas coordenadas com persistência.
- **Renderer**: exibe respostas estruturadas e ações sugeridas.

## Uso no Gestão Aprovada OS

Os agentes devem servir para:

- resumir o dia comercial;
- classificar mensagens e leads;
- sugerir follow-up;
- propor automações;
- preparar dashboards explicativos;
- gerar rascunhos de resposta;
- apoiar operação interna com contexto enxuto e confiável.

## Observabilidade

Todo uso relevante de agente deve registrar:

- tenant;
- usuário acionador;
- agente utilizado;
- objetivo;
- ferramentas chamadas;
- resultado;
- custo estimado;
- tempo total;
- necessidade de confirmação ou não.

## Critério de adoção

Agentes devem ser introduzidos progressivamente. Começar com poucos agentes bem definidos e expandir apenas quando houver contrato claro, fonte confiável e valor operacional comprovado.
