# ADR-003: Um schema do PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Relações:**
  - superseded by [ADR-013](ADR-013-tabelas-unicas-com-tenant-id.md)
  - depends on [ADR-001](ADR-001-postgresql-como-banco-de-dados.md)

## Contexto e problema

O sistema guardaria dados de saúde de pacientes de várias clínicas, que a LGPD trata como sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica para outra.

## Opções consideradas

1. **Um schema por clínica (`clinica_<slug>`)**: as mesmas tabelas em cada schema, e a aplicação aponta para o schema certo em cada requisição.
2. **Banco único com coluna `clinica_id`**: descartada pelo risco de vazamento, porque "basta uma consulta sem o filtro para mostrar dados de outra clínica".

## Decisão

Isolar cada clínica em um schema próprio. Um middleware identificava a clínica pelo usuário logado e trocava o `search_path` da conexão (`7a4da6ad5a`). O comando `tenants:migrate` aplicava as migrations em todos os schemas (`797ec444b3`).

A decisão valeu até 2022, quando a [ADR-013](ADR-013-tabelas-unicas-com-tenant-id.md) a substituiu. O código foi removido em `827b1b71a4` (2022-06-28).

## Consequências

### Positivas

- Com schemas separados, "uma consulta esquecida não enxerga outra clínica" (ata do kickoff).
- A separação dava proteção "de graça" aos dados sensíveis, nas palavras da DPO em 2022-05-03.

### Negativas

- As migrations passaram a exigir um comando próprio, que Rafael já antecipava no kickoff.
- O tempo de migration cresceu com o número de clínicas: uns 10 minutos com cerca de 60 clínicas em 2020 e cerca de 5h30 com 380 em 2022-04-12.
- Durante o deploy, schemas migrados e não migrados conviviam com o código novo. No incidente de 2022, todas as 380 clínicas tiveram erro em algum momento.
- A tabela de tokens da API também ficou no schema da clínica, o que obrigou o app a informar a clínica antes da autenticação (ver [ADR-008](ADR-008-tokens-opacos-com-sanctum.md)).

## Divergência entre fontes

- `docs/ARQUITETURA.md` diz que o isolamento por schema "foi a orientação do advogado da empresa".
- A ata do kickoff diz que o advogado recomendou o isolamento mais forte viável, e que o schema por clínica foi a forma decidida na reunião.

**Fonte adotada:** a ata. Ela foi escrita no dia da reunião por quem participou e separa a recomendação jurídica da escolha técnica. O documento de arquitetura é posterior e resume as duas coisas em uma.

## Evidências

- **Commits:** `3b304c1a01` (2019-05-06), `7a4da6ad5a` (2019-05-08), `797ec444b3` (2019-05-10), `47031f49b5` (2019-05-17), `827b1b71a4` (2022-06-28, remoção).
- **Arquivos (já removidos do HEAD):** `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3; `docs/ARQUITETURA.md`, "Banco de dados e clínicas"; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`.
