# Deployment

## Objetivo

Definir como o Gestão Aprovada OS é implantado na Cloudflare com foco em simplicidade operacional, segurança, previsibilidade e evolução gradual.

## Papel no sistema

O deployment é a camada que conecta o código, a documentação, os ambientes e a infraestrutura Cloudflare em um fluxo de entrega contínua controlado.

## Ambientes

A plataforma deve considerar, no mínimo:

- desenvolvimento local;
- preview;
- staging;
- produção.

Cada ambiente deve possuir:

- configuração explícita;
- variáveis isoladas;
- segredos separados;
- logs e telemetria próprios;
- regras de acesso compatíveis com o risco do ambiente.

## Estratégia de deploy

- Workers devem ser implantados de forma incremental e reversível sempre que possível.
- Mudanças estruturais devem ser validadas em preview antes de produção.
- Serviços de dados e estado devem respeitar a ordem de migração documentada.
- O deploy não deve misturar mudança de contrato com mudança de comportamento sem rastreio.

## Fluxo recomendado

1. Alterar documentação e contratos.
2. Atualizar código e testes.
3. Validar localmente.
4. Publicar em ambiente de preview.
5. Revisar comportamento real.
6. Promover para staging.
7. Promover para produção.

## Regras de operação

- Nenhuma alteração crítica deve ir direto para produção sem validação.
- Mudanças em contratos de evento ou API exigem compatibilidade planejada.
- Segredos nunca devem ser armazenados no código.
- Cada ambiente deve poder ser reproduzido com configuração equivalente.
- Rollback deve ser possível sem decisão improvisada.

## Relação com a plataforma Cloudflare

- **Workers**: são o principal alvo de deploy.
- **D1**: pode exigir migrações controladas.
- **Durable Objects**: podem demandar ajustes de versão e migração de estado.
- **Queues**: exigem atenção à compatibilidade dos consumidores.
- **R2**: precisa de estratégias de retenção e limpeza quando aplicável.
- **AI Gateway**: requer configuração de roteamento e observabilidade alinhada ao ambiente.

## Observabilidade do deploy

Cada entrega deve registrar:

- versão ou commit;
- ambiente;
- responsável;
- serviços afetados;
- horário;
- resultado;
- rollback, se houver.

## Critério de adoção

O processo de deployment deve ser simples o suficiente para o MVP, mas já preparado para crescer para um fluxo robusto com revisão, aprovação e automação de entrega.
