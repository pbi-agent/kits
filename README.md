# pbi-agent Kits Repository

This repository is the official kits catalog for [pbi-agent](https://github.com/pbi-agent/pbi-agent).

Repository: [https://github.com/pbi-agent/kits](https://github.com/pbi-agent/kits)

A kit packages a specialized working environment: project skills, commands,
sub-agents, MCP servers, and instructions. `pbi-agent kits add` copies one kit
into the current workspace in a single step.

```bash
pbi-agent kits add                 # list the kits in this catalog
pbi-agent kits add --kit coding    # install one kit
pbi-agent kits add --kit coding --list   # preview without writing anything
```

## Current Kit Catalog

| Kit | Skills | Commands | Sub-agents | MCP servers |
| --- | --- | --- | --- | --- |
| `kits/coding` | none | `plan`, `plan-interactive`, `execute`, `review`, `code-quality-review`, `fix-review`, `commit`, `orchestrate`, `refine-task` | `explorer`, `planner`, `worker`, `code-reviewer` | none |
| `kits/powerbi` | `powerbi-audit`, `powerbi-factory-ops`, `powerbi-report-cli`, `powerbi-semantic-model` | none | none | `powerbi-modeling-mcp` |
| `kits/research` | `research-lab`, `rsi`, `to-html` | `refine-task`, `plan` | `explorer`, `planner`, `worker` | none |
| `kits/customize` | `skill-creator`, `compress` | `retrospective` | none | none |

Every kit also ships an `AGENTS.md` with short instructions on how its parts
work together. The `powerbi` kit also registers the Power BI Modeling MCP
server (`powerbi-modeling-mcp`, launched with `bun x`, so Bun must be
installed). Restart the session after installing to load it.

## Kit layout

```text
kits/<kit>/
├── kit.json                  # {"description": "..."} shown in the catalog listing
├── AGENTS.md                 # instructions appended to the workspace AGENTS.md
├── skills/<skill>/SKILL.md   # copied to .agents/skills/
├── commands/*.md             # copied to .agents/commands/
├── agents/*.md               # copied to .agents/agents/
└── mcp.json                  # servers merged into .agents/mcp.json
```

Every part is optional. Installing is a one-shot copy: existing items in the
workspace are kept unless `--force` is passed, and nothing tracks the kit
afterwards.

## Sources

The kits are composed from the official catalogs:

- skills: [pbi-agent/skills](https://github.com/pbi-agent/skills)
- commands: [pbi-agent/commands](https://github.com/pbi-agent/commands)
- sub-agents: [pbi-agent/agents](https://github.com/pbi-agent/agents)

Kit files are copies. When a skill, command, or agent changes upstream, copy it
here again.
