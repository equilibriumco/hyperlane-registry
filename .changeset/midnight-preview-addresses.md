---
'@hyperlane-xyz/registry': minor
---

Added the addresses of the Midnight preview deployment of 1 December 2026 and
its `NIGHT/midnightpreview-sepolia` warp route. Sepolia's
`interchainGasPaymaster` is now the route's own IGP, which is where the
route's relayer looks for gas payments. Removed a Sepolia RPC URL that no
longer answers on its free plan.
