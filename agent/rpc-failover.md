# RPC failover

Leafy reads chains through pools of RPC endpoints, not one node. If a node fails, lags or refuses, the call moves on.

## How a call is routed

- **Your own endpoint first.** If you set your own (or a paid) endpoint for a chain, it is asked first. Its URL can carry an API key, so only its host is ever shown.
- **It steps aside when it struggles**: after a failure or a timeout, when its smoothed answer time goes over about 1.5 seconds, and for one call when it has not answered within about 1.2 seconds. Then the best public endpoint is asked too, and the first good answer wins. The first good answer after the cool-down makes your endpoint first again.
- **Public endpoints in turn.** On a network error, a timeout, HTTP 429 or 5xx, or an answer that means "this node will not do it" (limit exceeded, range too large, method disabled), the call moves to the next endpoint. A failing endpoint is cooled down with backoff.
- **Logs are special.** An endpoint that refuses `eth_getLogs` is not asked for logs again for 10 minutes, and each endpoint is only asked for a block range it has handled.
- **Health is learned from real calls only.** Nothing is probed in the background.
- **Read only.** The read pool's method list has no way to send a transaction.

For Elysium and BNB Chain, the public nodes are asked first and your own address is the last resort. A BNB Chain address that starts with `wss://` replaces the public websocket the feed listens on. Elysium's status check fails if a node answers with another chain id.

## The lists

The public endpoints Leafy ships with were checked live on December 5, 2026. They are published, per chain, in [Public RPC endpoints](../chains/public-rpcs.md).
