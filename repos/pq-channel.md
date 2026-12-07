# pq-channel

[github.com/Everleafapp/pq-channel](https://github.com/Everleafapp/pq-channel)

> **Beta, not audited.** The primitives come from the audited `@noble` libraries, but the protocol and its code are new and have had no independent review.

Encryption for data that must stay secret for years: card details, device pairing and payment notes. Someone who records encrypted traffic today could decrypt it later, once a large quantum computer can break today's key exchange ("harvest now, decrypt later").

- **Hybrid key exchange:** X25519 and ML-KEM-768 (NIST FIPS 203), combined with HKDF-SHA256, so the secret holds while either one holds. ML-KEM is believed to resist known quantum attacks; X25519 covers the case where ML-KEM turns out weaker than thought.
- **Encryption:** XChaCha20-Poly1305. Optional ML-DSA-65 (FIPS 204) signatures for a signed box.
- **Uses:** sealed boxes, card details sealed to the cardholder's device (the server keeps only ciphertext), payment notes only the payee can read, phone-to-desktop pairing over a QR code with a 6-digit check, and two-way sessions.

Pure TypeScript, runs in browsers and Node 20.19+. Not on npm yet.

## Sizes

A public key is 1,216 bytes; a sealed box adds 1,138 bytes; a pairing offer is about 1,680 characters as text.

## Tests

41 tests: NIST ACVP known answers for ML-KEM-768 and ML-DSA-65, RFC vectors for X25519, HKDF and XChaCha20-Poly1305, Everleaf's own vectors for the combiner and the sealed box, and tampering, wrong-key, replay and reflection cases.

## Limits

- JavaScript cannot promise secrets are wiped from memory.
- A server fully compromised while a card is being issued can still read that card.
- A Rust version is planned, not written.
