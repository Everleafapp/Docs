# leaf-shield

[github.com/Everleafapp/leaf-shield](https://github.com/Everleafapp/leaf-shield)

> **Research, not deployed. Not for real funds.** Not audited, on no chain, and switched off in the Everleaf app until a lawyer has reviewed it. **The proofs are not zero-knowledge yet**, so it does not give privacy today.

A design and reference implementation of a shielded pool built only from hash functions: note commitments, nullifiers and Merkle trees from Rescue-Prime, and STARK proofs (Winterfell) that a spend is valid. No elliptic curves and no pairings, so there is no discrete-log or pairing assumption for a quantum computer to break.

## Compliance in the design

- **Association sets** (the Privacy Pools model): every deposit gets a public label, and every note from it keeps that label. A spend proves its label is in a published set of approved deposits. A deposit dropped from the set can only leave by **ragequit**, in public, back to the account that deposited it.
- **View keys**: an auditor with a view key can confirm notes are in the pool and see when they were spent, but cannot spend them.
- **Caps**: per deposit, per depositor per day, and on the whole pool's withdrawals per day.
- **No hidden relayers**: relayers are off unless the pool owner turns them on; the recipient, fee and relayer are bound into the proof, so nobody can redirect a withdrawal.

## The proof

One proof spends two notes and makes two, with inputs equal to outputs plus the amount leaving the pool. Every value is range-checked below 2^49, so a "negative" output cannot mint money. 36 columns, 62 transition constraints. Since 0.1.1 the verifier gates on proven security (at least 100 bits); see the repo's README for the measured table.

Measured on an Intel Core i9-9980HK, December 7, 2026 (note tree and association set both depth 20): 44 ms to prove, 5.55 ms to verify, 47,865 bytes.

## What is not done

- Not zero-knowledge: closing that needs trace randomisation and a masked composition polynomial, or a prover with a zero-knowledge mode.
- No note encryption in the repository; the plan is to deliver notes with [pq-channel](pq-channel.md).
- No Starknet contract. `ONCHAIN.md` explains why (no Cairo verifier for these proofs, and a different hash) and the route via Poseidon and S-two.
- `COMPLIANCE.md` lists the legal questions that need answers before anything ships.
