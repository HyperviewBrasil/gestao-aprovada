# Codex Prompts

Este diretório reúne instruções e padrões de trabalho para o Codex e para qualquer agente de desenvolvimento que opere sobre o repositório `gestao-aprovada`.

## Objetivo

Garantir que qualquer geração ou alteração de código siga o mesmo raciocínio arquitetural da plataforma, respeitando os contratos, a divisão por domínios e o modelo operacional do GA OS.

## Princípios

- Ler a documentação antes de implementar.
- Preferir pequenos passos com validação contínua.
- Não inferir comportamento que não esteja documentado.
- Não misturar regras de negócio com camada de infraestrutura.
- Não quebrar contratos sem atualização explícita da documentação.
- Não introduzir dependências não justificadas pelo contexto do projeto.

## Tipos de prompts

- arquitetura e revisão de decisões;
- backend e serviços;
- frontend web e PWA;
- mobile e renderer;
- Cloudflare e infraestrutura;
- contratos e integração;
- testes e validação;
- segurança e observabilidade.

## Estrutura recomendada de cada prompt

Cada prompt deve conter, quando aplicável:

- objetivo;
- contexto do sistema;
- restrições técnicas;
- arquivos de referência;
- contratos envolvidos;
- regras de implementação;
- critérios de qualidade;
- critérios de aceite.

## Regras de uso

- O prompt deve ser específico o suficiente para orientar a implementação.
- O prompt deve apontar para documentação existente no repositório.
- O prompt deve evitar linguagem ambígua.
- O prompt deve refletir o estado atual dos contratos e da arquitetura.

## Exemplos de categorias futuras

- `architect.md`
- `backend.md`
- `frontend.md`
- `cloudflare.md`
- `database.md`
- `security.md`
- `review.md`
- `tests.md`

## Relação com o projeto

Os prompts apoiam a evolução da plataforma em todos os níveis:

- documentação;
- implementação;
- revisão;
- automação;
- refatoração;
- manutenção.

## Critério de adoção

Se uma tarefa puder ser executada com apoio de contexto documentado, ela deve ser guiada por um prompt apropriado antes de virar código.
