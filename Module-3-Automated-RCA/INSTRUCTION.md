# Module 3: Hands-on Workshop - Automated RCA

## Objectives

- Master the Three-Hat perspective for root cause analysis
- Execute the diagnostic workflow using MCP tools
- Use Sift tool for automatic error clustering
- Build complete incident response automation

---

## The Three-Hat Perspective

When performing RCA, the AI must cycle through three perspectives:

### 1. Build Hat
**Focus**: CI/CD Pipeline Failures

Questions to ask:
- Did the build succeed before deployment?
- Are there failing unit tests?
- Was there a recent commit that broke the build?
- Check: GitHub Actions, GitLab CI, Bitbucket Pipelines

### 2. Deploy Hat
**Focus**: Deployment-Related Issues

Questions to ask:
- Is this related to a rolling update or canary deployment?
- Did the deployment complete successfully?
- Are there pod restarts in Kubernetes?
- Check: ArgoCD, Flux, Kubernetes events

### 3. Ops Hat
**Focus**: Infrastructure and Resource Issues

Questions to ask:
- Are metrics showing resource saturation?
- Is there upstream latency?
- Are there network connectivity issues?
- Check: Prometheus metrics, Loki logs, Grafana dashboards

---

## Diagnostic Workflow

### Step 1: Discovery

```markdown
# GitHub Copilot prompt:
Search for relevant Grafana dashboards for the payment-service.
List all available datasources.
```

**Tools Used**:
- `search_dashboards(query="payment-service")`
- `list_datasources()`

### Step 2: Log Analysis

```markdown
# GitHub Copilot prompt:
Use log-diagnostic skill to analyze Loki logs for:
- Service: payment-service
- Time range: last 30 minutes
- Error patterns: 5xx errors, connection failures
```

**Tools Used**:
- `query_loki_logs()`
- `find_error_pattern_logs()` (requires Editor role)

**Architect's Note**: The Sift tool `find_error_pattern_logs` automatically clusters errors. This is highly recommended for complex incidents.

### Step 3: Metric Correlation

```markdown
# GitHub Copilot prompt:
Query Prometheus for payment-service metrics:
- Request rate
- Error rate
- Latency percentiles (p50, p95, p99)
```

**Tools Used**:
- `query_prometheus(expr="rate(payment_service_requests_total[5m])")`
- `query_prometheus_histogram(metric="http_request_duration_seconds", percentile=95)`

### Step 4: Communication

```markdown
# GitHub Copilot prompt:
Create a Jira bug with:
- Summary: Payment service 5xx errors - [brief description]
- Description: Complete diagnostic summary from log-diagnostic
- Severity: high
- Labels: ["incident", "automated-rca"]
- Link to Compass component: payment-service
- Link to Confluence runbook: INC-001
```

**Tools Used**:
- `createJiraIssue()`
- `getIssueLinkTypes()` (for linking)
- `addCommentToJiraIssue()`

---

## Sift Tool for Error Pattern Detection

The Sift tool is a powerful automated error clustering feature.

### Requirements
- Grafana Editor role (required for Sift backend initialization)

### Usage

```markdown
# GitHub Copilot prompt:
Use find_error_pattern_logs to analyze:
- Service: api-gateway
- Time range: last 1 hour
- Labels: {service: "api-gateway", env: "prod"}
```

### API Reference

```python
find_error_pattern_logs(
    name="investigation-name",      # Required: Name for this analysis
    labels={"service": "api-gateway"},  # Required: Labels to scope
    start="2024-01-01T00:00:00Z",  # Optional: Start time
    end="2024-01-01T01:00:00Z",     # Optional: End time
)
```

### Interpreting Results

The Sift tool returns clustered error patterns:
- Common error messages grouped together
- Count of occurrences per pattern
- Suggested root causes based on similarity

---

## Complete RCA Workflow Example

### Scenario

"You notice elevated 5xx errors from the payment service in Grafana. Use MCP to perform automated RCA."

### Implementation

```markdown
# Step 1: Discovery
Search for payment-service dashboards and verify datasources.

# Step 2: Log Analysis  
Execute find_error_pattern_logs for payment-service, last 30 minutes.

# Step 3: Metric Correlation
Query Prometheus for:
- payment_service_request_duration_seconds (p95)
- payment_service_errors_total

# Step 4: Dependency Check
Query Compass: What services depend on payment-service?

# Step 5: Ticket Creation
Create Jira issue with:
- Summary: [Automated RCA] Payment service elevated 5xx errors
- Description: Include error patterns, metrics, and recommendations
- Link to relevant Compass components
- Link to incident runbook
```

### Expected Outputs

1. **Dashboard**: Identifies which panels show anomalies
2. **Error Patterns**: Clustered error groups with counts
3. **Metrics**: Correlation between errors and resource usage
4. **Jira Ticket**: Created with full diagnostic context
5. **Compass Links**: Service dependency information

---

## Pro-Tips

### Truncation Detection

When configuring the MCP server, set `--max-loki-log-limit` to at least 1 below the Loki server's `max_entries_limit_per_query`:

```bash
# Loki server limit: 1000 entries
# Set client limit: 999
uvx mcp-grafana -t stdio --max-loki-log-limit 999
```

### Large JSON Payloads

Full dashboard JSON can crash the AI context window:
- Use `get_dashboard_summary` first
- Use `get_dashboard_panel_queries` for specific data
- Use `patch_dashboard` for modifications

### Efficient Queries

```bash
# ✗ Bad: Fetch all panels
get_dashboard_by_uid(uid="abc")

# ✓ Good: Summary first
get_dashboard_summary(uid="abc")

# ✓ Best: Specific panels only
get_dashboard_panel_queries(uid="abc", panelId=3)
```

---

## Exercise: End-to-End RCA

### Scenario

At 14:30 UTC, you receive alerts about database connection timeouts in the order-service.

### Tasks

1. [ ] Query Loki for connection timeout patterns
2. [ ] Identify if this correlates with database metrics
3. [ ] Check for recent deployments that might have caused this
4. [ ] Create a Jira incident ticket with findings
5. [ ] Link to relevant Compass components

### Success Criteria

- ✓ Loki query returns timeout error patterns
- ✓ Prometheus metrics show DB connection pool exhaustion
- ✓ Jira ticket created with complete diagnostic summary
- ✓ Compass shows order-service depends on database

---

## Next Steps

Proceed to [Module 4: Governance & Safety](../Module-4-Governance/INSTRUCTION.md)

---

## Reference

- [Grafana Sift Documentation](https://grafana.com/docs/tempo/latest/sift/)
- [PromQL Reference](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [LogQL Reference](https://grafana.com/docs/loki/latest/query/)
