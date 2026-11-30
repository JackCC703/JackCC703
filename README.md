<p align="center">
  <img width="760" src="./pic/logo-ascii-scan.svg" alt="JACK CC Scanline Logo" />
</p>

# Hi, I'm Jack CC

**Ethereum protocol & client software contributor · Ethereum Protocol Fellowship (Cohort 7) · M.Eng. student**

I work on Ethereum consensus and execution client software, with a focus on SSZ, Merkle proofs, light clients, protocol conformance, and fork-aware validation. Go is my primary language; I also work with TypeScript and Python across client implementations and specification tooling.

Currently contributing to **Erigon / Caplin** and **Lodestar**, and exploring decentralized consensus-layer synchronization.

[EPF7 final report](https://github.com/eth-protocol-fellows/cohort-seven/pull/551) · [Project walkthrough](projects/epf7-erigon-ssz.md) · [All public upstream PRs](https://github.com/pulls?q=is%3Apr+author%3AJackCC703+archived%3Afalse+is%3Apublic) · [Email](mailto:chencan0703@gmail.com)

## Open-source contributions

| Project | Focus | Merged PRs |
| --- | --- | ---: |
| [Erigon / Caplin](https://github.com/erigontech/erigon) | Go · SSZ, consensus types, Beacon API | [33](https://github.com/erigontech/erigon/pulls?q=is%3Apr+author%3AJackCC703+is%3Amerged) |
| [Ethereum execution-specs](https://github.com/ethereum/execution-specs) | Python · fork and execution-test tooling | [5](https://github.com/ethereum/execution-specs/pulls?q=is%3Apr+author%3AJackCC703+is%3Amerged) |
| [Lodestar](https://github.com/ChainSafe/lodestar) | TypeScript · light client correctness | [1](https://github.com/ChainSafe/lodestar/pulls?q=is%3Apr+author%3AJackCC703+is%3Amerged) |
| [Ethereum SSZ specs](https://github.com/ethereum/ssz-specs) | SSZ conformance tooling and release preparation | [1](https://github.com/ethereum/ssz-specs/pulls?q=is%3Apr+author%3AJackCC703+is%3Amerged) |
| [Mithril](https://github.com/Overclock-Validator/mithril) | Go · Solana client, sBPF and runtime validation | [3](https://github.com/Overclock-Validator/mithril/pulls?q=is%3Apr+author%3AJackCC703+is%3Amerged) |

<sub>43 merged PRs across the five projects above, as of 2026-11-30. The links show live repository-specific histories.</sub>

### Erigon / Caplin — selected merged work

| Area | Contribution |
| --- | --- |
| Progressive SSZ | Implemented EIP-7916 progressive Merkleization, progressive list roots and progressive byte-list roots with reference-vector tests ([#22446](https://github.com/erigontech/erigon/pull/22446), [#22689](https://github.com/erigontech/erigon/pull/22689), [#22783](https://github.com/erigontech/erigon/pull/22783)). |
| SSZ root correctness | Fixed Merkle tree depth for non-power-of-two limits, rejected over-limit inputs, and corrected uint64 vector padding ([#25265](https://github.com/erigontech/erigon/pull/25265), [#25361](https://github.com/erigontech/erigon/pull/25361), [#26566](https://github.com/erigontech/erigon/pull/26566)). |
| Fork-aware consensus types | Preserved configured payload attestation limits and corrected nested attester slashing decoding for custom chain configurations ([#25509](https://github.com/erigontech/erigon/pull/25509), [#26390](https://github.com/erigontech/erigon/pull/26390)). |
| Beacon API validation | Bounded JSON and SSZ block publication request bodies and enforced execution payload envelope size limits ([#26321](https://github.com/erigontech/erigon/pull/26321), [#26542](https://github.com/erigontech/erigon/pull/26542), [#26612](https://github.com/erigontech/erigon/pull/26612)). |
| Serialization robustness | Rejected null required fields and oversized nested lists; aligned JSON decoding with SSZ capacity checks ([#26613](https://github.com/erigontech/erigon/pull/26613), [#26699](https://github.com/erigontech/erigon/pull/26699), [#26610](https://github.com/erigontech/erigon/pull/26610)). |

### Other selected merged work

- **Lodestar:** corrected light client finality handling to preserve provable finality across sync committee periods and handle genesis and unavailable finalized headers ([#10689](https://github.com/ChainSafe/lodestar/pull/10689)).
- **Ethereum execution-specs:** optimized unchanged fork-template lookups in `ForkCache` and centralized fork module loading through the `Hardfork` abstraction ([#2738](https://github.com/ethereum/execution-specs/pull/2738), [#2778](https://github.com/ethereum/execution-specs/pull/2778)).
- **Ethereum SSZ specs:** prepared the v0.2.0 version bump for conformance vectors with type descriptors ([#267](https://github.com/ethereum/ssz-specs/pull/267)).
- **Mithril:** fixed negative immediate shift validation in the sBPF verifier, upgradeable loader buffer-account checks, and allocation bounds in vote-state decoding ([#344](https://github.com/Overclock-Validator/mithril/pull/344), [#350](https://github.com/Overclock-Validator/mithril/pull/350), [#355](https://github.com/Overclock-Validator/mithril/pull/355)).

## Current work

### Decentralized consensus-layer synchronization

Exploring verification of historical light client data from a finalized checkpoint, including epoch-by-epoch backfill and `LightClientEpochData` verification, based on the [decentralized CL sync draft](https://hackmd.io/@etan-status/decentralized-cl-sync).

- **Lodestar [#10792](https://github.com/ChainSafe/lodestar/pull/10792)** — separates light client data collection from canonical-head selection and enables the previously skipped `light_client/data_collection` specification tests. The PR reports 11/11 data collection tests passing; production fork-choice integration remains a follow-up. **Open.**

### Cross-implementation SSZ conformance

- **Erigon [#27067](https://github.com/erigontech/erigon/pull/27067)** — adds a type-descriptor-driven runner for upstream SSZ conformance vectors, covering serialization, roots, Merkle proofs and generalized indices. The PR reports 471 passing subtests. **Open.**
- Continuing Beacon API input validation and consensus serialization improvements in [open Erigon PRs](https://github.com/erigontech/erigon/pulls?q=is%3Apr+author%3AJackCC703+is%3Aopen).

## Research & prototypes

### EPF7 — SSZ execution blocks in Erigon

Built an experimental pipeline from Erigon block data to the proposed EIP-7807 18-field payload, its SSZ root and individual field proofs. The Go proof demo is independently cross-checked using Python and `remerkleable` on a deterministic fixture.

The payload adapter ([#23854](https://github.com/erigontech/erigon/pull/23854)) was closed without merging; the prototype remains on my fork. Broader historical-block coverage is future work.

[Technical walkthrough](projects/epf7-erigon-ssz.md) · [Proof demo](https://github.com/JackCC703/erigon/tree/eip7807-demo/dev/eip7807demo) · [Final report](https://github.com/eth-protocol-fellows/cohort-seven/pull/551) · [Presentation](https://github.com/eth-protocol-fellows/cohort-seven/pull/563)

### [Ethereum Finality Witness](https://github.com/JackCC703/ethereum-finality-witness)

An experimental Ethereum finality and state-attestation system that authenticates sync committee updates, finalized execution headers, and account/storage Merkle Patricia proofs. Includes a local LEZ actor prototype and archived verification evidence. Local experiments, not a public testnet deployment.

### [Upgrading Ethereum — Chinese translation](https://github.com/JackCC703/upgrading-ethereum-zh)

Independent Chinese translation of selected consensus chapters of *Upgrading Ethereum*, including LMD-GHOST and Casper FFG.

## Technical interests & contact

**Go · TypeScript · Python · SSZ · Merkle proofs · Ethereum consensus · Protocol testing · Linux · Docker**

Interested in Ethereum client engineering, blockchain infrastructure, protocol research, and Go backend internships or contributor opportunities.

Based in China (UTC+8) · [chencan0703@gmail.com](mailto:chencan0703@gmail.com)
