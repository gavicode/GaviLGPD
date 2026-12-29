# Changelog

## Unreleased

- A file that cannot be read is now reported as a finding instead of stopping `validate`.
- Security policy with a private contact.
- The code goes through Bandit on every push, and the check for known flaws in the libraries now
  fails when it finds one (before, it always passed).

## 1.0.0 (2026-11-26)

First release.

- YAML inventory: `organization.yaml` plus one file per processing operation.
- JSON Schema with the codes of LGPD arts. 5, II, 7, 11 and 33.
- `ropa-kit init`, `validate` (text or JSON, `--strict`), `report`, `ripd` and `schema`.
- 12 rules: sensitive data basis, legitimate interest assessment, retention, international
  transfer mechanism, processor contracts, DPIA for high-risk operations, security measures,
  duplicate ids and DPO contact.
- Self-contained HTML report with risk matrix and open issues.
- Messages and outputs in Portuguese and English.
