# ADR-015: WhatsApp pela Cloud API como canal principal, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Relações:**
  - amends [ADR-005](ADR-005-sms-via-twilio-para-lembretes.md)
  - depends on [ADR-006](ADR-006-interface-de-canal-para-lembretes.md)

## Contexto e problema

O WhatsApp era pedido pelas clínicas desde 2020 e foi adiado na [ADR-005](ADR-005-sms-via-twilio-para-lembretes.md). Em 2023, um piloto com 40 clínicas em julho e agosto mostrou as faltas caindo de 18% para 11%. O SMS custava caro por mensagem e era muito menos lido.

## Opções consideradas

1. **WhatsApp direto na Cloud API da Meta, com SMS de fallback**: um template aprovado e uma chamada HTTP por lembrete.
2. **WhatsApp por um BSP** (provedor intermediário): dois foram olhados. Descartados porque cobram em cima do que a Meta já cobra e porque seria "mais um intermediário guardando dado de paciente" (Juliana).
3. **Ficar só no SMS**: descartada. "O SMS é o 18% do piloto" (Rafael).

## Decisão

Usar o WhatsApp como canal principal em todas as clínicas, direto na Cloud API, e manter o SMS como fallback. O WhatsApp só vai para o paciente com `aceita_whatsapp` marcado. Sem o aceite, ou se o envio falhar, sai SMS.

**O que muda na [ADR-005](ADR-005-sms-via-twilio-para-lembretes.md):** o SMS deixa de ser o canal único e passa a ser o segundo da cadeia. O Twilio continua como provedor.

## Consequências

### Positivas

- Queda das faltas de 18% para 11% nas clínicas do piloto.
- Entrou como mais uma implementação de `CanalLembrete`, quase sem mexer no job ([ADR-006](ADR-006-interface-de-canal-para-lembretes.md)).
- Sem intermediário entre a Horalis e a Meta com acesso a dados de pacientes.

### Negativas

- O canal exige o aceite do paciente, que precisou de um campo novo no cadastro (`e1dc55ffc4`).
- O texto depende de um template aprovado pela Meta.
- O sistema passou a manter dois provedores externos de envio.
- O e-mail deixou de ser uma opção de configuração: a lista de canais ficou só com WhatsApp e SMS (`16d93d2f5c`). A classe foi apagada em `5b4aca3d61`, sem motivo registrado.

## Needs Input

- **Needs Input:** o piloto é de julho e agosto de 2023, mas o primeiro código de WhatsApp no repositório é de 2023-09-05 (`174d1ba217`). Falta saber com que implementação o piloto rodou.
- **Needs Input:** falta saber quais BSPs foram avaliados e a que preço.

## Evidências

- **Commits:** `174d1ba217` (2023-09-05), `e1dc55ffc4` (2023-09-06), `16d93d2f5c` (2023-09-12), `0e38e8f2dd` (2023-09-19, testes), `5b4aca3d61` (2023-12-05).
- **Arquivos:** `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `config/lembretes.php`.
- **Rastros:** `contexto/slack/geral.md`, 2023-09-12 10:00 a 10:32; `contexto/slack/arquitetura.md`, 2020-03-10.
