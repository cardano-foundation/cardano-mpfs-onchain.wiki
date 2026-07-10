# Logbook — July 2026

> **Week of Jul 6** — A security hole surfaced in the migration path: the `Migrating`
> mint let anyone forge a genuine state token for any cage's asset name and sweep its
> contributor deposits. The week was spent closing it — spec, plan, and tasks on
> Tuesday, then a two-commit fix merged Wednesday that parameterizes the state validator
> with a `previousPolicies` allowlist and forces migration to prove provenance by
> spending a genuine predecessor input. A live devnet gate confirmed the off-chain hash
> still matches the newly parameterized script.

## Tuesday 7th

### Migration provenance fix (PV)

Issue: [#76][i76]

- Opened [fix(76): authenticate migration provenance to stop cage-token forgery #96][96] — spec, plan, and tasks for closing the `Migrating` mint-path token-forgery hole

## Wednesday 8th

### Migration provenance fix (PV)

Issue: [#76][i76]

- Merged [fix(76): authenticate migration provenance to stop cage-token forgery #96][96] — parameterizes the state validator with a `previousPolicies` allowlist and forces migration to prove provenance by spending a genuine predecessor input; off-chain applies the empty genesis allowlist so `cfgScriptHash` still matches the on-chain script

[96]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/96
[i76]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/76
