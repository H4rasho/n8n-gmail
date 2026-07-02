# Apply Progress: Gmail Bank Statement Ingestion

## Batch

- Change: `gmail-bank-statement-ingestion`
- Mode: Standard
- Delivery strategy: forced chained PR slice
- Chain strategy: stacked-to-main
- Current slice: PR 4 End-to-End Verification
- Scope: cumulative progress through tasks 1.1-1.3, 2.1-2.5, and 3.1-3.4; PR 4 is blocked by the missing external smart-saver import surface

## Completed Tasks

- [x] 1.1 Create `docker-compose.yml` with n8n, PostgreSQL, private PDF retention volume, and no embedded secrets.
- [x] 1.2 Create `workflows/config/source-user-map.example.json` showing explicit Gmail/bank source to Clerk user mapping and fail-closed comments.
- [x] 1.3 Create `workflows/README.md` with setup, credentials, retention, rollback, and `docker compose config` verification.
- [x] 2.1 Create `workflows/gmail-bank-statement-ingestion.json` with Gmail polling and supported PDF attachment filtering.
- [x] 2.2 Add workflow nodes for ingestion attempt metadata, PDF SHA-256, retention path, and sanitized failure records.
- [x] 2.3 Add unlock/extraction steps that read PDF password credentials only and stop before import on parse failure.
- [x] 2.4 Add mapping, normalization, AI categorization fallback, and local fingerprint dedupe nodes.
- [x] 2.5 Document fixture/mock execution in `workflows/README.md` for detection, missing mapping, extraction failure, and reprocessing scenarios.
- [x] 3.1 Create `workflows/contracts/bank-statement-import.schema.json` for the smart-saver batch request/response contract.
- [x] 3.2 Create `workflows/contracts/bank-statement-import.example.json` with one income, one expense, nullable category, fingerprints, and sanitized metadata.
- [x] 3.3 Create `workflows/contracts/smart-saver-handoff.md` listing required external smart-saver work: authenticated import surface, user-scoped dedupe, validation, encryption reuse, duplicate skip response, and sanitized errors.
- [x] 3.4 Update `workflows/README.md` to state smart-saver implementation is an external dependency and no sibling repository paths are edited by this change.

## Blocked Tasks

- [ ] 4.1 After the external smart-saver import surface exists, wire `workflows/gmail-bank-statement-ingestion.json` to it with credential references only.
- [ ] 4.2 Update `workflows/README.md` with end-to-end runbook, retry eligibility, retained PDF lookup, and rollback by disabling workflow/import credential.
- [ ] 4.3 Verify the same fixture statement twice: first run imports valid rows; second run reports existing/skipped rows without duplicates.

## Blockers

- The workflow still terminates at `Await Import Contract`, with `importReady: false`, so no authenticated smart-saver handoff is available to wire from this repository.
- `workflows/README.md` and `workflows/contracts/smart-saver-handoff.md` both explicitly state that PR 4 depends on an external smart-saver import surface that does not exist/configure within the current repo boundary.
- Exact next dependency: a real authenticated smart-saver import surface (HTTP route or MCP tool) must exist and be configured for n8n credentials before PR 4 can wire the live handoff and run the duplicate-proof end-to-end verification.

## Files Changed

| File | Action | Notes |
|------|--------|-------|
| `docker-compose.yml` | Created | Added n8n and PostgreSQL services with named volumes for runtime data and private PDF retention; no real secrets embedded. |
| `workflows/config/source-user-map.example.json` | Created | Added explicit example source-to-Clerk-user mappings with fail-closed metadata and no secrets. |
| `workflows/README.md` | Updated | Added fixture/mock workflow validation guidance for detection, mapping failure, extraction failure, and dedupe/reprocessing scenarios. |
| `workflows/gmail-bank-statement-ingestion.json` | Created | Added the PR 2 workflow skeleton for Gmail polling, supported PDF filtering, attempt metadata, PDF hash/retention metadata, unlock/extraction placeholders, mapping, normalization, categorization fallback, dedupe, and sanitized failure branches. |
| `workflows/contracts/bank-statement-import.schema.json` | Created | Defined the external smart-saver batch request/response schema with sanitized source metadata, fingerprint rules, and duplicate-skip response semantics. |
| `workflows/contracts/bank-statement-import.example.json` | Created | Added a sanitized request/response example with one income row, one expense row, nullable category handling, and duplicate reporting. |
| `workflows/contracts/smart-saver-handoff.md` | Created | Documented the external smart-saver work required before PR 4 can wire a live import surface. |
| `workflows/README.md` | Updated | Clarified the external dependency boundary, added contract artifact references, and stated that no sibling repository paths are edited by this change. |
| `openspec/changes/gmail-bank-statement-ingestion/tasks.md` | Updated | Marked PR 1 Foundation and PR 2 workflow tasks as complete. |
| `openspec/changes/gmail-bank-statement-ingestion/tasks.md` | Updated | Marked PR 3 import contract artifact tasks as complete while keeping PR 4 unchecked. |
| `openspec/changes/gmail-bank-statement-ingestion/apply-progress.md` | Updated | Merged prior cumulative progress and recorded the PR 4 blocker plus the exact external dependency required before end-to-end wiring can start. |

## Verification

| Command | Outcome |
|---------|---------|
| `docker compose config` | Could not run in this workspace because `docker` is not installed (`/usr/bin/bash: line 1: docker: command not found`). |
| `python3 -m json.tool workflows/gmail-bank-statement-ingestion.json` | Passed; the workflow export is valid JSON. |
| `python3` structural check for required nodes, deferred import boundary, and placeholder-secret scan | Passed; required workflow nodes exist, import wiring remains deferred at `Await Import Contract`, and the file contains only placeholders/example identifiers. |
| `python3 -m json.tool workflows/contracts/bank-statement-import.schema.json` | Passed; the schema artifact is valid JSON. |
| `python3 -m json.tool workflows/contracts/bank-statement-import.example.json` | Passed; the example artifact is valid JSON. |
| `python3` schema-shape validation for `workflows/contracts/bank-statement-import.example.json` | Passed; the example satisfies the required contract structure, fingerprint/date patterns, nullable category handling, and sanitized retention metadata shape. |
| `python3` placeholder/secret scan for `workflows/contracts/*` and `workflows/README.md` | Passed; files contain example identifiers only and no real tokens, production mailbox names, live endpoints, or user ids. |
| `rg -n "Await Import Contract|importReady|external smart-saver dependency|No end-to-end import wiring" workflows/gmail-bank-statement-ingestion.json workflows/README.md workflows/contracts/smart-saver-handoff.md` | Passed; confirmed the workflow still stops before import wiring and repository docs declare PR 4 blocked until the external smart-saver import surface exists. |

## Risks

- Example compose defaults still require maintainers to supply local non-example values before running beyond configuration validation.
- Real source mapping files must remain private when they contain production mailbox or user identifiers.
- Compose syntax was not machine-validated here because Docker Compose is unavailable in the workspace.
- The workflow uses placeholder Gmail and PDF-password credential references and intentionally stops before import wiring, so a maintainer must complete PR 3 and PR 4 before production use.
- The mapping node currently mirrors the committed example identifiers; maintainers must replace them with private local configuration before enabling the workflow.
- The contract artifact defines the handoff shape, but smart-saver must still implement the authenticated import surface, validation, encryption reuse, and final user-scoped dedupe before end-to-end testing.
- PR 4 cannot proceed inside this repository alone because the required authenticated smart-saver import surface is external and currently unavailable/configured in the known workspace boundary.

## Deviations from Design

- The workflow keeps the source-user mapping as placeholder example data inside the mapping node for importable skeleton behavior; production configuration still needs a private runtime mapping source before enablement.

## Next Slice

- Resolve blocker first: provide and configure the external authenticated smart-saver import surface, then resume PR 4 end-to-end wiring, runbook updates, and idempotent reprocessing validation.
