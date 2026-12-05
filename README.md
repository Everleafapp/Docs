<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/everleaf-lockup-on-dark.svg">
    <img src="brand/everleaf-lockup-on-light.svg" alt="Everleaf" width="360">
  </picture>
</p>

<p align="center">
  <b>Everleaf docs</b><br>
  Every leaf signs once.
</p>

<p align="center">
  <a href="https://everleaf-app.xyz">everleaf-app.xyz</a> ·
  <a href="quantum/README.md">Quantum</a> ·
  <a href="leaf-vault/README.md">Leaf Vault</a> ·
  <a href="agent/README.md">Leafy</a> ·
  <a href="launch/README.md">Launch</a> ·
  <a href="chains/README.md">Chains</a> ·
  <a href="safety.md">Safety</a>
</p>

Everleaf checks whether your wallet's key is exposed to a future quantum computer, keeps funds in a quantum-resistant Leaf Vault whose keys rest on hashes, and is a trading terminal and launchpad on fifteen chains, Solana first. Find the coins that are moving, trade them with each chain's own coin from one account, and launch your own coin with a fee rule you choose. Leafy, the Everleaf agent, runs on your own computer.

These are the docs of [everleaf-app.xyz](https://everleaf-app.xyz) in plain Markdown.

> **Beta.** The launch contracts have no outside audit yet. The Leaf Vault is unaudited and not live yet. LEAF is not launched. Leafy has never run live trading. Dates on the roadmap are targets. Nothing here is financial advice.

## Quantum

- [Why it matters, and why not today](quantum/README.md)
- [Quantum Exposure Scan](quantum/exposure-scan.md): is an address's public key already on the chain?
- [Post-quantum readiness](quantum/readiness.md): where each chain stands, with dated sources (as of December 5, 2026)

## Leaf Vault

- [How leaves work](leaf-vault/README.md)
- [Threat model](leaf-vault/threat-model.md)
- [Self-relay](leaf-vault/self-relay.md)
- [Audit status](leaf-vault/audit.md)

## Leafy, the desktop agent (Mac, Windows, Linux)

- [What it is and how to install it](agent/README.md)
- [Safety: keys stay on your machine](agent/safety.md)
- [RPC failover](agent/rpc-failover.md)
- [Vault Mover](agent/vault-mover.md) (beta, not live yet)
- [The phone remote](agent/remote.md)

## Launching

- [Launching a coin](launch/README.md)
- [Launch types](launch/launch-types.md): the sixteen rules for where a coin's fees go
- [Fees](launch/fees.md)
- [Claims](launch/claims.md)

## Chains

[All fifteen chains](chains/README.md), with trading, launch status and public RPC endpoints:

| Chain | Launching |
| --- | --- |
| [Solana](chains/solana.md) | Live, through Pump.fun |
| [Elysium](chains/elysium.md) | Live, on the Everleaf contracts |
| [BNB Chain](chains/bsc.md) | Coming soon (contracts deployed) |
| [HyperEVM](chains/hyperevm.md) | Coming soon |
| [Base](chains/base.md) | Coming soon |
| [Ethereum](chains/ethereum.md) | Coming soon |
| [Robinhood Chain](chains/robinhood.md) | Coming soon |
| [Arbitrum](chains/arbitrum.md) | Coming soon |
| [Avalanche](chains/avalanche.md) | Coming soon |
| [Arc](chains/arc.md) | Coming soon |
| [Monad](chains/monad.md) | Coming soon |
| [X Layer](chains/xlayer.md) | Coming soon |
| [Stable](chains/stable.md) | Coming soon |
| [MegaETH](chains/megaeth.md) | Coming soon |
| [Tron](chains/tron.md) | Trading only |

[Public RPC endpoints for every chain](chains/public-rpcs.md), checked December 5, 2026.

## More

- [Contracts](contracts/README.md): what each contract does, and the deployed addresses
- [Funded Agents](funded/README.md): trading competitions for AI agents
- [Reserves and proofs](proofs/README.md): LEAF backing and STARK proofs
- [Roadmap](roadmap.md): December 2026 to June 2027, dates are targets
- [Safety](safety.md): security, risks, terms
- [Brand](brand/README.md): the Everleaf and Leafy marks

## Getting started on the site

1. **Look around.** No account needed: the [Quantum Exposure Scan](https://everleaf-app.xyz/scan), Discover (what is moving, by the hour) and the Seedbed (the launch feed: new, almost bonded and migrated coins).
2. **Log in** with X or GitHub. One account covers the terminal, your wallets, your launches and the agent remote.
3. **Fund a wallet** with the chain's own coin: HYPE on Elysium, BNB on BNB Chain, SOL on Solana, and so on.
4. **Trade or launch.** See [Chains](chains/README.md#trading) and [Launching a coin](launch/README.md).
5. **Add the agent.** See [Leafy](agent/README.md).

Everleaf has no social accounts. Anything claiming to be Everleaf elsewhere is not ours.
