# Public RPC endpoints

Free public endpoints for every Everleaf chain, checked live on December 5, 2026, fastest first. For EVM chains the check was `eth_chainId`, three `eth_blockNumber` calls and an `eth_getLogs` over 50 blocks; for Solana `getSlot`, `getLatestBlockhash`, `getAccountInfo`, `getSignaturesForAddress` and `getTokenAccountsByOwner`.

Public endpoints change, rate-limit and disappear without notice. Use your own or a paid endpoint for anything that matters, and keep several of these to fail over to. Leafy does exactly that: see [RPC failover](../agent/rpc-failover.md).

Endpoints dropped during the check: one Monad node far behind the chain head, `mainnet.base.org` (rate-limited), and several nodes that refused requests outright. Most `bsc-dataseed` nodes refuse `eth_getLogs`; one is kept below for plain calls.

## Solana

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

## Elysium

Chain id 99901.

| Endpoint | Notes |
| --- | --- |
| `https://rpc.elysium.kinetiq.xyz` |  |
| `https://elysium-rpc.publicnode.com` |  |
| `https://elysium.drpc.org` |  |
| `https://elysium-mainnet.drpc.org` |  |

## BNB Chain

Chain id 56.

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

## HyperEVM

Chain id 999.

| Endpoint | Notes |
| --- | --- |
| `https://hyperliquid.drpc.org` |  |
| `https://hyperliquid-rpc.publicnode.com` |  |
| `https://hyperliquid.api.pocket.network` |  |
| `https://hyperevm.rpc.sentio.xyz` |  |
| `https://999.rpc.thirdweb.com` |  |
| `https://rpc.purroofgroup.com` |  |
| `https://rpc.hyperliquid.xyz/evm` |  |

## Base

Chain id 8453.

| Endpoint | Notes |
| --- | --- |
| `https://base.drpc.org` |  |
| `https://base.daybreak-rpc.network` |  |
| `https://rpc-base.blockmachine.io` |  |
| `https://gateway.tenderly.co/public/base` |  |
| `https://base.api.pocket.network` |  |
| `https://base-rpc.blockreq.com/v1/rpc/public` |  |
| `https://base.rpc.sentio.xyz` |  |

## Ethereum

Chain id 1.

| Endpoint | Notes |
| --- | --- |
| `https://gateway.tenderly.co/public/mainnet` |  |
| `https://rpc-eth.blockmachine.io` |  |
| `https://ethereum-rpc.blockreq.com/v1/rpc/public` |  |
| `https://mainnet.rpc.sentio.xyz` |  |
| `https://ethereum.public.blockpi.network/v1/rpc/public` |  |
| `https://ethereum-rpc.publicnode.com` |  |
| `https://eth.drpc.org` |  |

## Robinhood Chain

Chain id 4663.

| Endpoint | Notes |
| --- | --- |
| `https://robinhood.daybreak-rpc.network` |  |
| `https://robinhood.drpc.org` |  |
| `https://rpc-robinhood.globalstake.io` |  |
| `https://rpc-robinhood.blockmachine.io` |  |
| `https://rpc.mainnet.chain.robinhood.com` |  |
| `https://robinhood.rpc.sentio.xyz` |  |
| `https://robinhood-mainnet-rpc.blockreq.com/v1/rpc/public` |  |

## Arbitrum

Chain id 42161.

| Endpoint | Notes |
| --- | --- |
| `https://arbitrum.drpc.org` |  |
| `https://arbitrum.daybreak-rpc.network` |  |
| `https://arbitrum.gateway.tenderly.co` |  |
| `https://rpc-arbitrum.blockmachine.io` |  |
| `https://arbitrum-one-rpc.blockreq.com/v1/rpc/public` |  |
| `https://arbitrum-one.rpc.sentio.xyz` |  |
| `https://arb1.arbitrum.io/rpc` |  |

## Avalanche

Chain id 43114.

| Endpoint | Notes |
| --- | --- |
| `https://avalanche.drpc.org` |  |
| `https://avalanche-mainnet.gateway.tenderly.co` |  |
| `https://avalanche-rpc.blockreq.com/v1/rpc/public` |  |
| `https://avalanche.rpc.sentio.xyz` |  |
| `https://api.avax.network/ext/bc/C/rpc` |  |
| `https://avalanche-c-chain-rpc.publicnode.com` |  |
| `https://avax.api.pocket.network` |  |

## Arc

Chain id 5042.

| Endpoint | Notes |
| --- | --- |
| `https://rpc.blockdaemon.mainnet.arc.io` |  |
| `https://rpc.drpc.mainnet.arc.io` |  |
| `https://rpc.quicknode.mainnet.arc.io` |  |
| `https://rpc.mainnet.arc.io` |  |
| `https://rpc-arc.blockmachine.io` |  |
| `https://arc-rpc.blockreq.com/v1/rpc/public` |  |
| `https://arc-rpc.publicnode.com` |  |

## Monad

Chain id 143.

| Endpoint | Notes |
| --- | --- |
| `https://rpc3.monad.xyz` |  |
| `https://rpc.monad.xyz` |  |
| `https://rpc-mainnet.monadinfra.com` |  |
| `https://infra.originstake.com/monad/evm` |  |
| `https://monad-mainnet.rpc.sentio.xyz` |  |
| `https://monad-rpc.huginn.tech` |  |
| `https://monad-mainnet-rpc.spidernode.net` |  |

## X Layer

Chain id 196.

| Endpoint | Notes |
| --- | --- |
| `https://xlayerrpc.okx.com` |  |
| `https://rpc.xlayer.tech` |  |
| `https://xlayer.drpc.org` |  |
| `https://xlayer-mainnet.rpc.sentio.xyz` |  |

## Stable

Chain id 988.

| Endpoint | Notes |
| --- | --- |
| `https://rpc.stable.xyz` |  |
| `https://stable.drpc.org` |  |
| `https://stable-mainnet.drpc.org` |  |
| `https://stable-mainnet.rpc.sentio.xyz` |  |

## MegaETH

Chain id 4326.

| Endpoint | Notes |
| --- | --- |
| `https://mainnet.megaeth.com/rpc` |  |
| `https://megaeth.drpc.org` |  |
| `https://megaeth.rpc.sentio.xyz` |  |
| `https://rpc-megaeth-mainnet.globalstake.io` |  |

## Tron

Tron's public endpoints were not part of the December 5, 2026 check, so none are listed here.
