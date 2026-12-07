# quantum-move

[github.com/Everleafapp/quantum-move](https://github.com/Everleafapp/quantum-move) · on the site: [everleaf-app.xyz/move](https://everleaf-app.xyz/move)

> **Beta, not audited.** Nothing is signed or broadcast. Check every transaction in your own wallet before you sign it: the destination, the amount and the fee.

Finds which of your keys are already exposed on chain and writes an ordered plan to move what they hold, as **unsigned** transactions for your own wallet. It never asks for a private key or seed phrase; if one is pasted, it is refused before any network call.

- **Chains:** the EVM chains in [quantum-kit](https://github.com/Everleafapp/quantum-kit), Solana, Bitcoin and Starknet.
- **Exposed** means the public key can be read on chain: an EVM account that has sent, any Solana address, Taproot and spent Bitcoin addresses, a deployed Starknet account.
- **The plan:** exposed keys first, largest value first; then hidden keys that hold something, moved in one transaction because the first send reveals the key; then contracts to check by hand.
- **Where to:** a [Leaf Vault](../leaf-vault/README.md), a Starknet [leaf account](leaf-account-starknet.md), or fresh, never-used Bitcoin addresses.
- **Output:** EIP-1559 wallet requests and raw unsigned bytes, Solana unsigned transactions, Starknet multicalls, Bitcoin PSBTs.

A command-line tool and a library; the browser-safe part runs the [Move](https://everleaf-app.xyz/move) page. Node 20.19+, not on npm yet.

## Limits

- Moves native coins (and STRK and ETH on Starknet). Tokens and NFTs are named in the plan but not built.
- Hidden Bitcoin coins are listed; the PSBT covers the exposed ones.
- The dead man's switch is a design document, not code.
