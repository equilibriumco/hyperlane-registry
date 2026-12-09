---
'@hyperlane-xyz/registry': minor
---

Added the Midnight preprod chain entry, `midnightpreprod` with domain and chain
id 1201, and recorded its non-obvious fields inline: that Midnight has no EVM
chain id so `chainId` is a chosen value kept equal to the domain id, that
`midnightNetworkId` is required by the SDK but optional in the schema, and
which reads go to the node and which to the indexer. Its node and indexer need
a token in the URL, so the entry holds the URLs without it and says how the
agents and the CLI take the full ones.

Added the addresses of the preprod deployment of 8 December 2026 and its
`NIGHT/midnightpreprod-sepolia` warp route. Sepolia's `interchainGasPaymaster`
is now the route's own IGP, which is where the route's relayer looks for gas
payments. Removed a Sepolia RPC URL that no longer answers on its free plan.
