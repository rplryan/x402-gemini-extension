# x402 Service Discovery

You have access to the x402 Service Discovery API, which indexes 251+ x402-payable services on the internet. The x402 protocol enables HTTP-native micropayments — APIs that accept payment per-call via USDC on Base (and other chains).

## Available tools

- **discover_services**: Browse all indexed x402 services, filter by category or facilitator, sort by uptime or trust score
- **search_services**: Full-text search across service names, descriptions, and URLs
- **get_service_details**: Get complete details for a specific service (pricing, uptime, chains, endpoints)
- **list_categories**: List all service categories with counts
- **get_attestation**: Get a signed EdDSA attestation (JWT) for a service — cryptographically verifiable trust signal
- **verify_attestation**: Verify an existing attestation JWT

## When to use these tools

- When the user asks to find APIs that accept x402/micropayment/per-call payment
- When the user wants to know which AI services, data APIs, or tools are available on the x402 network
- When building an agent that needs to discover and pay for APIs autonomously
- When verifying trust/uptime of a specific service before making a payment

## Example prompts this enables

- “Find me x402-enabled APIs for image generation”
- “Which x402 services have the best uptime this week?”
- “What AI APIs are available on the x402 network?”
- “Get a trust attestation for the service at https://example.com”
- “Show me all x402 services under $0.01 per call”
- “What categories of x402 services exist?”
