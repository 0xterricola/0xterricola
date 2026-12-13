# terricola

Software engineer working across systems programming, hardware security, privacy, and decentralized infrastructure.

I enjoy understanding how systems work, exploring their limitations, building experiments, and contributing what I learn upstream.

## Current work

### Logos — Wallets & Infrastructure

- [Field Wallet](https://github.com/0xterricola/field-wallet) — Native C++20/Qt wallet for the Logos Execution Zone, integrated with Basecamp.
- [LEZ Code](https://github.com/logos-blockchain/logos-execution-zone/issues/1197) — Proposed network-aware receive identifier using Bech32m encoding. [Proposal and community discussion](https://forum.logos.co/t/lez-code-a-unified-receive-identifier-for-the-logos-execution-zone/2953).
- [LEZ FFI #1199](https://github.com/logos-blockchain/logos-execution-zone/pull/1199) and [LEZ Core #86](https://github.com/logos-blockchain/logos-execution-zone-module/pull/86) — Upstream contributions supporting first-credit transactions.
- [Observer](https://github.com/0xterricola/observer) — Local-first sidecar for Logos node operators, providing node monitoring, mining and rewards diagnostics, authenticated client APIs, and scoped read-only access to Basecamp Chat.

### Keycard — Hardware Security

- [Keycard Shell #227](https://github.com/keycard-tech/keycard-shell/pull/227) — Hardware-backed OpenPGP identity creation and message signing called gapPGP. **Merged.**
- [GAPPGP Thunderbird](https://github.com/0xterricola/gappgp-thunderbird) — Experimental air-gapped OpenPGP integration.
- [GapPGP Web](https://github.com/0xterricola/gappgp-web) — Browser-local companion for hardware-backed OpenPGP identity creation, public certificate management, and signing-key possession verification using Keycard Shell. [Live demo](https://0xterricola.github.io/gappgp-web/).

### Ethereum — Privacy Research

- [RAILGUN](https://github.com/0xterricola/kohaku-key/tree/main/RAILGUN) — Experimental BabyJubJub, BN254, Poseidon, and physical JCOP4 EdDSA signing research. Ongoing.

### Tacit — Privacy Infrastructure

- [Tacit #213](https://github.com/z0r0z/tacit/pull/213) — Stuck TAC bounty research, exploring verified-outpoint accumulators and provenance checkpoints for historical pool-exit authentication. Ongoing.
- [Tacit #220](https://github.com/z0r0z/tacit/pull/220) — Fastbridge LP inventory source-history limit fix and collaborative cache-invalidation improvements, verified against 27 regression tests. Open PR.

### Social Web — Decentralized Social Infrastructure

- [Waystone](https://github.com/0xterricola/waystone) — A playable interface for the social web, exploring controller-first navigation, Farcaster and Hypersnap interoperability, and network-aware identity. [Live demo](https://0xterricola.github.io/waystone/).
- [Farcaster Wallet Client](https://github.com/0xterricola/farcaster-wallet-client) — Extended the official Farcaster client with external wallet support. **POIDH bounty winner.**

## Engineering principles

- Censorship resistance
- Open source and free software
- Privacy
- Security
- Self-custody and individual sovereignty

Influenced by the Ethereum Foundation's CROPS framework and applied independently across my work.

## Development methodology

I use AI-assisted engineering extensively, combining requirements definition, architectural decisions, scoped implementation, code review, regression testing, physical hardware validation, and upstream maintainer collaboration.

My account-wide policies are maintained in [0xterricola/.github](https://github.com/0xterricola/.github):

- [Security Policy](https://github.com/0xterricola/.github/blob/main/SECURITY.md)
- [Security Principles](https://github.com/0xterricola/.github/blob/main/SECURITY-PRINCIPLES.md)
- [Privacy Principles](https://github.com/0xterricola/.github/blob/main/PRIVACY-PRINCIPLES.md)
- [AI-Assisted Development](https://github.com/0xterricola/.github/blob/main/AI-ASSISTED-DEVELOPMENT.md)

Unless stated otherwise, my independent projects are experimental and have not undergone formal independent security audits.
