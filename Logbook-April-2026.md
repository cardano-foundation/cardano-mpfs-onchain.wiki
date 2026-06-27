# Logbook — April 2026

> **Week of Mar 30** — CI maintenance only: upgraded GitHub Actions to Node.js 24.
> The heavy redesign work begins next week.

## Friday 3rd

### CI maintenance (PV)

- Merged [Update GitHub Actions to Node.js 24 #34][34]

> **Week of Apr 13** — A significant on-chain redesign week. The `Reject` redeemer was
> replaced with a `RequestAction` parameter on `Modify` (action as data, not a
> constructor), removing a script and unifying the offchain modify/accept/reject path.
> This was followed immediately by the fair-fee model (validator charges `tx.fee + tip`
> instead of a fixed `max_fee`) and then the TypeScript E2E suite was replaced entirely
> with Haskell cage tx builders, merging cardano-mpfs-cage into the repo for a single
> source of truth on on-chain types.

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

> **Week of Apr 27** — Two large structural changes. Per-token cage parameterization
> landed Monday: each cage instance is now parameterized by its token, owners can sweep
> leftover state on cage end, and CI gained an E2E sweep job. Tuesday–Wednesday saw the
> biggest on-chain redesign yet: the global state and request validators were split into
> two independent scripts, removing the coupling that forced both scripts onto every
> transaction.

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
