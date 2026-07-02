# Gmail bank statement workflow foundation

This directory contains the runtime foundation and configuration artifacts for the Gmail bank statement ingestion change. It prepares n8n and PostgreSQL, documents private PDF retention, and provides example mapping data without embedding secrets.

## Quick path

1. Copy the example mapping structure into a private local file and replace every example source and Clerk user identifier.
2. Provide Gmail, PDF password, AI, and smart-saver credentials through n8n credentials only.
3. Validate the container configuration with `docker compose config` before starting the stack.

## Setup

### Runtime services

- `docker-compose.yml` starts `n8n` and `postgres`.
- `postgres_data` stores PostgreSQL state.
- `n8n_data` stores n8n state.
- `pdf_retention` stores retained statement PDFs on a private Docker volume mounted at `/data/retained-pdfs` inside the n8n container.

### Local environment

Create a local `.env` file beside `docker-compose.yml` before running the stack.

Required local values:

| Variable | Purpose |
|----------|---------|
| `POSTGRES_PASSWORD` | PostgreSQL password for the local runtime. |
| `N8N_HOST` | n8n host name used in local URLs. |
| `N8N_EDITOR_BASE_URL` | Base URL for the editor UI. |
| `WEBHOOK_URL` | Base URL for workflow webhooks. |

Optional local values include `POSTGRES_DB`, `POSTGRES_USER`, `N8N_PORT`, `N8N_PROTOCOL`, and `GENERIC_TIMEZONE`.

## Credentials and secrets

Store all secrets in n8n credentials, not in repository files.

| Secret class | Allowed location | Forbidden location |
|--------------|------------------|--------------------|
| Gmail OAuth or app credentials | n8n credential store | Workflow JSON, mapping files, compose file defaults |
| PDF password | n8n credential store | Mapping files, docs, logs |
| AI access token | n8n credential store | Workflow exports, docs, logs |
| smart-saver auth token | n8n credential store | Workflow exports, compose file defaults, retained artifacts |

The smart-saver import implementation is an external dependency. This repository documents the contract artifacts only and does not edit sibling repository paths.

Fail closed on missing configuration:

- Missing source mapping must stop the workflow before import.
- Missing credentials must stop the workflow before unlock, categorization, or import.
- Sanitized failure reporting must never include secret-derived values.

## Source mapping

Use `workflows/config/source-user-map.example.json` as a structure reference only.

- Replace every example source key, email address, and Clerk user ID.
- Keep the real mapping file private and outside committed artifacts when it contains production identifiers.
- Do not add fallback ownership rules. Explicit mapping is required for every source.

## Retention

- Retained PDFs live on the private `pdf_retention` Docker volume.
- The retention mount is intended for audit and reprocessing, not for public sharing.
- Keep filenames and metadata sanitized when later workflow steps record hashes, paths, or failure details.
- Back up or inspect the retention volume using Docker-managed access rather than copying files into versioned project artifacts.

## Fixture and mock execution

Use fixture or mock inputs to validate the workflow skeleton before PR 4 wires the downstream endpoint. PR 3 adds only the import contract artifacts and handoff documentation.

### Quick path

1. Import `workflows/gmail-bank-statement-ingestion.json` into n8n with the workflow disabled.
2. Replace placeholder Gmail and PDF-password credentials with local n8n credentials only.
3. Inject fixture or mock payloads at the Gmail/message stage and confirm the expected terminal node or sanitized failure record.

### Scenario checklist

| Scenario | How to simulate | Expected result |
|----------|-----------------|-----------------|
| Detection | Provide a PDF binary named like `bank-of-example-statement.pdf` from a sender matching `example-bank.test`. | `Expand Supported Attachments` emits one ingestion attempt and ignores unrelated attachments. |
| Missing mapping | Change `sourceKey` to a value not present in the mapping example before `Resolve Source Mapping`. | `Sanitize Failure Record` reports a mapping failure and no import payload is emitted. |
| Extraction failure | Use a fixture filename containing `parse-fail` or set `mockScenario` to `extraction-failure` before `Extract PDF Movements`. | `Extraction Succeeded?` follows the failure branch and no downstream normalization or import preparation runs. |
| Reprocessing / dedupe | Send duplicate mock movements with the same date, amount, and description into `Extract PDF Movements`. | `Local Fingerprint Dedupe` keeps one movement per fingerprint and reports duplicates in `dedupe.duplicateCount`. |

### Notes

- The workflow still stops at `Await Import Contract` by design until the external smart-saver import surface exists.
- The placeholder ownership map uses the same example identifiers as `workflows/config/source-user-map.example.json`; replace them only in private local configuration.
- Sanitized failure records must include source, step, reason, and retry eligibility without exposing passwords, tokens, or mailbox secrets.

## Verification

Run the compose validation before starting containers:

```bash
docker compose config
```

Expected result:

- Compose renders both services and all three named volumes.
- No real secret values appear in the rendered configuration.
- The `pdf_retention` volume remains a Docker-managed private volume.

## Rollback

If this foundation slice must be rolled back:

1. Stop the stack with `docker compose down`.
2. Disable the n8n workflow before deleting or rotating credentials.
3. Preserve retained PDFs when investigation or reprocessing is still required.
4. Remove containers or volumes only after confirming no audit or recovery need remains.

## Import contract status

- `workflows/contracts/bank-statement-import.schema.json` defines the request and response shape for the external handoff.
- `workflows/contracts/bank-statement-import.example.json` shows a sanitized example payload with nullable category handling and duplicate-skip reporting.
- `workflows/contracts/smart-saver-handoff.md` lists the required smart-saver work before PR 4 can wire a real endpoint.

## Next step

The next implementation slice is PR 4: end-to-end wiring after the external smart-saver dependency is available.
