# ADR-006: Interface `CanalLembrete` entre o job e o provedor de envio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:**
  - relates to [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md)

## Contexto e problema

Na mesma conversa em que o SMS foi escolhido ([ADR-005](ADR-005-sms-via-twilio-para-lembretes.md)), Helena avisou: "um dia vai ter WhatsApp, deixa preparado". O job de lembrete montava e enviava o e-mail por conta própria, então cada canal novo exigiria mexer nele.

## Opções consideradas

1. **Interface `CanalLembrete`, com uma implementação por canal**: o job conhece só a interface.
2. **O job chamar o Twilio direto**: descartada por Rafael ao ouvir que o WhatsApp viria.

Uma questão ligada ficou em aberto: quem escolhe o canal. Juliana perguntou se seria a clínica, nas configurações. A resposta foi "por enquanto simples: um canal pra todo mundo, configurado no .env".

## Decisão

O job de lembrete depende da interface `CanalLembrete`, e cada canal é uma implementação dela. O e-mail virou a primeira (`850b301b97`) e o SMS a segunda (`8aad430050`).

## Consequências

### Positivas

- O WhatsApp entrou em 2023 como mais uma implementação, com uma cadeia de fallback que usa a mesma interface. "Quase não mexemos no job" (Marcos, Slack #geral, 2023-09-12).
- "A interface de 2020 se pagou" (Juliana, mesma conversa).
- O driver de log usa a mesma interface no desenvolvimento (`8e6ba6a655`).

### Negativas

- A mensagem passou a ser um texto único para todos os canais. O e-mail perdeu o template próprio, removido no mesmo commit que criou a interface (`850b301b97`).
- A interface de 2020 não bastou para o fallback. Em 2023, ganhou o método `aceita`, que todas as implementações precisaram atender (`16d93d2f5c`).
- A escolha de canal ficou global, sem opção por clínica, como registrado na conversa.

## Evidências

- **Commits:** `850b301b97` (2020-03-10), `8aad430050` (2020-03-12), `8e6ba6a655` (2020-07-08), `16d93d2f5c` (2023-09-12).
- **Arquivos:** `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Jobs/EnviarLembreteAgendamento.php`.
- **Rastros:** `contexto/slack/arquitetura.md`, 2020-03-10 10:22 a 10:30; `contexto/slack/geral.md`, 2023-09-12 10:05 e 10:06.
