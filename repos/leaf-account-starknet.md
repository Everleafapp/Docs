# leaf-account-starknet

[github.com/Everleafapp/leaf-account-starknet](https://github.com/Everleafapp/leaf-account-starknet)

> **Beta, not audited.** Not deployed on any public network by Everleaf, testnet included. Hash-based signatures are believed to resist known quantum attacks; that is not the same as proven unbreakable.

A Starknet account whose signer is a Merkle tree of one-time, hash-based keys: WOTS+ over Poseidon, Starknet's own hash. It is the [Leaf Vault](../leaf-vault/README.md) scheme moved from keccak256 to Poseidon and felts. A TypeScript signer for starknet.js is included.

## Why

A usual Starknet account checks a STARK-curve signature, and its public key is on chain from the moment it is deployed. A large enough quantum computer could recover the private key from it. No such machine exists today. Starknet accounts are contracts, so the signature scheme is the account's choice; nothing new is needed at the protocol level. On December 3, 2026 StarkWare proposed a quantum-resistant design for its own Layer 1 (not yet voted on); this account brings the same ideas to Starknet accounts.

## What it does

- **One leaf per transaction.** The account stores the tree's root and the lowest leaf that may still sign, so a one-time key never verifies twice.
- **Guardian and delay.** With a delay set, changes to the account's settings and transfers above a per-token limit are queued. Anyone can run a queued batch after the delay; the account or its guardian can cancel it until then.
- **Rotation.** A new tree when the leaves run out, or a new seed if the old one may be known.
- **Upgrade in place.** An existing STARK-curve account can become a leaf account at the same address in one transaction, or move every balance to a new one in a single multicall.

## Cost

Measured on starknet-devnet 0.12.0 on December 7, 2026, at Starknet mainnet gas prices of that day: a STRK transfer from a leaf account (tree height 10) used about 4.44 million L2 gas, about $0.004, against about 1.45 million for an ECDSA account. Tree height barely changes the cost. The raw data is in `gas/` in the repository.

Building a height-10 tree (1,024 leaves) took 34 seconds in Node on an Intel i9-9980HK; signing one transaction took 31 ms.

## Tests

73 Cairo tests (snforge) and 35 TypeScript signer tests, plus vectors from the TypeScript signer checked in Cairo, so both agree on every hash.

## Limits

- The signer keeps a ledger of used leaves. Never restore an old ledger file and never sign from two machines with one seed.
- The delay does not cover tokens without a limit, transfers below the limit, or funds moved through other contracts after an approval within the limit.
