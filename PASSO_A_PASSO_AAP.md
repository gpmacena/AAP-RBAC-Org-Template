# Passo a passo no AAP 2.7 — RBAC por Organization

Guia para configurar e validar esta automação **pela interface do AAP**, do
zero até o teste de cada perfil. O modelo está explicado no
[README](README.md): **Org = área**, **Team = perfil**, **Role = permissões**.

> Faça tudo com um usuário **administrador da plataforma** (superuser).
> Os nomes sugeridos abaixo (`AAP Controller - Admin`, `Localhost`,
> `AAP-RBAC-Org`) são os que a automação espera. Se usar outros, ajuste as
> variáveis `rbac_jt_*` no Job Template do passo 5.

---

## 1. Credential de acesso à API do AAP

Os playbooks chamam a API do próprio AAP. Essa credential injeta o endereço e
o login no job (variáveis `CONTROLLER_*`).

1. **Automation Execution › Infrastructure › Credentials** → **Create credential**.
2. Preencha:
   - **Name:** `AAP Controller - Admin`
   - **Organization:** `Default`
   - **Credential type:** `Red Hat Ansible Automation Platform`
   - **Red Hat Ansible Automation Platform:** URL do AAP, ex.: `https://aap.lab.local`
   - **Username / Password:** um usuário superuser, ou um **OAuth Token**
   - **Verify SSL:** desmarque se o certificado for autoassinado
3. **Create credential**.

## 2. Credential do GitHub (só se o repositório for privado)

1. **Automation Execution › Infrastructure › Credentials** → **Create credential**.
2. **Name:** `GitHub - AAP-RBAC-Org` · **Credential type:** `Source Control`.
3. **Username:** seu usuário do GitHub · **Password:** um *Personal Access
   Token* com permissão de leitura no repositório.
4. **Create credential**.

## 3. Project apontando para o repositório

1. **Automation Execution › Projects** → **Create project**.
2. Preencha:
   - **Name:** `AAP-RBAC-Org`
   - **Organization:** `Default`
   - **Execution environment:** `Default execution environment`
   - **Source control type:** `Git`
   - **Source control URL:** `https://github.com/gpmacena/AAP-RBAC-Org.git`
   - **Source control branch:** `main`
   - **Source control credential:** a do passo 2, se o repo for privado
   - **Options:** marque **Update revision on launch**
3. **Create project** e espere o status do sync ficar **Success**.

> **Já tem um project apontando para este repositório com outro nome?**
> Pode usá-lo, mas informe o nome dele na variável `rbac_jt_project` no
> passo 5. Senão, o JT do passo 5 cria um **segundo** project chamado
> `AAP-RBAC-Org`, e os Job Templates passam a usar esse.

> Se o sync falhar ao instalar a collection `ansible.controller`, confira se
> o Automation Hub está configurado em **Settings › Automation Execution ›
> System** (Galaxy credentials da Organization `Default`), ou use um EE que
> já traga a collection.

## 4. Inventory `Localhost`

Os playbooks rodam em `localhost` e só falam com a API.

1. **Automation Execution › Infrastructure › Inventories** → **Create inventory**.
2. **Name:** `Localhost` · **Organization:** `Default` → **Create inventory**.
3. Aba **Hosts** → **Create host**:
   - **Name:** `localhost`
   - **Variables:**
     ```yaml
     ansible_connection: local
     ansible_python_interpreter: "{{ ansible_playbook_python }}"
     ```
4. **Create host**.

> Se o inventory `Localhost` já existir, pule este passo.

## 5. Job Template que cria os outros Job Templates

Este JT roda `playbooks/job_templates.yml`, que cria os 3 Job Templates do
RBAC já com survey. Faz-se uma vez, e de novo sempre que os surveys mudarem.

1. **Automation Execution › Templates** → **Create template** → **Create job template**.
2. Preencha:
   - **Name:** `RBAC Org - Provisionar Job Templates`
   - **Inventory:** `Localhost`
   - **Project:** `AAP-RBAC-Org`
   - **Execution environment:** `Default execution environment`
   - **Playbook:** `playbooks/job_templates.yml`
   - **Credentials:** `AAP Controller - Admin`
   - **Extra variables** (só o que for diferente do padrão):
     ```yaml
     rbac_jt_project: AAP-RBAC-Org                  # nome do project do passo 3
     rbac_jt_scm_credential: GitHub - AAP-RBAC-Org   # se o repo for privado
     rbac_jt_organization: Default                  # Org onde ficam o project e os JTs
     rbac_jt_inventory: Localhost
     rbac_jt_credential: AAP Controller - Admin
     ```
     O JT cria ou atualiza o project com o nome de `rbac_jt_project`. Use
     **o mesmo nome do passo 3** para não duplicar.
3. **Create job template** → **Launch**.
4. Ao terminar com **Successful**, em **Automation Execution › Templates**
   devem aparecer:
   - `RBAC Org - Garantir Perfis`
   - `RBAC Org - Criar Organization`
   - `RBAC Org - Definir Perfil de Usuário`

## 6. Criar as 4 roles de perfil

1. **Automation Execution › Templates** → `RBAC Org - Garantir Perfis` → **Launch**.
2. Em **Job type**, escolha **Check** (só mostra o que faria) → **Next** → **Launch**.
3. No **Output**, procure:
   - **"ignorando ..."**: permissões que o seu AAP não reconhece. Elas são
     descartadas sem quebrar o job; anote quais foram.
   - **"Permissoes de Organization fora do Administrator"**: o que o AAP
     oferece e o perfil Administrator ainda não tem. Anote para revisar.
4. **Launch** de novo, agora com **Job type = Run**.
5. Confira em **Access Management › Roles**: devem existir `Perfil -
   Administrator`, `Perfil - Operator`, `Perfil - Developer` e `Perfil -
   Auditor`.

> O JT "Criar Organization" também garante as roles. Este passo isolado serve
> para revisar as permissões antes, e para quando você mudar
> `vars/perfis.yml`.

## 7. Criar a primeira Organization (área)

1. **Automation Execution › Templates** → `RBAC Org - Criar Organization` → **Launch**.
2. **Job type:** `Check`. No survey:
   - **Organization (área):** `Infra-Linux`
   - **Descrição:** opcional
   - **Perfis:** deixe os 4 marcados
   - **Authenticator do AD / Grupos do AD:** deixe vazio por enquanto (passo 9)
3. **Launch** e leia o plano no final do output:
   ```
   Organization: Infra-Linux (seria criada)
   Teams e roles: ['Infra-Linux - Administrator <- Perfil - Administrator', ...]
   ```
4. **Launch** de novo com **Job type = Run** e as mesmas respostas.
5. Confira:
   - **Access Management › Organizations** → `Infra-Linux` → aba **Teams**:
     4 Teams `Infra-Linux - {Perfil}`.
   - Abra um Team (ex.: `Infra-Linux - Operator`) → aba **Roles**: deve ter a
     role `Perfil - Operator` em `Infra-Linux`.

Repita para uma **segunda Org** (ex.: `Infra-Windows`). Ela é necessária para
o teste de isolamento do passo 11.

## 8. Usuários de teste

Crie 4 usuários locais, um por perfil, para testar (ou use usuários do AD que
já tenham feito login uma vez):

1. **Access Management › Users** → **Create user**.
2. Ex.: `teste.admin`, `teste.operator`, `teste.developer`, `teste.auditor`.
   **User type:** `Normal user`. Defina uma senha.
3. **Não** adicione os usuários a Organization nem a Team por aqui: isso é
   feito no próximo passo.

## 9. Colocar cada pessoa no seu perfil

### Opção A: pelo Job Template (usuário local ou exceção)

1. **Automation Execution › Templates** → `RBAC Org - Definir Perfil de Usuário` → **Launch**.
2. Survey:
   - **Username:** `teste.operator`
   - **Organization (área):** `Infra-Linux`
   - **Perfil:** `Operator`
3. **Launch**. O resumo do output mostra o Team em que a pessoa entrou e de
   quais saiu.
4. Repita para os outros 3 usuários, cada um com seu perfil.

Para **trocar** o perfil, rode de novo com o perfil novo: a pessoa sai do
Team antigo daquela Org. Para **tirar** a pessoa da Org, use o perfil
`Nenhum`.

### Opção B: pelo AD (recomendado em produção)

Quem está no grupo do AD vira membro do Team sozinho, no login.

1. Descubra o **nome do authenticator** do AD em **Access Management ›
   Authentication Methods**. É o nome que aparece na lista, ex.: `AD Lab`.
2. Tenha o **DN de cada grupo**, um por perfil, ex.:
   `cn=gg_aap_linux_oper,ou=grupos,dc=lab,dc=local`.
3. Rode `RBAC Org - Criar Organization` de novo para a mesma Org, agora
   preenchendo:
   - **Authenticator do AD:** `AD Lab`
   - **Grupos do AD** (um por linha):
     ```
     Administrator=cn=gg_aap_linux_admin,ou=grupos,dc=lab,dc=local
     Operator=cn=gg_aap_linux_oper,ou=grupos,dc=lab,dc=local
     Developer=cn=gg_aap_linux_dev,ou=grupos,dc=lab,dc=local
     Auditor=cn=gg_aap_linux_audit,ou=grupos,dc=lab,dc=local
     ```
4. Confira em **Access Management › Authentication Methods** → `AD Lab` →
   aba **Mapping**. Deve haver um mapa `Infra-Linux - {Perfil} (AD)` do tipo
   **Team**, com gatilho **Based on groups** e o DN do grupo.
5. Entre com um usuário do grupo e confira, no Team, que ele virou membro.

> **Esta parte precisa de validação:** os mapas são criados pela API do
> gateway. Se o job falhar nesse passo, ou se o mapa ficar diferente na tela,
> mande o output e a tela do mapa.
>
> Com os mapas ativos, **mudança de perfil se faz no AD**: quem for colocado
> no Team pelo Job Template e não estiver no grupo é removido no próximo
> login.

## 10. Criar objetos de teste na Org

Entre como **`teste.admin`** e crie, em `Infra-Linux`:

1. **Automation Execution › Infrastructure › Inventories** → um inventory `Linux - Inventario Teste` com o host `servidor-teste-01`.
2. **Automation Execution › Infrastructure › Credentials** → uma credential `Machine` chamada `Linux - SSH Teste`.
3. **Automation Execution › Projects** → um project `Linux - Projeto Teste` com
   a URL `https://github.com/ansible/ansible-tower-samples.git`, branch `master`.
4. **Automation Execution › Templates** → um job template `Linux - Hello World`
   (playbook `hello_world.yml`, o inventory e a credential acima).
5. Um workflow `Linux - Workflow Teste` com o JT acima.

Siga esta ordem: o **Create job template** só fica habilitado depois que
existe um Project na Org (o AAP 2.7 não tem permissão própria de criar JT,
ele exige *use* num Project).

Se o `teste.admin` conseguir criar tudo isso, o Administrator está correto.

## 11. Testar cada perfil

Entre com cada usuário e confira:

| Teste | Admin | Operator | Developer | Auditor |
|---|:-:|:-:|:-:|:-:|
| Vê os objetos da `Infra-Linux` | ✅ | ✅ | ✅ | ✅ |
| Vê **algo** da `Infra-Windows` | ❌ | ❌ | ❌ | ❌ |
| Executa (Launch) o JT | ✅ | ✅ | ✅ | ❌ |
| Edita o JT | ✅ | ✅ | ✅ | ❌ |
| Cria um JT novo | ✅ | ✅ | ✅ | ❌ |
| Cria Credential / Inventory | ✅ | ✅ | ❌ | ❌ |
| Cria Project | ✅ | ✅ | ❌ | ❌ |
| Edita Project | ✅ | ✅ | ✅ | ❌ |
| Cria Workflow | ✅ | ✅ | ✅ | ❌ |
| **Apaga** qualquer objeto | ✅ | ❌ | ❌ | ❌ |
| Sync de Project / Inventory | ✅ | ❌ | ❌ | ❌ |
| Vê o valor das senhas das Credentials | ❌ | ❌ | ❌ | ❌ |

Depois, teste a troca de perfil: rode o passo 9 mudando `teste.operator` para
`Auditor`, entre de novo e confira que ele perdeu a execução e a edição.

## 12. Problemas comuns

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| `Variaveis CONTROLLER_* ausentes` | JT sem a credential do passo 1 | Anexe `AAP Controller - Admin` ao Job Template |
| Sync do Project falha | Repo privado sem credential, ou collection indisponível | Passo 2; conferir o Automation Hub/Galaxy |
| `Usuario '...' nao encontrado` | Usuário do AD que nunca fez login | Peça para a pessoa entrar uma vez no AAP |
| `Team '... - X' nao existe` | Org criada sem esse perfil | Rode o passo 7 incluindo o perfil |
| Job para em "Aguardar ... no controller" | Sincronização gateway → controller lenta | Rode de novo; se persistir, aumente `rbac_sync_retries` |
| **Create job template** aparece cinza (Workflow habilitado) | Não há nenhum Project em que o usuário tenha *use*; o AAP 2.7 libera a criação de JT só a partir disso | Crie um Project e um Inventory na Org (Administrator ou Operator) e recarregue a tela. O Developer não cria Project: numa Org vazia ele depende de um dos dois |
| Usuário não consegue salvar o JT | Escolheu Project ou Inventory de **outra** Org | Use objetos da Org do perfil dele |
| Usuário saiu do Team sozinho | Mapa do AD com revoke e pessoa fora do grupo | Faça a mudança no grupo do AD |
| "ignorando ..." no log | Permissão que o AAP não tem | Normal; anote e revise `vars/perfis.yml` |

## 13. Limpar o ambiente de teste

1. Apague os objetos de teste da `Infra-Linux` (como `teste.admin` ou admin da plataforma).
2. **Access Management › Teams**: apague os Teams `Infra-Linux - *` e `Infra-Windows - *`.
3. **Access Management › Organizations**: apague `Infra-Linux` e `Infra-Windows`.
4. Se usou o AD: **Authentication Methods** → authenticator → **Mapping**,
   apague os mapas `... (AD)`.
5. **Access Management › Users**: apague os usuários `teste.*`.
6. As roles `Perfil - *` podem ficar. Para removê-las, apague em
   **Access Management › Roles**, depois que nenhum Team as usar.

---

## Quando mudar permissões de um perfil

1. Edite `vars/perfis.yml`, faça commit e push.
2. Em **janela de manutenção**, rode `RBAC Org - Garantir Perfis` em **Check**:
   o output diz quais roles seriam recriadas.
3. Rode em **Run**. As roles alteradas são apagadas e recriadas, e as
   atribuições de todas as Orgs são refeitas. A lista guardada fica no output
   do job, caso precise refazer algo à mão.
