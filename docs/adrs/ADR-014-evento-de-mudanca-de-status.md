# ADR-014: Evento de domínio para a mudança de status do agendamento

- **Status:** Accepted
- **Data:** 2022-10-04
- **Relações:** nenhuma.

## Contexto e problema

Até outubro de 2022, os controllers do painel e da API alteravam o status do agendamento e salvavam, sem avisar outras partes do sistema. O commit `8aad4ed19f` muda isso: a troca passa por um método do model, que dispara o evento `AgendamentoStatusAlterado`.

**Needs Input:** falta saber qual necessidade motivou a mudança. O commit não traz explicação, e nenhum rastro menciona o evento.

## Opções consideradas

1. **Evento de domínio com listeners**: a opção adotada, visível no código.
2. **Needs Input:** falta saber se houve alternativas, como chamar cada reação direto nos controllers.

## Decisão

Toda mudança de status feita pelo painel ou pela API passa por `alterarStatus`, que salva e dispara `AgendamentoStatusAlterado`. As reações ficam em listeners registrados em um só lugar, o `EventServiceProvider`.

## Consequências

As fontes não trazem avaliação do time sobre os efeitos. Os itens abaixo são o que o código e o histórico permitem observar.

### Positivas

- Dois listeners entraram sem mudança nos controllers: o registro da mudança no log (`9c5c3ab1cb`, dois dias depois) e a marcação das entradas da lista de espera como avisadas (`3f249420ac`, 2023-11-14). Este segundo grava a data e uma linha no log, sem enviar mensagem.

### Negativas

- O efeito de uma troca de status deixou de ser visível no ponto que a chama. É preciso consultar o `EventServiceProvider` para saber o que acontece.
- Os listeners não vão para a fila: rodam na mesma requisição que muda o status.

## Evidências

- **Commits:** `8aad4ed19f` (2022-10-04), `9c5c3ab1cb` (2022-10-06), `3f249420ac` (2023-11-14).
- **Arquivos:** `app/Events/AgendamentoStatusAlterado.php`, `app/Models/Agendamento.php`, `app/Providers/EventServiceProvider.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php`.
- **Rastros:** nenhum.
