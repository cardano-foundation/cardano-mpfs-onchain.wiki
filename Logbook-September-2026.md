# Logbook — September 2026

> **Week of Aug 31** — The week turns from the migration fix to what comes next for the cages. Documentation was brought back in line with the shipped validators and a roadmap for permissionless registries was written, while the follow-up work was broken into two epics (plugin cages with delegated authorization, and a permissionless sweep that guarantees request exit without an owner signature) with their first tickets filed.

## Wednesday 2nd

### Permissionless registries planning (PV)

Filed the work breakdown that follows from the roadmap: an epic for plugin cages (delegated authorization and value routing, [#99][i99]) with tickets pinning `stake_script` and owner on the delegated path, routing processed-request value through the plugin, and a mint-coupled reference registry plugin with devnet e2e; a second epic for a permissionless sweep ([#98][i98]); and a bug report that `Modify` charges requesters an unbounded `tx_fee` ([#97][i97]).

## Thursday 3rd

### Docs synced to shipped behaviour, and the roadmap (PV)

Verified the documentation line by line against the validators and Lean sources and corrected it: `State` has six fields including `stake_script`, the `state` validator now takes the `previousPolicies` allowlist, migration checks full provenance, refunds are a range rather than an equality, and every cited test name now resolves. A new page lays out the permissionless registries roadmap, and the README, index and introduction point to it. Two more tickets were filed for the Lean plugin-parametric cage machine ([#103][i103]) and the leaf map of the KERI registry plugin ([#104][i104]). [docs: sync to shipped behaviour and add the permissionless registries roadmap #105][105]

[105]: https://github.com/cardano-foundation/cardano-mpfs-onchain/pull/105
[i97]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/97
[i98]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/98
[i99]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/99
[i103]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/103
[i104]: https://github.com/cardano-foundation/cardano-mpfs-onchain/issues/104
