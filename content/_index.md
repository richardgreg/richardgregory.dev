+++
title = 'Richard Gregory'
+++

**Ethereum protocol engineer.** I build test infrastructure for post-quantum Ethereum: black-box interoperability testing of lean consensus clients written in Rust, Zig and Python, across both the libp2p wire layer and the HTTP tooling endpoints.

Open to remote protocol engineering roles and research collaborations. [CV](/cv/) · [GitHub](https://github.com/richardgreg) · [RSS](/index.xml)

---

## Focus

- **Post-quantum consensus.** Lean Ethereum replaces BLS signatures with hash-based signatures (leanXMSS) so the protocol stays secure against quantum attackers. My work checks that independent client implementations agree with each other and with the executable spec.
- **Differential testing.** Driving multiple clients through the same scenarios and comparing what they do, first over HTTP to prove the comparison machinery, then at the libp2p wire layer, which is the real interoperability surface.
- **Validator key lifecycle.** leanXMSS keys are stateful: each signature consumes key state. Testing how clients manage that state over a validator's lifetime is next.

## Writing

{{< recent-posts limit=5 >}}

[All posts →](/posts/)

## Builds & contributions

<!-- TODO: add a repo link to each item, and add anything else you want shown. -->

- **Lean Ethereum client interop.** Interoperability test suite for lean consensus clients (Ream, Zeam and others) against `leanSpec`, run by a Hive-style orchestrator.
- **Ethereum Protocol Fellowship.** Permissionless participant, working in Rust.

## Contact

<!-- TODO: add your preferred contact (email, X or Telegram). -->

The fastest way to reach me is a message on [GitHub](https://github.com/richardgreg).
