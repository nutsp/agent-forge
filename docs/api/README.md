# API Specs

## Purpose

เก็บ API contract ของ service ใน target project

## Recommended Files

- `openapi.yaml` หรือ `openapi.json`
- `endpoints.md`
- `auth.md`
- `errors.md`
- `examples/`

## Agent Rules

- Backend and frontend agents must inspect relevant API spec before changing API integration
- Reviewer must check request, response, status code, error code, and auth impact
- If spec is missing or stale, ask or inspect the source app under `apps/`
