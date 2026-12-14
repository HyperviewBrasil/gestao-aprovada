# AI Gateway

## Objetivo

Definir o uso do Cloudflare AI Gateway como camada de observabilidade, roteamento, auditoria e controle de custo para chamadas de modelos de IA no Gestão Aprovada OS.

## Papel no sistema

O AI Gateway será o ponto central para padronizar o tráfego entre a plataforma e provedores de IA externos ou internos.

Ele não substitui o motor de IA do produto. Ele organiza, mede e controla as chamadas.

## Quando usar

Usar AI Gateway quando a plataforma precisar de:

- rastrear chamadas a modelos;
- comparar custo por tenant, usuário ou domínio de uso;
- aplicar políticas de roteamento entre provedores;
- obter logs e métricas unificados;
- centralizar retries e fallback de modelos;
- auditar prompts, respostas e uso agregado.

## Quando não usar

Não usar AI Gateway como camada para lógica de negócio.

Evitar AI Gateway quando:

- o problema for puramente local e não envolver modelo externo;
- não houver necessidade de observabilidade ou controle central;
- a chamada de IA for experimental, sem impacto operacional;
- o fluxo não justificar governança adicional.

## Responsabilidades

- aplicar roteamento de requests para provedores de IA;
- registrar metadados de uso;
- padronizar correlação de chamadas;
- ajudar a controlar custo por tenant;
- facilitar fallback entre modelos;
- apoiar políticas de segurança e governança.

## Integração com o GA OS

O AI Gateway será consumido principalmente por:

- **AI Platform**: orquestração de agentes, memória, tool calling e planejamento;
- **Renderer**: quando uma resposta de IA precisar gerar componentes declarativos;
- **Communication Hub**: quando a IA produzir resumos, sugestões ou classificações para atendimento;
- **Workflow Engine**: quando automações acionarem ações assistidas por modelos;
- **Analytics**: quando houver necessidade de métricas de uso de IA.

## Regras de uso

- Nenhuma chamada de IA deve sair da plataforma sem rastreabilidade mínima.
- O tenant deve ser sempre preservado no contexto da requisição.
- O request precisa carregar um identificador de correlação.
- Os dados observados pelo gateway devem respeitar privacidade e escopo de autorização.
- O gateway não deve armazenar segredos da aplicação em texto puro.

## Observabilidade

Registrar por chamada, quando aplicável:

- tenant;
- usuário;
- agente ou funcionalidade origem;
- provedor;
- modelo;
- latência;
- status;
- custo estimado;
- quantidade de tokens ou métrica equivalente disponível.

## Padrões de integração

- Requisições de IA devem passar por um adaptador de aplicação.
- O adaptador escolhe o provedor, o modelo e o contexto.
- O gateway recebe a chamada já contextualizada e retorna dados para o adaptador.
- O adaptador interpreta a resposta e decide se a saída gera texto, evento, ferramenta ou componente visual.

## Critério de adoção

Adotar AI Gateway desde o início do uso de modelos em produção, porque o custo de não observar as chamadas costuma crescer muito mais rápido do que o custo de instrumentar a camada corretamente.
