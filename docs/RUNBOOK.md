# xps-distallation-system Runbook

## Purpose
Operate `xps-distallation-system` as the strict truth and validation layer for the XPS platform.

## Responsibilities
- parse and normalize raw evidence
- enforce validation contracts
- maintain freshness and confidence logic
- package downstream-ready artifacts
- reject unsafe or low-confidence activation inputs

## Critical maintenance jobs
- validator regression audit
- contactability freshness audit
- confidence distribution audit
- dead-letter queue review
- packaging contract audit

## Failure conditions
- raw-to-CRM bypass
- broken validation path
- stale contactability data
- entity resolution ambiguity without review path
- packaging mismatch with downstream runtime
