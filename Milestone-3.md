# Permissionless multi-oracle registries

Last reconciled: **2026-10-26T17:54:02Z**. Team: **RUNNING**. [Milestone](https://github.com/cardano-foundation/cardano-mpfs-onchain/milestone/3).

The design is decided, modelled in Lean (113 theorems proved), independently audited and merged, and documented on the published site. Registry rules, request tokens, registries without oracles, the present condition and oracle conditions are in the model (PR #124, closing #123) after one audited repair. No validator, builder or conformance work has started.

> Stories describe outcomes; tickets are delivery containers. The mapping is many-to-many. Unticketed work, decisions and standing obligations are named explicitly. A landed enabler does not mean the product outcome is delivered.

## Delivery map

**Dependency-stage Gantt — not a calendar forecast.** Each equal-width bar occupies one dependency stage; positions are calculated from the prerequisites below. Synthetic dates are rendering coordinates only. Widths are not effort, duration or completion percentages. Standing obligations are checkpoints. Same-stage rows may be independent, but this chart grants no dispatch authority.

Labels report delivery state; only in-progress rows use active colouring.

```mermaid
%%{init: {"gantt": {"leftPadding": 380, "sectionFontSize": 12, "fontSize": 12}}}%%
gantt
    title Permissionless multi-oracle registries - dependency stages
    dateFormat YYYY-MM-DD
    axisFormat Stage %j
    tickInterval 1day
    todayMarker off
    section Design and formal proof
    Registry design decided [landed] :done, registry-design, 2025-01-01, 1d
    Design proved in Lean and audited [landed] :done, lean-model, 2025-01-02, 1d
    Design documented for readers [delivered] :done, design-documentation, 2025-01-03, 1d
    Open registry points settled [landed] :done, open-points, 2025-01-02, 1d
    Registries constrained by rules and oracle conditions [landed] :done, registry-rules, 2025-01-03, 1d
    section Executable model and conformance
    Executable model and replay corpus [planned] :executable-model, 2025-01-03, 1d
    Validators conform to the model [planned] :conformance-tests, 2025-01-06, 1d
    section On-chain validators
    One request script for every registry [planned] :request-script, 2025-01-04, 1d
    Anyone folds approved requests [planned] :registry-fold, 2025-01-05, 1d
    Requests settle or return after the deadline [planned] :request-exits, 2025-01-05, 1d
    section Off-chain transactions and queries
    Requesters, oracles and folders can act and find work [planned] :builders-queries, 2025-01-06, 1d
    section Assurance, cost and operations
    Fold cost measured on a devnet [planned] :devnet-cost, 2025-01-07, 1d
    Shipped cages and new registries coexist [planned] :coexistence-docs, 2025-01-06, 1d
    Lean proofs checked with the locked toolchain [landed] :done, lean-ci, 2025-01-01, 1d
```

State key: **landed/delivered** = evidence linked; **review/ready** = not landed; **blocked/decision** = unresolved prerequisite; **planned** = not commissioned; **standing** = continuing obligation.

## Design and formal proof

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Registry design decided](#registry-design) | enabler | Ticketed — [PR #107](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/107) | landed | paolino |
| [Design proved in Lean and audited](#lean-model) | enabler | Ticketed — [PR #107](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/107) | landed | paolino |
| [Design documented for readers](#design-documentation) | enabler | Ticketed — [PR #107](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/107) | delivered | paolino |
| [Open registry points settled](#open-points) | enabler | Ticketed — [#116](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/116) | landed | paolino |
| [Registries constrained by rules and oracle conditions](#registry-rules) | enabler | Ticketed — [#123](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/123), [PR #124](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/124) | landed | paolino |

<a id="registry-design"></a>

### Registry design decided

**As registry creator, I want a recorded design for registries that name their oracles, with every rejected alternative, so that implementers and reviewers share one authority.**

**Tracking:** Ticketed. The decision record specs/request-approval-fold/decisions.md is part of PR #107. [PR #107](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/107).

**Now — landed:** Decided in October 2026 through a single-oracle version, a multi-oracle version, two audits and one repair; one exit per time window, equivocation accepted.

**Acceptance:** Decision record merged on the default branch.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** Keep the record current as the open points are decided.

**Evidence:** [PR #107 merged](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/107)

<a id="lean-model"></a>

### Design proved in Lean and audited

**As implementer, I want every guarantee of the design proved over a model and checked by independent auditors, so that the validators have a precise target.**

**Tracking:** Ticketed. Model, theorems, witnesses and ledgers are in PR #107. [PR #107](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/107).

**Now — landed:** 60 theorems proved with standard axioms only. Statement and proof re-audit passed (only the uncommissioned blind readback open); mutation re-audit: 98 mutants, none survives; three rows uncountable by the strict rule, none a defect. Merged with the Lean check green on the locked toolchain.

**Acceptance:** Model and proofs merged; Lean CI green.

**Dependencies:** [Registry design decided](#registry-design)

**Next:** Extend into an executable model (#109).

**Evidence:** [PR #107 merged](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/107)

<a id="design-documentation"></a>

### Design documented for readers

**As reviewer or integrator, I want pages explaining the lifecycle, the decisions with their alternatives, the economics and the proofs, with diagrams, so that the design can be understood without reading Lean.**

**Tracking:** Ticketed. Docs pages under docs/design/registries are part of PR #107; they replace the old roadmap page. [PR #107](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/107).

**Now — delivered:** Five pages with eleven diagrams, published on the documentation site; the old roadmap page is retired.

**Acceptance:** Pages published on the documentation site after merge.

**Dependencies:** [Design proved in Lean and audited](#lean-model)

**Next:** Update the pages whenever a decision or the model changes.

**Evidence:** [PR #107 merged](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/107), [Published design pages](https://cardano-foundation.github.io/cardano-mpfs-onchain/design/registries/)

<a id="open-points"></a>

### Open registry points settled

**As implementer, I want the tag layout, the ordering policy, the hold-up stance and the encodings decided, so that validators and builders can be written without guessing.**

**Tracking:** Ticketed. One ticket for all four points; each may become its own decision. [#116](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/116).

**Now — landed:** Decided and recorded (PR #119): one tag per oracle, an on-chain price notice per oracle, ordering and hold-up accepted, everything in CDDL with role-led hashed names. The Lean model was extended to 78 theorems and independently audited (statement audit passed; no mutant survived), merged in PR #121; #116 closed.

**Acceptance:** Each point recorded in the decision record; the Lean model updated where a decision changes it.

**Dependencies:** [Registry design decided](#registry-design)

**Next:** None; later decisions are tracked as their own stories.

**Evidence:** [PR #119 merged](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/119), [PR #121 merged](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/121)

<a id="registry-rules"></a>

### Registries constrained by rules and oracle conditions

**As registry creator, I want to constrain writes with an on-chain rule, possibly without any oracle, and let oracles attach the conditions their judgment depends on, so that simple registries need no oracle, and approvals stay valid only while what the oracles assumed still holds.**

**Tracking:** Ticketed. Decision in PR #122; Lean model, audits and docs in PR #124, which closes #123. [#123](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/123), [PR #124](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/124).

**Now — landed:** Decided (PR #122) and modelled (PR #124): rules fixed at creation judge exactly the created request and the creating signatures and are never consulted again; request tokens are minted by the rule policy or the release policy, required by the fold and burned by every exit; registries without oracles need a rule; approvals carry oracle conditions proved at the request turn; empty folds are allowed. 113 theorems proved. The first audit found two weak theorems and two unprotected guards; after the repair the statement audit passed and no mutant survived (105 of 113 theorems killed, the rest blocked by dependency attribution only).

**Acceptance:** Lean model updated and independently audited for rules, request tokens, present and oracle conditions.

**Dependencies:** [Open registry points settled](#open-points)

**Next:** None for the model; the validators implement it under #110, #111 and #112.

**Evidence:** [PR #122 merged](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/122), [PR #124 merged](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/124)

## Executable model and conformance

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Executable model and replay corpus](#executable-model) | enabler | Ticketed — [#109](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/109) | planned | paolino |
| [Validators conform to the model](#conformance-tests) | outcome | Ticketed — [#114](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/114) | planned | paolino |

<a id="executable-model"></a>

### Executable model and replay corpus

**As implementer, I want to run the Lean model on concrete scenarios, so that implementations can be compared with it.**

**Tracking:** Ticketed. Whole ticket. [#109](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/109).

**Now — planned:** Not started. Step function, codecs, driver and corpus were omitted from the audited model on purpose.

**Acceptance:** Step-function correspondence theorem; every witness replays through the driver; corpus committed.

**Dependencies:** [Design proved in Lean and audited](#lean-model)

**Next:** Start after the Lean model lands.

**Evidence:** No completion evidence claimed.

<a id="conformance-tests"></a>

### Validators conform to the model

**As registry user, I want the deployed validators to behave as the proved model, so that the proofs say something about the chain.**

**Tracking:** Ticketed. Whole ticket. [#114](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/114).

**Now — planned:** Not started.

**Acceptance:** Every corpus scenario agrees between Aiken and Lean in CI; a seeded validator defect is caught.

**Dependencies:** [Executable model and replay corpus](#executable-model); [One request script for every registry](#request-script); [Anyone folds approved requests](#registry-fold); [Requests settle or return after the deadline](#request-exits)

**Next:** Wait for the executable model and the validators.

**Evidence:** No completion evidence claimed.

## On-chain validators

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [One request script for every registry](#request-script) | product | Ticketed — [#110](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/110) | planned | paolino |
| [Anyone folds approved requests](#registry-fold) | product | Ticketed — [#111](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/111) | planned | paolino |
| [Requests settle or return after the deadline](#request-exits) | product | Ticketed — [#112](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/112) | planned | paolino |

<a id="request-script"></a>

### One request script for every registry

**As requester, I want to send a request to any registry through one release-wide address, and oracles to judge it without touching it, so that no registry publishes its own script and oracles never contend.**

**Tracking:** Ticketed. Whole ticket: tag minting, judgment minting, judgment burn and request spending. [#110](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/110).

**Now — planned:** Not started.

**Acceptance:** Validator and policy pass the conformance corpus; negative tests for every guard in the semantic-atom ledger.

**Dependencies:** [Open registry points settled](#open-points); [Design proved in Lean and audited](#lean-model); [Registries constrained by rules and oracle conditions](#registry-rules)

**Next:** Start after the encodings are decided.

**Evidence:** No completion evidence claimed.

<a id="registry-fold"></a>

### Anyone folds approved requests

**As folder, I want to fold approved requests into any registry and keep their remainders, so that folding is an open service and no registry depends on its creator to move.**

**Tracking:** Ticketed. Whole ticket: registry creation and the fold. [#111](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/111).

**Now — planned:** Not started.

**Acceptance:** Conformance corpus passes; negative tests for missing approval, false condition, wrong order, duplicate request and underpaid oracle.

**Dependencies:** [One request script for every registry](#request-script); [Registries constrained by rules and oracle conditions](#registry-rules)

**Next:** Start with the request script.

**Evidence:** No completion evidence claimed.

<a id="request-exits"></a>

### Requests settle or return after the deadline

**As requester, I want a request that did not fold to be settled in its window or returned to me after it, so that no request is stuck and every oracle that answered is paid.**

**Tracking:** Ticketed. Whole ticket: complete account and owner withdrawal. [#112](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/112).

**Now — planned:** Not started.

**Acceptance:** Conformance corpus passes, including the window boundaries; each exit rejected outside its window.

**Dependencies:** [One request script for every registry](#request-script)

**Next:** Start with the request script.

**Evidence:** No completion evidence claimed.

## Off-chain transactions and queries

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Requesters, oracles and folders can act and find work](#builders-queries) | product | Ticketed — [#113](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/113) | planned | paolino |

<a id="builders-queries"></a>

### Requesters, oracles and folders can act and find work

**As oracle or folder operator, I want transaction builders for every step and queries for pending and approved requests, so that running an oracle or a folder needs no custom chain code.**

**Tracking:** Ticketed. Whole ticket. [#113](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/113).

**Now — planned:** Not started.

**Acceptance:** Builders produce transactions accepted on a devnet; replay rebuilds a registry tree from chain history.

**Dependencies:** [One request script for every registry](#request-script); [Anyone folds approved requests](#registry-fold); [Requests settle or return after the deadline](#request-exits)

**Next:** Start once the validators exist.

**Evidence:** No completion evidence claimed.

## Assurance, cost and operations

| Story | Kind | Tracking | State | Owner |
|---|---|---|---|---|
| [Fold cost measured on a devnet](#devnet-cost) | enabler | Ticketed — [#115](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/115) | planned | paolino |
| [Shipped cages and new registries coexist](#coexistence-docs) | operation | Ticketed — [#117](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/117) | planned | paolino |
| [Lean proofs checked with the locked toolchain](#lean-ci) | operation | Ticketed — [PR #108](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/108), [#89](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/89) | landed | paolino |

<a id="devnet-cost"></a>

### Fold cost measured on a devnet

**As folder, I want to know the cost of a fold per request, per condition and per judgment, so that bids and batch sizes can be set from data.**

**Tracking:** Ticketed. Whole ticket. [#115](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/115).

**Now — planned:** Not started.

**Acceptance:** Devnet end-to-end run in CI; cost table published.

**Dependencies:** [Requesters, oracles and folders can act and find work](#builders-queries)

**Next:** Start once builders exist.

**Evidence:** No completion evidence claimed.

<a id="coexistence-docs"></a>

### Shipped cages and new registries coexist

**As existing cage operator, I want to know whether my cage migrates or lives alongside new registries, so that no existing user is stranded.**

**Tracking:** Ticketed. Whole ticket, including documentation of both behaviours. [#117](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/117).

**Now — planned:** Not started.

**Acceptance:** Migration or coexistence decision recorded; docs describe both shipped behaviours.

**Dependencies:** [Anyone folds approved requests](#registry-fold); [Requests settle or return after the deadline](#request-exits)

**Next:** Decide after the validators land.

**Evidence:** No completion evidence claimed.

<a id="lean-ci"></a>

### Lean proofs checked with the locked toolchain

**As maintainer, I want CI to build the proofs with the Lean version the flake locks, so that proofs do not break when the runner registry drifts.**

**Tracking:** Ticketed. PR #108 covers the Lean part of #89; the Aiken pin and the dev-shell gate remain in #89. [PR #108](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/108), [#89](https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/89).

**Now — landed:** The registry Lean drifted to 4.35 and broke MpfsCage/Lib.lean on every new pull request; PR #108 builds with the locked 4.29 and was merged with all six checks green.

**Acceptance:** PR #108 merged with all checks green.

**Dependencies:** No prerequisite story recorded; this is not dispatch authority.

**Next:** None for this milestone; the Aiken pin and the dev-shell gate remain in #89.

**Evidence:** [PR #108 merged](https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/108)

## Maintenance

This page and its Gantt are generated from the adjacent story register. The milestone owner must reconcile it on material state changes and before handoff. Updating the timestamp alone is not reconciliation. A normal debrief reads this page; an authorised state sweep updates and publishes it. If publication is blocked, the desk must name the stale publication and pending changes.

Register schema: `milestone-stories/v1`. Parsed-register SHA-256: `cc4be82dd4ca72771913b6e195efe96d91537e2e8abaa675570753e324a79e9b`.

<!-- Generated by debrief/scripts/render-milestone.mjs; edit the JSON register, then regenerate. -->
