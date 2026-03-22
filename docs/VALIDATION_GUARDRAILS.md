# Validation Guardrails

## Rule
`xps-distallation-system` is the strict truth and validation layer.

## Required checks
- provenance
- entity normalization
- dedupe
- reachability
- freshness
- confidence score
- packaging schema conformance

## Triple-validation doctrine
1. source-level plausibility
2. normalized record validation
3. downstream activation readiness validation

## Prohibited behavior
- raw evidence directly entering CRM
- ambiguous entity activation
- missing freshness windows
- missing audit record on rejected or promoted candidates
