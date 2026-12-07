# Quantum

Wallet keys on today's chains rest on elliptic curves. A large enough quantum computer could one day work a private key out of its public key. No machine can do that today, and nobody can say when one will exist. Everleaf gives you two things to look at now:

- [Quantum Exposure Scan](exposure-scan.md): whether an address has already shown its public key, chain by chain, and how much sits there.
- [Post-quantum readiness](readiness.md): what each chain has published about moving to post-quantum signatures, with dated sources.

And one thing to act with: the [Leaf Vault](../leaf-vault/README.md), a wallet whose keys rest on hashes instead of curves (live in beta on the EVM chains, $500 cap per vault, unaudited).

## Not today

No machine can recover a wallet key today. The best hardware of 2026 has about 100 logical qubits; a 2026 estimate puts one key at about 1,200 logical qubits (fewer than 500,000 physical ones) and a few minutes of work. Nobody can say when such a machine will exist.

## What is at risk

Curve keys: secp256k1 (EVM chains, Bitcoin, Tron) and Ed25519 (Solana). Shor's algorithm would let a large quantum computer work a private key out of its public key.

- On **Solana** the address is the public key, so every wallet shows it.
- On **EVM chains and Tron** only a hash of the key is visible until the wallet sends for the first time. After that the public key is on the chain.

## What holds

Hash functions. Grover's algorithm only halves their strength: keccak256 drops from 256-bit to about 128-bit security, which is still considered safe. That is what the Leaf Vault is built on.

Everleaf says *quantum-resistant*, never *quantum-proof*.
