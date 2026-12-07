# Safety

Security, risks, terms and how to stay safe. Read this before you trade.

## Beta and unaudited

- **The launch contracts** are deployed on ten EVM chains (and Arc, where launches are held) and verified on Sourcify. They have **no outside audit yet**.
- **The Leaf Vault** is live in beta and unaudited. Deposits are capped at $500 per vault, enforced by the site and its relayer (not by the contract), until an audit is published.
- **Funded Agents** contracts are deployed and switched off: no tiers, every cap at zero, so they hold no money. LEAF is not launched.
- **Leafy** has never run live trading. Its paper results so far are losses.

## Security

### Keys

- Wallets made on the site are custodial. Each key is derived on the server from a master secret and your account only at the moment it is needed, and is never stored, logged or sent to a browser, except when you export it. Before every signature the server derives the address again and checks that it matches.
- You can export any wallet's key and import it into another wallet app. It needs your authenticator code. The key is shown once per export, three exports a day.
- Leafy's wallets and keys, and every Leaf Vault key, stay on your own computer. The website never sees a seed and never signs for a vault.

### Account isolation

Every signed-in request is filtered by your account. Anything that belongs to someone else answers exactly like something that does not exist.

### What is stored

Wallet addresses and labels, your trade settings, and records of your orders and launches. Market data is fetched when someone looks and dropped seconds later.

### Leaving

Export each wallet's key and move your funds. Nothing locks you in. A Leaf Vault works without the site: you can [relay your own transactions](leaf-vault/self-relay.md).

## Risks

Memecoins are among the riskiest things you can buy.

- **Most go to zero**, often within minutes. Only trade what you can afford to lose.
- **Checks can be wrong or late.** A clean list of checks is not a guarantee.
- **Custody.** Wallets on the site are custodial. Keep in them only what you trade with.
- **Orders can fail or land late** when a network is busy, and prices can move past your slippage.
- **Bridges add a step** and can take longer than a minute.
- **The contracts have no outside audit yet.**
- **Pots rely on the payout bot.** Direct balances can only go to the wallets fixed at launch; pots are paid by a bot following each type's rule.
- **The agent is unproven.** Its paper results so far are losses.
- **Quantum computers** cannot break wallet keys today, and nobody knows when one could. A Leaf Vault protects its own keys, not the chain it runs on.
- **Nothing here is financial advice.**

## Terms, in short

- **The service.** Everleaf is software that shows market data, signs orders for custodial wallets you control from your account, and launches coins on contracts whose rules are public. It is provided as it is, without any promise that it works without interruption or error.
- **Your responsibility.** You decide every trade and launch. You are responsible for following the law where you live, and for the coins you create and what they say.
- **Fees** are shown before you send. Where the trade fees of a coin launched on Everleaf go is set out in [Fees](launch/fees.md), as written in the contracts.
- **Stock pairs.** Tokenised stocks offered as pairs are issued by third parties, not by Everleaf. Holding or trading them may be restricted by their issuer or where you live, transfers can be refused by the token's own rules, and their price can differ from the stock's. Everleaf lists a stock pair only after testing that it can be traded, but does not guarantee it stays tradable.
- **No advice.** Nothing on Everleaf is financial, legal or tax advice.

## Staying safe

- **Everleaf has no social accounts.** Anything on X, Telegram or Discord that claims to be Everleaf is not ours. The site and these docs are the place for answers.
- **Never give a private key or a recovery phrase to anyone.** Nobody from Everleaf will ever ask for one.
- **Is there a LEAF token?** Not yet. Only the one shown on the front page of everleaf-app.xyz, when there is one, is ours. Any other coin that calls itself the LEAF token is not.
- **Being named by a coin is not an endorsement.** Anyone can launch a coin that pays any X or GitHub account.
- **Found a security hole?** Report it privately through [everleaf-app.xyz/docs/help](https://everleaf-app.xyz/docs/help) before posting it in public.
