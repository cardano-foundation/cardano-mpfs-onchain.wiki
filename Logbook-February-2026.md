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

- Merged [feat: enforce ADA refunds to requesters in Modify transactions #14][14] — `max_fee` in State, `fee` in Request, positional refund outputs
- Closed [#10][i10]

### Test DSL (PV)

- Merged [refactor: fluent builder DSL for E2E tests #15][15] — `Cage` class with PromiseLike chaining, migration test reduced from ~440 to ~48 lines

## Wednesday 18th

### Time-gated phases (PV)

Issue: [#8][i8]

- Merged [feat: time-gated request phases and Reject redeemer #16][16] — three exclusive time phases per request (Phase 1: oracle Modify, Phase 2: requester Retract, Phase 3: oracle Reject) enforced on-chain via `tx.validity_range`
- Closed [#8][i8]

### Formal verification (PV)

- Merged [feat: formal phase proofs (Lean 4) + corresponding fuzz tests #17][17] — Lean 4 machine-checked proofs for time-phase logic, 6 Aiken property-based fuzz tests
- Merged [feat: Lean 4 theorems for lib.ak token handling #19][19] — 7 machine-checked theorems mirroring Aiken unit tests
- Merged [docs: explain security relevance of each theorem and property][docs-sec]

### Code organization (PV)

- Merged [refactor: separate tests into dedicated modules #18][18] — moved phase fuzz tests to `cage.props.ak`, library tests to `lib.tests.ak`

### Dev tooling (PV)

- Merged [Add lean4 compiler to dev shell #20][20]
- Merged [chore: add direnv support #21][21]

## Thursday 19th

### Time params refactor (PV)

Issue: [#22][i22]

- Merged [refactor: move time params from validator params to State datum #23][23] — moved `process_time` and `retract_time` from validator parameters to State datum for per-request configuration
- Merged [docs: update mkdocs after time-params-to-datum refactor #26][26]
- Closed [#22][i22]

### Open work (PV)

- Opened [#24][i24] — per-token completeness proof strategy
- Opened [#25][i25] — use reference scripts for migration transactions

[16]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/16
[17]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/17
[18]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/18
[19]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/19
[20]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/20
[21]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/21
[docs-sec]: https://github.com/cardano-foundation/cardano-mpfs-onchain/commit/9fce1c1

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
[i22]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/22
[i24]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/24
[i25]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/25
[23]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/23
[26]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/26
