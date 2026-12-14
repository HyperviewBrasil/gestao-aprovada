# Memory

## Objetivo

Definir a camada de memória da AI Platform do Gestão Aprovada OS, responsável por preservar sinais úteis de curto e longo prazo para melhorar contexto, personalização, continuidade e consistência das respostas.

## Papel no sistema

A memória não substitui a fonte de verdade do domínio. Ela organiza informação derivada para uso assistido pela IA, respeitando tenant, permissões e escopo.

## Tipos de memória

- memória de curto prazo: contexto da interação atual;
- memória de médio prazo: resumos operacionais e preferências temporárias;
- memória de longo prazo: sinais persistentes aprovados para uso recorrente;
- memória derivada: informações reconstruídas a partir de eventos, documentos e interações.

## Responsabilidades

- armazenar preferências úteis;
- manter resumos de conversas e interações;
- registrar sinais de contexto relevantes;
- alimentar recomendações e continuidade de atendimento;
- reduzir repetição de informações já conhecidas;
- permitir retomada segura de contexto.

## Não escopo

A memória não deve:

- virar banco de dados genérico da plataforma;
- guardar tudo sem critério;
- contornar permissões;
- substituir o Event Bus, o CRM ou o banco transacional;
- expor conteúdo sensível sem autorização.

## Regras de design

- Toda memória deve ter origem, escopo e finalidade claros.
- Preferências e resumos devem ser versionáveis quando fizer sentido.
- Memória persistente deve ser aprovada por regras de política e contexto.
- O sistema deve poder descartar memória obsoleta ou incorreta.
- A memória deve ser consultável e auditável.

## Estrutura sugerida

Cada item de memória deve considerar:

- tenant;
- sujeito ou entidade relacionada;
- tipo de memória;
- origem;
- confiança;
- expiração ou validade;
- política de uso;
- timestamp de atualização.

## Integração com o sistema

- **Identity**: identifica o usuário que interage.
- **Authorization**: define o que pode ser lido ou usado.
- **Tenant**: delimita o espaço da memória.
- **Event Bus**: fornece fatos para compor memória derivada.
- **CRM**: alimenta contexto comercial e histórico de relacionamento.
- **Communication Hub**: fornece contexto de conversas e follow-ups.
- **Renderer**: pode exibir memórias e resumos aprovados em cards, painéis ou timelines.

## Uso no Gestão Aprovada OS

A memória deve servir para:

- continuidade de atendimento;
- personalização de respostas;
- resumos de conversas e reuniões;
- acompanhamento de preferências do usuário;
- apoio a decisões assistidas;
- redução de contexto repetido em fluxos longos.

## Observabilidade

Toda leitura ou escrita de memória relevante deve registrar:

- tenant;
- usuário ou agente;
- item afetado;
- origem;
- finalidade;
- resultado;
- tempo de execução.

## Critério de adoção

A Memory deve ser implementada desde o início, mas com disciplina forte: apenas sinais úteis, aprovados e rastreáveis devem ser persistidos. Isso evita ruído, custos desnecessários e perda de confiança na IA.
