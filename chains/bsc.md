# BNB Chain

> **Launching: coming soon.** The Everleaf contracts are deployed and verified on BNB Chain; launches open on the site once they are switched on. Trading works today.

| | |
| --- | --- |
| Chain id | 56 |
| Gas coin | BNB |
| Explorer | [bscscan.com](https://bscscan.com) |
| Launching | Coming soon (contracts deployed and verified; launches not switched on yet) |
| Leaf Vault | First chains for vaults (not live yet) |

## Trading

Pick BNB Chain in the chain dropdown and Discover, the Seedbed (the launch feed), coin pages, Portfolio and Wallets follow it. A buy pays with BNB from your wallet on BNB Chain. Your EVM wallets have the same address here as on every other EVM chain. On a coin page you can also pay with SOL from a Solana wallet; it is bridged in the same order.

## Launching

The Everleaf contracts are deployed on BNB Chain (PancakeSwap Infinity) at the same factory address as Elysium, and verified on Sourcify. The launch page shows launches here as coming soon until they are switched on. See [Contracts](../contracts/README.md).

### Contract addresses

| Contract | Address |
| --- | --- |
| Factory | [`0xa2c7fC6DB0CE4727a442cb27D4D3565437e996D4`](https://bscscan.com/address/0xa2c7fC6DB0CE4727a442cb27D4D3565437e996D4) |
| Router | [`0x8D470bC0E99CB76CbBBeDCA24a184b162B585E04`](https://bscscan.com/address/0x8D470bC0E99CB76CbBBeDCA24a184b162B585E04) |
| Fee vault | [`0x6Ff9dc9AFEB658E0a333F381F24b62d78a2E9134`](https://bscscan.com/address/0x6Ff9dc9AFEB658E0a333F381F24b62d78a2E9134) |
| Locker | [`0x1732E34dDa8F14191579B59B4c55c3363ad8661C`](https://bscscan.com/address/0x1732E34dDa8F14191579B59B4c55c3363ad8661C) |
| Hook | [`0x5afCEd15aDAf75ca50ffB93C0fDa0b9a2Ccbc03E`](https://bscscan.com/address/0x5afCEd15aDAf75ca50ffB93C0fDa0b9a2Ccbc03E) |

Deployed November 2026, source verified on Sourcify (exact match). No outside audit yet.

## Public RPC endpoints

Free public endpoints, checked on December 5, 2026, fastest first. Public endpoints change, rate-limit and go away without notice; keep a few and fail over between them. See [all chains](public-rpcs.md).

| Endpoint | Notes |
| --- | --- |
| `https://rpc-bsc.48.club` |  |
| `https://rpc-bsc.blockmachine.io` |  |
| `https://bsc-rpc.blockreq.com/v1/rpc/public` |  |
| `https://bsc.rpc.sentio.xyz` |  |
| `https://bsc-rpc.publicnode.com` |  |
| `https://public-bsc-mainnet.fastnode.io` |  |
| `https://bsc-dataseed.bnbchain.org` | plain calls only: refuses `eth_getLogs` |

Websocket: `wss://bsc-rpc.publicnode.com`.
