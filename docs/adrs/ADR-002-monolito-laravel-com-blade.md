# ADR-002: Monólito Laravel com telas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Relações:** nenhuma declarada aqui; a [ADR-007](ADR-007-api-rest-com-versao-na-url.md) depende desta.

## Contexto e problema

Três clínicas parceiras começariam a usar o sistema em produção no começo de julho de 2019. O prazo de três meses era inegociável, porque a primeira mensalidade contava a partir de julho. O time tinha duas pessoas desenvolvendo, Rafael Lima e Juliana Prado, e o escopo era de formulários e listagens.

## Opções consideradas

1. **Monólito em PHP com Laravel, telas renderizadas no servidor em Blade**: o time dominava a stack e já tinha entregado projetos assim.
2. **Back-end em Node com uma SPA em React**: descartada porque ninguém do time tinha experiência real com a combinação e o prazo não comportava a curva de aprendizado.

## Decisão

Construir um monólito em Laravel com telas em Blade, sem front-end separado. A ata registra três motivos: domínio da stack, falta de prazo para aprender outra ou manter dois projetos (API e front) e telas sem necessidade de interface muito dinâmica.

O código confirma a escolha antes e depois da reunião: `c5c258bd3a` cria o projeto em Laravel 5.8 e `92b00f0e34` remove o front-end do esqueleto ("vamos de blade puro"), ambos em 2019-04-01. A data adotada é a da ata, onde a decisão é declarada com motivos e alternativa.

## Consequências

### Positivas

- O MVP entrou no ar para as três parceiras em 2019-07-01, dentro do prazo (Slack #arquitetura).
- Um só projeto para manter, sem build de JavaScript (`docs/ARQUITETURA.md`, "Visão geral").
- Quando o app do paciente surgiu, a API entrou no mesmo monólito, em `routes/api.php` (`e75f6080ff`).

### Negativas

- Em 2021, quando o app do paciente precisou de dados, não havia API nenhuma: "hoje tudo é Blade, né?" (Beatriz, Slack #arquitetura, 2021-02-17). Ela teve de ser criada.
- A ata reconhece o limite: pode fazer sentido rever a decisão "se houver app ou front mais rico". As fontes não registram essa revisão.

## Evidências

- **Commits:** `c5c258bd3a` (2019-04-01), `92b00f0e34` (2019-04-01), `5a498bb8a9` (2019-04-04, layout base do painel), `e75f6080ff`.
- **Arquivos:** `composer.json`, `resources/views/layouts/painel.blade.php`, `routes/web.php`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md`, seções 1 e 2; `docs/ARQUITETURA.md`; `contexto/slack/arquitetura.md`, 2019-07-01 09:00 e 2021-02-17 10:02.
