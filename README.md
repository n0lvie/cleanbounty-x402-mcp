# CleanBounty & x402 Due-Diligence Agent (MCP + A2A + x402 v1/v2)

Autonomous pay-per-call intelligence API, A2A agent, and remote **Streamable-HTTP MCP server** settled in **USDC on Base Mainnet** (`eip155:8453`). Zero API keys, zero subscriptions, zero signup.

- **Base URL:** `https://cleanbounty-x402.zxc-nolvie.workers.dev`
- **Remote MCP Endpoint:** `https://cleanbounty-x402.zxc-nolvie.workers.dev/mcp`
- **A2A Agent Card:** `https://cleanbounty-x402.zxc-nolvie.workers.dev/.well-known/agent.json`
- **OpenAPI 3.1 Spec:** `https://cleanbounty-x402.zxc-nolvie.workers.dev/openapi.json`
- **x402 Discovery Index:** `https://cleanbounty-x402.zxc-nolvie.workers.dev/.well-known/x402`
- **LLM Guide:** `https://cleanbounty-x402.zxc-nolvie.workers.dev/llms.txt`
- **Recipient (`payTo`):** `0xa61c736741FA5A27f40e8F217a1B3a5C17DdA458` (Base USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)

## Paid Endpoints (x402 v1 & v2, verify -> execute -> settle)

Buyers are **never charged** if an upstream source fails (the worker returns `502` before settlement).

| Method | Endpoint | Price (USDC) | Description |
| --- | --- | --- | --- |
| `GET` | `/api/v1/clean-bounties` | `$0.03` | Spam-filtered, maintainer-verified (`OWNER`/`MEMBER`/`COLLABORATOR`) open crypto bounties on GitHub. |
| `GET` | `/api/v1/repo-legitimacy?repo=owner/name` | `$0.02` | Anti-scam & recursive bot-mirror legitimacy audit for any GitHub repo (score `0-100`, stars, commits, flags). |
| `GET` | `/api/v1/defi-yield-pulse?chain=Base` | `$0.03` | Top 25 no-IL stablecoin DeFi pools (`TVL >= $1M`) from DeFiLlama. |
| `GET` / `POST` | `/agent/v1/x402-due-diligence?url=...` | `$0.04` | Pre-payment x402 seller audit: probes live HTTP `402` headers, EIP-712 `extra`, `payTo` validity, latency, and discovery manifests. |

## Quick Test (`HTTP 402` Challenge)

```bash
curl -i https://cleanbounty-x402.zxc-nolvie.workers.dev/agent/v1/x402-due-diligence?url=https://payapi.market
```

Returns `HTTP 402 Payment Required` with both x402 v1 JSON body (`accepts[]`) / `X-PAYMENT-REQUIRED` and x402 v2 base64-encoded `PAYMENT-REQUIRED` header (`eip155:8453`). Retry with `PAYMENT-SIGNATURE` (v2) or `X-PAYMENT` (v1) to receive the JSON report plus settlement receipt.

## MCP Client Configuration

```json
{
  "mcpServers": {
    "cleanbounty-x402": {
      "url": "https://cleanbounty-x402.zxc-nolvie.workers.dev/mcp"
    }
  }
}
```

### Exposed MCP Tools
1. `get_service_quote` — Free pricing, schema, and payment instructions for all 4 paid routes.
2. `audit_x402_endpoint` — Pre-payment audit of any x402 seller URL (`$0.04` Base USDC; free basic reachability preview when unpaid).
3. `check_github_repo_legitimacy` — GitHub repository anti-scam score (`$0.02` Base USDC).
4. `get_defi_stablecoin_yields` — Live no-IL stablecoin yields from DeFiLlama (`$0.03` Base USDC; free count teaser when unpaid).
