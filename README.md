<p align="center">
  <img width="760" src="./pic/logo-ascii-scan.svg" alt="JACK CC Scanline Logo" />
</p>

# Hi, I'm Jack CC

**Ethereum protocol contributor · EPF7 alumnus · M.Eng. student**

I work on blockchain client software, focusing on SSZ, light clients, consensus-layer synchronization and protocol conformance. Primarily Go, with TypeScript and Python.

## Open-source contributions

**43 merged PRs across five protocol and client projects** (as of 2026-11-30).

| Project | Focus | Merged PRs |
| --- | --- | ---: |
| [Erigon / Caplin](https://github.com/erigontech/erigon) | SSZ, consensus types, Beacon API | [33](https://github.com/erigontech/erigon/pulls?q=is%3Apr+author%3AJackCC703+is%3Amerged) |
| [Ethereum execution-specs](https://github.com/ethereum/execution-specs) | Execution and fork tooling | [5](https://github.com/ethereum/execution-specs/pulls?q=is%3Apr+author%3AJackCC703+is%3Amerged) |
| [Lodestar](https://github.com/ChainSafe/lodestar) | Light clients | [1](https://github.com/ChainSafe/lodestar/pulls?q=is%3Apr+author%3AJackCC703+is%3Amerged) |
| [SSZ specs](https://github.com/ethereum/ssz-specs) | Conformance vectors | [1](https://github.com/ethereum/ssz-specs/pulls?q=is%3Apr+author%3AJackCC703+is%3Amerged) |
| [Mithril](https://github.com/Overclock-Validator/mithril) | Solana client, sBPF and runtime | [3](https://github.com/Overclock-Validator/mithril/pulls?q=is%3Apr+author%3AJackCC703+is%3Amerged) |

### Selected merged work

- **Erigon:** EIP-7916 progressive Merkleization and list roots ([#22446](https://github.com/erigontech/erigon/pull/22446), [#22689](https://github.com/erigontech/erigon/pull/22689), [#22783](https://github.com/erigontech/erigon/pull/22783)); SSZ root correctness ([#25265](https://github.com/erigontech/erigon/pull/25265)); Beacon API validation ([#26542](https://github.com/erigontech/erigon/pull/26542), [#26612](https://github.com/erigontech/erigon/pull/26612)).
- **Lodestar:** corrected light client finality handling ([#10689](https://github.com/ChainSafe/lodestar/pull/10689)).
- **Execution specs:** optimized fork caching and module loading ([#2738](https://github.com/ethereum/execution-specs/pull/2738), [#2778](https://github.com/ethereum/execution-specs/pull/2778)).
- **SSZ specs:** v0.2.0 release preparation ([#267](https://github.com/ethereum/ssz-specs/pull/267)).
- **Mithril:** sBPF verifier and runtime validation fixes ([#344](https://github.com/Overclock-Validator/mithril/pull/344), [#350](https://github.com/Overclock-Validator/mithril/pull/350), [#355](https://github.com/Overclock-Validator/mithril/pull/355)).

## Current work

- **Decentralized CL sync:** historical light client data verification and backfill; enabling Lodestar light client spec tests ([#10792](https://github.com/ChainSafe/lodestar/pull/10792), open).
- **SSZ conformance:** type-descriptor-driven test runner for Erigon, with 471 passing subtests reported in [#27067](https://github.com/erigontech/erigon/pull/27067) (open).

## Research & projects

- **[EPF7 — SSZ Execution Blocks](projects/epf7-erigon-ssz.md):** experimental EIP-7807 payload roots and field proofs, cross-checked against Python reference implementations. [Final report](https://github.com/eth-protocol-fellows/cohort-seven/pull/551) · [Demo](https://github.com/JackCC703/erigon/tree/eip7807-demo/dev/eip7807demo).
- **[Ethereum Finality Witness](https://github.com/JackCC703/ethereum-finality-witness):** experimental Ethereum light client and state-proof verification.
- **[Upgrading Ethereum (中文)](https://github.com/JackCC703/upgrading-ethereum-zh):** Chinese translation of selected consensus chapters.

---

Open to Ethereum client, protocol research and blockchain infrastructure opportunities.

[Email](mailto:chencan0703@gmail.com) · [Pull requests](https://github.com/pulls?q=is%3Apr+author%3AJackCC703+archived%3Afalse+is%3Apublic)
