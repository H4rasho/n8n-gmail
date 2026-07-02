# Design: Gmail Bank Statement Ingestion

## Technical Approach

Build the first useful slice as an n8n-owned ingestion pipeline and an app-owned smart-saver import boundary. n8n polls Gmail, filters supported PDF attachments, unlocks and extracts candidate movements, retains the original PDF with trace metadata, resolves ownership from explicit configuration, optionally categorizes with AI, and sends only validated batches to smart-saver. smart-saver remains responsible for authentication, validation, encryption, idempotent persistence, and cache revalidation. Direct Turso/LibSQL writes from n8n are rejected as out of scope.

## Architecture Decisions

| Decision | Options considered | Choice and rationale |
|---|---|---|
| Import boundary | Existing per-movement MCP tool, new batch API/MCP tool, direct DB write | Add a smart-saver-owned batch import contract. Existing MCP patterns already authenticate with Clerk, but one-by-one `create-movement` lacks batch idempotency. Direct DB writes bypass auth, encryption, and domain rules. |
| Idempotency owner | n8n-only dedupe, smart-saver-only dedupe, both | Use both. n8n computes candidate fingerprints for local skip/reporting; smart-saver enforces final dedupe by user plus `date + amount + normalized description` before insert. |
| PDF retention | Gmail only, database blob, filesystem/object volume | Retain original PDFs in n8n-managed durable storage mounted from Docker Compose, with metadata in workflow state/PostgreSQL. This keeps raw statements out of smart-saver while enabling audit and reprocessing. |
| User mapping | Infer from email, ask AI, explicit source map | Explicit source-to-Clerk-user map only. Missing mappings fail closed to prevent cross-user financial writes. |

## Data Flow

```text
Gmail Trigger
  -> Attachment Filter
  -> Ingestion Attempt + PDF Retention
  -> PDF Unlock/Extraction
  -> Source-to-User Mapping
  -> Normalize + AI Categorize
  -> Local Dedupe
  -> smart-saver Import Contract
  -> Attempt Result / Failure Report
```

n8n workflow boundaries: n8n owns Gmail polling, PDF password credential access, PDF file retention, extraction, category suggestion, mapping lookup, and operational reports. smart-saver owns accepted movement persistence, validation against the current user/category model, encryption of movement `name` and `amount`, and any database writes.

## File Changes

| File | Action | Description |
|---|---|---|
| `docker-compose.yml` | Create | Run n8n with PostgreSQL and a mounted retention volume for PDFs. |
| `workflows/gmail-bank-statement-ingestion.json` | Create | Exported n8n workflow with credential references only; no secrets embedded. |
| `workflows/config/source-user-map.example.json` | Create | Non-secret example map from Gmail/bank source identifiers to smart-saver Clerk user targets. |
| `workflows/README.md` | Create | Setup, credential, retention, and recovery notes. |
| `smart-saver/app/mcp/route.ts` or `smart-saver/app/api/imports/bank-statements/route.ts` | Modify/Create | Add authenticated batch import surface; do not use legacy `app/api/route.ts` direct `expenses` insert. |
| `smart-saver/app/core/movements/**` | Modify | Add import validation/dedupe helpers that reuse existing movement creation/encryption patterns. |

## Interfaces / Contracts

```ts
type BankStatementImportRequest = {
  source: { provider: string; mailbox: string; messageId: string; attachmentId: string; pdfSha256: string };
  targetUserId: string; // Clerk user id from explicit n8n mapping
  movements: Array<{
    transaction_date: string; // YYYY-MM-DD
    amount: number; // positive amount; type carries direction
    movement_type_id: number; // 1 income, 3 expense for first slice
    name: string;
    category_id: number | null;
    fingerprint: string; // sha256(date|amount|normalizedName)
  }>;
};
```

Response returns `importBatchId`, inserted/skipped counts, per-row status, and sanitized errors. Secrets never appear in requests, workflow exports, logs, or failure reports.

## Failure Handling / Observability

Every attempt records source identifiers, retained PDF path/hash, step, sanitized reason, retry eligibility, import result, and timestamps. Unlock, extraction, mapping, retention, categorization, dedupe, and import failures stop the batch before partial downstream import unless smart-saver returns row-level skipped duplicates.

## Security / Privacy

Gmail, PDF password, AI, and smart-saver tokens stay in n8n credentials. PDF retention storage is private, durable, and excluded from repository artifacts. n8n logs only source metadata and hashes. smart-saver continues encrypting sensitive movement fields before storage.

## Testing Strategy

| Layer | What to Test | Approach |
|---|---|---|
| Unit | normalization, fingerprinting, mapping fail-closed, import validation | Add tests when a runner exists; otherwise include fixture-driven scripts in first slice. |
| Integration | Gmail fixture PDF through workflow to mocked smart-saver import | Use a sample retained PDF and mocked credentials. |
| E2E | Reprocess same statement without duplicate movements | Run workflow twice against test smart-saver user. |

## Migration / Rollout

No migration is required in n8n. Roll out to one mailbox/source-user mapping with workflow disabled by default, then enable polling. Roll back by disabling the workflow and smart-saver import credential; remove imported rows by import metadata if added, otherwise by reviewed batch result.

## Open Questions

- [ ] Should the first smart-saver import surface be MCP-only or an HTTP route optimized for n8n?
- [ ] Should smart-saver add import metadata columns/tables now, or rely on response logs for the first slice?
