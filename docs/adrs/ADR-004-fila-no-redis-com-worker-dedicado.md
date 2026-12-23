# ADR-004: Fila no Redis com worker dedicado

- **Status:** Accepted
- **Data:** 2020-02-12
- **Relações:**
  - relates to [ADR-006](ADR-006-interface-de-canal-para-lembretes.md)
  - relates to [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)

## Contexto e problema

Os lembretes saíam por um comando síncrono, chamado pelo cron a cada 10 minutos, com uma conexão SMTP por e-mail. Em fevereiro de 2020, a Clínica Movimento reclamou de lembretes duplicados e até triplicados. No log, uma execução levou 14 minutos: a seguinte começava antes de a anterior acabar, e as duas pegavam os mesmos agendamentos.

## Opções consideradas

1. **Fila no Redis com worker em processo separado**: leve, exige subir um serviço novo.
2. **Só `withoutOverlapping` no agendamento**: resolveria a duplicação, mas não o tempo, e os lembretes atrasariam. Entrou como complemento, não como solução.
3. **Fila com driver `database`**: a mais fácil de subir. Descartada porque o worker faria polling e lock o tempo todo em um PostgreSQL já apertado, e pela dúvida de em qual schema a tabela ficaria.
4. **Amazon SQS**: descartada porque a empresa não estava na AWS. "Se um dia a gente for pra lá a gente revê."

## Decisão

Usar o Redis como fila, com um worker dedicado. O comando agendado passa a só selecionar e despachar, com um job por lembrete, `EnviarLembreteAgendamento`, na fila `notificacoes`. Uma trava em cache por agendamento evita despachar o mesmo lembrete duas vezes (`8142e75d0b`).

## Consequências

### Positivas

- O comando agendado passou de 14 minutos para 3 segundos (Slack, 2020-02-17).
- Nenhuma reclamação de duplicados no dia seguinte à entrada em produção (Slack, 2020-02-18).
- No incidente de 2022-04-12, os jobs falhos ficaram no Redis e puderam ser reprocessados (postmortem, "O que funcionou").
- A mesma infraestrutura de Redis serviu depois às sessões ([ADR-011](ADR-011-sessoes-no-redis.md)).

### Negativas

- O sistema passou a ter dois componentes a mais para operar: o Redis e o worker (`e4cf1d529e`).
- Job e worker precisam de limites de tempo coerentes entre si. Em março de 2024, com o timeout do job em 120 s e o do worker no padrão de 60 s, jobs ficaram presos e alguns lembretes se repetiram. O ajuste está em `83763e2beb`.

## Needs Input

- **Needs Input:** a empresa migrou para a AWS em 2021 ([ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)) e manteve o Redis. Falta saber se o SQS chegou a ser reavaliado, como combinado em 2020.

## Evidências

- **Commits:** `e4cf1d529e` (2020-02-12), `2fb26b9ebb` (2020-02-13), `d79772dcc2` (2020-02-17), `8142e75d0b` (2020-02-27), `83763e2beb` (2024-03-12).
- **Arquivos:** `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `config/queue.php`, `docker-compose.yml`.
- **Rastros:** `contexto/slack/arquitetura.md`, 2020-02-11 a 2020-02-18 e 2024-03-12; `docs/postmortems/2022-04-12-deploy-travado.md`.
