# Decisões arquiteturais da Horalis

São 15 ADRs, reconstruídas a partir do código, do histórico do git e dos rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. Catorze estão vigentes, e uma foi substituída. Para ver o sistema de hoje, leia o [HLD](../HLD.md).

Onde nenhuma fonte responde o porquê, a ADR traz a marcação **Needs Input** e diz o que falta saber.

## Linha do tempo

| Nº | Título | Status | Data | O que decidiu |
|---|---|---|---|---|
| 001 | [PostgreSQL como banco de dados](ADR-001-postgresql-como-banco-de-dados.md) | Accepted | 2019-04-01 | Banco relacional único da aplicação. Motivo: Needs Input |
| 002 | [Monólito Laravel com telas em Blade](ADR-002-monolito-laravel-com-blade.md) | Accepted | 2019-04-02 | Um só projeto, sem front-end separado |
| 003 | [Um schema do PostgreSQL por clínica](ADR-003-um-schema-por-clinica.md) | Superseded | 2019-04-02 | Isolamento por schema. Substituída pela 013 |
| 004 | [Fila no Redis com worker dedicado](ADR-004-fila-no-redis-com-worker-dedicado.md) | Accepted | 2020-02-12 | O envio de lembretes sai do cron |
| 005 | [SMS via Twilio como canal dos lembretes](ADR-005-sms-via-twilio-para-lembretes.md) | Accepted | 2020-03-10 | SMS no lugar do e-mail. Emendada pela 015 |
| 006 | [Interface `CanalLembrete`](ADR-006-interface-de-canal-para-lembretes.md) | Accepted | 2020-03-10 | O job não conhece o provedor de envio |
| 007 | [API REST com a versão na URL](ADR-007-api-rest-com-versao-na-url.md) | Accepted | 2021-02-17 | `/api/v1`, dentro do monólito |
| 008 | [Tokens opacos do Sanctum](ADR-008-tokens-opacos-com-sanctum.md) | Accepted | 2021-02-17 | Autenticação do app com revogação simples. Emendada pela 013 |
| 009 | [Migração da VPS para a AWS](ADR-009-migracao-da-vps-para-a-aws.md) | Accepted | 2021-06-07 | RDS e ElastiCache gerenciados. Motivo: Needs Input |
| 010 | [Anexos no S3 com URL temporária](ADR-010-anexos-no-s3-com-url-temporaria.md) | Accepted | 2021-08-10 | Arquivos fora do disco do servidor |
| 011 | [Sessões do painel no Redis](ADR-011-sessoes-no-redis.md) | Accepted | 2021-08-10 | Qualquer instância atende qualquer usuário |
| 012 | [Criptografia de campo e hash do CPF](ADR-012-criptografia-de-campo-e-hash-do-cpf.md) | Accepted | 2022-05-04 | Condição da DPO para unificar os dados |
| 013 | [Tabelas únicas com `tenant_id`](ADR-013-tabelas-unicas-com-tenant-id.md) | Accepted | 2022-05-20 | Substitui a 003 depois do deploy travado |
| 014 | [Evento de mudança de status](ADR-014-evento-de-mudanca-de-status.md) | Accepted | 2022-10-04 | Reações em listeners. Motivo: Needs Input |
| 015 | [WhatsApp com fallback para SMS](ADR-015-whatsapp-cloud-api-com-fallback-para-sms.md) | Accepted | 2023-09-12 | WhatsApp vira o canal principal |

## Relações entre as decisões

As setas saem da ADR que declara a relação. `relates to` vale nos dois sentidos. A ADR-014 não tem relação sustentada pelas fontes e aparece solta.

```mermaid
flowchart LR
    A001["ADR-001<br/>PostgreSQL"]
    A002["ADR-002<br/>Monólito Laravel"]
    A003["ADR-003<br/>Schema por clínica"]
    A004["ADR-004<br/>Fila no Redis"]
    A005["ADR-005<br/>SMS via Twilio"]
    A006["ADR-006<br/>CanalLembrete"]
    A007["ADR-007<br/>API REST v1"]
    A008["ADR-008<br/>Sanctum"]
    A009["ADR-009<br/>AWS"]
    A010["ADR-010<br/>Anexos no S3"]
    A011["ADR-011<br/>Sessões no Redis"]
    A012["ADR-012<br/>Criptografia de campo"]
    A013["ADR-013<br/>tenant_id"]
    A014["ADR-014<br/>Evento de status"]
    A015["ADR-015<br/>WhatsApp"]

    A003 -->|depends on| A001
    A004 <-->|relates to| A006
    A004 <-->|relates to| A009
    A005 -->|depends on| A006
    A007 -->|depends on| A002
    A008 -->|depends on| A007
    A010 -->|depends on| A009
    A010 <-->|relates to| A011
    A011 -->|depends on| A004
    A011 -->|depends on| A009
    A013 ==>|supersedes| A003
    A013 -->|amends| A008
    A013 -->|depends on| A012
    A015 -->|amends| A005
    A015 -->|depends on| A006

    classDef substituida stroke-dasharray: 5 5
    class A003 substituida
```

## Candidatos avaliados que não viraram ADR

A regra dos 3 Es pede que a decisão seja **estrutural** (muda a forma do sistema), **evidente** (dá para ver nas fontes que alguém decidiu) e **estável** (feita para durar). Basta falhar em um para ficar de fora.

| Candidato | Evidência | Qual E falhou |
|---|---|---|
| Busca com Scout e Meilisearch | `a08461fc0c`, `0494bd3dd4`, `8629f57bfa`; reverts `a9de541185`, `307e5646c8`, `c99efbbac1`; Slack #geral, 2023-05-09 a 2023-06-07 | **Estável.** Foi um teste combinado para duas semanas ("é teste. duas semanas e a gente decide") e revertido em 2023-06-06: "não compensou", por ser mais um serviço para manter e com diferença pequena no volume da época |
| Extração do serviço `Disponibilidade` | `e3b22522a2`, `8cd4f7d229` | **Estrutural.** É o caso mais próximo da fronteira. Painel e API passaram a usar a mesma classe, e a API ganhou um 422 para horário fora da agenda. Ainda assim, o commit se declara refatoração, e a mudança reorganiza regras que já existiam, sem alterar containers, dados nem a forma de integrar as partes. A [ADR-014](ADR-014-evento-de-mudanca-de-status.md) também é interna, mas criou um mecanismo novo, no qual outras funcionalidades se apoiam. Nenhum rastro fala da extração |
| Remoção do canal de e-mail | `5b4aca3d61` | **Estrutural.** Apaga uma classe que já não era usada desde `16d93d2f5c`, e a estrutura definida na [ADR-006](ADR-006-interface-de-canal-para-lembretes.md) não muda. O motivo não aparece em nenhum rastro |
| Lembrete síncrono por e-mail, no cron | `2187466d07`; ata de 2019-04-02; Slack #arquitetura, 2019-06-03 | **Estável.** Nasceu provisório ("por enquanto síncrono mesmo, são 3 clínicas"). É o contexto da [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md) |
| Produção em uma VPS | `48fa4b5607`; ata de 2019-04-02 | **Evidente.** A ata só informa a VPS contratada, sem problema nem alternativa em discussão. É o ponto de partida da [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md) |
| Timeout, tentativas e backoff dos jobs | `83763e2beb`; Slack #arquitetura, 2024-03-12 | **Estrutural.** Ajuste de parâmetros da fila que já existia |
| Correção do fuso dos lembretes | `81c99499d3`; Slack #geral, 2022-11-08 | **Estrutural.** Correção de bug. Está nas consequências da [ADR-013](ADR-013-tabelas-unicas-com-tenant-id.md) |
| Upgrades de Laravel e PHP | `5f57d55eba`, `2069974c6e`, `9cae2ef4e8`, `40d1dc920a` | **Estrutural.** Manutenção de versão da stack escolhida na [ADR-002](ADR-002-monolito-laravel-com-blade.md): "nada, só dependência" (Rafael, 2023-07-05) |
| Troca do php-cs-fixer pelo Pint | `d179407307`, `97ab0bf1e9`; Slack #geral, 2023-01-10 | **Estrutural.** Ferramenta de formatação, sem efeito no sistema em execução |
| S3Mock no lugar do MinIO | `23ac85a2d8` | **Estrutural.** Só muda o ambiente de desenvolvimento. A interface S3 é a mesma |
| Contêiner próprio para o scheduler | `d93c79ba68` | **Estrutural.** Muda como o cron é executado, não o que ele faz. Veio uma semana depois da [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md) |
| Sentry | `2bc64ae064` | **Estrutural.** Biblioteca ligada em um só ponto, o tratador de exceções. O motivo não está registrado |
| GraphQL e microsserviço de agenda | `docs/ARQUITETURA.md`, "Próximos passos" | **Evidente.** Eram planos de 2019, nunca implementados. O GraphQL é citado na [ADR-007](ADR-007-api-rest-com-versao-na-url.md) |
