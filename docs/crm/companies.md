# Companies

## Objetivo

Definir o subdomínio de empresas dentro do CRM do Gestão Aprovada OS, responsável por organizar as organizações com as quais o time comercial se relaciona e relacionar essas organizações a contatos, leads, oportunidades e histórico de atendimento.

## Papel no sistema

A empresa é a unidade corporativa principal usada para consolidar relacionamento comercial, contexto de vendas e histórico de interação.

Ela funciona como um agregador de:

- contatos vinculados;
- oportunidades abertas e fechadas;
- atividades e tarefas;
- reuniões;
- documentos e arquivos;
- conversas omnichannel associadas;
- observações e notas internas;
- indicadores comerciais.

## Responsabilidades

- registrar organizações;
- manter dados cadastrais e de identificação;
- vincular contatos e cargos;
- refletir o histórico comercial de forma consolidada;
- servir como base para pipeline, relatórios e automações;
- permitir segmentação por porte, setor, origem e estágio.

## Entidades principais

- nome corporativo;
- nome fantasia;
- documento fiscal ou identificador;
- site;
- setor;
- porte;
- localização;
- contatos associados;
- status comercial;
- origem;
- tags;
- observações;
- proprietário interno;
- tenant.

## Regras de design

- Uma empresa pode ter múltiplos contatos.
- Uma empresa pode ter múltiplas oportunidades ao longo do tempo.
- O histórico deve permanecer mesmo após encerramento de negociações.
- Empresas devem ser pesquisáveis e deduplicáveis.
- O registro deve ser associado ao tenant correto.
- A IA pode sugerir enriquecimento, mas não substituir controle humano.

## Fluxo esperado

1. Uma empresa é criada manualmente ou a partir de um lead.
2. O sistema tenta identificar duplicidade.
3. Contatos e oportunidades são vinculados.
4. Conversas e reuniões são associadas.
5. O Event Bus publica CompanyCreated, CompanyUpdated e eventos correlatos.
6. A AI Platform pode sugerir classificação, enriquecimento ou próximo passo.
7. O Renderer exibe listas, cards, timeline e visão consolidada.

## Integração com outros módulos

- **Identity**: valida usuário e sessão.
- **Authorization**: limita leitura e edição.
- **Tenant**: garante isolamento.
- **Event Bus**: propaga eventos de criação, atualização e vínculo.
- **Communication Hub**: associa mensagens e follow-ups.
- **AI Platform**: sugere dados faltantes e resumo de contexto.
- **Renderer**: exibe cards, listas, detalhamento e indicadores.

## Critério de adoção

O subdomínio de empresas deve ser um pilar do CRM e precisa estar pronto antes de fluxos avançados de automação ou classificação, porque ele sustenta o contexto corporativo do relacionamento comercial.
