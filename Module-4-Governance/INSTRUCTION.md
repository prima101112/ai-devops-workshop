# Module 4: Governance, Permissions, and Safety

## Objectives

- Understand permission mapping for AI assistants
- Implement the Senior DevOps Constraints Framework
- Configure read-only MCP operations for production
- Apply security best practices for MCP and skills

---

## Permission Mapping

Permissions control what actions AI assistants can perform. Configuration is typically in `opencode.json`:

```json
{
  "permission": {
    "skill": {
      "*": "ask",
      "read-only-*": "allow",
      "prod-deploy-*": "deny"
    }
  }
}
```

### Permission Levels

| Level | Behavior |
|-------|----------|
| `allow` | Executes without confirmation |
| `deny` | Blocks execution |
| `ask` | Prompts user for confirmation |

### Permission Patterns

```json
{
  "skill": {
    "*": "ask",                    // All skills require confirmation
    "log-diagnostic": "allow",     // This skill is allowed
    "prod-*": "deny",             // Production actions denied
    "read-metrics": "allow"        // Read-only allowed
  }
}
```

---

## Senior DevOps Constraints Framework

### Must Do

These are mandatory practices for safe AI-driven DevOps:

| Practice | Description |
|----------|-------------|
| **Infrastructure as Code (IaC)** | All changes must be codified (Terraform, CloudFormation, Pulumi) |
| **GitOps for Kubernetes** | Use ArgoCD or Flux for Kubernetes deployments |
| **Container Scanning** | Enable Trivy, Snyk, or similar in CI/CD |
| **Secret Management** | Use HashiCorp Vault, AWS Secrets Manager, or similar |

### Must Not Do

These are prohibited practices:

| Prohibition | Reason |
|-------------|--------|
| **No production deploys on Fridays** | Enhanced monitoring required; weekend support limited |
| **Never store secrets in .env files** | .env files get committed to version control |
| **Never store secrets in CI/CD variables** | Tokens visible in pipeline logs |
| **Never skip staging testing** | Production issues affect customers |
| **Never ignore resource limits** | Containers without limits can consume entire node |

---

## Read-Only Operations

For production environments, configure the Grafana MCP server with `--disable-write`:

```bash
# Launch read-only MCP server
uvx mcp-grafana -t stdio --disable-write
```

### Disabled Operations

With `--disable-write`, these mutations are blocked:

| Tool | Status |
|------|--------|
| `update_dashboard` | BLOCKED |
| `create_incident` | BLOCKED |
| `create_annotation` | BLOCKED |
| `add_chart` | BLOCKED |
| `patch_dashboard` | BLOCKED |

### Enabled Operations (Read-Only)

| Tool | Status |
|------|--------|
| `query_loki_logs` | ALLOWED |
| `query_prometheus` | ALLOWED |
| `search_dashboards` | ALLOWED |
| `get_dashboard_summary` | ALLOWED |
| `list_datasources` | ALLOWED |
| `find_error_pattern_logs` | ALLOWED |

---

## Production Configuration Guide

### 1. MCP Server Setup

```bash
# Production Grafana MCP - read-only mode
GRAFANA_URL="https://prod-grafana.example.com" \
GRAFANA_SERVICE_ACCOUNT_TOKEN="${GRAFANA_PROD_TOKEN}" \
uvx mcp-grafana -t streamable-http --disable-write
```

### 2. Network Security

```bash
# Use HTTPS only for MCP traffic
# Configure firewall rules for MCP endpoints

# Atlassian Rovo endpoints
ALLOWED_IPS+=("10.0.0.0/8")  # Internal network only
```

### 3. Token Management

```bash
# Use secret managers, never hardcode
# Example: HashiCorp Vault
GRAFANA_TOKEN=$(vault read -field=token secret/grafana/prod)

# Example: AWS Secrets Manager
GRAFANA_TOKEN=$(aws secretsmanager get-secret-value \
  --secret-id grafana/prod \
  --query SecretString \
  --output text \
  --profile production)
```

---

## Skill Security Guidelines

### Skill Permissions

```json
{
  "permission": {
    "skill": {
      "log-diagnostic": "allow",      // Read-only analysis
      "create-jira-ticket": "ask",     // Creates items - confirm
      "prod-deploy": "deny",           // Never auto-deploy
      "*-read": "allow"                // All read operations allowed
    }
  }
}
```

### Skill Validation

Before using a skill in production:

1. **Review SKILL.md** - Understand what it does
2. **Check tool calls** - Verify only approved tools are used
3. **Test in dev** - Validate behavior before production
4. **Audit logs** - Monitor skill execution

---

## Governance Checklist

### Pre-Production

- [ ] All MCP servers use `--disable-write` in production
- [ ] Service accounts have minimal required permissions
- [ ] Skills are reviewed and approved
- [ ] Permission mapping configured in `opencode.json`
- [ ] Secrets stored in secret managers only

### Ongoing

- [ ] Monthly review of skill permissions
- [ ] Quarterly audit of service account access
- [ ] Monitor MCP server logs for anomalies
- [ ] Update permissions when adding new skills

---

## Troubleshooting

### Permission Denied Errors

```bash
# Check your opencode.json configuration
cat ~/.config/opencode/opencode.json

# Verify skill name matches exactly (case-sensitive)
# Skill "log-diagnostic" != "Log-Diagnostic"
```

### Write Operations Blocked

If you need write access:
1. Verify MCP server is not running with `--disable-write`
2. Check permission mapping allows the operation
3. Ensure service account has Editor role (Grafana)

### Token Expiration

```bash
# Grafana service account tokens don't expire
# But OAuth tokens may - check with your IdP

# Refresh Atlassian OAuth token
# Site admin may need to re-authorize
```

---

## Next Steps

Congratulations! You've completed the AI-Driven DevOps workshop.

### Post-Workshop Actions

1. **Adapt** - Customize skills for your organization's infrastructure
2. **Configure** - Set up production MCP servers following these guidelines
3. **Train** - Ensure team understands the Must Do / Must Not Do framework
4. **Monitor** - Implement logging for AI-assisted operations

### Share Feedback

Complete the workshop survey to help improve future sessions.

---

## Reference

- [MCP Security Best Practices](https://modelcontextprotocol.io/docs/security)
- [GitHub Copilot Agent Security](https://docs.github.com/en/copilot/customizing-copilot/using-copilot-agent/security)
- [Grafana RBAC Documentation](https://grafana.com/docs/grafana/latest/administration/roles-and-permissions/)
- [Atlassian Rovo Security](https://developer.atlassian.com/docs/rovo/rovo-security)
