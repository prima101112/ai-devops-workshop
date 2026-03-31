---
name: log-diagnostic
description: Expert tool for Loki LogQL analysis and error pattern detection.
---

## What I do
- Execute LogQL queries via MCP to identify 5xx errors
- Correlate log spikes with Grafana Alerting states
- Generate structured summaries for incident tickets
- Detect truncation in Loki query results

## When to use me
- An incident is active with service errors
- Performing automated Root Cause Analysis (RCA)
- Investigating elevated error rates in Grafana
- Need to correlate logs with active alerts

## Tools I use
- `query_loki_logs`: Execute LogQL queries
- `list_loki_label_names`: Discover available labels
- `list_loki_label_values`: Get label value suggestions
- `find_error_pattern_logs`: Cluster errors automatically (requires Editor role)
- `query_prometheus`: Correlate with metric spikes

## Diagnostic Workflow
1. Identify the target service and time range
2. Query Loki for error patterns (filter: `level="error"`, `status_code=~"5.."`)
3. Use `find_error_pattern_logs` to cluster common errors
4. Cross-reference with Prometheus metrics for correlation
5. Format findings into actionable summary

## Truncation Detection
When Loki returns `limit + 1` results, data is truncated.
Always check if `max_entries_limit_per_query` is configured appropriately.

## Example Usage
```
Analyze Loki logs for payment-service errors in the last 30 minutes.
Look for 5xx errors and connection timeouts.
```
