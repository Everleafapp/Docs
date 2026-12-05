# Launch types

Every coin on the Everleaf contracts picks one of sixteen launch types. The type decides where the coin's share of every trade fee goes. It is written into the coin at launch and can never change. All sixteen are open on the live contracts; Cause opens once its listed cause wallets are set.

| # | Type | Where the coin's share goes | Paid by |
| --- | --- | --- | --- |
| 0 | Creator | The creator's wallet | The creator claims it |
| 1 | Team split | 2 to 10 wallets, by the shares fixed at launch | Each wallet claims its own share |
| 2 | Treasury | One wallet named at launch (a multisig is fine) | Anyone pushes it to that wallet |
| 3 | Holders | A pot for all real holders, by how much each holds | The payout bot, by rule |
| 4 | Buyback & burn | A pot that buys the coin and burns it | The payout bot spends it on the buy |
| 5 | Auto-burn | No pot: the same trade buys the coin and burns it | The trade itself, every time |
| 6 | Liquidity | A pot: bought and burned before graduation, added as locked liquidity after | The payout bot |
| 7 | Cashback | Traders, by how much each traded | Credited by the bot; each trader claims their own |
| 8 | Top 10 holders | A pot for the 10 largest real holders, by balance | The payout bot, at most 10 wallets a payout |
| 9 | Cause | A cause wallet from the listed causes, fixed at launch | Anyone pushes it to that wallet |
| 10 | X or GitHub account | Held for the named account until its owner signs in | Claimed by the owner; then paid straight to their wallet |
| 11 | GitHub repo | Half the creator's; half held for the repo's contributors | The creator claims; each contributor claims by signing in |
| 12 | Fork | Half the creator's; half buys the parent coin and burns it | The creator claims; the bot spends the rest on the parent |
| 13 | Bag Work | A pot for the X accounts whose posts about the coin did best | The payout bot, each round |
| 14 | Jackpot | A pot paid to one real holder a round, picked at random weighted by balance | The payout bot, one winner a payout |
| 15 | Cross-chain | An address on another chain, fixed at launch | Bridged when the cost is low, or claimed on the coin's own chain |

The number is the type's value in the contract's `LaunchType` list. New types are added at the end; none ever moves.

## Each type in full

**Creator.** The coin's share of every trade fee builds up for the wallet that creates it. You claim it on the coin page whenever you like, in the coin's pair. Nobody else is paid from it.

**Team split.** The share is split between 2 and 10 wallets at the percentages you set, which must add up to 100%. The fee vault pays each wallet its part directly. The split is fixed at launch.

**Treasury.** The share goes to one treasury wallet you name at launch. It can be a multisig, so a group decides how the money is spent. Anyone can push the balance to that wallet; nobody can send it anywhere else.

**Holders.** The share fills a pot. The distributor pays the pot out to all real holders, in proportion to what they hold. Pools, the burn address and contracts are left out.

**Buyback & burn.** The share fills a pot. The pot is spent buying the coin on the market, and those coins are burned on chain. Nobody is paid directly.

**Auto-burn.** The share never waits anywhere: in the same trade it buys the coin from its own pool and burns what it bought. Nobody is paid from it, and no bot has to act.

**Liquidity.** The share fills a pot. After the coin graduates, the distributor adds the pot to the coin's liquidity; before that, it buys the coin and burns it.

**Cashback.** There is no creator fee. The share is credited back to the traders, in proportion to how much they traded, and each trader claims their own cashback on the coin page.

**Top 10 holders.** The share fills a pot. The distributor pays it to the 10 largest real holders, by how much each holds. Pools and contracts do not count as holders.

**Cause.** The share goes to one wallet from a fixed list of causes, which you pick at launch. Anyone can push the balance to that wallet, and every payout is public on chain. A cause can be picked only once its verified wallet is listed by the factory.

**X or GitHub account.** The share is held in escrow for the X or GitHub account you name. It builds up until that account's owner signs in with it; their wallet is then linked on chain, the balance is theirs to claim and new fees go straight to them. Until then nobody can take it. See [Claims](claims.md).

**GitHub repo.** Half of the share is yours to claim. The other half fills a pot for the contributors of the GitHub repo you name, shared by their contributions. A contributor is paid once they sign in with GitHub; until then their share waits on chain under their account.

**Fork.** Half of the share is yours to claim. The other half buys the parent coin you name (a coin launched on Everleaf on the same pair) and burns it.

**Bag Work.** The share fills a pot. Each round, the distributor pays the X accounts whose posts about the coin did best. A winner is paid once they sign in with X; until then the prize waits on chain under their account.

**Jackpot.** The share fills a pot. Each round one real holder wins all of it, picked at random and weighted by how much they hold. The draw and the payout are public.

**Cross-chain.** The share fills a pot for one address on another chain, named at launch and never changeable. The pot is bridged there whenever the bridge and gas cost no more than 3% of it; until then it waits, and you can claim it on the coin's own chain instead at any time.

## Direct balances and pots

**Direct balances** (Creator, Team, Treasury, Cause, and the creator's half of Repo and Fork) can only ever be paid to the wallets fixed at launch.

**Pots** are paid out by the platform's payout bot following the type's rule: a payout pot only within its limits, and a Buyback, Liquidity or Fork pot only on a buy, never to a wallet. Cashback, once credited to a trader, is that trader's.

Pots rely on the payout bot acting. If it stops, pots wait; it cannot send a pot anywhere its rule does not allow.
