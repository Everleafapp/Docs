# Contracts

Three sets of contracts, all deployed in December 2026. **None has had an outside audit yet.**

| Set | Status |
| --- | --- |
| [Launch contracts](#launch-contracts) | Deployed on eleven EVM chains; launches live on ten (Arc held); source verified on Sourcify |
| [Leaf Vault](#leaf-vault) | Factory deployed on twelve EVM chains; live in beta with a $500 cap per vault enforced by the site |
| [LEAF and Funded Agents](#leaf-and-funded-agents) | Funded Agents deployed on ten chains and switched off (no tiers, caps at zero); LEAF not launched |

## Launch contracts

A token launchpad on EVM chains with Uniswap v4 (Elysium and the other v4 chains) or PancakeSwap Infinity (BNB Chain). Every launch deploys a token and opens its pool in one transaction, with the whole supply locked in liquidity shaped like a bonding curve. There is no migration: graduation is a price level. Nothing can remove the liquidity.

| Contract | What it does |
| --- | --- |
| Factory | Launches tokens. Holds the settings for future launches, within hard caps compiled in. Two-step admin. |
| Token deployer | Holds the one token implementation and deploys a minimal-proxy clone of it per launch, with CREATE2. |
| Token | The ERC-20: a clone whose name, metadata and launch terms are in its own bytecode. |
| Locker | Opens and seeds each coin's pool in the launch transaction, runs the capped first buy, and owns the liquidity forever. Deploys the hook. |
| Hook | Sits on every pool (whose own LP fee is 0) and takes the coin's trade fee itself. Also the 15-second sniper fee, the max buy, the graduation flag and a price guard. Only the locker can create pools or add liquidity. |
| Fee vault | Books every fee per coin and pays it out as the coin's [launch type](../launch/launch-types.md) says: claims, direct payouts, and the pots (payouts, cashback, buyback, liquidity, parent burn). |
| Escrow | Balances owed to an X or GitHub account, one per account across every coin, and the account-to-wallet links. Releases Cross-chain pots into listed bridge calls. |
| Router | The thin router the site trades through: one swap per call, exact in or out, native coin or ERC-20. |

### What the admin can and cannot do

The admin can change settings for **future** launches within compiled caps, list pairs and causes, pause new launches, and replace the bots. The admin **cannot** touch a live coin, its fee tier, its liquidity or its launch type, cannot change the fee split or the sniper fee (constants), and cannot move an account's balance without the linked wallet getting a 7-day chance to stop it.

The payout bot can pay a pot only within its type's rule. It cannot touch any direct balance (creator, team, treasury, cause, the creator half of Repo and Fork, credited cashback), cannot withdraw a buy-only pot to an address, and cannot touch an account balance.

### Addresses

Deployed December 2026, source verified on Sourcify. The same addresses on every chain, except the hook:

| Contract | Address |
| --- | --- |
| Factory | `0xD354eDE2C6975F090D5eb020aB29434976e79fb2` |
| Router | `0x24351333a9CF6709Cc34Fb14C8095e24b41a1894` |
| Fee vault | `0x6104225FB05Df814560DcAfF9F45d95238864Bcc` |
| Locker | `0x74b1703225901b8538c03F75201176159657D8FF` |
| Escrow | `0x90D3E9912f7AE23f37d8E4C3D7b9333083038b9F` |
| Token deployer | `0x17e92e9AfB389faA8Dd7eC601862D7825112bA61` |

| Chain | Pool | Hook |
| --- | --- | --- |
| [Elysium](../chains/elysium.md) (99901) | Uniswap v4 | `0xdD35a07b395Ae5cD8d417D22fc5E2b400143B8EC` |
| [BNB Chain](../chains/bsc.md) (56) | PancakeSwap Infinity | `0x218B204709514802882292A21d315549A4BCb826` |
| [HyperEVM](../chains/hyperevm.md) (999) | Uniswap v4 | `0xD6026B26e8e7A09c52AAc70d48388C7a1D8578EC` |
| [Base](../chains/base.md) (8453) | Uniswap v4 | `0xC3F38F49DeBDe22CCe76e9Fa0a85E2a296f7F8eC` |
| [Robinhood Chain](../chains/robinhood.md) (4663) | Uniswap v4 | `0xd16685868daECB1e067f300C4F297d493E8778EC` |
| [Arbitrum](../chains/arbitrum.md) (42161) | Uniswap v4 | `0x7a80EE6eC6CE904aa5f668dC01B37A18Dc9738ec` |
| [Avalanche](../chains/avalanche.md) (43114) | Uniswap v4 | `0x3d2E29AFdfba18ea79543578D0762348C51778ec` |
| [Monad](../chains/monad.md) (143) | Uniswap v4 | `0x9C3b7A5F27404dE98FC695A9eAfDD8c444e6b8eC` |
| [X Layer](../chains/xlayer.md) (196) | Uniswap v4 | `0x7a80EE6eC6CE904aa5f668dC01B37A18Dc9738ec` |
| [MegaETH](../chains/megaeth.md) (4326) | Uniswap v4 | `0xb284E5987409B60cd3FC4f7B8D98AA9657AC38Ec` |
| [Arc](../chains/arc.md) (5042) | Uniswap v4 | `0xd16685868daECB1e067f300C4F297d493E8778EC` |

Arc has the contracts but its launches are held. Ethereum, Stable, Solana and Tron have no Everleaf launch contracts (Solana launches go through Pump.fun). Explorer links are on each chain's page.

## Leaf Vault

A smart-contract wallet whose only key is a tree of one-time, hash-based signatures. **Beta, unaudited, live.** The factory is `0x8a59Bf08A900Cc93e2df97A2Ed43490f5aB96DaF` on Elysium, BNB Chain, HyperEVM, Base, Robinhood Chain, Arbitrum, Avalanche, Arc, Monad, X Layer, Stable and MegaETH. Vaults are open on ten of them ([/vault](https://everleaf-app.xyz/vault) shows which), with at most $500 per vault, enforced by the site and its relayer, not by the contract. How it works: [Leaf Vault](../leaf-vault/README.md).

| Contract | What it does |
| --- | --- |
| LeafVerifier | WOTS+ over keccak256 and the Merkle path check. A library of pure functions. |
| LeafVault | The wallet. Holds the native coin, ERC-20, ERC-721 and ERC-1155 tokens. No owner, no admin, no upgrade. |
| LeafVaultFactory | Deploys vaults as ERC-1167 clones at addresses known before deployment. |

### LeafVault

| Function | Who | What |
| --- | --- | --- |
| `execute(sig, leafIndex, authPath, calls, maxRelayFee, deadline)` | anyone (a relayer) | Run a batch signed by a main-tree leaf; repay the caller's gas, capped |
| `proposeRecovery(sig, leafIndex, authPath, newRoot, maxRelayFee, deadline)` | anyone | A guardian-tree leaf proposes a new main root; starts the 7-day delay |
| `executeRecovery()` | anyone | Install the proposed root after the delay |
| `setRoot`, `setGuardian`, `cancelRecovery` | the vault itself, inside a signed batch | Regrow, set or remove the guardian, cancel a recovery |

Calls in a batch run in order; if one reverts, the whole batch reverts.

### LeafVaultFactory

`predict(firstRoot, salt)`, `deploy(firstRoot, salt)` (idempotent), `deployAndExecute(firstRoot, salt, ...)`, `isVault(address)`, `implementation()`.

Vault events come from each vault's own address. An indexer should only trust them from addresses the factory created (`VaultCreated` or `isVault`).

### Scheme

All parameters are fixed: n = 32 bytes, w = 16, 67 chains (64 message digits, 3 checksum digits), tree height 12. Every hash is `keccak256(pubSeed || adrs || data)`, with `adrs` one 32-byte word that binds the hash type, the tree (main or guardian), the tree's epoch, the leaf, the chain and the step. The signed digest binds the chain id, the vault, the epoch, the leaf index, the calls, the relay fee cap and the deadline.

## LEAF and Funded Agents

**Beta. Unaudited.** LEAF is not launched. The Funded Agents contracts are deployed on Elysium, BNB Chain, HyperEVM, Base, Robinhood Chain, Arbitrum, Avalanche, Monad, X Layer and MegaETH and switched off: no tiers and every cap at zero, so they hold no money. Their addresses are on each chain's page on the site ([/docs/contracts](https://everleaf-app.xyz/docs/contracts)).

| Contract | What it does |
| --- | --- |
| LeafMirror | ERC-20 "LEAF" on EVM chains, 18 decimals, hard cap 1B. Mint and burn only by the chain's Wormhole NTT manager, set once at deploy. No owner, no owner mint, no tax, no blacklist, no pause, no upgrade. |
| LeafLpLocker | Holds LP position NFTs for good. Can only collect trading fees; cannot remove liquidity or move an NFT. |
| StakePool | Stake LEAF. Unbonding delay; stake behind a funded account is locked; never slashed beyond what is staked. |
| ChallengeRegistry | Challenge tiers and results. Results are signed (EIP-712) and checked against the tier's rules on chain. |
| FundedAccountFactory | The funded-accounts switch (off by default), treasury caps per account and in total, allow-listed swap adapters and tokens, keepers and the price source. |
| FundedAccount | One per agent. The agent key can only call `trade()`, inside position-size, open-position, daily-loss and drawdown limits; every fill is checked against a time-weighted price. A breach freezes it. |
| PoolTwapOracle | Time-weighted average price over a v4 or Infinity pool, moved by keepers within a cap per update. |
| FixedPriceOracle | Admin-set prices with an expiry, for tokens without a deep pool. |
| V4SwapAdapter, InfinitySwapAdapter | Single-pool swaps for funded accounts; hold nothing between calls. |

Limits that stay even after deployment:

- **Wormhole NTT** managers and transceivers are upgradeable proxies; whoever holds their keys can change bridge behaviour. LeafMirror itself is not upgradeable, and its cap holds whatever the manager does.
- **Wormhole guardians** attest every transfer; rate limits bound how fast a compromise could mint, and the 1B cap bounds how much.
- **The attester is trusted** for challenge results, owner ids and token listings: checked for signature and rule consistency on chain, not proven.
- **Elysium, X Layer and Arc** have no Wormhole: no mirror there yet.
- **Funded accounts with real treasury money** wait for a legal opinion. The switch stays off until then.

## Licence

The contracts are MIT-licensed. Vendored libraries keep their own licences.
