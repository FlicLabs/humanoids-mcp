# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in HUMANOIDS.ORG (`https://humanoids.org/api/mcp`) or this repository's plugin/skill manifests, please report it responsibly instead of opening a public issue:

- **Email:** [hello@humanoids.org](mailto:hello@humanoids.org) (subject line: `[SECURITY] humanoids-mcp`)
- **GitHub Security Advisories:** Use the private vulnerability reporting flow in this repository's Security tab (`https://github.com/FlicLabs/humanoids-mcp/security/advisories`).

Please include reproduction steps, affected endpoint or file path, and potential impact. We acknowledge reports within 48 hours and coordinate disclosure once a fix is verified.

## Security Architecture

- **Declarative remote MCP manifests:** This repository publishes declarative manifests (`server.json`, `.mcp.json`, `mcp.json`, plugin manifests, and Markdown Agent Skills) pointing to `https://humanoids.org/api/mcp`.
- **Zero-auth public MCP endpoint:** Read and tool calls on this endpoint do not require an API key or account credentials.

## Privacy and downloads

Keep secrets out of tool inputs. Our MCP handler counts calls by tool, client type and outcome without logging prompts or arguments. When your MCP client sends a Do Not Track or Global Privacy Control signal, we exclude your calls from reports and omit tracking tags from review links.

A secure cookie lets the download page recognize this browser for up to a year. Clearing cookies or closing a private window can remove access. If that happens, contact the merchant on your Stripe receipt. We store hashes of the browser and Stripe checkout session IDs, an order reference, and payment and download status. Stripe handles card details. We verify payment before each download. Refunds and disputes suspend access.
