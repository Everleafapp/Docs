# Audit status

The Leaf Vault is a beta. It has **not** been audited by an outside firm yet. The factory was deployed on twelve EVM chains in December 2026, and vaults are open in beta on ten of them.

## Until the audit

- Each vault takes deposits up to $500 per vault, enforced by the site and its relayer (not by the contract).
- Vaults are open on the EVM chains the [/vault](https://everleaf-app.xyz/vault) page lists; Solana and Bitcoin vaults come later.
- The contracts are tested against a separate reference model, with fuzzing and invariant tests, before the deploy:
  - **Vectors:** the Solidity verifier, a Solidity test signer, a Python reference model and a JavaScript signer agree byte for byte, including a signature from a full 4,096-leaf tree executed by a real vault.
  - **Attacks:** reused leaves, wrong chain id, replay across vaults, tampered calls, fee, deadline, signature and path, the chain-advance forgery the checksum exists to stop, reserved-leaf misuse, guardian timelock bypass, reentrancy, fee gouging.
  - **Invariants:** leaf counters only move forward; no reused leaf is ever accepted; funds only move with a valid signature; the relay refund never exceeds its cap; honest batches are always accepted.
  - **Fork rehearsals** on Elysium and BNB Chain: deploy the factory, deposit to a vault before it exists, first spend, transfers, skip-forward, guardian, regrow and guardian recovery, all relayed by a separate account.

## After the audit

The report will be published in full, and the cap lifted only then. This page will name the auditor; until it does, nothing here claims an audit.
