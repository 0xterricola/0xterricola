# 0xterricola

I build software around systems, hardware, cryptography, Ethereum, and decentralized infrastructure.

A lot of my work starts with curiosity: understanding how something works, exploring its limitations, building experiments, and contributing what I learn back to open-source projects.

## Featured research

### [kohaku-key](https://github.com/0xterricola/kohaku-key)

Independent research into hardware-backed Ethereum privacy protocols, cryptographic operations, and secure-element integration.

**[RAILGUN](https://github.com/0xterricola/kohaku-key/tree/main/RAILGUN)**

Exploring BabyJubJub, BN254, Poseidon, and hardware-assisted cryptography on JavaCard secure elements.

- Native BabyJubJub scalar multiplication demonstrated on physical JCOP3 hardware.
- PACE-GM point addition verified against 10/10 public vectors.
- Published experimental JavaCard applets, CAPs, benchmarks, and verification tools.
- Investigating JCOP4/4.5 compatibility and performance.

**[Privacy Pools V1](https://github.com/0xterricola/kohaku-key/tree/main/privacy-pools-v1)**

Research covering hardware-backed credential derivation, deterministic recovery, Keycard Shell QR integration, and Sepolia demonstrations.

The experiments also document security limitations of hardware-wallet integration with zero-knowledge proving.

Both tracks are experimental research, not official protocol releases or audited wallet implementations.

#### Upstream contributions from kohaku-key

Research findings have led to contributions across the Ethereum and Keycard ecosystems:

- [Ethereum Kohaku #382](https://github.com/ethereum/kohaku/pull/382) — Privacy Pools V1 sparse deposits and explicit indices.
- [Kohaku CLI #67](https://github.com/kassandraoftroy/kohaku-cli/pull/67), [#68](https://github.com/kassandraoftroy/kohaku-cli/pull/68), [#69](https://github.com/kassandraoftroy/kohaku-cli/pull/69) — External signing, Keycard integration, and EIP-7702 UserOperations.
- [Keycard Go #20](https://github.com/keycard-tech/keycard-go/pull/20) — Merged legacy ECDSA signature-buffer fix.
- [Keycard Shell #234](https://github.com/keycard-tech/keycard-shell/pull/234) — Experimental Privacy Pools hardware integration, closed following security-boundary review.

## OpenPGP / Keycard Shell

Contributed hardware-backed OpenPGP identity creation and signing to Keycard Shell through a three-PR integration:

- [#225](https://github.com/keycard-tech/keycard-shell/pull/225) — OpenPGP v4 certification primitives for Keycard-derived identities (open).
- [#226](https://github.com/keycard-tech/keycard-shell/pull/226) — Versioned identity request protocol (open).
- [#227](https://github.com/keycard-tech/keycard-shell/pull/227) — Trusted identity creation, on-device review, QR transport, and message signing (**merged**).

Also developing [gappgp-thunderbird](https://github.com/0xterricola/gappgp-thunderbird), an experimental Thunderbird integration for air-gapped OpenPGP signing with Keycard Shell.

## Other interests

Embedded Linux, wallet SDKs, Logos ecosystem infrastructure, developer tooling, and privacy-preserving systems.

## Engineering principles

I generally favor software that advances:

- **Censorship resistance**
- **Open source and free software**
- **Privacy**
- **Security**
- **Self-custody and user sovereignty**

These principles are influenced by the Ethereum Foundation's **CROPS** framework and applied independently across my work.

## Security & development disclosures

My account-wide policies are maintained in [0xterricola/.github](https://github.com/0xterricola/.github):

- [Security Policy](https://github.com/0xterricola/.github/blob/main/SECURITY.md)
- [Security Principles](https://github.com/0xterricola/.github/blob/main/SECURITY-PRINCIPLES.md)
- [Privacy Principles](https://github.com/0xterricola/.github/blob/main/PRIVACY-PRINCIPLES.md)
- [AI-Assisted Development](https://github.com/0xterricola/.github/blob/main/AI-ASSISTED-DEVELOPMENT.md)

I use AI-assisted development extensively for implementation, research, testing, debugging, and documentation. Generated work is subject to verification and is not a substitute for independent security review.

Unless stated otherwise, my projects have not undergone a formal independent security audit.
