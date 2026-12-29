# CoinEtnet Remote MCP Server

Zero-key Streamable HTTP MCP server providing real-time crypto derivatives, FX, stablecoin peg, and security intelligence from [CoinEtnet](https://coinetnet.lushha21.workers.dev/).

## Endpoint
- **Streamable HTTP URL**: `https://coinetnet.lushha21.workers.dev/mcp`
- **Authentication**: None required (zero API keys)
- **Server Card**: `https://coinetnet.lushha21.workers.dev/.well-known/mcp/server-card.json`
- **Agent Skill**: `https://coinetnet.lushha21.workers.dev/SKILL.md`

## Quick Config (Claude Desktop / Cursor / Windsurf)
```json
{
  "mcpServers": {
    "coinetnet": {
      "url": "https://coinetnet.lushha21.workers.dev/mcp"
    }
  }
}
```

## 5 Live Zero-Key Tools
1. `coinetnet_funding_extremes` — Live cross-sectional Hyperliquid 233-market funding regime & crowded long/short extremes.
2. `coinetnet_arbitrage_scanner` — Top delta-neutral perpetual funding carry candidates with daily $10k yield estimates.
3. `coinetnet_fx_convert` — Live crypto-to-local-fiat conversion across 8 cryptos & 13 regional currencies (BRL, MXN, ARS, COP, CLP, PEN, TWD, HKD, SGD, MYR, PHP, CAD, AUD).
4. `coinetnet_stablecoin_pegs` — Real-time USDT/USDC/DAI/USDe peg deviation (bps) + multi-chain EVM gas & BTC sat/vB.
5. `coinetnet_defi_hacks` — Latest DeFiLlama security exploits & bilingual crypto wire headlines.

## License
MIT
