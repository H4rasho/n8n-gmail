# Gmail Bank Statement Ingestion Specification

## Purpose

Define the first bank-statement ingestion flow: detect Gmail statement PDFs, extract movement records, normalize them for smart-saver, categorize them, retain source files, and hand off imports without making n8n the finance system of record.

## Requirements

### Requirement: Gmail Statement PDF Detection

The system MUST poll configured Gmail sources and select only supported bank-statement PDF attachments.

#### Scenario: Supported statement is detected
- GIVEN a configured Gmail source receives an email with a supported PDF attachment
- WHEN the ingestion workflow evaluates the message
- THEN it MUST create an ingestion attempt for that attachment
- AND it MUST ignore unrelated attachments in the same message

#### Scenario: Unsupported message is ignored
- GIVEN a message has no supported bank-statement PDF
- WHEN the workflow evaluates the message
- THEN it MUST NOT create an import attempt

### Requirement: Secret and Password Handling

The system MUST use credential storage for Gmail access, PDF passwords, AI access, and smart-saver authentication; secrets MUST NOT appear in workflow JSON, logs, retained artifacts, or failure reports.

#### Scenario: Password-protected PDF is unlocked
- GIVEN a supported PDF requires a configured password
- WHEN extraction begins
- THEN the password MUST be read from credentials only
- AND logs MUST redact credential-derived values

### Requirement: Movement Extraction

The system MUST extract transaction date, amount, description, and direction from supported PDFs or fail with a traceable extraction error.

#### Scenario: Valid PDF produces movements
- GIVEN an unlocked supported PDF with transaction rows
- WHEN extraction runs
- THEN each detected row MUST become a candidate movement

#### Scenario: Extraction fails safely
- GIVEN a supported PDF cannot be parsed
- WHEN extraction runs
- THEN the attempt MUST be marked failed
- AND no partial import MUST be sent to smart-saver

### Requirement: Configurable User Mapping

The system MUST resolve smart-saver ownership from explicit source-to-user configuration and MUST fail closed when no mapping exists.

#### Scenario: Mapping exists
- GIVEN a statement source maps to a smart-saver user
- WHEN candidate movements are prepared
- THEN every movement MUST include that user ownership target

#### Scenario: Mapping is missing
- GIVEN no mapping exists for the statement source
- WHEN ingestion reaches ownership resolution
- THEN the attempt MUST fail before import

### Requirement: Smart-Saver Movement Normalization

The system MUST normalize extracted rows into smart-saver-compatible movement records, including signed amount semantics, description, date, movement type, source metadata, and user target.

#### Scenario: Movement is normalized
- GIVEN an extracted transaction row
- WHEN normalization runs
- THEN the output MUST match the smart-saver import contract

### Requirement: AI Categorization

The system SHOULD assign a smart-saver-compatible category before import and MUST preserve uncategorized status when confidence or mapping is insufficient.

#### Scenario: Category is assigned
- GIVEN a normalized movement and available category context
- WHEN AI categorization succeeds with acceptable confidence
- THEN the movement SHOULD include the selected category

#### Scenario: Category is uncertain
- GIVEN AI cannot choose a category confidently
- WHEN categorization completes
- THEN the movement MUST remain importable without an invented category

### Requirement: Dedupe and Idempotent Reprocessing

The system MUST detect duplicates using date, amount, and description and MUST make reprocessing the same statement idempotent.

#### Scenario: Statement is reprocessed
- GIVEN movements from a statement were already imported
- WHEN the same statement is processed again
- THEN matching movements MUST be skipped or reported as existing
- AND no duplicate movement MUST be created

### Requirement: PDF Retention

The system MUST retain original PDFs and trace them to ingestion attempts, import batches, failures, and reprocessing.

#### Scenario: PDF is retained
- GIVEN a statement PDF enters ingestion
- WHEN the attempt completes or fails
- THEN the original PDF MUST remain retrievable by trace metadata

### Requirement: Failure Reporting

The system MUST report mapping, unlock, extraction, categorization, dedupe, retention, and import failures without exposing secrets.

#### Scenario: Failure is reported
- GIVEN an ingestion step fails
- WHEN the workflow records the failure
- THEN the report MUST include source, step, reason, and retry eligibility
- AND it MUST NOT include secret values

### Requirement: Smart-Saver Import Handoff

The system MUST send only validated normalized movements through an authenticated smart-saver import surface and MUST NOT write directly to smart-saver storage.

#### Scenario: Valid movements are handed off
- GIVEN validated normalized movements exist for a mapped user
- WHEN import is requested
- THEN smart-saver MUST receive the batch through its authenticated import contract
- AND the ingestion attempt MUST record the import result
