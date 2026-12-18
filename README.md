# AAP-RBAC-Org — RBAC do AAP 2.7 segregado por Organization

Automação para montar o RBAC do Ansible Automation Platform 2.7 com uma
responsabilidade clara para cada peça: teste-ingles

| Peça | Função | Exemplo |
|---|---|---|
| **Organization** | **onde** o acesso vale. Uma por área; é a fronteira de isolamento | `Infra-Linux`, `Infra-Windows` |
| **Team** | **quem** recebe. Um por perfil dentro da Org | `Infra-Linux - Operator` |
| **Role** | **o que** pode ser feito. Só 4 no AAP inteiro, reaproveitadas em todas as Orgs | `Perfil - Operator` |

```
Org "Infra-Linux"
 ├─ Team "Infra-Linux - Administrator"  ← role "Perfil - Administrator" @ Infra-Linux
 ├─ Team "Infra-Linux - Operator"       ← role "Perfil - Operator"      @ Infra-Linux
 ├─ Team "Infra-Linux - Developer"      ← role "Perfil - Developer"     @ Infra-Linux
 └─ Team "Infra-Linux - Auditor"        ← role "Perfil - Auditor"       @ Infra-Linux
```

A role é dada ao **Team**, valendo na **Organization**. As pessoas entram no
Team pelo Job Template "Definir Perfil de Usuário". Quem está numa Org não vê
nada das outras.

## AD: só autenticação

O AD é ligado ao AAP **uma única vez**, com **um único grupo** (ex.:
`gg_aap_usuarios`). Ele só decide **quem consegue logar**; **toda a permissão
é gerida no AAP**, pelos Teams.

```
AD                               AAP
gg_aap_usuarios  ──Allow map──►  pode logar (quem não está no grupo é barrado)
                                   │  JT "Definir Perfil de Usuário"
                                   ▼
                                 Team "Infra-Linux - Operator" ← Perfil - Operator @ Infra-Linux
```

- No authenticator LDAP (*Access Management › Authentication Methods*) existe
  só o mapa **Allow** com *Block non-matching users*. **Não** há mapas de Team
  nem de Organization, e a automação não cria nenhum.
- A pessoa só existe no AAP **depois do primeiro login**: ela entra, não vê
  nada, e aí recebe o perfil pelo JT.
- Desligamento: tirar do grupo (ou desativar a conta) bloqueia o login. Rode
  também o JT com perfil **Nenhum** para limpar os Teams.

## Perfis

| Perfil | Credential | Inventory | Project | Job Template | Workflow | Notif. / EE |
|---|---|---|---|---|---|---|
| Administrator | full | full | full | full | full | full |
| Operator | criar·ver·editar·usar | criar·ver·editar·usar | criar·ver·editar·usar | criar·ver·editar·executar | criar·ver·editar·executar | ver |
| Developer | ver·usar | ver·usar | ver·editar·usar | criar·ver·editar·executar | criar·ver·editar·executar | ver |
| Auditor | ver | ver | ver | ver | ver | ver |

*full* = tudo, inclusive apagar, sync, ad hoc e aprovar workflow.
O AAP 2.7 não tem permissão de *ver* Execution Environment: EEs globais são
visíveis para todos, e os da Org para quem enxerga a Org (todos os perfis).
Só o Administrator cria, edita e apaga EE da Org. As
permissões exatas estão em [`vars/perfis.yml`](vars/perfis.yml).

> **Criar Job Template:** o AAP 2.7 não tem a permissão `add_jobtemplate`.
> Cria JT quem tem *use* no Project **e** no Inventory escolhidos (e na
> Credential anexada), todos da Org onde a pessoa tem perfil.

Ao rodar, as permissões são conferidas contra o próprio AAP
(`/api/controller/v2/role_metadata/`). O que ele não reconhecer é ignorado com
aviso, e o log lista as permissões de Organization que o Administrator ainda
não tem.

## Estrutura

```
playbooks/
  perfis.yml         garante as 4 roles "Perfil - X"
  org.yml            cria Org + Teams de perfil + atribuições
  membro.yml         coloca uma pessoa no Team do perfil (e tira dos outros da Org)
  job_templates.yml  cria no AAP o Project e os Job Templates com survey
roles/rbac_org/tasks/
  perfis.yml  org.yml  membro.yml  validar_conexao.yml
vars/
  perfis.yml   os perfis e suas permissões
  conexao.yml  conexão com o AAP (variáveis CONTROLLER_*)
```

## Como validar

> Passo a passo completo pela interface do AAP, com o caminho dos menus e
> checklist por perfil: **[PASSO_A_PASSO_AAP.md](PASSO_A_PASSO_AAP.md)**.

Pré-requisitos no AAP: a credential `AAP Controller - Admin` (tipo *Red Hat
Ansible Automation Platform*), o inventory `Localhost` e o EE `Default
execution environment`. Os nomes podem ser trocados nas variáveis
`rbac_jt_*` de `playbooks/job_templates.yml`.

1. **Provisionar os Job Templates** (da sua máquina, uma vez):
   ```bash
   ansible-galaxy collection install -r collections/requirements.yml
   export CONTROLLER_HOST=https://aap.lab.local CONTROLLER_USERNAME=admin CONTROLLER_PASSWORD='...' CONTROLLER_VERIFY_SSL=false
   ansible-playbook playbooks/job_templates.yml -e rbac_jt_scm_url=https://github.com/<usuario>/<repo>.git
   ```
2. **RBAC Org - Criar Organization**: primeiro em modo *Check* (mostra o
   plano), depois em *Run*. Exemplo: `Infra-Linux`, todos os perfis.
   - No log, revise os avisos *"ignorando ..."* e *"fora do Administrator"*.
3. **RBAC Org - Definir Perfil de Usuário**: coloque um usuário de teste em
   cada perfil.
4. Crie uma segunda Org (`Infra-Windows`) e confirme que o usuário da
   primeira **não vê nada** dela.
5. Entre como cada usuário e confira a matriz. Os objetos de teste podem ser
   criados pelo próprio Administrator da Org: Inventory, Credential, Project,
   JT, Workflow.

### Checklist

- [ ] Administrator cria e apaga Credential, Inventory, Project, Job Template e Workflow
- [ ] Operator cria e edita, mas **não apaga**
- [ ] Developer cria JT e Workflow e edita Project, mas **não cria** Credential nem Inventory
- [ ] Auditor só vê; não executa nem edita
- [ ] Ninguém vê nada de outra Org
- [ ] Trocar o perfil do usuário tira o acesso do perfil antigo
- [ ] (AD) Usuário fora do grupo não consegue logar
- [ ] (AD) Usuário do grupo entra sem nenhum acesso; recebe o perfil pelo JT e **continua no Team depois de logout/login**

## Pontos de atenção

- **Roles valem para todas as Orgs.** Alterar uma permissão em
  `vars/perfis.yml` muda o perfil de todas as áreas. Como o AAP 2.7 não
  propaga essa alteração para o gateway, a role é **apagada e recriada**, e as
  atribuições são refeitas. Durante alguns segundos ninguém tem aquele perfil.
  Faça isso em janela de manutenção, rodando antes em *Check*. As atribuições
  guardadas ficam no log do job.
- **"Remove users" do authenticator (a validar):** se essa opção tirar das
  Teams, a cada login, quem não foi colocado por um mapa, o perfil dado pelo
  JT se perde. Teste com logout/login (checklist acima); se o usuário sair
  do Team, desmarque a opção.
- **Sessões ativas** continuam até expirar. Para desligamento imediato,
  desative a conta no AD **e** rode o JT com perfil `Nenhum`.
- **Recursos compartilhados entre áreas** (credentials, EEs, workflows de ponta
  a ponta) precisam de permissão objeto a objeto entre Orgs. Isso não está
  coberto aqui.
- Perfis retirados de uma Org (rodar de novo com menos perfis) **não** têm o
  Team apagado. Remova pela UI.
Sua nova linha aqui
