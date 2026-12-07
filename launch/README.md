# Launching a coin

The [Launch](https://everleaf-app.xyz/launch) page follows the chain you are on.

| Where | Status |
| --- | --- |
| Elysium, BNB Chain, HyperEVM, Base, Robinhood Chain, Arbitrum, Avalanche, Monad, X Layer, MegaETH | Live, on the Everleaf contracts, with one of [sixteen launch types](launch-types.md) |
| Solana | Live, through Pump.fun |
| Arc | Coming soon: contracts deployed, launches held |
| Ethereum, Stable | Coming soon |
| Tron | Trading only |

Where the server has not switched a chain's launches on, the launch page says so and nothing can be sent.

- [Launch types](launch-types.md): the sixteen rules for where a coin's fees go
- [Fees](fees.md): what a trade and a launch cost
- [Claims](claims.md): fees that wait for an X or GitHub account

## On the EVM chains

The same steps on every chain where launches are live. Uniswap v4 everywhere, PancakeSwap Infinity on BNB Chain.

1. **Choose the rule.** The launch type decides who gets the coin's share of every trade fee. It is written into the coin and can never change.
2. **Write the charter.** Name, ticker, picture, description, links, and what the rule needs (a team's wallets, a treasury, an account, a destination chain).
3. **Fees and first buy.** Pick the trade fee tier and the pair, and an optional first buy, which stops at 5% of the supply.
4. **Pay and seal it.** Pay with the chain's own coin from your wallet on that chain (HYPE on Elysium, BNB on BNB Chain, and so on). One transaction makes the coin and its own pool, with the liquidity locked for good.

### How a coin trades

Every launch deploys a token and opens its pool in one transaction, with the whole supply locked in liquidity shaped like a bonding curve. There is no migration: graduation is a price level. The pool trades on any route of its DEX from the first block, and nothing can remove the liquidity.

### The trade fee

One of 1.25%, 2.25%, 3.25%, 4.25% or 5.75%, picked at launch and locked, taken on every buy and sell.

For the first 15 seconds of a coin's life a buyer pays a higher fee, starting at 90% and stepping down to the tier, so snipers pay, not you. The coin page shows the rate a buyer pays at that moment.

### Pairs

A coin pairs with the chain's own coin by default. Elysium also lists kHYPE and USDH as pairs once the server switches them on. Stock tokens can be pairs on the chains that have them; each is tested first, because some stock tokens limit who may hold or move them. Where none is ready, the pair picker shows stocks as coming soon.

### Cross-chain

A Cross-chain coin sends its share of the fees to an address on another chain, chosen at launch and fixed on chain. Destinations: Elysium, BNB Chain, HyperEVM, Solana, Base, Ethereum, Robinhood Chain, Arbitrum, Avalanche and Arc (never Tron; never the coin's own chain).

The share collects in the coin's pot. Each pass, the payout bot asks for a live bridge price and bridges only when the bridge and gas cost 3% or less of the amount, so small amounts wait instead of being eaten by fees. The creator can also claim it on the coin's own chain at any time. At first, Cross-chain coins pair with the chain's own coin only.

## On Solana, through Pump.fun

- The creating wallet makes the coin with its first buy, and each of your wallets you picked buys right behind it, sent together as one bundle.
- The same launch types decide where the creator fee goes, Cross-chain included (paired with SOL).
- Before you launch, the page shows what each wallet needs and what the whole launch costs. Every wallet in a launch is yours.

Pump.fun's own trading fees apply, and Pump.fun pays the coin's creator fee out. Cashback and Mayhem coins carry no creator fee.
