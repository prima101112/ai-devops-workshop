Workshop Guide: AI-Driven DevOps with MCP and Agent Skills
==========================================================

1. Introduction to the AI-DevOps Ecosystem

Defining Core Technologies

As infrastructure environments scale, the cognitive load on DevOps engineers increases exponentially. This workshop leverages a dual-layered AI architecture to mitigate this:

* Model Context Protocol (MCP): A standardized, cloud-based bridge that provides AI agents with real-time access to your DevOps stack (Jira, Confluence, Grafana, Compass). MCP acts as the "sensory system," allowing the AI to fetch live metrics and documentation without manual data dumping.
* Agent Skills: A discovery mechanism for reusable operational logic. While MCP provides the data, Agent Skills provide the instructions. These are Markdown-defined behaviors that allow agents to "learn" specific workflows—like log analysis or CI/CD debugging—on demand.

The Value Proposition for Infrastructure

Integrating these technologies is no longer optional; it is a requirement for maintaining high-availability systems:

* Context Management: AI models fail when they lack environment-specific data. MCP provides the "third-party context" required to turn generic LLM responses into actionable infrastructure insights.
* Reducing "Metric Exhaustion": Manual debugging of disparate logs and metrics is exhausting. By bridging context and skills, we automate the "first look" at incidents, reducing Mean Time to Resolution (MTTR).
* Unified Diagnostic Flow: We move from fragmented tool-hopping to a cohesive workflow where a log entry in Grafana automatically informs a ticket in Jira and a component update in Compass.


--------------------------------------------------------------------------------


2. Technical Prerequisites & Environment Setup

System Requirements

Verify your environment meets these standards before the lab begins:

* Node.js: v18 or later (required for the mcp-remote proxy).
* Atlassian Cloud Site: Active instance with Jira, Confluence, and Compass.
* Grafana: Version 9.0 or later (older versions lack the required /datasources/uid endpoints).
* MCP Client: Claude Desktop, VS Code, or Cursor.

Authentication & Connectivity

We utilize three primary methods to secure the connection:

* OAuth 2.1: The standard for Atlassian Rovo. Note: Site admins must complete the initial 3LO consent flow.
* API Tokens: Optional Atlassian fallback if enabled by your organization admin.
* Service Account Tokens: Required for Grafana. Assign an Editor role to enable investigation-based tools.

Future-Proofing Rovo Endpoints

The Atlassian Rovo MCP server is transitioning. Do not use the /v1/sse endpoint, as it will be deprecated on 30th June 2026.

* Recommended Endpoint: https://mcp.atlassian.com/v1/mcp

Grafana MCP Transport Comparison

Transport\tConfiguration Flag\tUsage Context\tHealth Check (/healthz)
stdio\t-t stdio\tDirect integration with local AI assistants (Default).\tN/A
sse\t-t sse\tDocker-based deployments and containerized agents.\tAvailable
streamable-http\t-t streamable-http\tSecure server-to-server communication via HTTPS.\tAvailable

Installation Command Reference

Configure Grafana MCP Environment: The mcp-grafana server requires credentials to be set as environment variables rather than CLI flags for security.

export GRAFANA_URL="https://your-instance.grafana.net"
export GRAFANA_SERVICE_ACCOUNT_TOKEN="your-token-here"

# Launch using uvx
uvx mcp-grafana -t stdio


Add a Local Agent Skill:

pnpm dlx add-skill <SKILL_URL_OR_PATH>



--------------------------------------------------------------------------------


3. Module 1: Mastering Agent Skills via SKILL.md

Skill Architecture & Discovery

Agent Skills are discovered using a "walk-up" logic. The agent searches from your current working directory up to the git worktree root. For cross-tool compatibility, we support multiple discovery paths:

* OpenCode Native: .opencode/skills/<name>/SKILL.md
* Claude Compatible: .claude/skills/<name>/SKILL.md
* Agent Compatible: .agents/skills/<name>/SKILL.md
* Global Config: ~/.config/opencode/skills/<name>/SKILL.md

Writing Frontmatter & Validation

The SKILL.md file must contain YAML frontmatter with name and description.

Architectural Constraints for Names:

* Length: 1–64 characters.
* Regex: ^[a-z0-9]+(-[a-z0-9]+)*$
* Strict Rule: No consecutive hyphens (e.g., log--analyzer is invalid).

Example: Log Diagnostic Skill

---
name: log-diagnostic
description: Expert tool for Loki LogQL analysis and error pattern detection.
---

## What I do
- Execute LogQL queries via MCP to identify 5xx errors.
- Correlate log spikes with Grafana Alerting states.
- Generate a summary of error structures for Jira tickets.

## When to use me
Use this skill when an incident is active or when you need to perform an Automated Root Cause Analysis (RCA).



--------------------------------------------------------------------------------


4. Module 2: Connecting Infrastructure Context with MCP

Grafana: Metrics, Logs, and Context Management

The Grafana MCP server provides the observability "eyes."

* Data Tools: query_loki_logs, query_prometheus, and list_datasources.
* Efficiency Pro-Tip: Large JSON payloads can crash the AI's context window. Always prioritize get_dashboard_summary and patch_dashboard. patch_dashboard is specifically designed for targeted modifications without sending the entire dashboard JSON, saving thousands of tokens.

Atlassian Rovo: Jira, Confluence, and Compass

Rovo bridges the gap between infrastructure state and organizational knowledge:

* Compass Integration: Use create_service_component to register new microservices and query dependencies (e.g., "What depends on the api-gateway service?").
* Search & Fetch: Retrieve Confluence specs or Jira bug history in real-time.

Architectural Synthesis: The "Observation-to-Ticket" Workflow

Don't just view data—act on it. A senior architect configures a workflow where:

1. Grafana MCP detects a pattern of failed_to_connect in Loki logs.
2. The Agent Skill formats this into a diagnostic summary.
3. Rovo MCP creates a Jira issue with the log snippet as the description and links it to the relevant Compass component and Confluence runbook using the "Link content" tool.



--------------------------------------------------------------------------------


5. Module 3: Hands-on Workshop - Automated RCA

The Three-Hat Perspective

When performing RCA, the AI must cycle through these perspectives:

1. Build Hat: Did the CI/CD pipeline fail? Check GitHub Actions/GitLab configs.
2. Deploy Hat: Is the issue related to a rolling update or canary deployment?
3. Ops Hat: Are metrics showing resource saturation or upstream latency?

The Diagnostic Workflow

Step 1: Discovery Search for relevant dashboards using search_dashboards and verify active datasources with list_datasources.

Step 2: Analysis Execute query_loki_logs.

Architect's Note: Use the Sift tool find_error_pattern_logs to automatically cluster errors. This tool requires the Editor role because it initializes a Sift investigation on the Grafana backend.

Step 3: Communication Summarize findings via Rovo. Link the diagnostic logs directly to a new Jira bug and update the Confluence incident page.

Pro-Tip: Truncation Detection When configuring the server, set your --max-loki-log-limit to at least 1 below the Loki server's max_entries_limit_per_query. The MCP tool internally requests limit + 1; if it receives that extra line, it alerts the agent that data has been truncated.



--------------------------------------------------------------------------------


6. Module 4: Governance, Permissions, and Safety

Permission Mapping

Configuration is handled via opencode.json. Use wildcards (*) for global patterns to maintain control at scale.

{
  "permission": {
    "skill": {
      "*": "ask",
      "read-only-*": "allow",
      "prod-deploy-*": "deny"
    }
  }
}


The Senior DevOps Constraints Framework

Must Do:

* Use Infrastructure as Code (IaC) for all changes.
* Use GitOps for Kubernetes (ArgoCD or Flux).
* Enable container scanning in CI/CD.
* Store secrets in Secret Managers (never in .env files or code).

Must Not Do:

* No production deploys on Fridays without enhanced monitoring.
* Never store secrets in CI/CD variables.
* Never skip staging environment testing before a production rollout.
* Do not ignore resource limits in container specs.

Read-Only Operations

In production, start the Grafana MCP server with the --disable-write flag. This safely disables mutations like update_dashboard, create_incident, and create_annotation, while preserving all querying capabilities.



--------------------------------------------------------------------------------


7. Troubleshooting and Verification

Common Setup Failures

* Skill Not Appearing: Ensure SKILL.md is capitalized. Verify the name in frontmatter matches the directory name exactly.
* Admin Authorization: If you see "Your site admin must authorize this app," a Jira/Confluence admin must log in and approve the OAuth flow first.
* IP Allowlist Rejections: If using corporate VPNs, ensure your IP is added to the Atlassian Cloud allowlist for the Rovo MCP domains.

Health and Verification

For SSE and streamable-http, use the health endpoint to verify the proxy is active:

* Endpoint: GET /healthz
* Expected Body: ok
* Status: 200 OK (Note: This is not available for stdio transport).
