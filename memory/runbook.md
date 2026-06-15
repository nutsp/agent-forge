# Runbook Memory

## Local Development

```sh
find . -maxdepth 2 -type f | sort
rg "token-economy|handoff-protocol|memory-write-policy|manifest.yaml|Handoff" .
ruby -e 'require "yaml"; YAML.load_file("manifest.yaml"); puts "manifest yaml ok"'
bin/agent-forge --list-routes
```

## Test Commands

```sh
# Structural smoke check
find . -maxdepth 2 -type f | sort

# Routing/protocol reference check
rg "token-economy|handoff-protocol|memory-write-policy|manifest.yaml|Handoff" .

# YAML syntax check
ruby -e 'require "yaml"; YAML.load_file("manifest.yaml"); puts "manifest yaml ok"'

# Runner smoke check
bin/agent-forge --json "fix login error"
```

## Deployment

| Environment | Command or Pipeline | Verification | Rollback |
| --- | --- | --- | --- |
| Local | Edit markdown/YAML files | Run structural and YAML checks | Revert the edited files |
| Staging | Target runner integration | Route sample requests through `manifest.yaml` | Restore previous manifest/workflow files |
| Production | Target runner rollout | Confirm correct route, concise output, no secret writes | Roll back runner config or repo version |

## Health Checks

- Liveness: manifest file is readable
- Readiness: manifest paths exist and YAML parses
- Metrics: token usage per request, route accuracy, clarification rate
- Logs: selected route, loaded files, handoff summaries, memory writes

## Incident Notes

Use this section to record recurring operational issues, known mitigations, and escalation paths.
