# stark-reserves

[github.com/Everleafapp/stark-reserves](https://github.com/Everleafapp/stark-reserves)

> **Beta, not audited.** The proofs run on sample data until they go live. They are **not zero-knowledge**: Winterfell has no zero-knowledge mode, so a proof can leak information about the data behind it. Nothing is verified on chain.

STARK proofs that a balance sheet adds up, checked in the browser in a few milliseconds. Written in Rust with Winterfell, with a WebAssembly verifier for the [Reserves](https://everleaf-app.xyz/reserves) page.

## Three proofs

| Proof | What it shows |
| --- | --- |
| Reserves | The LEAF minted on other chains, added up, is no more than the LEAF locked on Solana, at stated blocks and slot |
| Card float | The float held for the Leaf Card covers the sum of every card balance. Each balance is a salted leaf in a Merkle sum tree; every value is range-checked, so no negative balance can hide a shortfall |
| Vault totals | Each published per-chain total of the Leaf Vaults is exactly the sum of that chain's vaults, each counted once. Vault balances are public on chain; the tree ties the totals to a fixed list each owner can check |

For the card float and vault totals, each user can check their own leaf is included with a small inclusion file: `checkInclusion(proof, inclusion)` in the browser, or the CLI.

## Security level

BLAKE3 commitments, Rescue-Prime inside the circuit. Since 0.2.0 the proofs carry about 111 bits of **proven** security (110 at the largest tree), and the verifier refuses anything below 100 proven bits. Version 0.1.0 relied on a conjectured figure (proven level about 63 bits); the conjecture behind it was disproved in 2025–2026. The hashes are believed to resist known quantum attacks; that is not the same as proven unbreakable.

## Measured

Intel Core i9-9980HK, December 7, 2026, `cargo run --release --example bench`:

| Proof | Prove | Proof size | Verify in the browser (WASM) |
| --- | --- | --- | --- |
| Reserves | 0.007 s | 18,315 bytes | 2.4 ms |
| Card float, 256 accounts (depth 8) | 0.41 s | 86,760 bytes | 5.3 ms |
| Card float, 4,096 accounts (depth 12) | 7.31 s | 117,236 bytes | not measured |
| Vault totals, 42 vaults | 0.11 s | 69,531 bytes | 3.9 ms |

The WebAssembly verifier is 600,450 bytes (225,377 gzipped).

## Starknet and S-two

`research/cairo-card-float` is a Cairo version of the card float check, proved with S-two (`scarb prove`) as a measurement: 256 leaves took 71,125 Cairo steps, 18.3 s and about 16 GB of memory to prove, with a 13.3 MB proof (1.9 MB gzipped) that verified in 0.49 s. Verifying on Starknet itself has not been measured. See `RESEARCH.md` in the repository.

## In the repository

- `crates/core`: the AIRs, provers and verifiers; `crates/cli`: proving, verifying and making or checking inclusion files
- `wasm/`: the browser verifier and its tests; `dist-web/`: the built bundle with SHA256SUMS
- `FORMAT.md`: the `proof.json` format, so anyone can write their own verifier
- Tests: Rust constraint tests (an honest trace passes, every single changed cell fails), cheating cases (a short float, a negative balance hiding a large one, a skipped or repeated leaf, a vault moved to another chain, changed balances, salts and proof bytes), and 16 browser-verifier tests
