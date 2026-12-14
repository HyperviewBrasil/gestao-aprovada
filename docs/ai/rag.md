# RAG

## Objetivo

Definir a camada de Retrieval-Augmented Generation da AI Platform do Gestão Aprovada OS, responsável por buscar conhecimento relevante antes de formular respostas, recomendações ou ações.

## Papel no sistema

O RAG complementa o modelo com informação verificável vinda de fontes autorizadas, reduzindo alucinação e melhorando consistência contextual.

## Responsabilidades

- localizar conhecimento relevante;
- selecionar fontes confiáveis;
- combinar trechos úteis com o contexto da tarefa;
- respeitar tenant, permissões e escopo;
- manter rastreabilidade das fontes utilizadas;
- permitir respostas baseadas em documentos, eventos, conversas e artefatos do sistema.

## Não escopo

O RAG não deve:

- virar busca genérica sem política;
- ignorar autorização;
- misturar informações de tenants diferentes;
- substituir o banco de domínio;
- inventar conteúdo ausente nas fontes.

## Regras de design

- Toda recuperação deve ser explicável.
- Fontes devem ser priorizadas por relevância e confiabilidade.
- O contexto recuperado deve ser o menor possível para cumprir a tarefa.
- O sistema deve poder repetir a busca com a mesma política para validação.
- Documentos e sinais recuperados devem ter origem identificável.

## Estrutura sugerida

Cada processo RAG pode considerar:

- tenant;
- objetivo da tarefa;
- tipo de fonte;
- fonte consultada;
- prioridade;
- recência;
- confiança;
- trecho recuperado;
- motivo da seleção;
- limites de uso.

## Fontes possíveis

- documentos de produto;
- contratos;
- eventos;
- conversas;
- notas;
- atividades;
- reuniões;
- dashboards;
- arquivos armazenados;
- respostas anteriores aprovadas.

## Integração com o sistema

- **Identity**: valida o usuário que solicita a busca.
- **Authorization**: limita o que pode ser recuperado e exposto.
- **Tenant**: isola o universo consultado.
- **Event Bus**: fornece fatos e mudanças recentes.
- **CRM**: fornece contexto comercial e histórico de relacionamento.
- **Communication Hub**: fornece contexto de mensagens e follow-ups.
- **Renderer**: pode exibir fontes e trechos em painéis, cards ou linhas de contexto.

## Uso no Gestão Aprovada OS

O RAG deve servir para:

- responder perguntas com base em dados reais;
- resumir documentação ou histórico;
- apoiar decisões assistidas;
- recuperar contexto de conversas e reuniões;
- alimentar copilotos e agentes;
- justificar recomendações com fontes rastreáveis.

## Observabilidade

Toda busca relevante deve registrar:

- tenant;
- consulta ou intenção;
- fontes consultadas;
- resultados encontrados;
- tempo de busca;
- custo estimado;
- uso efetivo do contexto recuperado.

## Critério de adoção

O RAG deve ser adotado desde o início, mas com disciplina forte: apenas fontes autorizadas, úteis e rastreáveis devem entrar no fluxo. Isso protege custo, qualidade e confiança do copiloto.
