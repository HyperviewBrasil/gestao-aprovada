# Hyperdrive

## Objetivo

Definir quando usar Cloudflare Hyperdrive para conectar a plataforma a um banco PostgreSQL externo com menor latência, melhor pooling e integração eficiente com Workers.

## Papel no sistema

Hyperdrive será uma ponte de infraestrutura, não a fonte de verdade principal do MVP.

Ele será usado quando a plataforma precisar acessar um PostgreSQL externo com:

- pooling mais eficiente;
- menor overhead de conexão;
- integração controlada com Workers;
- read models ou sistemas legados já existentes;
- transição gradual entre D1 e bancos externos.

## Quando usar

Usar Hyperdrive quando houver uma necessidade real de conectar Cloudflare Workers a um PostgreSQL fora do ecossistema Cloudflare.

Casos típicos:

- integração com banco legado existente;
- read replica externa;
- migração progressiva de uma base PostgreSQL;
- serviços externos que ainda não foram portados para D1.

## Quando não usar

Não usar Hyperdrive como desculpa para manter complexidade desnecessária.

Evitar Hyperdrive quando:

- o MVP puder ser resolvido com D1;
- o sistema não depender de PostgreSQL externo;
- houver risco de aumentar o acoplamento com infraestrutura herdada sem benefício claro.

## Regras de design

- Hyperdrive deve ser tratado como adaptador de integração.
- O domínio da aplicação não deve depender diretamente de detalhes do banco externo.
- O acesso via Hyperdrive deve passar por camada de aplicação e repositórios.
- Toda dependência externa precisa ter contratos, timeouts e fallback definidos.

## Integração com o sistema

- **Workers**: consomem o pool e executam queries controladas.
- **D1**: continua sendo a opção padrão do MVP para dados transacionais simples.
- **Event Bus**: deve continuar publicando eventos de domínio sem depender do banco externo.
- **Communication Hub**: não depende de Hyperdrive, mas pode consumi-lo em cenários de integração legada.

## Observabilidade

Toda operação via Hyperdrive deve registrar:

- origem da consulta;
- tenant;
- motivo do uso do banco externo;
- tempo de resposta;
- falhas de conexão e retry.

## Critério de adoção

Hyperdrive só deve entrar em cena quando a equipe precisar conectar um PostgreSQL externo com clareza arquitetural e ganho operacional real.
