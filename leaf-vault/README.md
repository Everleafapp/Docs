# Leaf Vault

> **Live in beta, unaudited.** The Leaf Vault factory is deployed on twelve EVM chains (`0x8a59Bf08A900Cc93e2df97A2Ed43490f5aB96DaF`, the same address on each) and vaults are open on ten of them; [/vault](https://everleaf-app.xyz/vault) shows which. Each vault takes at most $500 per vault, enforced by the site and its relayer (not by the contract), until an outside audit is published. Solana and Bitcoin vaults are coming soon. See [Audit status](audit.md).

A Leaf Vault is a smart-contract wallet whose only signer is a tree of one-time keys. The keys are built from a hash function, not from an elliptic curve, so the attack a quantum computer would use on wallet keys does not apply to them. **Every leaf signs once.**

- [How leaves work](#how-leaves-work)
- [Threat model](threat-model.md): what the vault protects against, and what it does not
- [Self-relay](self-relay.md): send your own vault transactions; no lock-in
- [Audit status](audit.md)
- [The contracts](../contracts/README.md#leaf-vault)

## How leaves work

### The tree

Each leaf is a WOTS+ one-time key over keccak256 (32-byte values, Winternitz parameter 16, 67 hash chains per signature). The leaves sit under a Merkle tree of height 12: 4,096 leaves under one 32-byte root. The vault stores only the root and the number of the next leaf.

### Every leaf signs once

A transaction carries a signature from the next leaf and the path from that leaf up to the root. The vault checks the signature against the leaf, the leaf against the root, and that the leaf number is not below the next one; then it moves the counter past it.

A leaf used twice would leak its key. So Leafy, the desktop agent that holds the keys, writes "leaf used" to disk and to the system's secure store before it ever shows a signature, and never signs twice with one leaf, even if the first signature was never sent.

### Regrow

The last 16 leaves of each tree are kept back: they can only set a new root (regrow) or act for recovery. Leafy regrows on its own when 64 leaves are left. After a restore from the 24 words, it reads the counter on chain and skips 32 leaves ahead as a safety gap.

### The address comes first

Vaults are made by a factory at an address worked out from the first root. The address is known before the vault exists, so you can fund it first; it is deployed with its first spend. Anyone may deploy it early: the address fixes the root, so a third party can only create exactly the vault its owner expects.

### The guardian

Optional and off by default: a second root, from a tree you keep on paper, that can replace the main root after a 7-day wait. The main tree can cancel it during the wait. Recovery needs no curve key at all. The guardian protects against loss, not against theft of the main seed: a thief holding the main seed can cancel the recovery.

### What the vault holds

The chain's own coin, ERC-20 tokens and NFTs (ERC-721 and ERC-1155). It has no owner, no upgrade and no admin key: the only things that change are the root, the counter and the guardian settings.

### Where the keys live

The seed and every leaf key stay in Leafy, on your own computer. The website never sees a seed and never signs for a vault.

## Where vaults open

Elysium first, then BNB Chain; Solana vaults come later. A vault transaction costs roughly ten times the gas of a plain transfer (about 180,000 to 250,000 gas), which is why vaults open on chains where gas is cheap.

## Known limits

- A vault cannot produce off-chain signatures (ERC-1271 "permit" approvals): signing arbitrary messages off-chain would spend leaves outside the counter's view.
- Contracts that send the native coin with a 2,300-gas stipend (`transfer`/`send`) may fail to pay a vault; senders that use `call` work.
- After 4,080 normal signatures the tree must be regrown (16 reserved leaves remain for that).
