# X Layer

> **Launching: live** on the Everleaf contracts. Beta, no outside audit yet.

| | |
| --- | --- |
| Chain id | 196 |
| Gas coin | OKB |
| Explorer | [www.oklink.com/xlayer](https://www.oklink.com/xlayer) |
| Launching | Live, on the Everleaf contracts |
| Leaf Vault | Factory deployed; beta, $500 cap per vault, open chain by chain (see [/vault](https://everleaf-app.xyz/vault)) |

## Trading

X Layer has coin pages and search; there is no trending list or launch feed for it yet. A buy pays with OKB from your wallet on X Layer. Your EVM wallets have the same address here as on every other EVM chain.

## Launching

A coin is made on the Everleaf contracts with one of [sixteen launch types](../launch/launch-types.md), on Uniswap v4. You pay with OKB from your X Layer wallet; one transaction makes the coin and its own pool, with the liquidity locked for good. See [Launching a coin](../launch/README.md).

### Contract addresses

| Contract | Address |
| --- | --- |
| Factory | [`0xD354eDE2C6975F090D5eb020aB29434976e79fb2`](https://www.oklink.com/xlayer/address/0xD354eDE2C6975F090D5eb020aB29434976e79fb2) |
| Router | [`0x24351333a9CF6709Cc34Fb14C8095e24b41a1894`](https://www.oklink.com/xlayer/address/0x24351333a9CF6709Cc34Fb14C8095e24b41a1894) |
| Fee vault | [`0x6104225FB05Df814560DcAfF9F45d95238864Bcc`](https://www.oklink.com/xlayer/address/0x6104225FB05Df814560DcAfF9F45d95238864Bcc) |
| Locker | [`0x74b1703225901b8538c03F75201176159657D8FF`](https://www.oklink.com/xlayer/address/0x74b1703225901b8538c03F75201176159657D8FF) |
| Hook | [`0x7a80EE6eC6CE904aa5f668dC01B37A18Dc9738ec`](https://www.oklink.com/xlayer/address/0x7a80EE6eC6CE904aa5f668dC01B37A18Dc9738ec) |
| Escrow | [`0x90D3E9912f7AE23f37d8E4C3D7b9333083038b9F`](https://www.oklink.com/xlayer/address/0x90D3E9912f7AE23f37d8E4C3D7b9333083038b9F) |
| Token deployer | [`0x17e92e9AfB389faA8Dd7eC601862D7825112bA61`](https://www.oklink.com/xlayer/address/0x17e92e9AfB389faA8Dd7eC601862D7825112bA61) |
| Leaf Vault factory | [`0x8a59Bf08A900Cc93e2df97A2Ed43490f5aB96DaF`](https://www.oklink.com/xlayer/address/0x8a59Bf08A900Cc93e2df97A2Ed43490f5aB96DaF) |

Deployed December 6, 2026, source verified on Sourcify. No outside audit yet. The same addresses are used on every chain except the hook, which is per chain.

## Public RPC endpoints

Free public endpoints, checked on December 5, 2026, fastest first. Public endpoints change, rate-limit and go away without notice; keep a few and fail over between them. See [all chains](public-rpcs.md).

| Endpoint | Notes |
| --- | --- |
| `https://xlayerrpc.okx.com` |  |
| `https://rpc.xlayer.tech` |  |
| `https://xlayer.drpc.org` |  |
| `https://xlayer-mainnet.rpc.sentio.xyz` |  |
