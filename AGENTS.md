---
contract: "DOCUMENTATION_CONTRACT.md"
id: "AGENTS"
version: "1.0.0"
owner: "contracts-team"
status: "implemented"
last_verified: "2026-12-07"
---
# AGENTS.md

mw-contracts — Interface and Contract Authority.

## Exec

| Key | Value |
|---|---|
| Mode | Autonomous. Zero micro-confirmations on safe tasks. |
| Repo | `A-L-L-A-H/mw-contracts` · branch `main` |
| Stack | JSON / OpenAPI |
| Profile | contract-repo |
| Loop | `DISCOVER → PLAN → AUDIT → IMPLEMENT → VERIFY → DOCUMENT → PUSH → EVOLVE` |

## Responsibilities

- Shared OpenAPI definitions
- Shared JSON Schemas
- AsyncAPI where needed
- Shared data contracts
- Event schemas
- Error contracts
- Compatibility policy
- Versioning policy
- Generated SDK specifications
- Contract changelogs

## Directory Structure

- `schemas/` — Shared JSON Schemas
- `openapi/` — Shared OpenAPI definitions
- `events/` — Event schemas
- `tests/` — Contract validation tests
- `docs/` — Contract documentation
- `scripts/` — Contract generation scripts

## Commands

- `npm test` — Run contract validation tests

## Standards

- OpenAPI 3.1.0 — https://spec.openapis.org/oas/3.1.0
- JSON Schema — https://json-schema.org/
- Semantic Versioning — https://semver.org/

## Forbidden

- Do not own runtime API implementations or product business logic
- Runtime implementations belong to product repositories
