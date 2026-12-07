# Quantum Exposure Scan

[The scan](https://everleaf-app.xyz/scan) reads public chain data for an address and tells you, chain by chain, whether its public key is visible. An 0x address is checked on all thirteen EVM chains at once; a Solana or Tron address on its own chain.

It is free and read-only: nothing is signed, no key is asked for, and you do not need an account.

## Chain by chain

One key signs on every EVM chain. So once an 0x address has sent on any chain, its public key is public everywhere: a balance on a chain it never sent from is exposed too.

A chain where the address holds nothing and has sent nothing shows as empty. A chain that does not answer within a few seconds shows as no answer. Answers are kept for a minute.

## What the answers mean

| Answer | When | What it means |
| --- | --- | --- |
| Exposed | Every Solana address; an EVM or Tron address that has sent at least once (or delegates its code) | The public key is on the chain. A large quantum computer could one day work the private key out of it. |
| Hidden | An EVM or Tron address that has never sent | Only a hash of the key is visible, until the first send. |
| Contract | A contract address | No key of its own; as safe as whoever controls it. |
| Leaf Vault | A vault made by the Leaf Vault factory | Signed only by one-time, hash-based keys. |

## Value at risk

The scan adds up the coins it can price at the address, in US dollars, from the same market data the terminal uses: the gas coin on every chain, and on Solana the largest tokens too. Value at risk counts only the chains where the key is exposed. Coins it cannot price are not counted.

## Sharing

The result can be saved or shared as a picture. The address is left off the picture unless you tick the box.

## What to do with the answer

Nothing is urgent: no quantum computer can recover a key today. If you want to move funds off exposed keys ahead of time, the [Leaf Vault](../leaf-vault/README.md) and Leafy's [Vault Mover](../agent/vault-mover.md) are built for that. Both are beta: vaults are open on the EVM chains with a $500 cap per vault, and the Vault Mover is described on its page. To plan a move yourself, as unsigned transactions you sign in your own wallet, use [quantum-move](../repos/quantum-move.md) or the [Move](https://everleaf-app.xyz/move) page.
