# Rundeck Peoplesoft

> Automação de clone, deploy e rotina de manutenção de ambientes PeopleSoft usando Rundeck Community Edition.

---

## 🇧🇷 Visão Geral
Este projeto traz um conjunto de jobs exportados do Rundeck Community Edition para automatizar tarefas críticas de PeopleSoft:
- clone de ambiente
- cópia de scripts SQL
- importação de dump
- criação e remoção de schemas
- execução de scripts pós-clone
- masking de dados
- parada e configuração de ambiente

### ✅ Vantagens de usar Rundeck no clone do PeopleSoft
- Automação replicável: repete o mesmo processo em cada execução sem depender de scripts manuais.
- Parâmetros centralizados: uso de `DynamicOptions` garante escolhas controladas de ambiente.
- Segurança: credenciais armazenadas no Key Storage do Rundeck evitam expor senhas em scripts.
- Controle e auditoria: cada execução tem histórico, logs e resultados dentro do Rundeck.
- Integração SSH: comandos como `scp`, `sqlplus`, `impdp` e operações remotas rodam a partir do servidor Rundeck.
- Agilidade: reduz o tempo de deploy e clone de ambientes PeopleSoft, principalmente em dev/hom.

### 📌 Para quem é este repositório?
Ideal para times de infraestrutura e DBA que já usam Rundeck e precisam de uma base pronta para operações de PeopleSoft.

---

## Estrutura do repositório
- `jobs/` — jobs Rundeck exportados em formato XML.
- `DynamicOptions/` — listas de opções dinâmicas usadas pelas jobs.
- `files/etc/project.properties` — configuração do projeto Rundeck.
- `rundeck_files/projects/Peoplesoft/jobs/` — arquivos e templates usados pelos jobs.
- `webhooks.yaml` — arquivo de webhooks presente, atualmente vazio.

### Jobs disponíveis
- `DBCopyACMTemplateToServer.xml`
- `DBCopySQLPreCloneToServer.xml`
- `DBCopySQLAfterCloneToServer.xml`
- `DBCreatePSSchemas.xml`
- `DBDeleteDumpAtDev.xml`
- `DBDropPSSchema.xml`
- `DBImportDump.xml`
- `DBAfterCloneScripts.xml`
- `DBPostCloneActions.xml`
- `PSCloneEnvironmentProdToDevDropTable.xml`
- `PSDataMasking.xml`
- `PSSetupScripts.xml`
- `PSStopEnvironment .xml`

### O que faz cada pasta
- `DynamicOptions/`: define ambientes, tags de DB, nomes de servidores, portas, paths e versões.
- `files/etc/project.properties`: define source de nodes, SSH, cache e outras propriedades do projeto.
- `rundeck_files/projects/Peoplesoft/jobs/`: contém templates de arquivos e scripts necessários para executar os jobs.

---

## Requisitos
- Rundeck Community Edition.
- Projeto Rundeck nomeado como `Peoplesoft` ou equivalente.
- `DynamicOptions/` configurado no projeto.
- `files/etc/project.properties` disponível.
- Diretório físico `/u01/app/rundeck_files/projects/${job.project}/jobs/${job.name}` com os scripts referenciados.
- Key Storage do Rundeck configurado para senhas seguras.
- Nodes/recursos configurados e acesso SSH válido.
- Utilitários Oracle disponíveis nos nodes de execução (`sqlplus`, `impdp`, etc.).

---

## Como configurar
1. Crie ou importe um projeto no Rundeck chamado `Peoplesoft`.
2. Importe os arquivos XML de `jobs/` pelo menu de importação de jobs.
3. Garanta o acesso a `DynamicOptions/` no projeto.
4. Copie `files/etc/project.properties` para a configuração do projeto, se desejar manter os valores exportados.
5. Distribua os templates de `rundeck_files/projects/Peoplesoft/jobs/` para o diretório físico de Rundeck.
6. Configure as credenciais no Key Storage do Rundeck, por exemplo:
   - `keys/projects/Peoplesoft/DB/DBUSER.password`
   - `keys/projects/Peoplesoft/DB/DTI1145159.password`
   - `keys/projects/Peoplesoft/DB/sys.password`
   - `keys/projects/Peoplesoft/APP/HC91MPRD_PSEM`
7. Ajuste a fonte de nodes ou `resources.xml` para incluir os servidores alvos.
8. Verifique o `ssh-keypath` em `project.properties` e teste a conexão SSH.
9. Atualize caminhos, nomes de host e variáveis de ambiente conforme sua infraestrutura.

---

## Observações importantes
- Jobs desenvolvidos para Rundeck Community Edition.
- Dependência de uma infraestrutura PeopleSoft/Oracle já existente.
- Antes de executar em produção, revise parâmetros, senhas, nomes de host e paths.

---

## 🇺🇸 English

> PeopleSoft clone and deployment automation using Rundeck Community Edition.

### What this project does
This repository contains Rundeck jobs exported from Rundeck Community Edition to automate PeopleSoft tasks such as:
- environment cloning
- SQL script copy
- dump import
- schema creation and drop
- post-clone scripts
- data masking
- environment stop and setup

### Why use Rundeck for PeopleSoft clone?
- Repeatable automation: the same process runs consistently every time.
- Centralized parameters: `DynamicOptions` keeps environment choices controlled.
- Secure secrets: passwords are stored in Rundeck Key Storage, not in plain scripts.
- Audit trail: Rundeck logs and history track each execution.
- SSH integration: remote shell commands, `scp`, `sqlplus`, `impdp` and more run from Rundeck.
- Faster deployment: reduces manual errors and speeds up dev/hom clones.

### Repository structure
- `jobs/` — Rundeck XML job exports.
- `DynamicOptions/` — dynamic option lists.
- `files/etc/project.properties` — project settings.
- `rundeck_files/projects/Peoplesoft/jobs/` — job support files and templates.
- `webhooks.yaml` — webhook file, currently empty.

### Requirements
- Rundeck Community Edition installed.
- Rundeck project named `Peoplesoft` or equivalent.
- `DynamicOptions/` available in the project.
- `files/etc/project.properties` present.
- Physical folder `/u01/app/rundeck_files/projects/${job.project}/jobs/${job.name}` with scripts used by the jobs.
- Rundeck Key Storage configured for secure parameters.
- Nodes or resources defined and SSH access available.
- Oracle utilities available on execution nodes (`sqlplus`, `impdp`, etc.).

### Setup steps
1. Create or import a Rundeck project named `Peoplesoft`.
2. Import the XML files from `jobs/` through the job import interface.
3. Ensure dynamic options are available from `DynamicOptions/`.
4. Copy `files/etc/project.properties` into project configuration if needed.
5. Copy `rundeck_files/projects/Peoplesoft/jobs/` contents to Rundeck's physical path.
6. Configure Key Storage secrets referenced by the jobs.
7. Verify the node source includes the target servers.
8. Confirm SSH access from Rundeck to target hosts.
9. Adjust paths, hosts, and environment variables for your infrastructure.

### Notes
- Jobs were created for Rundeck Community Edition.
- Execution requires existing PeopleSoft and Oracle infrastructure.
- Review and adapt parameters, passwords, and host names before production use.
