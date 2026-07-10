# Logbook — June 2026

> **Week of Jun 1** — Migrated CI to the builder-new self-hosted runners, dropped the
> broken `mpf-test-lib` cage library dependency, and fixed the reject refund min-UTxO
> invariant — three separate issues that had been queued up after the May sublibrary
> work settled.

## Monday 1st

### NixOS runners (PV)

- Merged [ci: run nix builds on builder-new self-hosted runners + setup-nix v0.1.0 #60][60]

## Friday 5th

### Fixes (PV)

- Merged [fix: drop mpf-test-lib from cage library #61][61]
- Merged [Fix reject refund min-UTxO top-up invariant #62][62]

> **Week of Jun 22** — A plain-language introduction page landed in the docs to help
> non-expert readers grasp what MPFS does on-chain, then CI moved onto the nix-enabled
> ARC runner fleet. The week closed on a new validator extension: an optional
> staking-script ownership hook that lets a cage authorize `Modify`/`End` through a
> staking-script withdrawal instead of an owner signature — opened Friday and merged
> Saturday the 27th.

## Monday 22nd

### Docs (PV)

- Merged [docs: add plain-language introduction page #65][65]

## Thursday 25th

### NixOS runners (PV)

- Opened [ci: run on nix-enabled-runners #67][67]

## Friday 26th

### NixOS runners + staking-script hook (PV)

- Merged [ci: run on nix-enabled-runners #67][67]
- Opened [feat: add optional staking-script ownership hook #71][71]

## Saturday 27th

### Staking-script ownership hook (PV)

Issue: [#68][i68]

- Merged [feat: add optional staking-script ownership hook #71][71] — `State` gains an optional `stake_script` hook; when set, `Modify`/`End` can be authorized via a staking-script withdrawal instead of an owner signature

> **Week of Jun 29** — With the ownership hook merged, focus shifted to proving it
> end-to-end. A first cut of the staking-script withdrawal E2E was set aside and
> reopened cleanly rebased on main, which merged Tuesday — driving a full
> register-credential → boot → insert → Modify → End flow with withdrawals on devnet,
> plus the tx-builder wiring needed to author it.

## Tuesday 30th

### Staking-script withdrawal E2E (PV)

Issue: [#72][i72]

- Merged [e2e: staking-script withdrawal path #75][75] — devnet E2E for `stake_script = Some` cages plus the tx-builder wiring; full register → boot → insert → Modify → End with withdrawals
- Closed [e2e: staking-script withdrawal path #74][74] — first cut, superseded by #75 (cleanly rebased on main after #71 merged)

[60]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/60
[61]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/61
[62]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/62
[65]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/65
[67]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/67
[71]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/71
[74]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/74
[75]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/75
[i68]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/68
[i72]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/72
