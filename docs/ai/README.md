# AI Platform

A plataforma de IA do Gestão Aprovada OS é responsável por transformar dados, eventos e documentos em ações, explicações e interfaces úteis para o usuário.

## Objetivo

A IA deve atuar como copiloto da plataforma, não como substituta da lógica de negócio.

Ela precisa:

- responder perguntas com base em dados reais do sistema;
- resumir conversas, reuniões e atividades;
- sugerir próximos passos;
- criar automações assistidas;
- acionar ferramentas com segurança;
- gerar componentes de interface declarativos quando necessário;
- respeitar tenant, permissões e contexto de uso.

## Papel no sistema

A AI Platform é um serviço transversal. Ela não pertence a um único módulo.

Ela pode ser usada por:

- CRM;
- Communication Hub;
- Event Bus;
- Renderer;
- Workflow Engine;
- Analytics;
- Knowledge Base;
- Tenant Admin.

## Responsabilidades

A AI Platform deve cuidar de:

- construção de contexto;
- roteamento de modelos;
- memória de curto e longo prazo;
- tool calling;
- RAG;
- sumarização;
- classificação;
- geração de recomendações;
- geração de estruturas para renderização de UI;
- controle de custo e latência.

## Não escopo

A AI Platform não deve:

- assumir controle de permissões;
- acessar dados sem mediação de serviços ou ferramentas;
- substituir o backend de domínio;
- armazenar tudo sem estratégia;
- responder fora do tenant ou das permissões do usuário;
- expor prompts e segredos sensíveis.

## Componentes principais

- **Context Builder**: monta o contexto útil para cada consulta ou ação.
- **Memory**: guarda preferências, resumos e sinais persistentes relevantes.
- **RAG**: busca conhecimento em documentos, conversas e artefatos.
- **Tool Calling**: permite que o modelo acione ações controladas.
- **Model Router**: escolhe o modelo mais adequado para cada tarefa.
- **Guardrails**: aplica regras, limites e validações.
- **Prompt Library**: armazena instruções base por caso de uso.
- **Cost Controller**: acompanha custo por tenant, recurso e fluxo.

## Princípios de uso

### IA como assistente

A IA deve apoiar o usuário, não tomar decisões sem política ou ferramenta adequada.

### Dados com origem verificável

Toda resposta importante deve poder apontar para fontes reais: conversa, evento, documento, tarefa, relatório ou ferramenta.

### Contexto mínimo suficiente

Não enviar contexto demais quando menos já resolve. O custo e a latência importam.

### Ferramentas antes de improviso

Quando houver uma ação clara no sistema, a IA deve usar ferramenta adequada em vez de inventar uma resposta abstrata.

### Segurança por design

Toda ação da IA deve respeitar tenant, sessão, escopo e permissões.

## Casos de uso

- responder perguntas de negócio;
- resumir leads, oportunidades e conversas;
- sugerir follow-up comercial;
- classificar mensagens;
- extrair entidades de texto;
- gerar dashboards explicativos;
- criar rascunhos de respostas;
- propor automações;
- gerar componentes declarativos para o Renderer.

## Integração com o sistema

- **Identity**: valida quem está pedindo a ação.
- **Authorization**: define o que pode ser feito.
- **Tenant**: delimita o universo de dados.
- **Event Bus**: fornece sinais e fatos do sistema.
- **Communication Hub**: envia e recebe mensagens com apoio da IA.
- **CRM**: alimenta contexto comercial.
- **Renderer**: converte intenções da IA em UI declarativa.
- **D1 / R2**: armazenam dados persistidos e artefatos.

## Métricas principais

- custo por tenant;
- custo por tarefa;
- latência de resposta;
- taxa de acerto por tipo de tarefa;
- uso de ferramentas;
- taxa de fallback;
- volume de contexto enviado;
- sucesso de recuperação de conhecimento.

## Critério de adoção

A AI Platform deve ser adotada desde o início, mas com disciplina: somente fluxos com retorno claro, rastreabilidade e integração segura devem acionar modelos. O custo precisa ser observado desde o MVP.
