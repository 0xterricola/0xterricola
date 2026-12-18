# terricola

**Systems Engineering · Hardware Security · Privacy · Decentralized Infrastructure**

Independent software engineer exploring how systems work, investigating their limitations, building experiments, and contributing upstream.

`C++` · `Rust` · `TypeScript` · `JavaCard` · `Qt` · `Cryptography`

## Current work

### Logos — Wallets & Infrastructure

- **[Field Wallet](https://github.com/0xterricola/field-wallet)**\
  Native C++20/Qt wallet for the Logos Execution Zone, integrated with Basecamp.
- **[LEZ Code](https://github.com/logos-blockchain/logos-execution-zone/issues/1197)**\
  Proposed network-aware receive identifier using Bech32m encoding.\
  [Forum discussion](https://forum.logos.co/t/lez-code-a-unified-receive-identifier-for-the-logos-execution-zone/2953).
- **[Observer](https://github.com/0xterricola/observer)**\
  Local-first sidecar for Logos node operators, providing node monitoring, mining and rewards diagnostics, authenticated client APIs, and scoped read-only access to Basecamp Chat.

#### Upstream contributions

##### Logos Execution Zone

Contributions to the Rust wallet, FFI, and native C++ Core module, driven by wallet integration testing and ecosystem collaboration.

| Contribution | LEZ (Rust) | LEZ Core (C++) |
|---|---|---|
| **First-credit transfers** | [#1199](https://github.com/logos-blockchain/logos-execution-zone/pull/1199) · Merged | [#86](https://github.com/logos-blockchain/logos-execution-zone-module/pull/86) |
| **LEZ Code reference implementation** | [#1208](https://github.com/logos-blockchain/logos-execution-zone/pull/1208) · Draft | [#91](https://github.com/logos-blockchain/logos-execution-zone-module/pull/91) · Draft |
| **Remote transaction and receipt lookups** | [#1221](https://github.com/logos-blockchain/logos-execution-zone/pull/1221) | [#97](https://github.com/logos-blockchain/logos-execution-zone-module/pull/97) |
| **Remote chain discovery and structural validation** | [#1223](https://github.com/logos-blockchain/logos-execution-zone/pull/1223) | [#98](https://github.com/logos-blockchain/logos-execution-zone-module/pull/98) |
| **Private credit and block-range integrity** | [#1220](https://github.com/logos-blockchain/logos-execution-zone/pull/1220) | — |
| **Private fee error propagation** | [#1225](https://github.com/logos-blockchain/logos-execution-zone/pull/1225) | — |
| **Signing-free public transaction simulation** | [#1232](https://github.com/logos-blockchain/logos-execution-zone/pull/1232) | — |

##### Logos Blockchain

| Contribution | PR | Scope |
|---|---|---|
| **Leader voucher selection and recovery** | [#4502](https://github.com/logos-blockchain/logos-blockchain/pull/4502) | Excludes consumed vouchers from claim selection and reconciles stored inventory during recovery. |
| **Leader voucher reconciliation at finalization** | [#4503](https://github.com/logos-blockchain/logos-blockchain/pull/4503) | Reconciles voucher inventory during block finalization. Depends on #4502. |

[All upstream Logos contributions](https://github.com/pulls?q=is%3Apr+author%3A0xterricola+org%3Alogos-blockchain)

### Keycard — Hardware Security

- **[Keycard Shell #227](https://github.com/keycard-tech/keycard-shell/pull/227)**\
  Hardware-backed OpenPGP identity creation and message signing called gapPGP. **Merged.**
- **[GAPPGP Thunderbird](https://github.com/0xterricola/gappgp-thunderbird)**\
  Experimental air-gapped OpenPGP integration.
- **[GapPGP Web](https://github.com/0xterricola/gappgp-web)**\
  Browser-local companion for hardware-backed OpenPGP identity creation, public certificate management, and signing-key possession verification using Keycard Shell.\
  [Live demo](https://0xterricola.github.io/gappgp-web/).

### Ethereum — Privacy Research

- **[RAILGUN](https://github.com/0xterricola/kohaku-key/tree/main/RAILGUN)**\
  Experimental BabyJubJub, BN254, Poseidon, and physical JCOP4 EdDSA signing research. Ongoing.

### Tacit — Privacy Infrastructure

- **[Tacit #213](https://github.com/z0r0z/tacit/pull/213)**\
  Stuck TAC bounty research, exploring verified-outpoint accumulators and provenance checkpoints for historical pool-exit authentication. Ongoing.
- **[Tacit #220](https://github.com/z0r0z/tacit/pull/220)**\
  Fastbridge LP inventory source-history limit fix and collaborative cache-invalidation improvements, verified against 27 regression tests.

### Social Web — Decentralized Social Infrastructure

- **[Waystone](https://github.com/0xterricola/waystone)**\
  A playable interface for the social web, exploring controller-first navigation, Farcaster and Hypersnap interoperability, and network-aware identity.\
  [Live demo](https://0xterricola.github.io/waystone/).
- **[Farcaster Session Signer](https://github.com/0xterricola/farcaster-session-signer)**\
  Browser-native ephemeral Ed25519 session signing, scoped authorization research (FIP-266), and post-quantum ML-DSA-44 interoperability research (FIP-285). Independent reference implementation for backend-free Farcaster clients.\
  [Live demos](https://0xterricola.github.io/farcaster-session-signer/).
- **[Farcaster Wallet Client](https://github.com/0xterricola/farcaster-wallet-client)**\
  Extended the official Farcaster client with external wallet support. **POIDH bounty winner.**

## Engineering principles

**Censorship resistance · Open source and free software · Privacy · Security · Self-custody and individual sovereignty**

Influenced by the Ethereum Foundation's CROPS framework and applied independently across my work.

## Development methodology

AI-assisted engineering with human-directed requirements and architecture, scoped implementation, code review, adversarial regression testing, physical hardware validation, and upstream maintainer collaboration.

My account-wide policies are maintained in [0xterricola/.github](https://github.com/0xterricola/.github):

[Security Policy](https://github.com/0xterricola/.github/blob/main/SECURITY.md) · [Security Principles](https://github.com/0xterricola/.github/blob/main/SECURITY-PRINCIPLES.md) · [Privacy Principles](https://github.com/0xterricola/.github/blob/main/PRIVACY-PRINCIPLES.md) · [AI-Assisted Development](https://github.com/0xterricola/.github/blob/main/AI-ASSISTED-DEVELOPMENT.md)

Unless stated otherwise, my independent projects are experimental and have not undergone formal independent security audits.
