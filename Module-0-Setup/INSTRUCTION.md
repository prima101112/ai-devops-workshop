# Module 0: Environment Setup

## Objectives

- Verify Node.js v18+ is installed
- Confirm access to Atlassian Cloud (Jira, Confluence, Compass)
- Verify Grafana 9.0+ access
- Configure MCP server environment variables
- Test connectivity to MCP endpoints

---

## Prerequisites Checklist

### System Requirements

```bash
# Check Node.js version (must be v18+)
node --version

# Expected output: v18.x.x, v20.x.x, or higher
```

### Atlassian Cloud Access

1. Navigate to your Atlassian Cloud site (e.g., `https://your-org.atlassian.net`)
2. Verify you can log in to:
   - **Jira**: https://your-org.atlassian.net/jira
   - **Confluence**: https://your-org.atlassian.net/confluence
   - **Compass**: https://your-org.atlassian.net/compass

### Grafana Access

1. Navigate to your Grafana instance
2. Verify you can access dashboards
3. Check Grafana version (must be 9.0+):
   - Click the gear icon → Help → About
   - Or check `/api/health` endpoint

---

## MCP Server Configuration

### Environment Variables

Create a `.env` file for MCP credentials:

```bash
# Grafana Configuration
export GRAFANA_URL="https://your-instance.grafana.net"
export GRAFANA_SERVICE_ACCOUNT_TOKEN="your-token-here"

# Atlassian Rovo Configuration
# Uses OAuth 2.1 - site admin must complete initial 3LO consent flow
export ATLASSIAN_CLIENT_ID="your-client-id"
export ATLASSIAN_CLIENT_SECRET="your-client-secret"
```

### Transport Modes

| Transport | Flag | Best For |
|-----------|------|----------|
| `stdio` | `-t stdio` | Local AI assistants (default) |
| `sse` | `-t sse` | Docker/containerized agents |
| `streamable-http` | `-t streamable-http` | Server-to-server HTTPS |

### Launching MCP Servers

#### Grafana MCP Server

```bash
# Using uvx (recommended)
uvx mcp-grafana -t stdio

# With explicit environment variables
GRAFANA_URL="https://your-instance.grafana.net" \
GRAFANA_SERVICE_ACCOUNT_TOKEN="your-token" \
uvx mcp-grafana -t stdio
```

#### Atlassian Rovo MCP Server

```bash
# Standard launch
uvx mcp-atlassian-rovo -t stdio

# For SSE transport (Docker)
uvx mcp-atlassian-rovo -t sse
```

---

## Verification Steps

### 1. Verify Node.js

```bash
node --version
# Must be v18 or later
```

### 2. Test Grafana Connection

```bash
# Health check (if using SSE/streamable-http)
curl https://your-grafana.com/api/health

# Expected response includes "commit" and "version"
```

### 3. Test Atlassian Connection

Visit: https://mcp.atlassian.com/v1/mcp

### 4. Verify MCP Servers

```bash
# List running MCP servers (depends on your AI assistant)
# In GitHub Copilot, use: /mcp list
```

---

## Common Setup Failures

### "Your site admin must authorize this app"

**Cause**: OAuth consent not completed  
**Solution**: A Jira/Confluence admin must log in and approve the OAuth flow

### IP Allowlist Rejections

**Cause**: Corporate VPN blocking Atlassian MCP domains  
**Solution**: Ensure your IP is added to the Atlassian Cloud allowlist

### Grafana Token Error

**Cause**: Service account lacks required role  
**Solution**: Assign Editor role to the service account in Grafana

---

## Next Steps

Once environment is verified, proceed to [Module 1: Mastering Agent Skills](../Module-1-Agent-Skills/INSTRUCTION.md)

---

## Reference

- [Grafana MCP Server](https://grafana.com/docs/grafana-cloud/machine-learning/)
- [Atlassian Rovo MCP](https://developer.atlassian.com)
- Node.js download: https://nodejs.org/
