# Logbook — May 2026

> **Week of May 25** — Dependency modernization: bumped the Haskell cage to GHC 9.12.3
> and cardano-node 10.7.0, then tightened the sublibrary dependencies so the cage only
> pulls in pure sublibraries (mpf-write, mpf-test-lib, tx-build) rather than the full
> library closures. This reduces the build graph and sets a clean baseline for the
> facts-only migration work arriving from the offchain side.

## Monday 25th

### GHC 9.12.3 / node 10.7.0 (PV)

- Merged [fix(haskell): support Moog GHC 9.12.3 / cardano-node 10.7.0 pins #56][56]

## Sunday 31st

### Pure sublibrary deps (PV)

- Merged [feat(cage): depend on pure cardano-tx-tools:tx-build sublibrary #58][58]
- Merged [feat(cage): depend on pure mpf-write / mpf-test-lib sublibraries #59][59]

[56]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/56
[58]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/58
[59]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/59
