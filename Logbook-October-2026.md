# Logbook — October 2026

> **Week of Oct 19** — The roadmap of September is replaced by a different design. Instead of making the owner-gated cage permissionless piece by piece, a registry now names the oracles that judge it and the protocol they judge, one request script per release serves every registry, and anyone can fold what the oracles approved. The design was brainstormed, modelled in Lean, independently audited, repaired and re-audited within three days, and its implementation became a milestone. Status of that milestone: [Milestone 3](Milestone-3).

## Saturday 24th

### Removing the request script, single-oracle version (PV)

Started from the Singular refactoring in which the request lifecycle belongs to the application ([lambdasistemi/singular#731][s731], [#741][s741]). Settled roles: the requester states a write and conditions on the tree, the oracle authorizes the request independently of the tree, and anyone folds by proving the write applies now. Requests carry a seed for replay protection and a tag for discovery; the old compare-and-swap operations become writes with conditions. A first Lean model with 18 theorems was written and 17 proved; a statement audit stopped on a missing dispatch packet before inspecting anything.

## Sunday 25th

### Multiple oracles, money and exits (PV)

Moved to registries judged by several oracles, each checking a different aspect. Judgments are minted by reference to the request, so oracles never contend. Approval and refusal pay the same fee, so oracles judge honestly. The registry has no owner and no end; its oracles and protocol are its identity. After several rejected variants (vouchers per oracle, prepaid fees, provable failure, incremental claims, early exit on one refusal, ballots against equivocation), each time window now has exactly one exit: the fold before the deadline, the complete account inside the window, the owner's withdrawal after it.

### Lean model, audits and repair (PV)

A 46-theorem model was proved, then audited independently: the statement audit found two theorems weaker than the decisions, and the mutation audit found six model faults no theorem caught. The repair grew the model to 60 theorems; the re-audit passed the statement audit and no mutant survived. Opened the draft [Permissionless multi-oracle registries: decisions and Lean model #107][107].

## Monday 26th

### Milestone, CI and documentation (PV)

Created the milestone [Permissionless multi-oracle registries][m3] with the epic [#118][i118] and nine tickets, from settling the open points ([#116][i116]) through the executable model ([#109][i109]), the validators ([#110][i110], [#111][i111], [#112][i112]), builders and queries ([#113][i113]), conformance ([#114][i114]), devnet cost ([#115][i115]) and coexistence with the shipped cage ([#117][i117]). Closed the superseded issues of the old roadmap: [#98][i98], [#99][i99], [#100][i100], [#101][i101], [#102][i102], [#69][i69], [#28][i28], [#97][i97], [#77][i77].

The Lean CI job used the runner registry's Lean, which drifted to 4.35 and broke `MpfsCage/Lib.lean` on every new pull request; [ci(lean): build proofs with the flake's locked Lean #108][108] builds with the locked 4.29.

Added the design pages to [#107][107]: overview, request lifecycle, decisions with the alternatives they rejected, economics, and the formal model with its audits. They replace the September roadmap page.

Merged [#108][108] and then [#107][107], both with all six checks green; the design pages are live at https://cardano-foundation.github.io/cardano-mpfs-onchain/design/registries/.

### Open registry points decided (PV)

Settled the open points of [#116][i116] and recorded them in [docs(specs): settle tags, prices, ordering, hold-up and encodings #119][119]: one tag per oracle, so each oracle finds its work across every registry with one query; an on-chain price notice per oracle, so wallets can price a registry; ordering by the folder and hold-up by oracles accepted, with fairness left to oracle policy; and everything specified in CDDL describing the Plutus Data encoding, with names hashed over a role-led tuple. The Lean model update for these decisions has started.

### Tags, prices and rules (PV)

The Lean model was extended for tags per oracle, price notices and role-led names and audited again: the statement audit passed and no mutant survived ([feat(lean): tags per oracle, price notices and role-led names #121][121], closing [#116][i116]). The documentation site gained a light and dark theme toggle ([#120][120]). Then registries gained rules: a rule is a compiled minting policy that mints the request token and checks each request once at creation, reaching the tree only by demanding conditions that the fold proves; every request now carries a request token; a registry needs an oracle or a rule; oracles may attach conditions to their approvals so that an approval is only usable while what they assumed still holds ([docs(specs): registry rules, request tokens and oracle conditions #122][122]).

### Rules in the Lean model (PV)

Issue: [#123][i123]

The Lean model now covers registry rules, request tokens, registries without oracles, the `present` condition and oracle conditions on approvals ([feat(lean): registry rules, request tokens and oracle conditions #124][124]). The first audits found two theorems weaker than the decisions (dead approvals with conditions, a rule-burn theorem true by definition) and two guards no theorem protected (the request and signatures a rule judges, and the policy that mints the request token). One repair closed all four: the statement audit passed and the mutation audit ran 145 mutants, none surviving; 113 theorems are proved. The decision record now says that approvals carrying conditions are found by listing judgment outputs, since their names cannot be computed in advance.

[124]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/124
[i123]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/123
[120]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/120
[121]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/121
[122]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/122
[119]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/119
[107]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/107
[108]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/108
[m3]: https://github.com/cardano-foundation/cardano-mpfs-onchain/milestone/3
[s731]: https://github.com/lambdasistemi/singular/issues/731
[s741]: https://github.com/lambdasistemi/singular/issues/741
[i28]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/28
[i69]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/69
[i77]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/77
[i97]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/97
[i98]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/98
[i99]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/99
[i100]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/100
[i101]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/101
[i102]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/102
[i109]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/109
[i110]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/110
[i111]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/111
[i112]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/112
[i113]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/113
[i114]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/114
[i115]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/115
[i116]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/116
[i117]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/117
[i118]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/118
