# Context Builder

## Objetivo

Definir a camada responsável por montar o contexto útil para a AI Platform em cada interação, tarefa ou automação.

## Papel no sistema

O Context Builder reúne apenas o que é necessário para a tarefa atual, respeitando tenant, permissões, escopo e custo.

## Responsabilidades

- selecionar sinais relevantes;
- combinar dados de eventos, CRM, conversas, tarefas e documentos;
- reduzir ruído e duplicação;
- preparar contexto para modelos, ferramentas e renderização declarativa;
- registrar a origem do contexto entregue à IA;
- manter limites claros de tamanho, frescor e confiabilidade;
- priorizar fontes com maior valor operacional.

## Não escopo

O Context Builder não deve:

- buscar tudo indiscriminadamente;
- substituir o banco de dados ou o Event Bus;
- ignorar regras de autorização;
- enviar contexto desnecessário;
- misturar dados de tenants diferentes;
- inventar dados que não existam em fontes reais.

## Regras de design

- Cada contexto deve ter objetivo explícito.
- O contexto deve ser o menor possível para cumprir a tarefa.
- Fontes devem ser rastreáveis.
- Resumos e extrações devem poder ser refeitos se necessário.
- O builder deve favorecer previsibilidade e baixo custo.
- O contexto final deve ser estável o suficiente para testes e auditoria.

## Estrutura sugerida

Cada contexto pode incluir:

- tenant;
- usuário;
- papel e permissões;
- objetivo da tarefa;
- histórico recente;
- entidades relacionadas;
- sinais derivados;
- ferramentas permitidas;
- limites de uso;
- fontes consultadas;
- nível de confiança dos sinais.

## Integração com o sistema

- **Identity**: identifica o solicitante.
- **Authorization**: limita o que pode ser enviado.
- **Tenant**: delimita o universo de dados.
- **Event Bus**: fornece fatos recentes.
- **CRM**: fornece relacionamento comercial.
- **Communication Hub**: fornece histórico de mensagens.
- **Renderer**: recebe contextos para montar respostas declarativas.

## Uso no Gestão Aprovada OS

O Context Builder deve servir para:

- respostas do copiloto;
- resumos de conversa;
- sugestões de ação;
- geração de dashboards e cards;
- automações assistidas;
- buscas semânticas e tarefas de RAG.

## Observabilidade

Toda construção de contexto relevante deve registrar:

- tenant;
- tarefa ou intenção;
- fontes utilizadas;
- volume de contexto;
- tempo de montagem;
- custo estimado;
- resultado final entregue ao modelo ou ferramenta.

## Critério de adoção

O Context Builder é essencial desde o início, mas sua implementação deve seguir o princípio de contexto mínimo suficiente para evitar custo, latência e ruído desnecessários.
