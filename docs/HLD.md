# HLD: Horalis hoje

Retrato do sistema no HEAD do repositório, conferido no código. O que só os rastros afirmam, principalmente sobre a produção, está marcado como tal. As decisões por trás das escolhas estão nas [ADRs](adrs/README.md), e os diagramas, em [`docs/c4/`](c4/).

> `docs/ARQUITETURA.md` descreve o sistema de julho de 2019 e não vale como retrato atual. Schema por clínica, anexos em disco local, sessão em arquivo, lembrete por e-mail e VPS já foram substituídos.

## 1. Objetivo técnico

O Horalis é um SaaS de agendamento para clínicas. Uma única instalação atende todas as clínicas e oferece:

- um painel web para a equipe da clínica cuidar de agenda, pacientes e anexos;
- uma API versionada para o app do paciente consultar horários, marcar, remarcar e cancelar;
- lembretes automáticos de consulta por WhatsApp ou SMS, com 24 horas de antecedência.

O requisito que mais molda o sistema é guardar dados de saúde de muitas clínicas na mesma base sem que uma enxergue a outra. Em fevereiro de 2025, eram 900 clínicas ativas (Slack #geral, 2025-02-03).

## 2. Arquitetura geral

É um monólito em PHP 8.2 com Laravel 10 e telas em Blade ([ADR-002](adrs/ADR-002-monolito-laravel-com-blade.md)). A mesma imagem roda em três processos: a aplicação web, o worker da fila e o agendador.

| Container | Tecnologia | Papel |
|---|---|---|
| `nginx` | nginx 1.27 | Recebe o HTTP, serve os estáticos e repassa o PHP por FastCGI |
| `app` | PHP-FPM 8.2, Laravel 10 | Painel e API |
| `worker` | mesma imagem, `queue:work` | Envia os lembretes das filas `notificacoes` e `default` |
| `scheduler` | mesma imagem, `schedule:work` | Enfileira os lembretes a cada 10 minutos |
| `postgres` | PostgreSQL 16 | Dados do sistema ([ADR-001](adrs/ADR-001-postgresql-como-banco-de-dados.md)) |
| `redis` | Redis 7 | Fila, cache, travas e sessões ([ADR-004](adrs/ADR-004-fila-no-redis-com-worker-dedicado.md), [ADR-011](adrs/ADR-011-sessoes-no-redis.md)) |
| `s3` | API S3 (S3Mock no desenvolvimento) | Anexos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)) |

**Sistemas externos:** WhatsApp Cloud API (Meta), Twilio, Sentry e o app do paciente, que é cliente da API.

**Produção, segundo os rastros:** roda na AWS, com RDS, ElastiCache e duas instâncias da aplicação atrás de um balanceador ([ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md)), além do S3. A descrição mais recente dessa topologia é o postmortem de abril de 2022, e a do S3, o Slack de agosto de 2021. O repositório só contém o ambiente de desenvolvimento, em `docker-compose.yml`, e a pipeline de deploy citada no postmortem não está versionada.

## 3. Componentes

| Componente | Onde está | Responsabilidade |
|---|---|---|
| Painel | `app/Http/Controllers/`, `resources/views/` | Login, agenda, agendamentos, pacientes e anexos. Profissionais e lista de espera são só consulta |
| API do app | `app/Http/Controllers/Api/V1/` | Token, horários livres e agendamentos do paciente |
| Tenancy | `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php` | Descobre a clínica pelo usuário ou token e filtra as consultas por `tenant_id` |
| Disponibilidade | `app/Agenda/Disponibilidade.php` | Horários livres, conflitos, bloqueios e feriados. Usada pelo painel e pela API |
| Lembretes | `app/Lembretes/`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php` | Seleção, fila e envio, com WhatsApp primeiro e SMS como alternativa ([ADR-006](adrs/ADR-006-interface-de-canal-para-lembretes.md), [ADR-015](adrs/ADR-015-whatsapp-cloud-api-com-fallback-para-sms.md)) |
| Evento de status | `app/Events/`, `app/Listeners/` | Registra no log cada mudança e trata a lista de espera nos cancelamentos ([ADR-014](adrs/ADR-014-evento-de-mudanca-de-status.md)) |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no S3 e gera a URL temporária de download |
| Criptografia | `app/Criptografia/HashCpf.php`, casts nos models | CPF e notas clínicas cifrados, hash do CPF para busca |
| Comandos | `app/Console/Commands/` | `lembretes:enfileirar`, `relatorios:faltas` e `pacientes:criptografar` |

**Lista de espera:** quando um agendamento é cancelado, o listener marca as entradas compatíveis como avisadas e grava uma linha no log. Nenhuma mensagem é enviada ao paciente. O painel só lista as entradas, e o único código que cria uma é o seed.

## 4. Fluxo de requisição

### Painel

1. O navegador chama o nginx, que repassa ao PHP-FPM.
2. O middleware `auth` valida a sessão, guardada no Redis.
3. `IdentificarTenant` carrega a clínica do usuário no `TenantContext`.
4. O controller consulta os models, e o escopo global acrescenta o filtro por `tenant_id`.
5. A resposta é uma página Blade.

### Marcação pelo app

1. O app envia o token do Sanctum para `POST /api/v1/agendamentos`.
2. O token identifica o paciente, e o paciente identifica a clínica.
3. Em uma transação, a linha do profissional é travada, e a API confere conflito e disponibilidade.
4. Horário já ocupado devolve 409. Horário fora da agenda devolve 422. Se der certo, a resposta é 201.
5. Quando a requisição traz `reagendar_de`, o agendamento anterior é cancelado na mesma transação.

### Lembrete

```mermaid
sequenceDiagram
    participant S as scheduler
    participant P as PostgreSQL
    participant R as Redis
    participant W as worker
    participant M as WhatsApp Cloud API
    participant T as Twilio

    S->>P: agendamentos das próximas 24 h sem lembrete, por clínica
    S->>R: trava por agendamento (1 h) e job na fila notificacoes
    W->>R: busca o job
    W->>P: carrega o agendamento e confere se ainda está ativo
    alt paciente aceita WhatsApp
        W->>M: envia o template por HTTPS
    end
    opt sem aceite ou envio com erro
        W->>T: envia SMS por HTTPS
    end
    W->>P: grava lembrete_enviado_em
```

Se nenhum canal funcionar, o job falha e é tentado de novo. São até três tentativas por job, com timeout de 30 segundos cada. Se todas falharem, o agendador enfileira o lembrete outra vez quando a trava de 1 hora expira, enquanto a consulta não tiver começado.

### Anexos

O upload passa pela aplicação, que grava no S3. No download, a aplicação confere o login e a clínica e redireciona o navegador para uma URL do S3 válida por 10 minutos.

## 5. Modelo de dados

Todas as clínicas compartilham as mesmas tabelas, com `tenant_id` ([ADR-013](adrs/ADR-013-tabelas-unicas-com-tenant-id.md)).

```mermaid
erDiagram
    tenants ||--o{ users : "equipe"
    tenants ||--o{ profissionais : ""
    tenants ||--o{ servicos : ""
    tenants ||--o{ pacientes : ""
    profissionais ||--o{ disponibilidades : "faixas por dia da semana"
    profissionais |o--o{ bloqueios : "vazio bloqueia a clínica"
    profissionais ||--o{ agendamentos : ""
    servicos ||--o{ agendamentos : "define a duração"
    pacientes ||--o{ agendamentos : ""
    agendamentos ||--o{ anexos : ""
    pacientes ||--o{ lista_espera : ""
    profissionais |o--o{ lista_espera : ""
    servicos |o--o{ lista_espera : ""
    pacientes ||--o{ personal_access_tokens : "acesso do app"
```

- **`tenants`** guarda nome, slug e fuso horário da clínica. O "agora" de cada clínica é calculado nesse fuso.
- **`agendamentos`** tem início, fim e status (`agendado`, `confirmado`, `cancelado`, `faltou` ou `realizado`). Os horários são gravados no horário local da clínica, sem fuso.
- **`pacientes`** tem o CPF cifrado, o `cpf_hash` para busca, a senha do app e o aceite de WhatsApp. O e-mail é único por clínica.
- `disponibilidades`, `bloqueios`, `agendamentos`, `anexos` e `lista_espera` também têm `tenant_id`, omitido no diagrama. `bloqueios` aceita ficar sem profissional, e `lista_espera`, sem profissional e sem serviço.
- `failed_jobs` guarda os jobs que esgotaram as tentativas.

## 6. Interfaces públicas

### API do app ([ADR-007](adrs/ADR-007-api-rest-com-versao-na-url.md))

| Método e rota | Uso | Autenticação |
|---|---|---|
| `POST /api/v1/auth/token` | Login com e-mail, senha e slug da clínica | nenhuma |
| `GET /api/v1/horarios` | Horários livres por profissional, serviço e data | Bearer |
| `GET /api/v1/agendamentos` | Agendamentos do paciente, 20 por página | Bearer |
| `POST /api/v1/agendamentos` | Marca ou remarca | Bearer |
| `DELETE /api/v1/agendamentos/{id}` | Cancela | Bearer |

### Painel

Rotas em `routes/web.php`, com sessão e proteção CSRF: `/login`, `/logout`, `/agenda`, `/agendamentos`, `/pacientes`, `/profissionais`, `/anexos` e `/lista-espera`.

### Operação

`GET /health` responde `{"status":"ok"}` sem autenticação.

### Saída

| Destino | Protocolo | Conteúdo |
|---|---|---|
| WhatsApp Cloud API ([ADR-015](adrs/ADR-015-whatsapp-cloud-api-com-fallback-para-sms.md)) | HTTPS com token | Template com o texto do lembrete |
| Twilio ([ADR-005](adrs/ADR-005-sms-via-twilio-para-lembretes.md)) | HTTPS com autenticação básica | SMS com o texto do lembrete |
| S3 | API S3 | Anexos |
| Sentry | HTTPS, quando há DSN configurado | Exceções não tratadas |

## 7. Escalabilidade

- **Aplicação sem estado local.** Sessão, cache e fila ficam no Redis, e anexos no S3, então dá para somar instâncias atrás de um balanceador ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md), [ADR-011](adrs/ADR-011-sessoes-no-redis.md)).
- **Envio fora da requisição.** Os lembretes passam pela fila, e o worker escala separado da aplicação.
- **Migrations independentes do número de clínicas**, desde a unificação das tabelas ([ADR-013](adrs/ADR-013-tabelas-unicas-com-tenant-id.md)).
- **Concorrência entre pedidos do app** resolvida com trava na linha do profissional. O painel não usa essa trava (ver riscos).
- **Pontos que crescem com o volume:** o agendador faz uma consulta por clínica a cada 10 minutos, e a busca por nome usa `ILIKE '%termo%'`. Em 2023, o time testou um buscador dedicado e concluiu que o banco dava conta (Slack #geral, 2023-06-06).

## 8. Segurança

- **Isolamento entre clínicas:** escopo global por `tenant_id`, com o tenant vindo do usuário autenticado e nunca de um parâmetro da requisição. Só o login do app recebe o slug da clínica, antes de haver token. Há testes de isolamento em `tests/Feature/Tenancy/`.
- **Dados sensíveis:** CPF e notas clínicas cifrados pela aplicação, com busca por HMAC-SHA256 ([ADR-012](adrs/ADR-012-criptografia-de-campo-e-hash-do-cpf.md)). As chaves são `APP_KEY` e `CPF_HASH_KEY`.
- **Painel:** e-mail e senha, com sessão no Redis e proteção CSRF.
- **App:** token opaco do Sanctum, guardado no banco com hash ([ADR-008](adrs/ADR-008-tokens-opacos-com-sanctum.md)).
- **Limite de uso:** 60 requisições por minuto na API, por usuário ou por IP.
- **Anexos:** só PDF, JPG, PNG e TXT, até 10 MB. O download exige login e usa URL temporária.
- **WhatsApp:** só para o paciente que deu o aceite no cadastro ([ADR-015](adrs/ADR-015-whatsapp-cloud-api-com-fallback-para-sms.md)).

## 9. Observabilidade

- **Erros:** exceções não tratadas vão para o Sentry (`app/Exceptions/Handler.php`).
- **Logs:** o `.env.example` usa a saída de erro do contêiner. Cada mudança de status é registrada com clínica, valores anterior e novo e o id de quem a fez. O registro não diz se esse id é de um usuário do painel ou de um paciente do app. Falha de um canal de lembrete gera um aviso.
- **Fila:** jobs que esgotam as tentativas ficam em `failed_jobs`.
- **Saúde:** `/health` confirma que a aplicação responde. Não consulta o banco nem o S3.
- **O que não existe no repositório:** métricas, painéis, alertas e rastreamento distribuído. O postmortem de 2022 previa um alerta no Sentry, mas a configuração dele, se existe, fica fora daqui.

## 10. Riscos

São observações sobre o código de hoje, não decisões registradas.

### Isolamento e segurança

| Risco | Evidência |
|---|---|
| O escopo de tenant não filtra nada quando não há clínica no contexto. Comandos e jobs rodam assim e dependem de filtro manual | `app/Tenancy/TenantScope.php`, `app/Console/Commands/EnfileirarLembretes.php` |
| `tenant_id` aceita nulo nas sete tabelas migradas em 2022. O banco não impede um registro sem clínica | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` |
| Os papéis (`admin`, `recepcao` e `profissional`) existem no cadastro, mas nenhuma rota os verifica. Todo usuário da clínica acessa tudo, inclusive notas clínicas | `app/Models/User.php`, `routes/web.php` |
| O login do painel não limita tentativas | `app/Http/Controllers/Auth/LoginController.php`, `routes/web.php` |
| Os tokens do app não expiram, e nenhum código os revoga. Um aparelho perdido continua com acesso até alguém apagar o token no banco | `config/sanctum.php`, `routes/api.php` |
| A aplicação não confia em nenhum proxy. A confiança criada em 2021 para o balanceador (`69b2887b6a`) se perdeu no upgrade para o Laravel 10 (`40d1dc920a`). Atrás de um balanceador, o limite por IP passa a contar o IP dele, e redirecionamentos podem sair em `http`. Se há compensação em produção, ela não está no repositório | `app/Http/Middleware/TrustProxies.php` |
| O nginx versionado só atende HTTP. As fontes não dizem onde o TLS termina em produção | `docker/nginx/default.conf` |
| O link de teleconsulta e o texto do lembrete vão para provedores externos. Com o driver `log`, telefone e mensagem ficam no log, e o lembrete é marcado como enviado sem sair. Esse é o driver padrão quando a variável de ambiente falta | `config/lembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/Canais/LogCanal.php` |
| Trocar a `APP_KEY` torna ilegíveis os dados já cifrados. Trocar a `CPF_HASH_KEY` quebra a busca por CPF. Não há rotina de rotação | `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php` |

### Agenda e lembretes

| Risco | Evidência |
|---|---|
| A marcação pelo painel verifica conflito e grava sem trava nem transação. Dois pedidos simultâneos, do painel ou do painel com o app, podem ocupar o mesmo horário, e o banco não tem restrição que impeça. O painel também aceita horário fora da faixa de atendimento, que a API recusa | `app/Http/Controllers/AgendamentoController.php` |
| O cancelamento pela API aceita agendamento em qualquer status. Uma consulta já realizada ou uma falta pode virar cancelada e sair do relatório de faltas | `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Console/Commands/RelatorioFaltas.php` |
| O fallback para SMS só acontece quando a chamada ao WhatsApp dá erro. Mensagem aceita pela Meta e não entregue não é percebida, porque não há retorno de entrega | `app/Lembretes/CanalComFallback.php`, `app/Lembretes/Canais/WhatsAppCloud.php` |
| Se o job for interrompido depois do envio e antes de gravar `lembrete_enviado_em`, o lembrete pode sair de novo | `app/Jobs/EnviarLembreteAgendamento.php` |
| Os feriados móveis cadastrados vão só até 2020. Carnaval, Sexta-feira Santa e Corpus Christi não bloqueiam a agenda nos anos seguintes. A lista fixa também não tem o 20 de novembro | `config/feriados.php` |
| A lista de espera marca o paciente como avisado sem avisá-lo | `app/Listeners/AvisarListaEspera.php` |

### Operação e documentação

| Risco | Evidência |
|---|---|
| O Redis concentra fila, sessão, cache e travas. Com ele parado, painel, API e `/health` responderam 500 no teste local, e a fila não anda | `.env.example`, `config/queue.php`, `config/session.php`, `config/cache.php` |
| `/health` não verifica banco nem S3, e só acusa o Redis de forma indireta, pela sessão | `routes/web.php` |
| A tela de novo agendamento carrega todos os pacientes da clínica em uma lista. A maior tinha cerca de 30 mil em 2023 | `app/Http/Controllers/AgendamentoController.php`, Slack #geral, 2023-06-06 |
| Não há comando nem tela para criar clínicas, usuários, profissionais, serviços, disponibilidades ou bloqueios. Só o seed cria esses registros. O antigo `tenants:criar` saiu na unificação (`827b1b71a4`), e as fontes não dizem como isso é feito hoje | `routes/web.php`, `database/seeders/ClinicaBemEstarSeeder.php` |
| A infraestrutura de produção e a pipeline de deploy não estão versionadas | ausência no repositório |
| O Slack cita um PR de push notification (2021-11-03), mas não há push no código nem no histórico | `contexto/slack/arquitetura.md` |
