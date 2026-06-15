# Tech Stack Context

## Current Stack

Agent Forge เป็น markdown-first agent prompt pack ยังไม่มี runtime application, backend service, frontend app, database, หรือ deployment pipeline ใน repo นี้

| Layer | Technology | Version | Notes |
| --- | --- | --- | --- |
| Agent definition | Markdown | N/A | `agents/*.md` |
| Workflow definition | Markdown | N/A | `workflows/*.md` |
| Routing | YAML | N/A | `manifest.yaml` |
| Runner | Ruby CLI | Ruby 2.6+ | `bin/agent-forge`, stdlib only |
| Memory | Markdown | N/A | `memory/*.md` |
| Context | Markdown | N/A | `context/*.md` |
| Docs | Markdown/YAML/JSON | N/A | `docs/`, API spec and data schema |
| Apps | External repos/apps | N/A | `apps/`, project app index and local repos |
| Runtime | External agent runner | User-provided | This repo supplies prompts and protocols only |

## Local Commands

```sh
# List files
find . -maxdepth 2 -type f | sort

# Search agent rules
rg "token-economy|Handoff|Memory" .

# Validate YAML syntax if yq is installed
yq '.' manifest.yaml

# Generate route bundle
bin/agent-forge --json "fix login error"
```

## Constraints

- Keep instructions concise and token-efficient
- Do not store secrets in context or memory
- Treat this repo as reusable guidance; target-project facts must be added before real implementation
- `bin/agent-forge` only builds prompt bundles; LLM/API execution is handled by the caller
