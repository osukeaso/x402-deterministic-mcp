# x402 Deterministic MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-osukeaso-x402-deterministic-mcp-d570e0f1/badge.svg)](https://www.tensorblock.co/mcp/servers/github-osukeaso-x402-deterministic-mcp-d570e0f1)

Stateless **x402 v2** (Base Mainnet USDC, `eip155:8453`) MCP server and HTTP API providing deterministic geometry, exact optimization, and visible-text / FSM verification with SHA-256 Merkle audit receipts.

- **Service root:** https://x402-arbitrage-node.x402-arbitrage-node.workers.dev/
- **MCP endpoint (Streamable HTTP):** `https://x402-arbitrage-node.x402-arbitrage-node.workers.dev/mcp`
- **OpenAPI 3.1 (x402scan):** https://x402-arbitrage-node.x402-arbitrage-node.workers.dev/openapi.json
- **Discovery manifests:** https://x402-arbitrage-node.x402-arbitrage-node.workers.dev/.well-known/x402 and https://x402-arbitrage-node.x402-arbitrage-node.workers.dev/.well-known/x402.json
- **Agent index:** https://x402-arbitrage-node.x402-arbitrage-node.workers.dev/llms.txt

## Tools & pricing (Base Mainnet USDC)

| HTTP POST | MCP Tool | Price | Purpose |
| --- | --- | ---: | --- |
| `/v1/quarantine-geometry` | `quarantine_geometry` | `$0.005` | Filter invisible/occluded text (CIEDE2000 / CIE76) and verify tool sequences against an FSM policy |
| `/v1/exact-solve` | `exact_solve` | `$0.020` | Exact BigInt rational LP (two-phase simplex + duality/Farkas certificate) and weighted MaxSAT |
| `/v1/geometry-nest-repair` | `geometry_nest_repair` | `$0.050` | 2D non-convex polygon nesting (NFP) and triangle mesh welding / orientation / hole repair |

## Quick probe (unpaid HTTP 402 quote)

```bash
curl -sS -X POST https://x402-arbitrage-node.x402-arbitrage-node.workers.dev/v1/exact-solve \
  -H "content-type: application/json" \
  -d '{"lp":{"A":[[2,1],[1,2],[-1,0]],"b":[4,4,-1],"c":[1,1]}}'
```

Unpaid calls return `HTTP 402 Payment Required` with the x402 v2 challenge in both JSON body and `PAYMENT-REQUIRED` header. Resubmit with a signed v2 payload in `PAYMENT-SIGNATURE` (or `params._meta["x402/payment"]` on `/mcp`).

## Related offline tools

- [KerfNest Local](https://kerfnest-local.pages.dev/) — offline DXF/SVG repair, nesting, G02/G03 arc recovery
- [FramePulse 8K](https://framepulse-8k.pages.dev/) — passive mouse polling, Allan deviation, USB xHCI check
- [MorphForge](https://github.com/osukeaso/morph-forge) — direct 3D outfit fitting with 24-pose validation
- [QuotientGate](https://github.com/osukeaso/quotient-gate) — static dominator guard checks & Paige-Tarjan quotients
