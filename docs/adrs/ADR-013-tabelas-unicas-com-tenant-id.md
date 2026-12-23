# ADR-013: Tabelas únicas com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Relações:**
  - supersedes [ADR-003](ADR-003-um-schema-por-clinica.md)
  - amends [ADR-008](ADR-008-tokens-opacos-com-sanctum.md)
  - depends on [ADR-012](ADR-012-criptografia-de-campo-e-hash-do-cpf.md)

## Contexto e problema

Em 2022-04-12, uma migration simples precisou passar por 380 schemas e levou cerca de 5h30, em horário comercial. Enquanto isso, clínicas ainda não migradas recebiam erro 500. O postmortem pediu a reavaliação do modelo de multi-tenancy.

Na reunião de 2022-05-20, Rafael definiu os dois problemas que qualquer opção teria de resolver:

1. o tempo de migration cresce com o número de clínicas (a previsão era passar de 600 até o fim de 2023);
2. durante o deploy, parte das clínicas fica no schema novo e parte no antigo.

## Opções consideradas

1. **Schema único com `tenant_id` e escopo global na aplicação**: a migration roda uma vez só, e o estado misto deixa de existir.
2. **Manter um schema por clínica, com migrations em paralelo**: cairia para perto de 50 minutos em um teste, mas o tempo continuaria crescendo e o estado misto também.
3. **Um banco por clínica**: pioraria a migração e a gestão de conexões.
4. **Schema único com Row Level Security**: a variável de sessão conflita com o pool de conexões, com risco de uma requisição herdar a clínica da anterior, e ninguém do time dominava RLS.

## Decisão

Unificar as tabelas das clínicas em um schema só, com `tenant_id`. A trait `BelongsToTenant` aplica um escopo global nos models, e um middleware identifica a clínica pelo usuário logado ou pelo token. A migração só começaria com a criptografia de campos em produção ([ADR-012](ADR-012-criptografia-de-campo-e-hash-do-cpf.md)).

A janela em produção foi concluída no sábado, 2022-06-25, "contagens batendo em todas as tabelas" (Slack, 2022-06-27).

## Consequências

### Positivas

- A migration passa a rodar uma vez, qualquer que seja o número de clínicas, com o `php artisan migrate` normal.
- O deploy deixa de ter clínicas em estados diferentes.
- O custo de infraestrutura caiu. A ata trata isso como efeito colateral, não como motivo.

### Negativas

- A separação física deixa de existir. Uma consulta fora do escopo global pode trazer dados de outra clínica. A mitigação combinada foi ter testes de isolamento (`f61f6057e1`) e revisão obrigatória.
- O filtro só age quando há uma clínica no contexto da requisição. Comandos e jobs rodam sem esse contexto e precisam filtrar por conta própria (`app/Tenancy/TenantScope.php`).
- Os tokens do app não foram copiados na migração, e os pacientes precisaram entrar de novo (aviso do próprio comando de cópia, `f60eb60863`).
- A reescrita do comando de lembretes na unificação (`827b1b71a4`) passou a comparar horários em UTC. Os lembretes saíram 3 horas adiantados até a correção de 2022-11-08 (`81c99499d3`).

## Divergência entre fontes

O motivo aparece de duas formas:

- **Economia:** em 2023-10-17, no #geral, Helena diz que "a unificação do banco foi pra economizar no RDS", e Thiago responde "sim, a conta caiu bastante depois disso".
- **Deploy:** a ata de 2022-05-20 aponta o tempo de migration e o estado misto. Sobre o custo, registra que "**não foi motivo da escolha**".

**Fonte adotada:** a ata. Ela é do dia da decisão, foi escrita com os participantes e nega a versão da economia de forma explícita. O postmortem, também de 2022, confirma a origem do problema. A mensagem de 2023 é uma lembrança de 17 meses depois. Helena não consta entre os participantes da reunião, e a resposta de Thiago confirma que a conta caiu, não que esse era o objetivo.

Há também uma diferença entre plano e código. A ata previa que os jobs carregassem o `tenant_id` no payload, mas `827b1b71a4` removeu esse campo, e o job recebe só o id do agendamento. **Needs Input:** falta saber por que o plano mudou.

## Evidências

- **Commits:** `396964c118` (2022-06-07), `e75b0d0be1` (2022-06-08), `08fab1a32b` (2022-06-09), `f60eb60863` (2022-06-14), `f61f6057e1` (2022-06-21), `827b1b71a4` (2022-06-28), `9356b121db` (2022-07-12), `81c99499d3` (2022-11-08).
- **Arquivos:** `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- **Rastros:** `contexto/atas/2022-05-20-reuniao-tenancy.md`; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md`, 2022-06-27; `contexto/slack/geral.md`, 2022-11-08 e 2023-10-17.
