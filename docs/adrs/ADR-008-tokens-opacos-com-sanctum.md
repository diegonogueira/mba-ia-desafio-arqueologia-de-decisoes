# ADR-008: Autenticação da API com tokens opacos do Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - amended by [ADR-013](ADR-013-tabelas-unicas-com-tenant-id.md)
  - depends on [ADR-007](ADR-007-api-rest-com-versao-na-url.md)

## Contexto e problema

O app do paciente precisava de autenticação própria, separada da sessão do painel. Uma exigência orientou a conversa: poder derrubar um acesso. "Paciente perde o celular, clínica bloqueia o paciente, como derruba o token?" (Juliana).

## Opções consideradas

1. **Laravel Sanctum, com token opaco guardado no banco**: "revogar é apagar a linha" (Rafael). É oficial do Laravel, uma dependência de terceiro a menos.
2. **JWT com `tymon/jwt-auth`**: proposta inicial de Beatriz, que já conhecia o pacote. Descartada porque o token stateless é difícil de revogar. Blacklist em cache ou token curto com refresh levaria a isto: "aí a gente reinventa sessão em cima de jwt" (Rafael).

## Decisão

Usar o Sanctum, com um token por dispositivo.

No dia seguinte, a equipe definiu que os tokens ficariam no schema de cada clínica. O app mandaria o slug no login e no header `X-Clinica`, e o middleware ajustaria o `search_path` antes do Sanctum.

**O que mudou depois:** a [ADR-013](ADR-013-tabelas-unicas-com-tenant-id.md) desfez essa segunda parte. A tabela de tokens foi para o schema único (`08fab1a32b`) e a clínica passou a ser a do dono do token (`9356b121db`). O slug continua sendo informado no login. O token opaco e o Sanctum continuam valendo.

## Consequências

### Positivas

- Revogar um acesso passou a depender só de apagar uma linha no banco, sem mecanismo extra.
- O pacote é mantido pelo próprio Laravel e acompanhou os upgrades do framework.

### Negativas

- A facilidade de revogar motivou a escolha, mas nenhum código do repositório apaga tokens, nem no histórico. **Needs Input:** falta saber como uma clínica bloqueia hoje um paciente ou um aparelho perdido.
- Com um schema por clínica, a API precisava saber a clínica antes de validar o token, o que criou a dependência do header `X-Clinica` até 2022.

## Evidências

- **Commits:** `4381c6bdf5` (2021-03-02, instala o Sanctum), `e75f6080ff` (2021-03-04, login por token), `08fab1a32b` (2022-06-09), `9356b121db` (2022-07-12).
- **Arquivos:** `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- **Rastros:** `contexto/slack/arquitetura.md`, 2021-02-17 10:20 a 10:30 e 2021-02-18.
