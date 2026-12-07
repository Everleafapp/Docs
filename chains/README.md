# Chains

Everleaf lists fifteen chains, Solana first. Every chain trades from the same account with its own gas coin. Launching is live on Solana (through Pump.fun) and on ten EVM chains on the Everleaf contracts, deployed December 6, 2026 at the same addresses on every chain. The Leaf Vault factory is deployed on twelve EVM chains; [/vault](https://everleaf-app.xyz/vault) shows where vaults are open.

| Chain | Gas coin | Launching |
| --- | --- | --- |
| [Solana](solana.md) | SOL | Live, through Pump.fun |
| [Elysium](elysium.md) | HYPE | Live, on the Everleaf contracts |
| [BNB Chain](bsc.md) | BNB | Live, on the Everleaf contracts |
| [HyperEVM](hyperevm.md) | HYPE | Live, on the Everleaf contracts |
| [Base](base.md) | ETH | Live, on the Everleaf contracts |
| [Ethereum](ethereum.md) | ETH | Coming soon |
| [Robinhood Chain](robinhood.md) | ETH | Live, on the Everleaf contracts |
| [Arbitrum](arbitrum.md) | ETH | Live, on the Everleaf contracts |
| [Avalanche](avalanche.md) | AVAX | Live, on the Everleaf contracts |
| [Arc](arc.md) | USDC | Coming soon (contracts deployed, launches held) |
| [Monad](monad.md) | MON | Live, on the Everleaf contracts |
| [X Layer](xlayer.md) | OKB | Live, on the Everleaf contracts |
| [Stable](stable.md) | USDT0 | Coming soon (after a Uniswap v4 check) |
| [MegaETH](megaeth.md) | ETH | Live, on the Everleaf contracts |
| [Tron](tron.md) | TRX | Trading only, no launches planned |

[Public RPC endpoints for every chain](public-rpcs.md)

## One choice per visit

The dropdown in the top bar sets the chain for this visit: Discover, the Seedbed (the launch feed), Launch, Portfolio and Wallets all follow it, and links carry it in the address. A new visit starts on Solana again.

## Trading

An order is built by a trading route, signed by the server for your wallet, and sent. Every fee is on the ticket before you press.

- **Each chain's own coin.** A buy pays with the chain's gas coin from your wallet on that chain: HYPE on Elysium and HyperEVM, BNB on BNB Chain, ETH on Base, Ethereum, Arbitrum, Robinhood Chain and MegaETH, SOL on Solana, and so on. On a coin page you can also pay with SOL from a Solana wallet; it is bridged in the same order.
- **Quick buy.** Discover and every Seedbed column have a quick-buy amount, kept per chain in your browser. One press buys that much. Turn on *ask before every trade* in Settings to be asked first.
- **Presets P1, P2, P3.** Three saved sets of slippage and fees, switched from the bar along the bottom.
- **Solana settings.** Slippage from 0.5% to 50%; a priority fee up to 0.05 SOL; a Jito tip up to 0.05 SOL (0 turns Jito off).
- **Never twice.** Every press carries its own key, so a double press never trades twice, and every step is saved before it is sent: after a restart an order is followed, never sent again.

Until the server has completed a real order on a chain, the ticket says so. Start with a small amount.

## The Seedbed

Three live columns of launchpad coins on the chain you are on: **New** (just created, early on their bonding curve), **Almost bonded** (close to completing their curve) and **Migrated** (trading in a pool). Each card shows curve progress, age and links, market cap and volume, buys against sells, and the share held by the top ten wallets, the developer, snipers, insiders and bundled buys. Each column has its own filters and quick-buy amount. A column stops reordering while your pointer is over it.

## Wallets

Wallets made on the site are custodial: the server can sign for them, which is what lets an order go out the moment you press. Up to ten per chain family; EVM wallets share one address on every EVM chain. Each key is derived on the server from a master secret and your account only when it is needed, and is never stored. You can export any wallet's key with your authenticator code (shown once per export, three exports a day). Treat these wallets like a hot wallet: keep in them only what you trade with.

## Coming soon

On a chain marked coming soon, the launch page shows the addresses the contracts will have, worked out from the deployer's next transactions, so anyone can check them before the deploy. Trading on those chains works today.
