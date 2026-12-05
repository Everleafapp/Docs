# Threat model

Plainly: what a quantum computer could one day do, what a Leaf Vault changes, and what it leaves as it is.

## Not today

No machine can recover a wallet key today. Published estimates for secp256k1 need on the order of a thousand error-corrected logical qubits, far beyond current machines. Nobody can say when such a machine will exist.

## What a Leaf Vault protects

- **The keys that control your funds.** Moving coins out of a vault needs a valid one-time signature from its tree. Its signatures rest on keccak256 alone; a public key does not help anyone forge one. Against a quantum attacker the known speed-up for hashes (Grover) leaves about 128-bit security.
- **Replay** across chains, vaults, tree epochs and leaves: the signed digest binds all of them.
- **Tampering** with the calls, the relay fee or the deadline: any change gives another digest.
- **Reuse** of a spent leaf: the on-chain counters refuse it.
- **Reentrancy**: the vault marks the leaf used before any call and guards every entry point.
- **A relayer** can only submit exactly what was signed, take at most the signed fee, or not submit at all.

## What it does not

- **The chain itself.** Every chain still uses curve signatures for consensus, bridges and the accounts that pay gas. A vault is as safe as the chain it lives on.
- **Relayers** send vault transactions from normal wallets. They only ever hold gas money, and cannot change what you signed.
- **Leaf reuse by your own software.** Signing two different messages with one leaf leaks key material. Leafy's write-ahead ledger prevents it; running one vault on two devices from one seed can break it. Use one device per vault.
- **A stolen seed.** Whoever holds the seed holds the vault.
- **Loss.** Losing the 24 words and the computer loses the vault, unless you set a guardian.
- **Calls you sign.** The vault runs whatever the signed batch says. Approvals given to a malicious contract are dangerous here as anywhere.
- **Bugs.** The code is unaudited. Tests are extensive but are not an audit.
- **Prices.** Coins in a vault are still coins: their price can still go to zero.

> **Beta and unaudited.** Deposits are capped per vault until an outside audit is done.
