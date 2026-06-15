# Architecture Memory

## Current State

Agent Forge เป็น documentation-driven agent system ไม่มี runtime service ภายใน repo นี้ โครงหลักคือ manifest route -> workflow -> agent prompts -> memory/context protocols

## Service Boundaries

| Area | Owner | Responsibility | Notes |
| --- | --- | --- | --- |
| Routing | `manifest.yaml` | Map user intent to workflow, agents, context, and memory | Source of truth for runner integration |
| Agents | `agents/*.md` | Role-specific engineering behavior | Keep concise and responsibility-focused |
| Workflows | `workflows/*.md` | Ordered process and handoff points | Use manifest before direct workflow selection |
| Memory | `memory/*.md` | Durable rules, protocols, and project knowledge | Write only through memory policy |
| Context | `context/*.md` | Product, stack, domain, glossary | Must be updated for target repo use |
| Docs | `docs/` | API spec, data schema, and contracts | Load index first, then relevant spec only |
| Apps | `apps/` | Related target repos/apps/services | Load index first, then inspect relevant app |

## Architecture Principles

- Business flow should be readable from the main use-case/service file
- Protocol translation belongs at adapters or API boundaries
- Domain rules belong with the owner that changes for that business reason
- Shared code must stay domain-free unless the contract is intentionally shared
- Contract changes require migration and compatibility notes

## Decision Log

| Date | Decision | Reason | Impact |
| --- | --- | --- | --- |
| 2026-06-16 | Use `manifest.yaml` as routing source of truth | Agent runners need deterministic route selection | Requests route to workflows before loading full context |
| 2026-06-16 | Require token economy, handoff, and memory-write policy on every route | Keeps agents concise and prevents memory noise | All workflows must load shared protocols first |
| 2026-06-16 | Add `docs/` and `apps/` indexes | Agents need API/schema contracts and related repo entrypoints | Manifest loads indexes without loading every app/spec |

## Diagrams

```mermaid
flowchart LR
  User["User request"] --> Manifest["manifest.yaml"]
  Manifest --> Workflow["workflow"]
  Workflow --> Agent["agent prompt"]
  Agent --> Handoff["handoff packet"]
  Handoff --> Next["next agent or user"]
  Agent --> Memory["memory write policy"]
```
