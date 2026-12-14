# Memory

## Objetivo

Definir como a AI Platform guarda, recupera e organiza memórias úteis para suporte à decisão, personalização e continuidade de contexto no Gestão Aprovada OS.

## Papel no sistema

A memória é um recurso transversal da AI Platform. Ela não substitui o banco principal nem o Event Bus. Seu papel é armazenar conhecimento resumido, preferências, sinais persistentes e evidências úteis para conversas e automações futuras.

## Tipos de memória

- **Curto prazo**: contexto da interação atual.
- **Médio prazo**: contexto consolidado de uma sessão, conversa ou tarefa.
- **Longo prazo**: preferências, padrões, resumos e sinais persistentes do usuário ou do tenant.
- **Derivada**: informações reconstruíveis a partir de eventos, documentos ou registros oficiais.

## Responsabilidades

- manter resumos relevantes;
- registrar preferências e padrões de uso;
- preservar contexto entre interações;
- apoiar tool calling e RAG;
- evitar repetição desnecessária de contexto;
- permitir recuperação de informações úteis com baixo custo.

## Não escopo

A memória não deve:

- agir como fonte única de verdade para dados transacionais;
- substituir D1, documentos ou eventos oficiais;
- armazenar conteúdo sensível sem política clara;
- acumular contexto irrelevante;
- cruzar tenant ou permissões indevidamente.

## Regras de design

- A memória deve ser segmentada por tenant e, quando necessário, por usuário, conversa ou sessão.
- O conteúdo armazenado deve ser seletivo e resumido.
- Sempre que possível, a memória deve apontar para origem verificável.
- O sistema deve poder limpar, atualizar ou invalidar memórias obsoletas.
- Memórias persistentes precisam ter política de retenção e versionamento quando aplicável.

## Estrutura sugerida

A memória pode organizar-se em blocos como:

- preferências do usuário;
- resumos de conversas;
- contexto comercial;
- sinais de intenção;
- histórico de decisões;
- preferências de interface;
- alertas e observações persistentes;
- referências para documentos e eventos.

## Integração com o sistema

- **Identity**: identifica quem está interagindo.
- **Authorization**: limita o que pode ser memorizado e recuperado.
- **Tenant**: isola dados entre empresas.
- **Event Bus**: alimenta e invalida memória a partir de fatos do sistema.
- **CRM**: fornece contexto comercial resumido.
- **Communication Hub**: injeta sinais de conversa e follow-up.
- **Renderer**: pode exibir memórias como contexto visual ou painéis auxiliares.

## Observabilidade

A memória deve ser observável por:

- quantidade por tenant;
- taxa de uso por tarefa;
- relevância percebida;
- tempo de recuperação;
- custos associados;
- taxa de atualização e invalidação;
- risco de memória obsoleta ou duplicada.

## Critério de adoção

A memória deve ser usada desde o início, mas com disciplina. Memorizar apenas o que é útil para continuidade, produtividade ou personalização. Memória excessiva é ruído; memória seletiva é vantagem.
