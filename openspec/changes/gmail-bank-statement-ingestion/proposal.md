# Proposal: Gmail Bank Statement Ingestion

## Intent

Automate the first useful slice of bank-statement ingestion: read statement PDFs from Gmail and import smart-saver-compatible movement records. `smart-saver` remains the system of record.

## Scope

### In Scope
- Gmail polling and attachment detection for configured bank-statement sources.
- PDF unlock, extraction, normalized movement creation, and retention.
- Configurable source-to-user mapping.
- Automatic AI categorization before import.
- Duplicate detection using `date + amount + description`.
- Import through an authenticated smart-saver MCP/API surface.

### Out of Scope
- Standalone finance UI, reporting, or savings-goal changes.
- Multi-bank/general ingestion beyond the first statement flow.
- Manual review queue, reconciliation, or direct Turso/LibSQL writes.

## Capabilities

### New Capabilities
- `gmail-bank-statement-ingestion`: Gmail PDF ingestion, extraction, retention, user mapping, categorization, dedupe, and import contract.

### Modified Capabilities
- None.

## User and Business Rules

- User ownership MUST be resolved from explicit configuration; missing mappings fail closed.
- Secrets MUST stay in n8n credentials and out of workflow JSON, logs, and artifacts.
- Duplicates MUST be skipped or reported idempotently.
- Original PDFs MUST be retained for audit and reprocessing.

## Approach

Use Docker Compose with n8n and PostgreSQL. n8n handles Gmail polling, PDF unlock, extraction, categorization, dedupe, and retention metadata, then sends normalized records to smart-saver through an app-owned authenticated import surface. Implementation should later be planned as chained, reviewable PR slices; no tasks are created now.

## Affected Areas

| Area | Impact | Description |
|------|--------|-------------|
| `openspec/specs/gmail-bank-statement-ingestion/spec.md` | New | Capability requirements. |
| `docker-compose.yml` | New | n8n/PostgreSQL runtime. |
| `workflows/` | New | n8n workflow export/config. |
| `smart-saver` import surface | Modified | Movement import endpoint/tool. |

## Risks and Open Questions

| Risk | Likelihood | Mitigation |
|------|------------|------------|
| No import idempotency fields. | Med | Define import contract; start with date/amount/description dedupe. |
| Wrong user mapping. | Med | Require explicit mappings and fail closed. |
| Fragile PDF extraction. | Med | Retain PDFs and record failures for reprocessing. |
| Secret leakage. | Med | Use credentials only; redact logs. |

## Rollout and Rollback

Roll out to one mailbox/user mapping first. Roll back by disabling the n8n workflow and import credential; remove imported movements by source/import metadata or reviewed statement batch.

## Dependencies

- Gmail credentials, bank PDF password credential, AI access, and smart-saver import surface.

## Success Criteria

- [ ] A supported Gmail statement PDF creates smart-saver-compatible movement records.
- [ ] Reprocessing the same statement creates no duplicates.
- [ ] Original PDFs are retained and traceable to the import attempt.
- [ ] Mapping, extraction, or import failures are reported.
