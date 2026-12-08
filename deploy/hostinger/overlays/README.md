# Hostinger deployment overlays

## Hindsight explicit read banks

- Purpose: preserve the live `read_bank_ids` setting after Hindsight moved out of Hermes core. It exposes configured banks only to explicit recall and reflect tools; automatic recall and writes remain restricted to the primary bank.
- Base: Vectorize Hindsight `hindsight-integrations/hermes` at commit `0aca9f80ec87237756c445ac27bf9e5affdc67fe` (plugin version `2.0.0`), matching `plugin-catalog/hindsight.yaml`.
- Patch: `hindsight-explicit-read-bank.patch`
- SHA-256: `a9229802b65a8a5c7ceae0b2b765c3f69c53c2762212d534bc31021fa68614d3`
- Owner: Laduex Hermes deployment.
- Apply after installing the pinned plugin and before starting the gateway. Verify the plugin manifest and patch checksum first. The patch is idempotent only when checked with `patch --dry-run` or an equivalent reverse check.
- Rollback: restore the verified Hermes state backup, or reinstall the same Hindsight commit with `hermes plugins install hindsight --ref 0aca9f80ec87237756c445ac27bf9e5affdc67fe --force --yes-deps --no-enable` and leave `read_bank_ids` unused until the compatibility patch is reapplied. This does not alter Hindsight bank data.
