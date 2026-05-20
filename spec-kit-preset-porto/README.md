# spec-kit-preset-porto

Preset Spec Kit com overrides de fluxo para projetos Porto. Substitui comandos padrão do Spec Kit por versões alinhadas às convenções e integrações do ambiente Porto.

## Comandos sobrescritos

| Comando | Comportamento customizado |
|---|---|
| `speckit.implement` | Executa tasks sem chamar ferramentas Jira; sync delegado ao hook `after_implement` |
| `speckit.taskstoissues` | Cria Epic → Stories com ACs INVEST extraídos do `spec.md` → Sub-tasks; executa transições de workflow após criar cada Story (`speckit.porto-jira.specstoissues`) |

## Dependências

Requer a extensão `porto-jira` instalada no projeto:

```bash
specify extension add --dev /caminho/para/spec-kit-porto-jira
```

A extensão provê:
- Config `.specify/extensions/porto-jira/porto-jira-config.yml` (mcp_server, project.key, hierarchy, workflow)
- Hooks `after_tasks` e `after_implement` para sync automático com o Jira

## Instalação

```bash
specify preset add --dev /caminho/para/spec-kit-preset-porto
```

## Estrutura

```
spec-kit-preset-porto/
├── preset.yml
├── README.md
└── commands/
    ├── speckit.implement.md
    └── speckit.taskstoissues.md
```
