# porto-jira — Extensão SpecKit para Jira

Integração Jira customizada para o projetos da Porto. Substitui a extensão comunitária
`spec-kit-jira` com stories ricas, workflow próprio e sync granular de tasks.

## O que resolve

| # | Problema | Comportamento anterior | Comportamento desta extensão |
|---|----------|----------------------|------------------------------|
| 1 | Stories com descrição vaga | "Phase from spec: X\nTasks: T001..." | Contexto completo + critérios de aceite INVEST do spec.md |
| 2 | Sync somente no final | Sync manual após todo o implement | Hook `after_implement` + comando `sync-task` para sync individual |
| 3 | Stories criadas em Backlog | Sem transição após criação | Cascata automática: Backlog → Refiner → Tec Refiner → Ready To Dev |
| 4 | Status final vai para Done | Transição direta para Done | Navega pelo workflow até "Deploy" sem pular etapas |

## Estrutura

```
spec-kit-porto-jira/
├── extension.yml                  # Manifesto da extensão
├── porto-jira-config.template.yml  # Template de configuração
├── README.md
└── commands/
    ├── specstoissues.md           # Cria hierarquia Epic → Stories → Sub-tasks
    ├── sync-status.md             # Sync batch de todas as tasks
    └── sync-task.md               # Sync de uma task específica por ID
```

## Instalação

```bash
# A partir do diretório do repositório central-specs
specify extension add --dev /caminho/para/spec-kit-porto-jira

# Remover a extensão jira comunitária (não será mais necessária)
specify extension remove jira
```

O `--dev` cria um symlink — alterações nos arquivos da extensão são refletidas imediatamente.

## Configuração

Após instalar, copie o template e ajuste:

```bash
cp .specify/extensions/porto-jira/porto-jira-config.template.yml \
   .specify/extensions/porto-jira/porto-jira-config.yml
```

Edite `porto-jira-config.yml` com as chaves do seu projeto e workflow.

## Comandos

### `speckit.porto-jira.specstoissues`

Cria a hierarquia Epic → Stories → Sub-tasks no Jira a partir do `spec.md` e `tasks.md`.

- Extrai critérios de aceite INVEST de cada User Story do spec.md
- Cria Stories com descrição rica (narrativa + ACs + regras + DoD + tasks)
- Após criar cada Story, executa a cascata de transições configurada
- Salva `jira-mapping.json` para uso pelos comandos de sync

```bash
speckit run speckit.porto-jira.specstoissues
speckit run speckit.porto-jira.specstoissues --spec meu-spec
```

**Alias:** `speckit.specstoissues`

---

### `speckit.porto-jira.sync-status`

Lê o `tasks.md`, compara com `jira-mapping.json` e transiciona todas as issues
desatualizadas para o status correto no workflow.

- `[x]` → navega até `workflow.task_complete_status` (ex: "Deploy")
- `[~]` → transiciona para `workflow.task_in_progress_status` (ex: "In Progress")
- `[ ]` → sem transição

```bash
speckit run speckit.porto-jira.sync-status
```

**Alias:** `speckit.jira.sync-status`

---

### `speckit.porto-jira.sync-task`

Sincroniza uma task específica por ID. Use durante o implement para visibilidade
contínua sem esperar o final da sessão.

```bash
speckit run speckit.porto-jira.sync-task T001
speckit run speckit.porto-jira.sync-task --task T001 --status in_progress
speckit run speckit.porto-jira.sync-task --task T002 --status done
```

## Hooks automáticos

A extensão registra dois hooks no manifesto:

| Hook | Comando | Prompt |
|------|---------|--------|
| `after_tasks` | `specstoissues` | "Criar issues no Jira com detalhes completos...?" |
| `after_implement` | `sync-status` | "Sincronizar tasks implementadas para o Jira?" |

Ambos são `optional: true` — o usuário confirma antes da execução.

## Configuração do extensions.yml

Após instalar a extensão, adicione o hook `after_implement` no `extensions.yml` do repositório:

```yaml
after_implement:
  - extension: git
    command: speckit.git.commit
    enabled: true
    optional: true
    prompt: "Commit das implementações?"
  - extension: porto-jira
    command: speckit.porto-jira.sync-status
    enabled: true
    optional: true
    prompt: "Sincronizar tasks implementadas para o Jira?"
```

O hook `after_tasks` é registrado automaticamente pelo manifesto da extensão.

## Workflow configurado

O workflow padrão da porto:

```
Backlog → Em Refinamento → Em Refinamento Técnico → Preparado Para Desenvolviento → Selecionado para Desenvolvimento → Em Desenvolvimento → Pronto para Teste → Em Testes → Testado → Em Homologação → Homologado → Preparação para Implantação → Pronto para Implantar → Pronto
```

- **Stories criadas** percorrem: Backlog → Em Refinamento → Selecionado para Desenvolvimento
- **Tasks completadas** (`[x]`) vão para: Pronto
- **Tasks em andamento** (`[~]`) vão para: Fazendo

O campo `fallback_to_sequence: true` garante navegação passo a passo quando
não há transição direta disponível entre dois estados.
