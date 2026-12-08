---
'@hyperlane-xyz/registry': minor
---

Added the Midnight preprod chain entry, `midnightpreprod` with domain and chain
id 1201. Its node and indexer are Blockfrost's, which need a project token in
the URL, so the entry holds the URLs without it and says how the agents and the
CLI take the full ones.
