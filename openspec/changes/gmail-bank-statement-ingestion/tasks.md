# Tasks: Gmail Bank Statement Ingestion

## Review Workload Forecast

| Field | Value |
|-------|-------|
| Estimated changed lines | 620-780 in this repo; PR slices target 120-280 each |
| 800-line budget risk | Low |
| 400-line budget risk | High |
| Chained PRs recommended | Yes; forced by delivery strategy |
| Suggested split | PR 1 foundation → PR 2 workflow → PR 3 import contract artifact → PR 4 integration wiring after external dependency |
| Delivery strategy | force-chained |
| Chain strategy | stacked-to-main |

Decision needed before apply: No
Chained PRs recommended: Yes
Chain strategy: stacked-to-main
400-line budget risk: High
800-line budget risk: Low

### Suggested Work Units

| Unit | Goal | Likely PR | Verification |
|------|------|-----------|--------------|
| 1 | n8n runtime, retention, and non-secret source mapping | PR 1 to main | `docker compose config`; docs review for secret-free examples |
| 2 | Gmail PDF workflow skeleton with extraction, mapping, categorization, dedupe, and failure paths | PR 2 to main after PR 1 | Import workflow JSON; run fixture/mock execution manually |
| 3 | smart-saver import contract artifact and handoff checklist in this repo | PR 3 to main after PR 2 | Validate schema/example payload contains no secrets and matches normalized workflow output |
| 4 | End-to-end wiring docs after external smart-saver import surface exists | PR 4 to main after external dependency | Process same fixture twice against selected import endpoint/tool |

## Phase 1: PR 1 Foundation

- [x] 1.1 Create `docker-compose.yml` with n8n, PostgreSQL, private PDF retention volume, and no embedded secrets.
- [x] 1.2 Create `workflows/config/source-user-map.example.json` showing explicit Gmail/bank source to Clerk user mapping and fail-closed comments.
- [x] 1.3 Create `workflows/README.md` with setup, credentials, retention, rollback, and `docker compose config` verification.

## Phase 2: PR 2 n8n Workflow

- [x] 2.1 Create `workflows/gmail-bank-statement-ingestion.json` with Gmail polling and supported PDF attachment filtering.
- [x] 2.2 Add workflow nodes for ingestion attempt metadata, PDF SHA-256, retention path, and sanitized failure records.
- [x] 2.3 Add unlock/extraction steps that read PDF password credentials only and stop before import on parse failure.
- [x] 2.4 Add mapping, normalization, AI categorization fallback, and local fingerprint dedupe nodes.
- [x] 2.5 Document fixture/mock execution in `workflows/README.md` for detection, missing mapping, extraction failure, and reprocessing scenarios.

## Phase 3: PR 3 Import Contract Artifact

- [x] 3.1 Create `workflows/contracts/bank-statement-import.schema.json` for the smart-saver batch request/response contract.
- [x] 3.2 Create `workflows/contracts/bank-statement-import.example.json` with one income, one expense, nullable category, fingerprints, and sanitized metadata.
- [x] 3.3 Create `workflows/contracts/smart-saver-handoff.md` listing required external smart-saver work: authenticated import surface, user-scoped dedupe, validation, encryption reuse, duplicate skip response, and sanitized errors.
- [x] 3.4 Update `workflows/README.md` to state smart-saver implementation is an external dependency and no sibling repository paths are edited by this change.

## Phase 4: PR 4 End-to-End Verification

- [ ] 4.1 After the external smart-saver import surface exists, wire `workflows/gmail-bank-statement-ingestion.json` to it with credential references only.
- [ ] 4.2 Update `workflows/README.md` with end-to-end runbook, retry eligibility, retained PDF lookup, and rollback by disabling workflow/import credential.
- [ ] 4.3 Verify the same fixture statement twice: first run imports valid rows; second run reports existing/skipped rows without duplicates.
