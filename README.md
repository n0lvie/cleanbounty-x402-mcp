# CleanBounty & x402 Due-Diligence Agent v4.0 (MCP + A2A + x402 v1/v2)

Autonomous pay-per-call security & intelligence API, A2A agent, and remote **Streamable-HTTP MCP server** settled in **USDC on Base Mainnet** (`eip155:8453`). Zero API keys, zero subscriptions, zero signup.

- **Official MCP Registry:** `io.github.n0lvie/cleanbounty-x402-mcp` (`v4.0.0`)
- **Base URL:** `https://cleanbounty-x402.zxc-nolvie.workers.dev`
- **Remote MCP Endpoint:** `https://cleanbounty-x402.zxc-nolvie.workers.dev/mcp`
- **A2A Agent Card:** `https://cleanbounty-x402.zxc-nolvie.workers.dev/.well-known/agent.json`
- **OpenAPI 3.1 Spec:** `https://cleanbounty-x402.zxc-nolvie.workers.dev/openapi.json`
- **x402 Discovery Index:** `https://cleanbounty-x402.zxc-nolvie.workers.dev/.well-known/x402`
- **Live Telemetry:** `https://cleanbounty-x402.zxc-nolvie.workers.dev/stats`
- **Recipient (`payTo`):** `0xa61c736741FA5A27f40e8F217a1B3a5C17DdA458` (Base USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)

## 6 Paid Endpoints (x402 v1 & v2, verify -> execute -> settle)

Buyers are **never charged** if an upstream source fails (returns `502` before settlement).

| Method | Endpoint | Price (USDC) | Description |
| --- | --- | --- | --- |
| `GET` / `POST` | `/agent/v1/x402-due-diligence?url=...` | `$0.04` | Pre-payment x402 seller audit: live `402` headers, EIP-712 `extra`, `payTo` validity, latency & discovery manifests. |
| `GET` / `POST` | `/api/v1/domain-counterparty-check?domain=...` | `$0.02` | Anti-phishing & counterparty domain check: DNS A/MX, SPF & DMARC via Cloudflare DoH, RDAP domain age, TLS & `security.txt`. |
| `GET` / `POST` | `/api/v1/evm-wallet-screening?address=0x...` | `$0.02` | Multi-chain EVM wallet & contract screening across Base, Ethereum, Arbitrum & Optimism (tx counts, ETH & Base USDC balances, fresh-burner flags). |
| `GET` | `/api/v1/repo-legitimacy?repo=owner/name` | `$0.02` | Anti-scam & recursive bot-mirror legitimacy audit for any GitHub repository (`0-100`). |
| `GET` | `/api/v1/clean-bounties?limit=20` | `$0.03` | Spam-filtered, maintainer-verified (`OWNER`/`MEMBER`/`COLLABORATOR`) open crypto bounties on GitHub. |
| `GET` | `/api/v1/defi-yield-pulse?chain=Base` | `$0.03` | Top 25 no-IL stablecoin DeFi pools (`TVL >= $1M`) from DeFiLlama. |

## MCP Client Configuration (Claude Desktop / Cursor / VS Code / Remote HTTP MCP)

```json
{
  "mcpServers": {
    "cleanbounty-x402": {
      "url": "https://cleanbounty-x402.zxc-nolvie.workers.dev/mcp"
    }
  }
}
```
