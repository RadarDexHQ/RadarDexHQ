# Radar

Radar ([radarscreener.xyz](https://radarscreener.xyz)) is a multi-chain DEX screener covering 62 chains, with on-chain launch forensics, deployer and funding-source tracing, and same-ticker resolution. The same analysis is exposed to AI agents through a free, read-only MCP server and an x402 pay-per-scan endpoint.

## Components

| Component | Mechanics |
| --- | --- |
| 62-chain screener | Pairs, price, liquidity, market cap and volume across 62 chain ids, from Solana and the major EVM networks to TON, Sui, Tron, XRPL and others. |
| Launch Forensics | Reads the mint's earliest transactions oldest-first (about the first 200). A sniper is a non-deployer wallet whose first buy lands within 4 slots (about 1.6 s) of the launch slot. Same-slot clusters flag 2 or more distinct non-deployer buyers in the launch slot, or 3 or more in any slot within the first 20. Bundle wallets are the union of those clusters and early buyers linked by a shared non-exchange funder or funded directly by the deployer. Solana. |
| Deployer & Funding Forensics | Resolves the deployer wallet, enumerates its other launches and classifies how they ended (alive at $30K+ market cap, collapsed under $10K, graduated off the bonding curve), and traces the deployer's first funding back 1 to 2 hops to an exchange, a fresh wallet or another launcher. Solana and EVM chains. |
| Same-Ticker & OG Check | Collects every token Radar finds under one ticker across all chains. The earliest one that still trades is marked OG. Creation time is the first pool, or the mint time where reported. |
| MCP server | Streamable HTTP transport, JSON-RPC 2.0, stateless, no authentication. Four read-only tools. 40 tool calls per minute per IP. |
| x402 endpoint | `GET /api/x402/scan` answers HTTP 402 with payment requirements: `exact` scheme, 5,000 base units of USDC on Solana ($0.005). A paid call returns the scan together with deployer forensics. |

## MCP

```text
Endpoint:   https://radarscreener.xyz/api/mcp
Discovery:  https://radarscreener.xyz/.well-known/mcp.json
Transport:  Streamable HTTP (POST JSON-RPC 2.0)
Tools:      scan_token, deployer_forensics, check_same_ticker, get_feed
```

Client configuration, tool schemas and `curl` examples: [radar-mcp](https://github.com/RadarDexHQ/radar-mcp). Reference: [radarscreener.xyz/agents](https://radarscreener.xyz/agents).

## Links

- Website: [radarscreener.xyz](https://radarscreener.xyz)
- AI agents & API: [radarscreener.xyz/agents](https://radarscreener.xyz/agents)
- X: [@RadarDexHQ](https://x.com/RadarDexHQ)
- Telegram: [t.me/Radardexhq](https://t.me/Radardexhq)

## Security notice

**Radar has no token, no contract address, and no on-site trading.** Any token presented as Radar is not official.

Checks that cannot be read are reported as unknown rather than estimated. Results are informational and can miss risks. Not financial advice.
