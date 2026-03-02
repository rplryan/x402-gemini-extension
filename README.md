# x402 Service Discovery — Gemini CLI Extension

> Discover, search, and verify x402-payable APIs for AI agents.

[![x402 Discovery API](https://img.shields.io/badge/x402%20Discovery-251%2B%20services-blue)](https://x402-discovery-api.onrender.com)
[![MCP Server](https://img.shields.io/badge/MCP-Streamable%20HTTP-green)](https://x402-discovery-api.onrender.com/mcp/)
[![Gemini CLI](https://img.shields.io/badge/Gemini%20CLI-Extension-orange)](https://github.com/google-gemini/gemini-cli)

## What is this?

This extension adds **x402 payment awareness** to Gemini CLI. The [x402 protocol](https://github.com/coinbase/x402) enables HTTP-native micropayments — any API can accept per-call payments in USDC without accounts, subscriptions, or API keys.

This extension connects Gemini to the **x402 Service Discovery API**, which:
- Indexes **251+ x402-enabled services** across AI, data, blockchain, and more
- Tracks **uptime and trust scores** for every service
- Issues **EdDSA-signed attestations** (JWTs) as cryptographic trust signals
- Updates automatically every 6 hours

## Installation

```bash
gemini extensions install https://github.com/rplryan/x402-gemini-extension
```

That’s it. No API key required. No OAuth. Free.

## Usage

Once installed, Gemini will automatically use x402 discovery tools when relevant.

### Natural language queries

Just ask Gemini naturally:

```
> Find me x402-enabled APIs for image generation
> Which x402 services have the best uptime this week?
> What AI APIs are available on the x402 payment network?
> Get a trust attestation for https://example.com
> Show me all x402 services under $0.01 per call
> What categories of x402 services exist?
```

### Slash commands

```bash
# Discover services (optionally filter by category)
/discover
/discover AI
/discover blockchain data

# Search by keyword  
/x402-search image generation
/x402-search weather data

# Get trust attestation for a service
/x402-trust https://example.com
```

## Available Tools

| Tool | Description |
|------|-------------|
| `discover_services` | Browse all indexed x402 services, filter and sort |
| `search_services` | Full-text search across service names and descriptions |
| `get_service_details` | Complete info: pricing, uptime, chains, endpoints |
| `list_categories` | All service categories with service counts |
| `get_attestation` | Get a signed EdDSA JWT attestation for a service |
| `verify_attestation` | Verify an existing attestation JWT |

## Example session

```
$ gemini
> I want to add AI image generation to my agent. What x402 APIs are available?

I’ll search the x402 discovery network for image generation services...

🔍 Found 8 x402-enabled image generation services:

| Service          | Price/call | Uptime | Trust Score |
|------------------|-----------|--------|-------------|
| StabilityAI x402 | $0.002    | 99.1%  | 94/100      |
| DALL-E Gateway   | $0.004    | 98.7%  | 91/100      |
| Flux Proxy       | $0.001    | 97.3%  | 88/100      |
...

> Get me a trust attestation for the first one

🔒 Trust Attestation (EdDSA-signed JWT)
Service: StabilityAI x402
Verified: 2026-03-02T10:00Z
Trust Score: 94/100
JWT: eyJhbGciOiJFZERTQS...
```

## How it works

This extension registers a remote [MCP server](https://modelcontextprotocol.io) with Gemini CLI. When you ask about x402 services, Gemini calls the discovery tools over Streamable HTTP — no local processes, no binary dependencies.

**Architecture:**
```
Gemini CLI → MCP (Streamable HTTP) → x402 Discovery API → 251+ indexed services
                                           ↓
                                    EdDSA attestations
                                    Trust scoring
                                    6h auto-refresh
```

## About x402

The [x402 protocol](https://github.com/coinbase/x402) (developed by Coinbase) enables any HTTP API to accept micropayments natively. AI agents can pay for APIs autonomously — no human in the loop for billing.

- 💳 Payment: USDC on Base (and other EVM chains)
- ⚡ Per-call billing: pay only for what you use
- 🔑 No API keys required: payment IS the auth
- 🤖 Agent-native: built for autonomous AI systems

## Links

- 🌐 **Discovery API**: https://x402-discovery-api.onrender.com
- 📚 **API Docs**: https://x402-discovery-api.onrender.com/docs
- 💙 **MCP Server**: https://x402-discovery-api.onrender.com/mcp/
- 🔍 **MCP Registry**: `io.github.rplryan/x402-discovery-mcp`
- 🐝 **Smithery**: https://smithery.ai/server/@rplryan/x402-discovery-mcp
- 🛡️ **Glama**: https://glama.ai/mcp/servers/@rplryan/x402-discovery-mcp

## License

Apache 2.0
