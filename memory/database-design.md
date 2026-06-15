# Database Design Memory

## Current State

Repo นี้ไม่มี database หรือ persistence runtime ใช้ markdown files เป็น durable knowledge store

## Principles

- Database constraints should protect important invariants, not only application code
- Migrations must include forward path, rollback or recovery notes, and data backfill plan when needed
- Avoid ambiguous nullable fields; document whether null means unknown, not applicable, or not loaded
- Store external IDs separately from internal IDs when both exist
- Treat timestamps with explicit timezone semantics

## Tables

| Store | Owner | Purpose | Important Constraints |
| --- | --- | --- | --- |
| `memory/*.md` | Agent Forge | Durable agent/team knowledge | No secrets, no unverified behavior assumptions |
| `context/*.md` | Agent Forge / target project owner | Project facts used for decisions | Must be updated before target-project implementation |
| `docs/schema/*` | Target project owner | Data schema and migration source-of-truth | Load only relevant schema files |
| `manifest.yaml` | Agent Forge | Routing config | Paths must exist and routes must stay concise |

## Migration Checklist

- What data changes?
- Is the change backward compatible?
- Does application code deploy before or after migration?
- Is backfill required?
- How is rollback handled?
- What queries or dashboards verify success?

## Query And Performance Notes

- Use `rg` to search rules before reading full files
- Prefer route-specific context loading from `manifest.yaml`
