# ADR-011: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - depends on [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md)
  - depends on [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)
  - relates to [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md)

## Contexto e problema

A sessão do painel ficava em arquivo, no disco de cada servidor. Com a segunda instância no ar, a reclamação era de "gente sendo deslogada do nada". A causa: "trocou de instância, perdeu a sessão" (Juliana, 2021-08-10).

## Opções consideradas

1. **Sessão no Redis**: usa a conexão que já existia, no ElastiCache. "Sessão é só SESSION_DRIVER=redis" (Rafael).
2. **Manter em arquivo e voltar a uma instância**: usada como paliativo no mesmo dia.

**Needs Input:** as fontes não registram outras opções. Falta saber se afinidade de sessão no balanceador ou sessão no banco foram cogitadas.

## Decisão

Guardar as sessões no Redis, "no mesmo movimento" da ida dos anexos para o S3.

## Consequências

### Positivas

- Qualquer instância atende qualquer usuário. As duas instâncias voltaram ao balanceador (Slack, 2021-08-18).
- Nenhum componente novo: o Redis já existia por causa da fila.

### Negativas

- O Redis passou a acumular papéis. Além da fila, guarda as sessões e, desde o mesmo commit, também o cache (`4e96d46f73`).

## Needs Input

- **Needs Input:** o commit `4e96d46f73` também muda o driver padrão de cache de arquivo para Redis. A conversa só trata da sessão. Falta saber se a mudança do cache foi decidida pelo mesmo motivo.

## Evidências

- **Commits:** `4e96d46f73` (2021-08-17).
- **Arquivos:** `config/session.php`, `config/cache.php`, `.env.example`.
- **Rastros:** `contexto/slack/arquitetura.md`, 2021-08-10 10:46 a 11:13 e 2021-08-18; `docs/postmortems/2022-04-12-deploy-travado.md` ("Redis gerenciado (ElastiCache) para fila e sessões").
