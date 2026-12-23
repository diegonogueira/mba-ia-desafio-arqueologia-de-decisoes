# ADR-001: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-01
- **Relações:** nenhuma declarada aqui; a [ADR-003](ADR-003-um-schema-por-clinica.md) depende desta.

## Contexto e problema

O Horalis nasceu como um MVP de três meses e precisava de um banco para agenda, pacientes e usuários. O primeiro commit do repositório já traz o PostgreSQL configurado como conexão padrão e como serviço do ambiente de desenvolvimento (`c5c258bd3a`, 2019-04-01).

No dia seguinte, a ata do kickoff técnico registra o banco como fato consumado: "Postgres (o Rafael já deixou configurado)". A escolha aparece pronta, sem discussão.

## Opções consideradas

1. **PostgreSQL**: a opção adotada.
2. **Needs Input:** nenhuma fonte registra outra opção avaliada. Falta saber se Rafael Lima comparou alternativas antes de 2019-04-01 e quais foram.

## Decisão

Usar PostgreSQL como único banco relacional da aplicação.

**Needs Input:** o motivo não está em nenhuma fonte. Falta saber por que PostgreSQL. A separação por schemas ([ADR-003](ADR-003-um-schema-por-clinica.md)) usa um recurso dele, mas foi decidida na reunião do dia seguinte, e nenhum rastro diz que ela pesou nesta escolha.

## Consequências

### Positivas

- O recurso de schemas e de `search_path` do PostgreSQL sustentou o primeiro modelo de isolamento entre clínicas (`7a4da6ad5a`).
- O banco permaneceu o mesmo nas trocas de infraestrutura e de modelo de dados. O compose passou das versões 11 a 13 (`ea99585870`), 15 (`3962b4f174`) e 16 (`c83bd4a26b`) sem mudar de tecnologia.

### Negativas

- Na VPS, o banco dividia recursos com a aplicação e "já fica apertado na VPS de tarde" (Rafael, Slack #arquitetura, 2020-02-12). Isso pesou contra usá-lo também como fila, na [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md).

## Evidências

- **Commits:** `c5c258bd3a` (2019-04-01, projeto inicial), `7a4da6ad5a`, `ea99585870`, `3962b4f174`, `c83bd4a26b`.
- **Arquivos:** `config/database.php`, `docker-compose.yml`, `.env.example`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2; `contexto/slack/arquitetura.md`, 2020-02-12 10:15; `docs/ARQUITETURA.md`, "Banco de dados e clínicas".
