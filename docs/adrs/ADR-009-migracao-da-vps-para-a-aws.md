# ADR-009: Migração da VPS para a AWS com serviços gerenciados

- **Status:** Accepted
- **Data:** 2021-06-07
- **Relações:**
  - relates to [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md)

## Contexto e problema

Desde 2019, a produção rodava em uma única VPS, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor (`docs/ARQUITETURA.md`, "Infraestrutura"). Em 2020, entraram nela o Redis e o worker (`e4cf1d529e`).

A mudança aparece nas fontes já pronta. Em 2021-06-07, Rafael avisa no Slack: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30". No git, o primeiro sinal é a configuração para rodar atrás de um load balancer, em 2021-05-11 (`69b2887b6a`).

**Needs Input:** falta saber qual problema motivou a migração. Há sinais de aperto na VPS em 2020: PostgreSQL "apertado" e SMTP lento à tarde em fevereiro, disco em 85% em maio. Nenhuma fonte os liga a esta decisão, então ficam aqui só como contexto.

## Opções consideradas

1. **AWS com serviços gerenciados** (RDS para o PostgreSQL, ElastiCache para o Redis): a opção adotada.
2. **Needs Input:** falta saber se outras opções foram avaliadas, como permanecer na VPS ou usar outro provedor.

## Decisão

Mover a produção para a AWS, com banco no RDS, Redis no ElastiCache e aplicação e worker rodando lá.

A data adotada é a do aviso, primeiro registro que declara a mudança. **Needs Input:** falta a data em que a migração foi decidida, que é anterior a 2021-05-11.

## Consequências

### Positivas

- A aplicação foi preparada para rodar atrás de um balanceador e ganhou uma segunda instância em agosto de 2021.
- Banco e Redis passaram a ser gerenciados. A DPO registra que o banco na AWS está com criptografia de disco ativada (e-mail de 2022-05-03).
- O script de deploy por SSH, o crontab e a configuração do supervisor saíram do repositório (`cad4e262ae`). Uma semana depois, o compose de desenvolvimento ganhou um contêiner para o agendador (`d93c79ba68`). As fontes não dizem como ele roda em produção.

### Negativas

- Com duas instâncias, o que ficava no disco do servidor deixou de funcionar. Anexos davam 404 e usuários eram deslogados, o que levou às decisões [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md) e [ADR-011](ADR-011-sessoes-no-redis.md).
- O limite de conexões do RDS virou uma preocupação, citada na ata de 2022-05-20.

## Evidências

- **Commits:** `e4cf1d529e` (2020-02-12), `69b2887b6a` (2021-05-11), `cad4e262ae` (2021-06-08), `d93c79ba68` (2021-06-15).
- **Arquivos:** `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`, `scripts/deploy.sh` e `scripts/crontab` (removidos em `cad4e262ae`). A infraestrutura da AWS não está descrita em nenhum arquivo do repositório.
- **Rastros:** `contexto/slack/arquitetura.md`, 2020-05-06, 2021-06-07 e 2021-08-10; `docs/postmortems/2022-04-12-deploy-travado.md`, "Contexto da infraestrutura"; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/atas/2022-05-20-reuniao-tenancy.md`.
