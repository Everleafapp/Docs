# Fees

Every price is shown before you send: on the ticket for a trade, on the launch page for a launch.

## What a trade costs

The network's gas, the pool's own fee, your priority settings on Solana, and the platform fee shown on the ticket. A buy paid with SOL on another chain adds the bridge's fee. On a coin launched on the Everleaf contracts, the coin's own trade fee applies to every buy and sell, and the coin page shows the rate a buyer pays at that moment.

## The terminal's swap fee

Separate from any coin's trade fee: a share of each swap made through the terminal, shown on the ticket before you trade, goes to the platform.

## What a launch costs

Your first buy, gas and any launch fee, in the chain's coin, added up before you send.

## The trade fee of an Everleaf coin

The launcher picks one tier at launch. It is locked for the life of the coin.

| Tier |
| --- |
| 1.25% |
| 2.25% |
| 3.25% |
| 4.25% |
| 5.75% |

For the first 15 seconds a buyer pays a higher fee, starting at 90% and stepping down to the tier, so snipers pay, not the launcher.

## Where each trade fee goes

A share of every trade fee goes to the coin's [launch type](launch-types.md): its creator, team, holders, cause and so on, as its rule says. The rest goes to Everleaf. The split is a constant in the contracts, the same on every chain, and cannot change for a live coin. For Repo and Fork coins, the launch type's share is halved between the creator and the coin's pot.

## On Pump.fun

Pump.fun's own trading fees apply, and Pump.fun pays the coin's creator fee out. That creator fee is shared between the coin's launch type and Everleaf. Cashback and Mayhem coins carry no creator fee to share.

## The Leaf Vault relay fee

A Leaf Vault cannot pay its own gas: every transaction still needs a normal sender. A relayer sends it, and the vault pays the relayer back from its own balance. At launch the vault repays the **real gas cost only**, with no markup, and never more than the most you signed for. Anyone can relay, so you can also send your own (see [Self-relay](../leaf-vault/self-relay.md)). Leaf Vaults are live in beta, with at most $500 per vault, enforced by the site and its relayer (not by the contract).
