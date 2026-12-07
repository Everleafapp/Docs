# Self-relay

Anyone can relay a Leaf Vault transaction. If the Everleaf site disappeared, your vault would still work.

> Leaf Vaults are live in beta on the EVM chains. The verifier, the signer and the scheme are open source in [quantum-kit](https://github.com/Everleafapp/quantum-kit).

## How a relay works

Every transaction on an EVM chain needs a sender that pays gas with an ordinary key. A vault has no such key, so a relayer sends for it.

Leafy signs the transaction with the next leaf. Inside the signature: the calls, the most the vault may pay for gas (`maxRelayFee`), a deadline, the chain and the vault. Any wallet can submit it to the vault's `execute` function and pay the gas; the vault repays that wallet from its own balance, never more than the signed limit.

## The relay fee

At launch the vault repays the **real gas cost only**, with no markup, and never more than the `maxRelayFee` inside your signature.

## Doing it yourself

1. In Leafy, sign the transaction and choose **Export for self-relay**. You get the signed payload as a file.
2. Submit it with the Everleaf SDK, or any tool that can call a contract, from a wallet that holds a little gas.
3. The vault checks the signature and runs the calls. If the deadline has passed, it refuses.

If a relayed transaction fails, resubmit the exact same signed batch, or sign a new batch with a new leaf. Never sign a different batch with the same leaf.
