# ADR-007: API REST com a versão na URL

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - depends on [ADR-002](ADR-002-monolito-laravel-com-blade.md)

## Contexto e problema

Em fevereiro de 2021, Rafael e Beatriz fecharam o escopo do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até ali, tudo era Blade, e o app precisava de uma API.

O contrato tinha uma restrição forte: "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada" (Beatriz).

## Opções consideradas

1. **REST com a versão na URL (`/api/v1`)**: visível no log, simples de rotear, e no app é só a URL base.
2. **REST com a versão no header**: Marcos perguntou se não seria mais "correto". Beatriz concordou que "até seria", mas a URL ganhou pela praticidade.
3. **GraphQL**: era o plano registrado em `docs/ARQUITETURA.md` em 2019 ("consumindo uma API GraphQL"). Não aparece na discussão de 2021.

**Needs Input:** falta saber por que o plano de GraphQL foi abandonado. Nenhuma fonte trata da mudança.

## Decisão

Expor uma API REST dentro do mesmo monólito, em `routes/api.php`, com a versão na URL. Uma mudança que quebre o contrato vira `/api/v2`, e a v1 continua no ar até os pacientes atualizarem o app.

## Consequências

### Positivas

- A v1 continuou servindo o app: em 2023-08-01, Beatriz registra que o app 3.0 "continua usando /api/v1, não precisou de v2".
- A atualização para o Laravel 10, em 2023, não mudou nada na API para fora (Slack, 2023-07-05).

### Negativas

- Contratos antigos precisam continuar funcionando enquanto houver app desatualizado. É o custo aceito na própria proposta.
- Painel e API compartilham o mesmo deploy: no incidente de 2022-04-12, os dois tiveram erro 500 juntos (postmortem, "Impacto").

## Evidências

- **Commits:** `e75f6080ff` (2021-03-04, prefixo `v1`), `c1f87bc663` (2021-03-09), `5d1b376bcf` (2021-03-11), `b2673615d8` (2021-03-17).
- **Arquivos:** `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`.
- **Rastros:** `contexto/slack/arquitetura.md`, 2021-02-17 10:00 a 10:30, 2023-07-05 e 2023-08-01; `docs/ARQUITETURA.md`, "Próximos passos"; `docs/postmortems/2022-04-12-deploy-travado.md`.
