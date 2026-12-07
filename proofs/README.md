# Reserves and proofs

> **LEAF is not launched yet.** Until it is, the [Reserves page](https://everleaf-app.xyz/reserves) shows how LEAF will be counted and says "not launched yet". The proofs on that page run on **sample data** until they go live; you can verify them in your browser today.

## LEAF reserves

LEAF will have one supply, 1,000,000,000, launched on Pump.fun on Solana. The Reserves page shows that every LEAF on another chain is backed one to one.

### How mirrors work

- The bridge is Wormhole NTT, hub and spoke. On Solana, LEAF sent to another chain is **locked** in the bridge's custody account; nothing new is minted there.
- On each other chain a plain token named LEAF is **minted** by the bridge for the amount locked, and burned when it goes back. Only the bridge can mint it; it has a hard cap of 1B, no owner mint, no tax and no blacklist.
- Each chain has daily limits each way, set in the bridge.
- Pools: Uniswap v4 on most chains, PancakeSwap on BNB Chain, seeded from the treasury.
- Elysium has no Wormhole yet, so it has no mirror for now.

### What the page reads

The custody account's LEAF balance on Solana (with the slot) and the mirror token's total supply on each chain (with the block), from public RPC, refreshed every minute. **Backed** means locked on Solana is at least the sum minted elsewhere. Every number links to an explorer so you can check it yourself.

## STARK proofs

Proofs are published on the Reserves page as they are made, each with the proof file, its sha256 and the public verifier.

- **Proof of reserves:** the LEAF supply on every other chain, added up, is no more than the LEAF held in the custody account on Solana, at stated blocks and slot.
- **Card float:** the float held for the Leaf Card covers the sum of every card balance. Balances sit in a Merkle sum tree of salted leaves, each range-checked; each cardholder can check their own leaf with an inclusion file.
- **Vault totals:** each published per-chain total of the Leaf Vaults is exactly the sum of that chain's vaults, each counted once.
- **Agent performance** (for [Funded Agents](../funded/README.md)): an agent's trade list, kept private behind a commitment, met a profit target in a time window, never drew down more than a set limit, never lost more than a set limit in a UTC day, and has at least a set number of trades.

The circuits, the command-line tool and the browser verifier are open source: [stark-reserves](../repos/stark-reserves.md). The page loads its WebAssembly verifier, so the check runs on your device, not on the server.

### Why STARKs

| | STARKs (used here) | Pairing-based SNARKs |
| --- | --- | --- |
| Setup | None: all randomness comes from hashing | A trusted setup ceremony |
| Security rests on | Collision resistance of a hash function (BLAKE3) | Elliptic-curve discrete log and pairings |
| Quantum computers | No known attack beyond generic speed-ups on hashing | Broken by Shor's algorithm |
| Proof size | 17 to 120 KB | About 200 bytes to 1 KB |

"Plausibly post-quantum" is the accurate claim: STARKs are believed to resist quantum attacks because they only use hashes, but nobody can prove a future attack impossible.

### Security level

Since stark-reserves 0.2.0 the proofs are sized for **proven** security: about 111 proven bits for the sample proofs (110 at the largest tree), recomputed from the parameters inside each proof, and the verifiers reject any proof below 100 proven bits. Version 0.1.0 targeted a conjectured figure whose underlying FRI conjecture was disproved in 2025–2026 (ePrint 2025/2046, 2026/782); its proven level was about 63 bits. Proven security makes proofs about twice as large.

### Status

Beta, not audited. The circuits were written and tested in-house; no third party has reviewed them. Verification happens off chain (command line or browser); nothing is verified on chain yet.

The proofs are **not zero-knowledge**: the prover has no zero-knowledge mode, so a proof can leak some information about the balances behind it. Balances are hidden by salted hashes in the commitments, not by the proof system. A Cairo version proved with S-two was measured as research; see the repository's `RESEARCH.md`.
