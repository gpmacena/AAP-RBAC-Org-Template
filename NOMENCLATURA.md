# Nomenclatura: Organization, Teams e Roles

Este documento mostra **como ficam os nomes** no AAP quando uma Organization é
criada pelo Job Template **RBAC Org - Criar Organization** (`playbooks/org.yml`)
e **quais permissões cada perfil recebe**.

## A regra

| Objeto           | Padrão do nome         | Quantos existem                         |
|------------------|------------------------|-----------------------------------------|
| **Organization** | `{Org}`                | uma por área                            |
| **Team**         | `{Org} - {Perfil}`     | um por perfil, em cada Organization     |
| **Role**         | `Perfil - {Perfil}`    | **uma só no AAP inteiro**, para cada perfil |

- O nome da Organization é usado **exatamente como digitado** no survey
  (maiúsculas, minúsculas e hífens são mantidos). `ACME-INFRA-CLOUD` e
  `acme-infra-cloud` geram nomes diferentes.
- O separador entre a Org e o perfil é **espaço, hífen, espaço** (` - `).
- A role **não leva o nome da Org**. A mesma role `Perfil - Operator` é
  reaproveitada em todas as Organizations. O que restringe o acesso a uma
  Org é a **atribuição**: a role é vinculada ao Team *valendo naquela
  Organization*.
- Os perfis vêm de [vars/perfis.yml](vars/perfis.yml): `Administrator`,
  `Operator`, `Developer` e `Auditor`. O prefixo `Perfil - ` vem de
  `rbac_role_prefix`.

---

## Exemplo 1: `ACME-INFRA-CLOUD`

```
Organization "ACME-INFRA-CLOUD"
 ├─ Team "ACME-INFRA-CLOUD - Administrator"  <- role "Perfil - Administrator" @ ACME-INFRA-CLOUD
 ├─ Team "ACME-INFRA-CLOUD - Operator"       <- role "Perfil - Operator"      @ ACME-INFRA-CLOUD
 ├─ Team "ACME-INFRA-CLOUD - Developer"      <- role "Perfil - Developer"     @ ACME-INFRA-CLOUD
 └─ Team "ACME-INFRA-CLOUD - Auditor"        <- role "Perfil - Auditor"       @ ACME-INFRA-CLOUD
```

| Team                              | Role vinculada           | Vale em           | Descrição do Team (gerada)                                        |
|-----------------------------------|--------------------------|-------------------|-------------------------------------------------------------------|
| `ACME-INFRA-CLOUD - Administrator`  | `Perfil - Administrator` | `ACME-INFRA-CLOUD`  | Pessoas com o perfil Administrator na Organization ACME-INFRA-CLOUD |
| `ACME-INFRA-CLOUD - Operator`       | `Perfil - Operator`      | `ACME-INFRA-CLOUD`  | Pessoas com o perfil Operator na Organization ACME-INFRA-CLOUD      |
| `ACME-INFRA-CLOUD - Developer`      | `Perfil - Developer`     | `ACME-INFRA-CLOUD`  | Pessoas com o perfil Developer na Organization ACME-INFRA-CLOUD     |
| `ACME-INFRA-CLOUD - Auditor`        | `Perfil - Auditor`       | `ACME-INFRA-CLOUD`  | Pessoas com o perfil Auditor na Organization ACME-INFRA-CLOUD       |

## Exemplo 2: `ACME-INFRA-WINDOWS`

```
Organization "ACME-INFRA-WINDOWS"
 ├─ Team "ACME-INFRA-WINDOWS - Administrator"  <- role "Perfil - Administrator" @ ACME-INFRA-WINDOWS
 ├─ Team "ACME-INFRA-WINDOWS - Operator"       <- role "Perfil - Operator"      @ ACME-INFRA-WINDOWS
 ├─ Team "ACME-INFRA-WINDOWS - Developer"      <- role "Perfil - Developer"     @ ACME-INFRA-WINDOWS
 └─ Team "ACME-INFRA-WINDOWS - Auditor"        <- role "Perfil - Auditor"       @ ACME-INFRA-WINDOWS
```

| Team                                | Role vinculada           | Vale em             |
|-------------------------------------|--------------------------|---------------------|
| `ACME-INFRA-WINDOWS - Administrator`  | `Perfil - Administrator` | `ACME-INFRA-WINDOWS`  |
| `ACME-INFRA-WINDOWS - Operator`       | `Perfil - Operator`      | `ACME-INFRA-WINDOWS`  |
| `ACME-INFRA-WINDOWS - Developer`      | `Perfil - Developer`     | `ACME-INFRA-WINDOWS`  |
| `ACME-INFRA-WINDOWS - Auditor`        | `Perfil - Auditor`       | `ACME-INFRA-WINDOWS`  |

## As duas juntas no AAP

### Organograma

```mermaid
flowchart TD
    AAP["AAP"]

    AAP --> CLOUD["Organization<br/><b>ACME-INFRA-CLOUD</b>"]
    AAP --> WIN["Organization<br/><b>ACME-INFRA-WINDOWS</b>"]

    CLOUD --> C1["Team<br/>ACME-INFRA-CLOUD - Administrator"]
    CLOUD --> C2["Team<br/>ACME-INFRA-CLOUD - Operator"]
    CLOUD --> C3["Team<br/>ACME-INFRA-CLOUD - Developer"]
    CLOUD --> C4["Team<br/>ACME-INFRA-CLOUD - Auditor"]

    WIN --> W1["Team<br/>ACME-INFRA-WINDOWS - Administrator"]
    WIN --> W2["Team<br/>ACME-INFRA-WINDOWS - Operator"]
    WIN --> W3["Team<br/>ACME-INFRA-WINDOWS - Developer"]
    WIN --> W4["Team<br/>ACME-INFRA-WINDOWS - Auditor"]

    C1 -.- R1(["Perfil - Administrator"])
    W1 -.- R1
    C2 -.- R2(["Perfil - Operator"])
    W2 -.- R2
    C3 -.- R3(["Perfil - Developer"])
    W3 -.- R3
    C4 -.- R4(["Perfil - Auditor"])
    W4 -.- R4
```

Linha cheia: hierarquia (Org contém Teams). Linha pontilhada: role vinculada
ao Team, valendo só na Org daquele Team. As 4 roles são as mesmas para as
duas Orgs.

Versão em texto:

```
                                   AAP
                                    │
            ┌───────────────────────┴───────────────────────┐
            │                                               │
   ┌────────┴─────────┐                           ┌─────────┴─────────┐
   │  ACME-INFRA-CLOUD  │                           │ ACME-INFRA-WINDOWS  │
   └────────┬─────────┘                           └─────────┬─────────┘
            │                                               │
            ├─ ACME-INFRA-CLOUD - Administrator               ├─ ACME-INFRA-WINDOWS - Administrator
            │     └ role: Perfil - Administrator            │     └ role: Perfil - Administrator
            ├─ ACME-INFRA-CLOUD - Operator                    ├─ ACME-INFRA-WINDOWS - Operator
            │     └ role: Perfil - Operator                 │     └ role: Perfil - Operator
            ├─ ACME-INFRA-CLOUD - Developer                   ├─ ACME-INFRA-WINDOWS - Developer
            │     └ role: Perfil - Developer                │     └ role: Perfil - Developer
            └─ ACME-INFRA-CLOUD - Auditor                     └─ ACME-INFRA-WINDOWS - Auditor
                  └ role: Perfil - Auditor                        └ role: Perfil - Auditor
```

Depois de criar as duas Organizations, o AAP fica assim:

- **Roles** (aba *Access Management > Roles*): continuam sendo só 4.
  - `Perfil - Administrator`
  - `Perfil - Operator`
  - `Perfil - Developer`
  - `Perfil - Auditor`
- **Teams**: 8 no total (4 em cada Org).
- **Isolamento**: quem está em `ACME-INFRA-CLOUD - Operator` opera só a
  `ACME-INFRA-CLOUD`. Não enxerga nada da `ACME-INFRA-WINDOWS`, mesmo que a role
  seja a mesma.

> **Perfis parciais:** no survey, o campo *Perfis* permite escolher só alguns.
> Se você marcar apenas `Operator` e `Auditor` para `ACME-INFRA-WINDOWS`, só
> serão criados `ACME-INFRA-WINDOWS - Operator` e `ACME-INFRA-WINDOWS - Auditor`.
> Para incluir os outros depois, rode o JT de novo marcando os perfis que
> faltam. O que já existe não é recriado.

---

## O que cada perfil pode fazer

Todos os perfis têm `shared.view_organization`, ou seja, enxergam a
Organization. As permissões valem **só dentro da Org** onde o Team foi
vinculado.

### Resumo

| Recurso               | Administrator | Operator              | Developer            | Auditor |
|-----------------------|---------------|-----------------------|----------------------|---------|
| Credential            | tudo          | criar, ver, editar, usar | ver, usar         | ver     |
| Inventory             | tudo          | criar, ver, editar, usar | ver, usar         | ver     |
| Project               | tudo          | criar, ver, editar, usar | ver, editar, usar | ver     |
| Job Template          | tudo          | ver, editar, executar | ver, editar, executar | ver    |
| Workflow Job Template | tudo          | criar, ver, editar, executar | criar, ver, editar, executar | ver |
| Notification Template | tudo          | ver                   | ver                  | ver     |
| Execution Environment | criar, editar, apagar | —             | —                    | —       |
| **Apagar**            | **sim**       | não                   | não                  | não     |

"Tudo" significa criar, ver, editar, usar/executar e **apagar**, mais as ações
extras: sincronizar Inventory e Project, rodar ad hoc no Inventory e aprovar
etapas de Workflow.

### Administrator: `Perfil - Administrator`

Faz tudo dentro da Organization (cria, edita, executa e apaga).

| Recurso               | Permissões                                                                                  |
|-----------------------|---------------------------------------------------------------------------------------------|
| Organization          | `shared.view_organization`                                                                  |
| Credential            | `add`, `view`, `change`, `use`, `delete`                                                    |
| Inventory             | `add`, `view`, `change`, `use`, `adhoc`, `update`, `delete`                                 |
| Project               | `add`, `view`, `change`, `use`, `update`, `delete`                                          |
| Job Template          | `view`, `change`, `execute`, `delete`                                                       |
| Workflow Job Template | `add`, `view`, `change`, `execute`, `approve`, `delete`                                     |
| Notification Template | `add`, `view`, `change`, `delete`                                                           |
| Execution Environment | `add`, `change`, `delete`                                                                   |

### Operator: `Perfil - Operator`

Cria, edita e executa na Organization, mas não apaga.

| Recurso               | Permissões                              |
|-----------------------|-----------------------------------------|
| Organization          | `shared.view_organization`              |
| Credential            | `add`, `view`, `change`, `use`          |
| Inventory             | `add`, `view`, `change`, `use`          |
| Project               | `add`, `view`, `change`, `use`          |
| Job Template          | `view`, `change`, `execute`             |
| Workflow Job Template | `add`, `view`, `change`, `execute`      |
| Notification Template | `view`                                  |

### Developer: `Perfil - Developer`

Desenvolve Projects, Job Templates e Workflows. Usa Credentials e Inventories
que já existem, sem criá-los nem editá-los.

| Recurso               | Permissões                              |
|-----------------------|-----------------------------------------|
| Organization          | `shared.view_organization`              |
| Credential            | `view`, `use`                           |
| Inventory             | `view`, `use`                           |
| Project               | `view`, `change`, `use`                 |
| Job Template          | `view`, `change`, `execute`             |
| Workflow Job Template | `add`, `view`, `change`, `execute`      |
| Notification Template | `view`                                  |

### Auditor: `Perfil - Auditor`

Somente leitura de tudo na Organization.

| Recurso               | Permissões                 |
|-----------------------|----------------------------|
| Organization          | `shared.view_organization` |
| Credential            | `view`                     |
| Inventory             | `view`                     |
| Project               | `view`                     |
| Job Template          | `view`                     |
| Workflow Job Template | `view`                     |
| Notification Template | `view`                     |

### Observações do AAP 2.7

- **Criar Job Template:** não existe `awx.add_jobtemplate`. Cria JT quem tem
  `use` no Project **e** no Inventory escolhidos (e `use` na Credential
  anexada). Por isso Administrator, Operator e Developer conseguem criar JT;
  o Auditor não.
- **Execution Environment:** não existe `awx.view_executionenvironment`. EEs
  globais são visíveis para todos, e EEs da Org são visíveis para quem
  enxerga a Org (todos os perfis). Só o Administrator cria, edita e apaga EE
  da Org.

---

## Colocando pessoas nos Teams

O JT **RBAC Org - Definir Perfil de Usuário** (`playbooks/membro.yml`) recebe
*Username*, *Organization* e *Perfil* e coloca o usuário no Team
`{Org} - {Perfil}`.

Exemplo: usuário `joao.silva`, Org `ACME-INFRA-CLOUD`, perfil `Developer`.

- Entra em `ACME-INFRA-CLOUD - Developer`.
- Sai automaticamente de `ACME-INFRA-CLOUD - Administrator`, `- Operator` e
  `- Auditor`, se estivesse em algum. **Um perfil por pessoa em cada Org.**
- Os Teams de outras Orgs não são alterados. O mesmo `joao.silva` pode ser
  `Developer` em `ACME-INFRA-CLOUD` e `Auditor` em `ACME-INFRA-WINDOWS`.
- Com o perfil `Nenhum`, o usuário sai de todos os Teams de perfil daquela Org.

O AD só autentica. Não existe mapeamento de grupo do AD para Team: o perfil é
sempre definido por esse Job Template.

> **Atenção:** a role é única para todas as Orgs. Alterar uma permissão em
> [vars/perfis.yml](vars/perfis.yml) muda o perfil em **todas** as
> Organizations ao mesmo tempo, e a role é apagada e recriada. Faça isso em
> janela de manutenção.
