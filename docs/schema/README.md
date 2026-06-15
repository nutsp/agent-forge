# Data Schemas

## Purpose

เก็บ database schema, event schema, file schema, และ migration notes ของ target project

## Recommended Files

- `database.md`
- `events.md`
- `files.md`
- `migrations.md`
- `erd.md`

## Agent Rules

- Backend and QA agents must inspect relevant schema before data/state changes
- Architect must define migration and rollback impact for schema changes
- Reviewer must check backward compatibility and data invariant risk
