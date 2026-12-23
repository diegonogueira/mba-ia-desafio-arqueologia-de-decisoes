# ADR-005: SMS via Twilio como canal dos lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:**
  - amended by [ADR-015](ADR-015-whatsapp-cloud-api-com-fallback-para-sms.md)
  - depends on [ADR-006](ADR-006-interface-de-canal-para-lembretes.md)

## Contexto e problema

Os lembretes iam só por e-mail. Em 2020-03-10, Helena Duarte relatou conversas com seis clínicas, todas com a mesma queixa: "paciente não lê e-mail". A Odonto Vila Mariana mediu 22% de faltas em fevereiro. As clínicas pediam SMS, e muitas pediam WhatsApp.

## Opções consideradas

1. **SMS por provedor externo (Twilio)**: rápido de fazer, API simples e número brasileiro.
2. **Continuar no e-mail, melhorando texto e horário**: descartada. "O paciente não abre o e-mail, não é questão de horário" (Helena).
3. **WhatsApp oficial**: adiado. "Whatsapp oficial hoje é bem burocrático" (Juliana).

**Needs Input:** as fontes não registram outros provedores de SMS. Falta saber se o Twilio foi comparado com algum concorrente.

## Decisão

Enviar os lembretes por SMS, usando o Twilio. Rafael justificou o provedor externo com "não vou inventar nada" e o Twilio pela API simples e pelo número brasileiro.

O SMS foi o canal único até 2023, quando a [ADR-015](ADR-015-whatsapp-cloud-api-com-fallback-para-sms.md) o tornou alternativa ao WhatsApp. A decisão continua vigente nesse papel.

## Consequências

### Positivas

- O canal entrou em produção em seis dias, primeiro nas três clínicas parceiras (Slack, 2020-03-16).
- Continua no código como segundo canal da cadeia (`config/lembretes.php`).

### Negativas

- O envio tem custo por mensagem. Em 2023, Rafael o descreve como "caro por mensagem" e menos lido que o WhatsApp.
- O envio depende da disponibilidade de um terceiro: em março de 2024, a instabilidade do Twilio deixou jobs presos.

## Needs Input

- **Needs Input:** Helena perguntou o custo por SMS. Marcos respondeu "uns centavos" e prometeu uma planilha, que não está no material exportado. Falta saber o valor considerado na época.

## Evidências

- **Commits:** `8aad430050` (2020-03-12, canal SMS), `ecca671ee9` (2020-03-16, SMS vira o padrão), `16d93d2f5c` (2023-09-12, vira fallback).
- **Arquivos:** `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`.
- **Rastros:** `contexto/slack/arquitetura.md`, 2020-03-10 a 2020-03-16 e 2024-03-12; `contexto/slack/geral.md`, 2023-09-12 10:18.
