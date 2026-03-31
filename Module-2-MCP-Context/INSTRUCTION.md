# Module 2: Connecting Infrastructure Context with MCP

## Objectives

- Configure Grafana MCP server for observability data 🔍
- Configure Atlassian Rovo MCP for Jira, Confluence, and Compass 🎫
- Learn efficient data retrieval patterns 📊
- Implement the Observation-to-Ticket workflow 🔄

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     Your AI Assistant                             │
│                  (GitHub Copilot Agent)                          │
└─────────────────────────────────────────────────────────────────┘
                                 │
                     ┌───────────┴───────────┐
                     │                       │
               ┌─────▼─────┐           ┌──────▼──────┐
               │  Grafana  │           │   Atlassian  │
               │    MCP    │           │  Rovo  MCP   │
               └─────┬─────┘           └──────┬──────┘
                     │                        │
        ┌────────────┼────────────┐           │
        │            │            │           │
    Metrics      Logs         Dashboards   Jira/Confluence
    (Prometheus) (Loki)       (Grafana)     Compass
```

---

## 🔌 MCP Configuration (opencode.jsonc)

Here's the exact configuration you need for your `opencode.jsonc`:

### Grafana MCP Configuration

```jsonc
{
  "mcp": {
    "grafana": {
      "type": "local",
      "command": ["uvx", "mcp-grafana"],
      "enabled": true,
      "environment": {
        "GRAFANA_URL": "https://grafana.mekari.io",           // Your Grafana instance URL
        "GRAFANA_SERVICE_ACCOUNT_TOKEN": "glsa_xxxxxxx"       // Service account token
      }
    }
  }
}
```

**Or via shell (for testing):**
```bash
export GRAFANA_URL="https://your-instance.grafana.net"
export GRAFANA_SERVICE_ACCOUNT_TOKEN="glsa_xxxxxxx"
uvx mcp-grafana -t stdio
```

### Atlassian Rovo MCP Configuration

```jsonc
{
  "mcp": {
    "atlassian-rovo": {
      "type": "local",
      "command": ["npx", "-y", "mcp-remote", "https://mcp.atlassian.com/v1/mcp"],
      "enabled": true
    }
  }
}
```

**Key Points:**
- Uses **OAuth 2.1** authentication (handled by the MCP client)
- Endpoint: `https://mcp.atlassian.com/v1/mcp` ✅
- **DEPRECATED:** `/v1/sse` (will stop working June 30, 2026) ❌

---

## Grafana MCP Server

### Prerequisites

1. **Grafana version 9.0+** required
2. **Service Account** with appropriate permissions
3. **Service Account Token** (NOT API keys - they're deprecated)

### Creating a Service Account Token

1. Go to your Grafana → **Administration** → **Service Accounts**
2. Click **"Add service account"**
3. Fill in name (e.g., `mcp-server`) and role (**Editor** for full access)
4. Click **"Add service account token"**
5. Copy the token (you won't see it again!)

### Transport Modes

| Transport | Flag | Best For | Command |
|-----------|------|----------|---------|
| **stdio** | `-t stdio` | Local AI assistants (GitHub Copilot) | `uvx mcp-grafana -t stdio` |
| **SSE** | `-t sse` | Docker/containerized | `uvx mcp-grafana -t sse` |
| **streamable-http** | `-t streamable-http` | Server-to-server HTTPS | `uvx mcp-grafana -t streamable-http` |

### Key Grafana MCP Tools

| Tool | Purpose | Efficiency Tip |
|------|---------|---------------|
| `query_loki_logs` | Execute LogQL queries | Set `limit` appropriately |
| `query_prometheus` | Execute PromQL queries | Use range queries for trends |
| `list_datasources` | Discover available sources | Cache results |
| `get_dashboard_summary` | Overview without full JSON | **Use this first!** |
| `get_dashboard_panel_queries` | Get specific panel data | Best for targeted analysis |
| `patch_dashboard` | Targeted modifications | Preferred over full updates |
| `find_error_pattern_logs` | Sift error clustering | Requires **Editor role** |

### ⚡ Efficiency Best Practices

**STOP fetching full dashboards** - they'll crash your AI context window:

```bash
# ❌ Bad - full dashboard JSON (thousands of tokens!)
get_dashboard_by_uid(uid="abc123")

# ✅ Good - summary first
get_dashboard_summary(uid="abc123")

# ✅ Best - specific panel queries only
get_dashboard_panel_queries(uid="abc123", panelId=5)
```

---

## Atlassian Rovo MCP Server

### Endpoint Information

| Item | Value |
|------|-------|
| **Recommended Endpoint** | `https://mcp.atlassian.com/v1/mcp` |
| **Deprecated** | `/v1/sse` (use `/v1/mcp` instead) |
| **Auth Method** | OAuth 2.1 |

### Initial Setup

1. **First-time:** Site admin must complete the 3LO OAuth consent flow
2. API tokens available as fallback (if enabled by org admin)
3. Compass integration for microservice management

### Key Atlassian Rovo MCP Tools

| Tool | Purpose |
|------|---------|
| `searchJiraIssuesUsingJql` | Search Jira with JQL |
| `getJiraIssue` | Get issue details |
| `createJiraIssue` | Create new issues |
| `transitionJiraIssue` | Change issue status |
| `addCommentToJiraIssue` | Add comments to issues |
| `getConfluencePage` | Fetch Confluence pages |
| `searchConfluenceUsingCql` | Search Confluence |
| `createIssueLink` | Link related issues |
| `getIssueLinkTypes` | Query dependency relationships |

---

## 🔄 Observation-to-Ticket Workflow

This is the core workflow pattern for AI-driven incident response:

```
┌─────────────────────────────────────────────────────────────────┐
│ Step 1: DETECT 🕵️                                               │
│ Grafana MCP detects error patterns in Loki logs                 │
│ Tool: find_error_pattern_logs                                   │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 2: ANALYZE 🧠                                              │
│ Agent Skill formats diagnostic summary                           │
│ Tool: log-diagnostic skill                                       │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 3: CREATE 🎫                                               │
│ Rovo MCP creates Jira issue with:                                │
│ - Log snippet as description                                     │
│ - Links to Compass component                                     │
│ - Links to Confluence runbook                                    │
│ Tools: createJiraIssue, createIssueLink                         │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 4: NOTIFY 📢                                               │
│ Update incident timeline                                         │
│ Tools: addCommentToJiraIssue, grafana_add_activity_to_incident │
└─────────────────────────────────────────────────────────────────┘
```

### Example Implementation

```markdown
# Prompt to GitHub Copilot:
Use the log-diagnostic skill to analyze Loki logs for the payment-service.
If errors are found, create a Jira bug with:
- Severity: high
- Description: Summary of error patterns
- Link to the api-gateway Compass component
- Link to the incident runbook in Confluence
```

---

## 📏 Truncation Detection

### The Problem

Loki has a `max_entries_limit_per_query` setting. The MCP tool requests `limit + 1` internally to detect truncation.

### The Solution

**Configuration**: Set `--max-loki-log-limit` to at least 1 below the server's limit.

```bash
# Example: Loki server limit is 1000
# Set client limit to 999 (to detect truncation)
uvx mcp-grafana -t stdio --max-loki-log-limit 999
```

---

## 🔐 Security Best Practices

### DO ✅

- Use environment variables for credentials
- Use `--disable-write` in production
- Use least-privilege service accounts
- Store tokens in secret managers (Vault, AWS Secrets Manager)

### DON'T ❌

- Pass credentials via CLI flags
- Use API keys (deprecated)
- Store tokens in .env files (they get committed!)
- Give more permissions than needed

---

## 📝 Exercise: Configure Your MCP Servers

### Part 1: Grafana MCP

1. Create a Grafana service account with **Editor** role
2. Generate a service account token
3. Add to your `opencode.jsonc`:

```jsonc
{
  "mcp": {
    "grafana": {
      "type": "local",
      "command": ["uvx", "mcp-grafana"],
      "enabled": true,
      "environment": {
        "GRAFANA_URL": "https://your-instance.grafana.net",
        "GRAFANA_SERVICE_ACCOUNT_TOKEN": "glsa_xxxxxxx"
      }
    }
  }
}
```

4. Test the connection:
```bash
curl -H "Authorization: Bearer glsa_xxxxxxx" https://your-instance.grafana.net/api/health
```

### Part 2: Atlassian Rovo MCP

1. Ensure OAuth consent is complete (admin approval required)
2. Add to your `opencode.jsonc`:

```jsonc
{
  "mcp": {
    "atlassian-rovo": {
      "type": "local",
      "command": ["npx", "-y", "mcp-remote", "https://mcp.atlassian.com/v1/mcp"],
      "enabled": true
    }
  }
}
```

3. Test connectivity:
```bash
curl -X POST https://mcp.atlassian.com/v1/mcp -H "Content-Type: application/json" -d '{"jsonrpc":"2.0","method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0.0"}},"id":1}'
```

---

## Next Steps

Proceed to [Module 3: Automated RCA](../Module-3-Automated-RCA/INSTRUCTION.md) where we put all this together! 🚀

---

## Reference

- [Grafana MCP Server GitHub](https://github.com/grafana/mcp-grafana)
- [Atlassian Rovo MCP Documentation](https://support.atlassian.com/rovo/docs/atlassian-remote-mcp-server/)
- [Loki Query Best Practices](https://grafana.com/docs/loki/latest/query/)
