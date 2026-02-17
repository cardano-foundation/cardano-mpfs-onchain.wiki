## Saturday 15th

### Repository setup (PV)

- Created `cardano-foundation/cardano-mpfs-onchain` repo
- Merged [Import on-chain Aiken validators #2][2] — `cage.ak`, `types.ak`, `lib.ak` from `cardano-foundation/mpfs`
- Merged [feat: MkDocs architecture documentation #1][1] — Material theme, mermaid diagrams, docs CI

## Monday 16th

### Nix build (PV)

- Merged [feat: add Nix flake for building Aiken validators #3][3] — `nix build` produces `plutus.json`, `nix develop` provides Aiken shell

### Test suite (PV)

- Merged [feat: comprehensive test suite and security properties docs #4][4] — 44 tests (242 checks), property tests via `aiken-lang/fuzz`, security properties documentation

### Documentation fixes (PV)

- Merged [fix: update URLs to cardano-foundation and add README #5][5]
- Merged [fix: correct documentation errors found during review #6][6] — 13 fixes cross-referenced against source code

### Migration support (PV)

Issues: [#7][i7], [#8][i8], [#9][i9]

- Opened and closed [#7][i7] — support contract migration with non-empty initial root
- Opened [#8][i8] — allow oracle to consume requests without updating MPF root
- Opened and closed [#9][i9] — analysis: ADA refund outputs in Modify transactions
- Merged [feat: migration support with version parameter and E2E tests #13][13] — `_version: Int` parameter, `Migrating` redeemer, E2E tests with Yaci DevKit
- Closed PR [#11][11] — superseded by [#13][13]
- Opened [feat: add version parameter to mpfCage validator #12][12]

### ADA refunds (PV)

Issue: [#10][i10]

- Opened [#10][i10] — enforce ADA refunds to requesters in Modify transactions

## Tuesday 17th

### ADA refunds (PV)

Issue: [#10][i10]

- Opened [feat: enforce ADA refunds to requesters in Modify transactions #14][14] — `max_fee` in State, `fee` in Request, positional refund outputs

### Test DSL (PV)

- Opened [refactor: fluent builder DSL for E2E tests #15][15] — `Cage` class with PromiseLike chaining, migration test reduced from ~440 to ~48 lines

[1]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/1
[2]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/2
[3]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/3
[4]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/4
[5]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/5
[6]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/6
[11]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/11
[12]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/12
[13]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/13
[14]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/14
[15]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/15
[i7]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/7
[i8]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/8
[i9]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/9
[i10]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/10
