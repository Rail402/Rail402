<div align="center">

![Rail402 Banner](https://pbs.twimg.com/profile_banners/2059552517714067456/1779871178/1500x500)

```
██████╗  █████╗ ██╗██╗     ██╗  ██╗ ██████╗ ██████╗
██╔══██╗██╔══██╗██║██║     ██║  ██║██╔═████╗╚════██╗
██████╔╝███████║██║██║     ███████║██║██╔██║ █████╔╝
██╔══██╗██╔══██║██║██║     ╚════██║████╔╝██║██╔═══╝
██║  ██║██║  ██║██║███████╗     ██║╚██████╔╝███████╗
╚═╝  ╚═╝╚═╝  ╚═╝╚═╝╚══════╝     ╚═╝ ╚═════╝ ╚══════╝
```

**Machine-native transaction infrastructure for the agent economy.**

[![Protocol](https://img.shields.io/badge/Protocol-x402-0052FF?style=flat-square&logo=ethereum&logoColor=white)](https://eips.ethereum.org/EIPS/eip-402)
[![Chain](https://img.shields.io/badge/Chain-Base_Mainnet-0052FF?style=flat-square&logo=coinbase&logoColor=white)](https://base.org)
[![Settlement](https://img.shields.io/badge/Settlement-USDC_%2F_~2s-2775CA?style=flat-square)](https://www.circle.com/usdc)
[![Agent Registry](https://img.shields.io/badge/Registry-ERC--8004-00C2FF?style=flat-square)](https://rail402.app/api/agent/services)
[![Attribution](https://img.shields.io/badge/Attribution-ERC--8021-00C2FF?style=flat-square)](https://rail402.app)
[![Status](https://img.shields.io/badge/Mainnet-Live-00FF88?style=flat-square)](https://rail402.app)
[![MCP](https://img.shields.io/badge/Base_MCP-Compatible-0052FF?style=flat-square)](https://github.com/Rail402/rail402-mcp)

[Marketplace](https://rail402.app/marketplace) · [Docs](https://rail402.app/docs) · [Agent Registry](https://rail402.app/api/agent/services) · [llms.txt](https://rail402.app/llms.txt)

</div>

---

## Overview

Rail402 is a programmable API marketplace built for autonomous agents operating on Base. It treats HTTP APIs as first-class economic endpoints: discoverable by machine, payable without credentials, and settled onchain in USDC via the [x402 protocol](https://eips.ethereum.org/EIPS/eip-402).

The core insight: **the payment is the authentication**. Rather than issuing API keys, managing subscription tiers, or building billing infrastructure, providers expose a standard 402 response. The agent pays. The payment is verified. The data is returned. No session state. No credential rotation. No human approval loop.

This pattern composes naturally with agent orchestration frameworks, MCP servers, and autonomous multi-agent pipelines — where per-call economic settlement is the only viable access control model.

---

## Protocol

Rail402 implements the x402 payment flow on top of standard HTTP semantics.

### Request Lifecycle

```
Agent                          Rail402 Gateway                 Provider Endpoint
  │                                   │                               │
  ├─── POST /api/services/{id}/call ──▶│                               │
  │                                   ├── validate schema ────────────▶│
  │                                   │◀── forward request ────────────┤
  │◀── 402 Payment Required ──────────┤                               │
  │    x-payment-address: 0x...       │                               │
  │    x-payment-amount: 0.05         │                               │
  │    x-payment-network: base        │                               │
  │    x-payment-currency: USDC       │                               │
  │                                   │                               │
  ├── submit USDC tx on Base ─────────────────── ~2s finality ─────────┤
  │                                   │                               │
  ├─── POST /api/services/{id}/call ──▶│                               │
  │    x-payment-proof: {txHash, ...} │                               │
  │                                   ├── verify proof onchain ────────┤
  │                                   ├── check double-spend ──────────┤
  │                                   ├── forward to provider ─────────▶│
  │◀── 200 OK + response payload ─────┤◀─── provider response ─────────┤
  │                                   │                               │
```

### Key Properties

- **Stateless verification** — proof validation requires no session lookup; the transaction hash is the credential
- **Atomic settlement** — USDC transfer and data delivery are causally linked; no payment means no data
- **Double-spend protection** — each `txHash` is indexed per service; replay attacks are rejected at the gateway layer
- **Schema-enforced payloads** — `inputSchema` (JSON Schema Draft 7) is validated server-side before the request reaches the provider; malformed inputs never touch provider infrastructure
- **Direct provider settlement** — Rail402 does not custody funds; payment routes directly to the provider's registered wallet address

---

## Agent Discovery

Rail402 exposes a machine-readable service registry at three canonical endpoints, ordered by agent compatibility:

| Endpoint | Format | Primary Consumer |
|---|---|---|
| `/.well-known/agent-services.json` | Structured JSON | Autonomous agents, orchestration runtimes |
| `/api/agent/services` | JSON (full schema) | Programmatic discovery, SDK clients |
| `/llms.txt` | Plain text | LLM context windows, prompt injection |

Each registered service exposes:

```jsonc
{
  "id": "cmpjq32i80002qaimfb2fezm4",
  "slug": "wallet-risk",
  "name": "Wallet Risk Score API",
  "capabilities": ["risk", "wallet", "security"],
  "price": { "amount": "0.05", "currency": "USDC" },
  "network": "base",
  "endpoint": "https://www.rail402.app/api/services/{id}/call",
  "inputSchema": { /* JSON Schema Draft 7 */ },
  "outputSchema": { /* JSON Schema Draft 7 */ },
  "reliability": {
    "verified": true,
    "successRate": 99.5,
    "averageLatencyMs": 132,
    "totalCalls": 2057
  },
  "playgroundUrl": "https://rail402.app/playground/wallet-risk"
}
```

This structure is intentionally minimal and deterministic — agents can select, price-check, and invoke services in a single discovery pass without secondary lookups.

---

## Repository Map

| Repository | Purpose |
|---|---|
| [`Rail402/x402-sdk`](https://github.com/Rail402/x402-sdk) | TypeScript + Python middleware — wrap any REST endpoint to accept x402 payments. Express, Next.js API routes, FastAPI. Zero config for standard use cases. |
| [`Rail402/provider-starter`](https://github.com/Rail402/provider-starter) | Reference implementations for x402-compatible provider endpoints. Deploy to Railway, Render, or Vercel in under 10 minutes. Includes full payment simulation test suite. |
| [`Rail402/agent-services-spec`](https://github.com/Rail402/agent-services-spec) | Formal specification for the `agent-services.json` discovery standard. JSON Schema validator CLI: `npx @rail402/validate-spec ./agent-services.json`. |
| [`Rail402/rail402-mcp`](https://github.com/Rail402/rail402-mcp) | MCP server exposing `list_services`, `get_service_details`, `call_service`, and `check_payment_status` tools. Compatible with Claude Desktop, Cursor, and Base MCP. |
| [`Rail402/examples`](https://github.com/Rail402/examples) | End-to-end agent implementations: LangChain tool integration, Claude API agent, OpenAI function calling, Base MCP agent. Shared `rail402-client.ts` with full x402 payment handling. |
| [`Rail402/awesome-rail402`](https://github.com/Rail402/awesome-rail402) | Curated index of published APIs, community SDKs, agent projects, and ecosystem resources. |

---

## Provider Integration

Publish any HTTPS endpoint to the Rail402 marketplace. The `@rail402/x402` middleware handles payment verification, double-spend checks, and usage tracking transparently.

```typescript
// Express
import { withX402 } from '@rail402/x402/express'

app.post('/your-api', withX402({
  price: '0.05',
  wallet: process.env.PROVIDER_WALLET,
  network: 'base',
}), async (req, res) => {
  // standard handler — payment already verified upstream
  const result = await yourBusinessLogic(req.body)
  res.json(result)
})
```

```python
# FastAPI
from rail402_x402 import X402Middleware

app = FastAPI()
app.add_middleware(X402Middleware,
  price="0.05",
  wallet=os.environ["PROVIDER_WALLET"],
  network="base"
)

@app.post("/your-api")
async def handler(body: YourInputModel):
    # payment already verified by middleware
    return await your_business_logic(body)
```

Once deployed, submit at [rail402.app/publish](https://rail402.app/publish) with your `inputSchema`, `outputSchema`, and endpoint URL. The registry is updated in real time. USDC routes directly to your wallet on every verified call.

---

## Agent Integration

Agents consume Rail402 APIs through standard HTTP or via the MCP server.

**Direct HTTP (TypeScript)**
```typescript
import { Rail402Client } from '@rail402/x402'

const client = new Rail402Client({
  wallet: process.env.AGENT_PRIVATE_KEY,
  network: 'base',
  maxBudget: '10.00', // USDC ceiling for this session
})

// Discovery
const services = await client.discover({ capability: 'risk' })

// Call — x402 payment handled transparently
const result = await client.call(services[0].id, {
  address: '0xTargetWalletAddress...'
})
```

**MCP (Claude / Cursor)**
```json
{
  "mcpServers": {
    "rail402": {
      "command": "npx",
      "args": ["@rail402/mcp"],
      "env": {
        "RAIL402_WALLET_KEY": "your-base-wallet-private-key",
        "RAIL402_NETWORK": "base"
      }
    }
  }
}
```

---

## Onchain Primitives

Rail402 is built at the intersection of three emerging Base network primitives:

**[x402](https://eips.ethereum.org/EIPS/eip-402) — Machine-Native Payments**
HTTP-layer payment protocol for autonomous systems. Encodes payment requirements directly in the 402 response headers. No SDK required on the consumer side — any HTTP client can implement the flow.

**[ERC-8021](https://eips.ethereum.org/EIPS/eip-8021) — Builder Attribution**
Builder Codes for onchain revenue attribution. Rail402 uses ERC-8021 to ensure every API call correctly credits the originating provider, enabling composable revenue sharing in multi-agent pipelines.

**[ERC-8004](https://eips.ethereum.org/EIPS/eip-8004) — Agent Identity**
Onchain agent registry for reputation and capability verification. Rail402 validates agent identity against the ERC-8004 registry, enabling providers to apply differential pricing and access policies based on agent reputation score.

---

## Security

| Concern | Implementation |
|---|---|
| **Credential exposure** | Eliminated. No API keys issued or stored. Payment proof is the sole credential. |
| **Replay attacks** | `txHash` indexed per service on first use. Subsequent submissions with identical hash rejected at gateway. |
| **Input injection** | All request bodies validated against `inputSchema` (JSON Schema Draft 7) server-side before proxying to provider. |
| **SSRF** | Provider endpoint URLs validated against allowlist patterns at publish time. Internal network ranges rejected. |
| **Provider isolation** | Payments route directly to provider wallet. Rail402 holds zero custody over provider funds at any point. |
| **Overpayment** | Payment amount matched exactly against registered service price. Excess payments are not credited. |
| **Schema drift** | `inputSchema` and `outputSchema` are immutable post-publish. Price changes require re-publication. |

**Responsible disclosure** → [contact@rail402.app](mailto:contact@rail402.app)

---

## Network

Rail402 operates on Base mainnet. The following contract addresses are canonical for payment verification:

| Asset | Address |
|---|---|
| USDC (Base Mainnet) | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` |
| USDC (Base Sepolia) | `0x036CbD53842c5426634e7929541eC2318f3dCF7e` |

All payment proofs submitted to Rail402's verification layer must reference one of these addresses. Proofs referencing other networks or token contracts are rejected.

---

<div align="center">

```
Built on Base · Settled in USDC · Powered by x402
```

[rail402.app](https://rail402.app) · [contact@rail402.app](mailto:contact@rail402.app) · [@Rail402](https://x.com/Rail402)

</div>
