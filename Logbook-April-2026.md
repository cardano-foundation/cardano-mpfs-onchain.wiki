# Logbook — April 2026

## Friday 3rd

### CI maintenance (PV)

- Merged [Update GitHub Actions to Node.js 24 #34][34]

## Monday 13th

### Modify redeemer redesign (PV)

Replaced the `Reject` redeemer with a `RequestAction` parameter on `Modify` — same
on-chain effect, but the action becomes data instead of a redeemer constructor, which
removes a script and lets the offchain server reuse the modify path for accept/reject.
Pinned cardano-mpfs-cage to the working branch, then to main once merged. Speckit spec +
plan + tasks for issue #39 captured the rationale; Lean spec updated; E2E codec updated.

## Wednesday 15th

### Fair fee model (PV)

Replaced the fixed `max_fee` with the fair-fee model — the validator now charges
`tx.fee + tip` so fee accounting works under TxBuild's convergent balancing
[#41][41].

## Thursday 16th

### Cage merge: TypeScript E2E → Haskell (PV)

Replaced the TypeScript E2E suite with Haskell cage tx builders [#43][43] and merged
cardano-mpfs-cage into this repo as a Haskell package. One source of truth for on-chain
types, with idiomatic test infrastructure.

## Monday 27th

### Per-token cage with owner sweep (PV)

Specced and shipped per-token parameterization with owner sweep: each cage instance is
parameterized by its token, an owner can sweep the cage's leftover state when the cage
ends. Aligned the Haskell cage `Types` and tests with the new on-chain shapes,
threaded per-cage parameterization through blueprint/config/boot/E2E, and added
`TxBuilder.Sweep` + CI E2E job + Nix exposure. Devnet genesis bundled into the test
artefact and `E2E_GENESIS_DIR` set in CI.

## Tuesday 28th

### Split state and request validators (PV)

- Opened [feat: split cage state and request validators #50][50]
- Opened [feat: add Blaster UPLC property bridge #51][51]

Big on-chain redesign: split the global state validator and the request validator into
two independent scripts. Removed the validator-coupling that was forcing every request to
attach the state validator (and vice-versa). Exposed Aiken checks (`aiken-check`,
`aiken-build`) so CI uses `.#checks` rather than `nix develop -c just …`.

## Wednesday 29th

### Split state and request validators (PV)

- Merged [feat: split cage state and request validators #50][50]

[34]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/34
[41]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/41
[43]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/43
[50]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/50
[51]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/51
