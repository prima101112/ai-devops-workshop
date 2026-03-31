# Module 2: Connecting Infrastructure Context with MCP

## Objectives

- Configure Grafana MCP server for observability data
- Configure Atlassian Rovo MCP for Jira, Confluence, and Compass
- Learn efficient data retrieval patterns
- Implement the Observation-to-Ticket workflow

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     Your AI Assistant                            │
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

## Grafana MCP Configuration

### Environment Setup

```bash
# Required environment variables
export GRAFANA_URL="https://your-instance.grafana.net"
export GRAFANA_SERVICE_ACCOUNT_TOKEN="your-service-account-token"
```

### Important Security Notes

- Never pass credentials via CLI flags
- Always use environment variables
- The service account needs **Editor role** for investigation tools

### Transport Modes

```bash
# stdio (local - recommended for GitHub Copilot)
uvx mcp-grafana -t stdio

# SSE (Docker/containerized)
uvx mcp-grafana -t sse

# streamable-http (HTTPS server-to-server)
uvx mcp-grafana -t streamable-http
```

### Key Grafana MCP Tools

| Tool | Purpose | Efficiency Tip |
|------|---------|---------------|
| `query_loki_logs` | Execute LogQL queries | Set `limit` appropriately |
| `query_prometheus` | Execute PromQL queries | Use range queries for trends |
| `list_datasources` | Discover available sources | Cache results |
| `get_dashboard_summary` | Overview without full JSON | Use before detailed queries |
| `patch_dashboard` | Targeted modifications | Preferred over full updates |

### Efficiency Best Practices

**Don't fetch full dashboards** - they can be thousands of tokens:

```bash
# ✗ Bad - full dashboard JSON
get_dashboard_by_uid(uid="abc123")

# ✓ Good - summary first
get_dashboard_summary(uid="abc123")

# ✓ Best - specific panel queries
get_dashboard_panel_queries(uid="abc123", panelId=5)
```

**Use patch_dashboard for modifications**:
- Updates only changed fields
- Avoids sending entire dashboard JSON
- Saves tokens and reduces errors

---

## Atlassian Rovo MCP Configuration

### Endpoint Information

| Item | Value |
|------|-------|
| **Recommended Endpoint** | `https://mcp.atlassian.com/v1/mcp` |
| **Deprecated (do not use)** | `/v1/sse` (deprecated June 30, 2026) |
| **Auth Method** | OAuth 2.1 |

### Initial Setup

1. Site admin must complete the 3LO consent flow
2. API tokens available as fallback if enabled by org admin
3. Compass integration for microservice management

### Key Atlassian Rovo MCP Tools

| Tool | Purpose |
|------|---------|
| `searchJiraIssuesUsingJql` | Search Jira with JQL |
| `getJiraIssue` | Get issue details |
| `createJiraIssue` | Create new issues |
| `getConfluencePage` | Fetch Confluence pages |
| `searchConfluenceUsingCql` | Search Confluence |
| `create_service_component` | Register Compass services |
| `getIssueLinkTypes` | Query dependency relationships |

---

## Observation-to-Ticket Workflow

This is the core workflow pattern for AI-driven incident response:

```
┌─────────────────────────────────────────────────────────────────┐
│ Step 1: DETECT                                                  │
│ Grafana MCP detects error patterns in Loki logs                 │
│ Tool: find_error_pattern_logs                                   │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 2: ANALYZE                                                  │
│ Agent Skill formats diagnostic summary                           │
│ Tool: log-diagnostic skill                                       │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 3: CREATE                                                   │
│ Rovo MCP creates Jira issue with:                                │
│ - Log snippet as description                                     │
│ - Links to Compass component                                     │
│ - Links to Confluence runbook                                    │
│ Tools: createJiraIssue, createIssueLink                         │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 4: NOTIFY                                                   │
│ Update incident timeline                                         │
│ Tools: add_comment_to_jira_issue, grafana_add_activity_to_incident│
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

## Truncation Detection

### The Problem

Loki has a `max_entries_limit_per_query` setting. The MCP tool requests `limit + 1` internally.

### The Solution

If the MCP tool receives that extra line, it signals that data has been truncated.

**Configuration**: Set `--max-loki-log-limit` to at least 1 below the server's limit.

```bash
# Example: Server limit is 1000
# Set client limit to 999
uvx mcp-grafana -t stdio --max-loki-log-limit 999
```

---

## Grafana MCP Transport Comparison

| Transport | Flag | Health Endpoint | Usage |
|-----------|------|-----------------|-------|
| `stdio` | `-t stdio` | N/A | Direct local integration |
| `sse` | `-t sse` | `/healthz` | Docker deployments |
| `streamable-http` | `-t streamable-http` | `/healthz` | Secure HTTPS |

---

## Exercise: Configure Your MCP Servers

### Part 1: Grafana MCP

1. Export your Grafana credentials:
   ```bash
   export GRAFANA_URL="https://your-instance.grafana.net"
   export GRAFANA_SERVICE_ACCOUNT_TOKEN="your-token"
   ```

2. Launch the server:
   ```bash
   uvx mcp-grafana -t stdio
   ```

3. Test with a simple query:
   ```bash
   # In another terminal, test the connection
   curl -X POST http://localhost:8080/health  # if using HTTP
   ```

### Part 2: Atlassian Rovo MCP

1. Ensure OAuth consent is complete (admin approval required)
2. Launch the server:
   ```bash
   uvx mcp-atlassian-rovo -t stdio
   ```

3. Verify connectivity:
   ```bash
   curl https://mcp.atlassian.com/v1/mcp
   ```

---

## Next Steps

Proceed to [Module 3: Automated RCA](../Module-3-Automated-RCA/INSTRUCTION.md)

---

## Reference

- [Grafana MCP Server GitHub](https://github.com/grafana/mcp-grafana)
- [Atlassian Rovo MCP](https://developer.atlassian.com/docs/rovo/rovo-mcp)
- [Loki Query Best Practices](https://grafana.com/docs/loki/latest/query/)
