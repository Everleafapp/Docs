# Roadmap

December 2026 to June 2027. **Every date is a target, not a promise.** Plans change; when a tool ships, it is marked live here and on [everleaf-app.xyz](https://everleaf-app.xyz).

## December 8 to 14, 2026 (being built now)

- **Quantum Exposure Scan** ([docs](quantum/exposure-scan.md)): See, chain by chain, which of your wallets have already shown their public key, and how much sits in them.
- **Post-Quantum Readiness** ([docs](quantum/readiness.md)): Where Bitcoin, Ethereum, Solana, BNB and the rest stand on post-quantum signatures, with dated sources.
- **Starknet in the scan** (live): Starknet accounts in the Quantum Exposure Scan: deployed accounts show their key, undeployed ones only a hash.
- **Quantum Move planner** (live, [docs](repos/quantum-move.md)): an ordered plan off exposed keys, with unsigned transactions you check and sign in your own wallet.
- **pq-channel** (live, [docs](repos/pq-channel.md)): open-source hybrid X25519 + ML-KEM-768 encryption for pairing, card details and payment notes. Beta, not audited.
- **Vault Mover** ([docs](agent/vault-mover.md)): Leafy moves funds from exposed wallets into a Leaf Vault in batches, after you approve each one. Beta: up to $500 per vault until the audit.
- **Solana and Bitcoin vaults**: Leaf Vaults beyond the EVM chains. Coming soon.

## December 15, 2026 to January 31, 2027

- **Proof of float and vault totals** ([docs](proofs/README.md)): STARK proofs that the card float covers every card balance, and of the totals in Leaf Vaults, checked in your browser. Sample data until they go live.
- **Sealed card details** ([docs](repos/pq-channel.md)): card number and CVV sealed to your device with pq-channel; the server keeps only ciphertext.
- **Starknet leaf account** ([docs](repos/leaf-account-starknet.md)): a Starknet account signed by one-time, hash-based keys, on testnet first. Follows StarkWare's quantum-resistant L1 proposal (December 3, not yet voted).
- **Token Safety Check**: Mint and freeze rights, LP lock, top holders and a sell test, on every chain.
- **Launch Radar**: New launches across every chain, each with its safety score.
- **Bundle and dev-wallet check**: Who funded the dev, and which first buyers move together.
- **Alerts**: Wallets, tokens, vaults and launches, sent to Telegram, Leafy or your phone.

## February 2027

- **Portfolio and P&L**: Every wallet on every chain in one view.
- **Approval revoker**: Every token allowance on the EVM chains, revoked in one batch.
- **Fee claimer**: Creator fees from every launchpad, claimed in one place.
- **Route finder**: The cheapest way to move funds or gas between chains.
- **RPC status board**: Uptime and speed of every chain's network endpoints.

## March 2027

- **Leaf Shield research** ([docs](repos/leaf-shield.md)): hash-based private transfers with compliance rules built in. Research only; nothing ships without a legal opinion and an audit.
- **Locks and vesting**: LP locks and team-token vesting, with a public lock page for every coin.
- **Multisender and airdrop check**: Send to many wallets at once, and look up what you are owed.

## April 2027

- **Everleaf API for agents**: Other AI agents use scan, safety, launch and quotes, paying per call in USDC.
- **Proven leaderboard**: Funded-account results backed by proofs anyone can check.

## May 2027

- **Phone approvals**: Approve Leafy's trades and vault moves from your phone.
- **Paper arena**: Try Leafy's strategies in the browser with paper money.
- **Wallet watch**: Follow any wallet across chains, with alerts.

## June 2027

- **Strategy marketplace**: Publish a Leafy strategy; others follow it with limits, and you earn a share.
