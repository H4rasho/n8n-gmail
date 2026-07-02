## Exploration: Gmail bank statement ingestion

### Current State
`n8n-gmail` still has only OpenSpec scaffolding, so the integration boundary is being designed from scratch. The target app, `smart-saver`, is a Next.js 16 / React 19 app that uses Clerk for auth, Drizzle ORM with Turso/LibSQL for storage, and server actions/MCP tools for mutations. Its current write model centers on `users`, `categories`, `movements`, `movement_types`, `savings_goals`, and `savings_goal_contributions` (`/tmp/opencode/smart-saver/app/core/**/model/*.ts`, `/tmp/opencode/smart-saver/database/database.ts`, `/tmp/opencode/smart-saver/app/mcp/route.ts`).

### Affected Areas
- `openspec/changes/gmail-bank-statement-ingestion/exploration.md` — refreshed integration analysis.
- `openspec/config.yaml` — still describes the n8n workspace baseline, but now the downstream app dependency matters.
- `/tmp/opencode/smart-saver/package.json` — confirms Next.js, Clerk, Drizzle, Turso/LibSQL, OpenAI, and MCP-related deps.
- `/tmp/opencode/smart-saver/app/core/movements/model/movement-model.ts` — canonical transaction storage shape.
- `/tmp/opencode/smart-saver/app/core/savings-goals/model/savings-goals-model.ts` — savings domain is separate from transactions.
- `/tmp/opencode/smart-saver/lib/encryption.ts` and `/tmp/opencode/smart-saver/lib/encrypted_movements.ts` — smart-saver already encrypts sensitive movement fields.
- `/tmp/opencode/smart-saver/app/mcp/route.ts` and `/tmp/opencode/smart-saver/app/api/route.ts` — existing write surfaces; MCP is the safer app-owned path, while `/api/route` is a legacy direct insert into `expenses`.
- `/tmp/opencode/smart-saver/proxy.ts` and `/tmp/opencode/smart-saver/lib/create-user-profile.ts` — show Clerk-owned identity and app-side user provisioning.

### Approaches
1. **App-owned write surface (recommended)** — n8n unlocks/parses the Banco Falabella PDF, then sends normalized movements to `smart-saver` through an authenticated API or MCP tool.
   - Pros: preserves Clerk ownership, keeps DB/revalidation/encryption inside smart-saver, avoids direct DB access, fits current app architecture.
   - Cons: requires one small import endpoint/tool in smart-saver.
   - Effort: Medium

2. **Direct DB write from n8n** — n8n connects straight to Turso/LibSQL and inserts rows into `movements`.
   - Pros: simplest plumbing.
   - Cons: bypasses auth/revalidation/domain rules, couples n8n to schema, riskier for secrets and idempotency.
   - Effort: Low

3. **Queued import table in smart-saver** — n8n drops raw extracted rows into a staging/import table; smart-saver later validates and promotes them.
   - Pros: best auditability and retry story.
   - Cons: needs new schema, processor, and import lifecycle.
   - Effort: High

### Recommendation
Use an **app-owned authenticated import surface** in `smart-saver` (preferably extending the existing MCP/API layer) and keep n8n responsible only for Gmail polling, attachment handling, PDF unlock, and extraction. The Banco Falabella PDF password must stay in n8n secret storage/credentials and never appear in workflow JSON, logs, or smart-saver artifacts. Smart-saver should own persistence, validation, idempotency, and user-bound writes to `movements`.

### Risks
- No import-specific `source_id` / `external_id` column exists yet, so repeated statements can duplicate unless the import contract adds idempotency.
- `movements` is keyed by `clerk_id`, so n8n needs a deterministic mapping from Gmail/bank source to the correct smart-saver user.
- The current repo has no dedicated import queue or staging table, so raw file retention/audit must be designed explicitly.
- Banco Falabella PDFs are password-protected; password handling must stay secret and out of logs/artifacts.

### Ready for Proposal
Yes — the next phase should define the import contract, idempotency strategy, and where the PDF unlock happens.
