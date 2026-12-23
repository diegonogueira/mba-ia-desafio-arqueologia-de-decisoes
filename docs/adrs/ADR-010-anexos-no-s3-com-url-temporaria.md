# ADR-010: Anexos no S3 com download por URL temporária

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - depends on [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)
  - relates to [ADR-011](ADR-011-sessoes-no-redis.md)

## Contexto e problema

Exames e documentos ficavam no disco local do servidor. Em 2021-08-09, Thiago subiu a segunda instância da aplicação. Na manhã seguinte, a Clínica Movimento reclamou que "o anexo sumiu": o upload caía em uma instância e o download na outra, com erro 404 intermitente.

## Opções consideradas

1. **S3 com URL pré-assinada**: arquivo acessível por qualquer instância e nunca público.
2. **Manter o disco local e voltar a uma instância**: usada como paliativo no mesmo dia, "até resolver".

**Needs Input:** as fontes não registram outra forma de armazenamento compartilhado. Falta saber se alguma foi avaliada.

## Decisão

Guardar os anexos no S3. O download passa a ser por URL pré-assinada, que expira em poucos minutos: "o arquivo nunca fica público" (Rafael). O código fixou a validade em 10 minutos (`1eec607b72`). O bucket foi criado com bloqueio de acesso público e criptografia, e com uma role que só permite put e get.

## Consequências

### Positivas

- Upload e download passaram a funcionar alternando entre instâncias (teste de Marcos, Slack, 2021-08-18), e a segunda instância voltou ao balanceador.
- O arquivo deixou de trafegar pela aplicação no download: ela só redireciona para a URL temporária.

### Negativas

- Foi preciso copiar cerca de 41 mil arquivos com um comando próprio (`220dd2ef65`) e conferir as contagens antes de apagar o disco local.
- O download deixou de entregar o nome original do arquivo, que antes era informado pela aplicação (`1eec607b72`).
- O ambiente de desenvolvimento ganhou mais um serviço, um S3 local (`72295a38d2`).

## Evidências

- **Commits:** `72295a38d2` (2021-08-10), `1eec607b72` (2021-08-11), `220dd2ef65` (2021-08-12), `d7a7363703` (2022-08-09, remove o comando de cópia já executado).
- **Arquivos:** `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`.
- **Rastros:** `contexto/slack/arquitetura.md`, 2021-08-10 a 2021-08-19.
