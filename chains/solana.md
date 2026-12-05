# Solana

> **Launching: live**, through Pump.fun. Solana is the chain every page opens on.

| | |
| --- | --- |
| Gas coin | SOL |
| Explorer | [solscan.io](https://solscan.io) |
| Launching | Live, through Pump.fun |

## Trading

Every page opens on Solana. A buy pays with SOL from your Solana wallet. Slippage (0.5% to 50%), a priority fee and an optional Jito tip (each up to 0.05 SOL) are set in your presets; see [Trading](README.md#trading).

## Launching

Coins launch through Pump.fun. The creating wallet makes the coin with its first buy, and each of your wallets you picked buys right behind it, sent together as one bundle. The same launch types as on the Everleaf contracts decide where the creator fee goes. See [Launching a coin](../launch/README.md#on-solana-through-pumpfun).

## Public RPC endpoints

Free public endpoints, checked on December 5, 2026, fastest first. Public endpoints change, rate-limit and go away without notice; keep a few and fail over between them. See [all chains](public-rpcs.md).

| Endpoint | Notes |
| --- | --- |
| `https://api.mainnet-beta.solana.com` |  |
| `https://solana-rpc.publicnode.com` | refuses `getTokenAccountsByOwner` |
| `https://solana.rpc.sentio.xyz` |  |
| `https://solana.api.pocket.network` | refuses `getTokenAccountsByOwner` |
| `https://api.mainnet.solana.com` |  |
| `https://xrpc.cl/solana` | refuses `getTokenAccountsByOwner` |

Websocket: `wss://api.mainnet-beta.solana.com`, `wss://solana-rpc.publicnode.com`.

No free public Solana endpoint is good for sending transactions at speed or for `getProgramAccounts`. For anything beyond reads, use a paid endpoint of your own and keep these as a fallback.
