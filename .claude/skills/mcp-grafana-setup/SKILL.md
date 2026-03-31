---
name: mcp-grafana-setup
description: Expert guide for configuring Grafana MCP server with environment variables and transport modes.
---

## What I do
- Guide Grafana MCP server installation and configuration
- Set up environment variables securely
- Configure transport modes (stdio, SSE, streamable-http)
- Verify connectivity and health

## When to use me
- Setting up Grafana MCP for the first time
- Troubleshooting Grafana MCP connection issues
- Configuring read-only production mode
- Setting up transport modes for different deployment scenarios

## Prerequisites
- Grafana 9.0 or later
- Grafana service account with Editor role
- Network access to your Grafana instance

## Environment Setup

### Required Variables

```bash
export GRAFANA_URL="https://your-instance.grafana.net"
export GRAFANA_SERVICE_ACCOUNT_TOKEN="your-token-here"
```

### Transport Modes

| Transport | Command | Best For |
|-----------|---------|----------|
| stdio | `uvx mcp-grafana -t stdio` | Local AI assistants |
| SSE | `uvx mcp-grafana -t sse` | Docker deployments |
| streamable-http | `uvx mcp-grafana -t streamable-http` | Server-to-server HTTPS |

### Read-Only Mode (Production)

```bash
uvx mcp-grafana -t stdio --disable-write
```

This disables mutations: `update_dashboard`, `create_incident`, `create_annotation`, `patch_dashboard`

## Health Check

For SSE and streamable-http transports:
```bash
curl https://your-grafana.com/api/health
```

For stdio transport, health endpoint is not available.

## Service Account Setup

1. Grafana → Administration → Service Accounts
2. Create new service account
3. Assign Editor role (required for investigation tools)
4. Generate token
5. Use token as `GRAFANA_SERVICE_ACCOUNT_TOKEN`

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Token invalid" | Verify service account has Editor role |
| "Connection refused" | Check GRAFANA_URL is correct |
| "Permission denied" | Ensure IP is allowlisted if applicable |

## Example Usage
```
Configure Grafana MCP server for local development using stdio transport.
```
