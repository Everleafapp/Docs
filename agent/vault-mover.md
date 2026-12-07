# Vault Mover

> **Beta.** Moving happens only on chains where the site reports Leaf Vaults open ([/vault](https://everleaf-app.xyz/vault)), and only when vault sending is switched on in your Leafy build; otherwise the Vault Mover shows its plan and sends nothing. Leaf Vaults are unaudited; each takes at most $500 until an audit is published.

The Vault Mover moves funds out of wallets whose public key is exposed, into your Leaf Vault, one chain at a time, after you approve each batch.

## Scan

On demand, Leafy checks every wallet it holds a key for (its EVM wallet, and its Solana wallets) on every chain it can read:

- **Is the key exposed?** On an EVM chain: has the wallet ever sent? On Solana: always, because the address is the key.
- **What does it hold?** The chain's gas coin, and stablecoins priced at $1.

The answer is kept for 60 seconds. For any other address, use the [Quantum Exposure Scan](../quantum/exposure-scan.md) on the site.

## Plan

One batch per chain where Leaf Vaults are open, toward your vault on that chain:

- Exposed wallets only, the largest first.
- Tokens before the gas coin; the last part of the gas coin stays behind to pay the network fees.
- Each vault takes at most the beta cap, less what it already holds. What is over the cap stays where it is, and the plan says so.
- Every other chain shows "no vault on this chain yet". Nothing is bridged.

## Approve and run

- You approve one batch at a time, at the computer. An approval lasts two minutes and is for those exact transfers: a plan that differs gets a new id and needs its own approval.
- Each step is signed with the wallet's own key and sent through the chain's [failover pool](rpc-failover.md), then waited for. The batch stops at the first failure.
- Every step is written to a log on your computer.
