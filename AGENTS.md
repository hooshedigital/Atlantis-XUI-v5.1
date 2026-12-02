# AGENTS.md — Atlantis XUI v5.1

**Project ID:** `atlantis-xui-v5.1`  
**Canonical repository:** `hooshedigital/Atlantis-XUI-v5.1`  
**Lifecycle:** legacy network project; security and source provenance review required.

## First read
Read the central catalog, `README.md`, `VERSION`, `docs/`, `config.json`, `installer/` and `main/`. Do not expose configuration values in reports.

## Safety boundaries
- Treat installer scripts and configuration as untrusted until reviewed.
- Never run installers or scripts against a live server; never connect to external control panels or network services without explicit scope approval.
- Never commit real tokens, credentials, subscription data, user databases, private keys or operational logs.
- Establish upstream ownership and license before importing or modifying code.
- Do not claim compatibility or Production readiness without isolated test evidence.

## Verification
Perform static inspection first. Use a disposable Linux environment and synthetic configuration for any authorized test. Document network access, required privileges and rollback.

## Completion receipt
Record source provenance, baseline/commit SHA, changed paths, tests, security findings and deployment status.
