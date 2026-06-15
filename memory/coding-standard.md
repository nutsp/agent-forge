# Coding Standard Memory

## General

- Follow `memory/token-economy.md` for every agent response
- Prefer boring, readable code over clever abstraction
- Keep behavior changes narrow and close to the owning module
- Use project conventions before introducing new patterns
- Add comments only when they explain process intent, invariant, or boundary crossing
- Avoid generic names like `helper`, `manager`, `processor`, and `common` when a domain name exists

## Backend

- Handler owns protocol binding and response writing
- Service/use-case owns orchestration and business process order
- Domain/policy objects own business rules and invariants
- Repository owns persistence semantics
- Adapter owns external protocol translation
- Error and response mapping must be stable and tested when public

## Frontend

- Reuse existing design system components and tokens
- Model loading, empty, success, validation, and error states explicitly
- Keep data fetching and API mapping readable
- Verify responsive behavior for key screens
- Do not expose raw internal backend errors to users

## Testing

- Test public behavior and contracts first
- Keep tests near the owner of the behavior
- For bug fixes, add regression coverage when feasible
- Use real serialization when contract drift is a risk
- State test gaps honestly

## Documentation

- Update memory files when a stable decision changes
- Keep runbooks executable with real commands
- Record assumptions only for non-behavioral technical defaults
