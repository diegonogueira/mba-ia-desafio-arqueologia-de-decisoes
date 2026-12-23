# ADR-012: Criptografia de campo para CPF e notas clínicas, com hash para busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Relações:** nenhuma declarada aqui; a [ADR-013](ADR-013-tabelas-unicas-com-tenant-id.md) depende desta.

## Contexto e problema

Depois do incidente de 2022-04-12, o time avaliava juntar os dados de todas as clínicas em uma base só e consultou a DPO, Paula Mendes. Em 2022-05-03, ela respondeu que a mudança não é proibida pela LGPD, mas retira uma proteção que vinha "de graça" da separação. Por isso, CPF e notas clínicas precisavam ser gravados já criptografados pela aplicação.

A DPO apontou uma dificuldade prática: um CPF criptografado não pode ser pesquisado diretamente, e, segundo ela, a recepção busca pacientes por CPF o tempo todo.

## Opções consideradas

1. **Criptografia campo a campo na aplicação, com hash com chave para a busca**: a recomendação da DPO.
2. **Só a criptografia em repouso do banco gerenciado**: já estava ativa. A DPO explicou que não basta, porque protege contra o roubo do disco ou de um backup, mas não contra quem consulta o banco nem contra uma consulta mal escrita.
3. **Criptografar depois de unificar, ou ao mesmo tempo**: não recomendada pela DPO.

## Decisão

Criptografar `cpf` e `notas_clinicas` na aplicação e guardar ao lado do CPF um hash com chave própria, `cpf_hash`, usado na busca. Rafael aceitou em 2022-05-04: "vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação".

A implementação usa o cast `encrypted` do Laravel (`1be1d22637`) e HMAC-SHA256 (`98ff77d525`).

## Consequências

### Positivas

- Quem consulta a tabela diretamente vê só texto cifrado nesses campos.
- O CPF pode ser buscado sem ser decifrado, por igualdade de hash.
- Cumpriu a condição da DPO para unificar as clínicas ([ADR-013](ADR-013-tabelas-unicas-com-tenant-id.md)).

### Negativas

- A busca por CPF só aceita o número completo, já que o hash só permite comparar igualdade.
- A aplicação passou a depender de uma chave a mais, `CPF_HASH_KEY`, que precisa ficar separada do banco.
- Os dados existentes precisaram ser convertidos por um comando próprio (`1896d92d18`).

## Divergência entre fontes

- O e-mail da DPO trata a busca por CPF como algo que já existia e "precisa continuar funcionando".
- No código, a busca por CPF nasce em `98ff77d525`. Até ali, a tela de pacientes só buscava por nome.

**Fonte adotada:** o código, para o que o sistema fazia, e o e-mail, para o motivo do hash. **Needs Input:** falta saber como a recepção localizava um paciente por CPF antes de 2022-05-12.

## Needs Input

- **Needs Input:** a ata de 2022-05-20 deixa pendente confirmar que a conversão rodou em todos os schemas, com prazo em 2022-05-27. Nenhuma fonte registra a confirmação.
- **Needs Input:** a DPO recomendou atualizar o relatório de impacto (RIPD). Falta saber se foi feito.

## Evidências

- **Commits:** `1be1d22637` (2022-05-10), `98ff77d525` (2022-05-12), `1896d92d18` (2022-05-17), `0b019dedcf` (2022-05-24, testes).
- **Arquivos:** `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Console/Commands/CriptografarDadosPacientes.php`.
- **Rastros:** `contexto/emails/2022-05-03-dpo-criptografia.md`, resposta de Rafael em 2022-05-04; `contexto/atas/2022-05-20-reuniao-tenancy.md`, "Condição para a migração".
