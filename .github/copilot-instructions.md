# xps-distallation-system — Copilot Instructions

You are working in the `xps-distallation-system` repository.

## Repository role
This repository owns the transformation layer from raw data to trusted intelligence:
- ingestion handoff contracts
- normalization rules
- deduplication rules
- validation rules
- freshness rules
- distillation jobs
- export packaging

## Required reading before changes
1. Read the repo wiki Home page.
2. Read this file.
3. Inspect the repository structure.
4. Read the architecture and issue ladder docs.

## Rules
- No direct CRM writes.
- No fabricated validation.
- No fake quality scoring.
- Keep distillation deterministic and auditable.
- Prefer explicit contracts and manifests over hidden logic.
- Preserve provenance through every stage.
