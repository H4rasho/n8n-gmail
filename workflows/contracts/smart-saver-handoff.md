# Smart-saver import handoff

This change stops at the contract boundary. The smart-saver implementation remains an external dependency and is intentionally not edited from this repository.

## Quick path

1. Implement an authenticated bank-statement import surface in smart-saver.
2. Reuse smart-saver validation, encryption, and user-scoped dedupe rules behind that surface.
3. Return duplicate-skip outcomes and sanitized errors that match the contract artifacts in this directory.

## Required external work

| Area | Requirement |
|------|-------------|
| Authenticated import surface | Add a smart-saver-owned HTTP route or MCP tool that accepts the batch contract and authenticates the caller before any write. |
| User-scoped dedupe | Enforce final idempotency per target user using `date + amount + normalized description` and/or the provided fingerprint before insert. |
| Validation | Reject malformed dates, unsupported `movement_type_id` values, empty names, invalid hashes, and unauthorized user/category combinations. |
| Encryption reuse | Reuse the existing smart-saver movement encryption path for sensitive fields instead of creating a parallel persistence path. |
| Duplicate skip response | Return per-row results that distinguish `inserted` from `skipped_duplicate`, plus inserted and skipped counts for the batch. |
| Sanitized errors | Return contract-safe error codes and messages only; never expose secrets, mailbox identifiers, raw tokens, stack traces, or internal SQL details. |

## Reviewer checklist

- [ ] The import surface is owned by smart-saver, not by direct n8n database writes.
- [ ] Authentication happens before validation or persistence.
- [ ] Dedupe is enforced per user.
- [ ] Existing encryption logic is reused.
- [ ] Duplicate responses match the contract example.
- [ ] Error payloads are sanitized.

## Out of scope for this repo

- No sibling repository files are edited by this change.
- No live endpoint, token, or mailbox value is added to the n8n workflow.
- No end-to-end import wiring is done until the external smart-saver dependency exists.
