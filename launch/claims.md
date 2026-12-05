# Claims

Some coins pay an account rather than a wallet: an X or GitHub account, a repo's contributors, the winners of Bag Work. Those fees wait on chain until the account's owner signs in.

## How it works

1. A coin names an account at launch. Its fees collect for that account, one balance per account across every coin that pays it. Anyone can see what waits.
2. The owner opens the claim page (`/claim/x/<handle>` or `/claim/github/<username>` on everleaf-app.xyz) and signs in with that same X or GitHub account. The account itself is checked, not just the name.
3. The account is linked to the owner's wallet. What waits is sent there, and every new fee goes straight to it from then on.

A new link becomes usable only after a 24-hour delay, and a pending link can be cancelled in that time.

Being named by a coin is not an endorsement: anyone can launch a coin that pays any account.

Only named accounts wait on a person. Creator, Team, Treasury, Cause and Auto-burn coins settle to their wallets directly.
