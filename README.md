# Arqueologia de Decisões: Horalis

Reconstrução das decisões arquiteturais da Horalis, de 2019 a 2025, e retrato da arquitetura de hoje. A base foi o que o repositório permite provar: código, histórico do git e rastros.

O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md).

## Por onde começar

| Ordem | Arquivo | O que você encontra |
|---|---|---|
| 1 | [`docs/adrs/README.md`](docs/adrs/README.md) | Linha do tempo, grafo de relações e candidatos descartados |
| 2 | [`docs/adrs/`](docs/adrs/) | As 15 ADRs. As mais densas são a [013](docs/adrs/ADR-013-tabelas-unicas-com-tenant-id.md), com a divergência sobre o motivo, e a [003](docs/adrs/ADR-003-um-schema-por-clinica.md), que ela substitui |
| 3 | [`docs/HLD.md`](docs/HLD.md) | O sistema como está no HEAD, com os riscos |
| 4 | [`docs/c4/`](docs/c4/) | Diagramas [C1](docs/c4/horalis-c1.puml), [C2](docs/c4/horalis-c2.puml) e [C3](docs/c4/horalis-c3.puml) em PlantUML |

Quem só precisa entender o sistema atual pode ir direto ao HLD. Ele leva às ADRs vigentes.

## Ferramentas de IA

| Ferramenta | Papel |
|---|---|
| Claude Code com Claude Opus 5.6 | Condução da investigação, escrita das ADRs, do índice, do HLD, dos diagramas e deste README, e execução das verificações |
| Subagente com Claude Sonnet | Rascunho independente: mapeou as decisões e escreveu quatro ADRs sem ver a lista principal, como contraprova |
| Dois subagentes com Claude Opus 5.6 | Revisão: um conferiu as ADRs contra as fontes, outro conferiu HLD e C4 contra o código |
| Plugins `adrs-management` e `diagrams-generator` da Full Cycle | Ponto de partida dos prompts. Não foram executados como plugin: o gerador de ADRs foi adaptado para o formato pedido, e do gerador de C4 vieram as convenções dos arquivos PlantUML |

O plano, com a lista de ADRs e de descartes, foi aprovado antes de qualquer arquivo ser escrito.

## Como o trabalho foi organizado

1. **Rastros primeiro.** Começou pelo `contexto/LEIA-ME.md`, que avisa que o material é incompleto e escrito de memória. Depois vieram atas, e-mail, Slack, documento de 2019 e postmortem.
2. **Histórico em seguida.** A lista completa de commits foi cruzada com os rastros. Cada decisão ganhou um commit que a prova e, quando havia, um rastro que a explica. O diff serviu para confirmar o que a mensagem do commit dizia.
3. **Triagem.** Cada candidato passou pela regra dos 3 Es. O que falhou foi para a lista de descartados, com o motivo.
4. **Código do HEAD.** A leitura do código veio antes do HLD, para não herdar nada do documento de 2019. A aplicação também foi executada em uma cópia separada: 60 testes passaram, e login, API, fila e envio pelos dois canais foram exercitados.
5. **Escrita.** Nesta ordem: ADRs, índice, HLD e C4, com o `-checkonly` do PlantUML rodado assim que os diagramas ficaram prontos.
6. **Verificação.** Um script conferiu hashes, caminhos, datas, links, citações literais, pares de relação e a igualdade entre o grafo Mermaid e os metadados. Depois vieram as duas revisões independentes.

A regra em todas as etapas foi a mesma: o porquê só entra com fonte. Sem fonte, vira **Needs Input**.

## Prompts

### Rascunho independente

Adaptado do `adr-generator` do plugin do curso. O original traduz status e a marcação Needs Input quando escreve em português, usa outro formato de data e não cita commits.

```text
Você é um gerador de ADRs (adaptado do adr-generator do plugin adrs-management da Full Cycle).
Fontes: código, `git log` completo, docs/ARQUITETURA.md, docs/postmortems/, contexto/
(comece pelo LEIA-ME.md).

Tarefa 1. Mapeie as decisões arquiteturais de 2019 a 2025. Para cada uma: título, data
(AAAA-MM-DD), status (Proposed, Accepted, Rejected, Deprecated ou Superseded, em inglês),
hashes, arquivos, rastro do motivo e relação com as outras. Liste à parte os candidatos que
não pedem ADR pela regra dos 3 Es (estrutural, evidente, estável).

Tarefa 2. Escreva o rascunho MADR em português de quatro delas: banco de dados, saída da VPS
para a AWS, modelo de multi-tenancy vigente e evento de mudança de status do agendamento.

Regras que mudam em relação ao plugin original:
- status e a marcação "Needs Input" ficam em inglês; data em AAAA-MM-DD;
- cada ADR cita hash de commit e caminho de arquivo;
- o porquê só entra com fonte; sem fonte, escreva "Needs Input" e diga o que falta saber;
- se duas fontes discordam, registre as duas e justifique a adotada.
```

### Revisão contra as fontes

Usado nas duas revisões, cada uma com o seu escopo.

```text
Você revisa uma documentação que pode conter erros. Não confie nela: procure o que está errado.

Para cada afirmação factual, ache a fonte: linha do rastro, arquivo do HEAD ou diff do commit.
Classifique o problema como:
- ERRADO: a fonte diz outra coisa;
- SEM FONTE: soa razoável, mas nada sustenta (motivo, alternativa ou consequência inventada);
- OMISSÃO: a fonte traz algo que muda o entendimento da decisão ou do sistema, e o texto não traz.

Para cada problema, devolva arquivo, trecho, evidência (caminho e linha, ou hash) e correção.
Não relate estilo. Não relate o que está certo. Se não achar nada, diga isso.
```

## Onde a IA errou

### 1. Transformou um experimento em decisão

O rascunho independente listou "Busca de pacientes com Scout e Meilisearch" como ADR com status Rejected.

- **O que denunciou:** no Slack #geral, em 2023-05-09, Rafael define o escopo: "é teste. duas semanas e a gente decide". Os três commits da POC foram revertidos em 2023-06-06 (`a9de541185`, `307e5646c8`, `c99efbbac1`).
- **Correção:** o caso ficou fora das ADRs, em qualquer status. Está na lista de descartados, porque falha no E de estável.

### 2. Inventou uma alternativa

No rascunho da migração para a AWS, a IA listou "Manter a VPS" como opção considerada.

- **O que denunciou:** a migração só aparece nos rastros depois de pronta, no aviso de 2021-06-07. Nenhuma fonte traz opções avaliadas. A alternativa é plausível, mas é um palpite.
- **Correção:** na [ADR-009](docs/adrs/ADR-009-migracao-da-vps-para-a-aws.md), as alternativas, o motivo e a data exata da decisão estão como Needs Input.

### 3. Errou a data de um commit por causa do fuso

A primeira versão da ADR-013 datava a correção dos lembretes em 2022-11-09.

- **O que denunciou:** o script comparou a data escrita com a do git. O commit `81c99499d3` é de 2022-11-08 às 23:40, no horário de Brasília. A data errada vinha da API do GitHub, que responde em UTC. O Slack confirma: "hotfix no ar" às 23:41 do dia 8.
- **Correção:** a data foi ajustada, e o script passou a valer para todas as datas anotadas ao lado de hashes.

### 4. Tratou a palavra da fonte como fato do código

A primeira versão da ADR-012 dizia que a busca por CPF "continuou funcionando" depois da criptografia.

- **O que denunciou:** a revisão contra as fontes. No commit anterior a `98ff77d525`, a tela de pacientes só busca por nome. Quem diz que a busca já existia é o e-mail da DPO.
- **Correção:** a [ADR-012](docs/adrs/ADR-012-criptografia-de-campo-e-hash-do-cpf.md) registra a divergência entre o e-mail e o código e marca o que falta saber.

### 5. O revisor também errou

Ao comentar as regras de horário, o subagente revisor citou um commit com um hash que não existe.

- **O que denunciou:** `git cat-file -e` falhou. O começo do hash estava certo, e o resto, não. O commit real é `0ff72466c8`.
- **Correção:** o hash errado não entrou na entrega. Cada apontamento dos revisores foi conferido antes de virar mudança. Um deles, o de que `/health` cai junto com o Redis, foi testado derrubando o Redis na cópia local.

## Como conferir

```bash
git merge-base --is-ancestor 683762ff17 main && echo ok
```

```bash
git diff --stat 683762ff17 main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'
```

```bash
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

O segundo comando não deve listar nada, e o terceiro deve terminar com código 0.
