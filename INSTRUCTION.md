# AI-Driven DevOps with MCP and Agent Skills

## Workshop Instructions

Welcome to the AI-Driven DevOps workshop! This hands-on workshop teaches you how to leverage Model Context Protocol (MCP) and Agent Skills to build AI-powered DevOps workflows.

---

## Workshop Overview

| Module | Title | Duration |
|--------|-------|----------|
| 0 | Environment Setup | 30 min |
| 1 | Mastering Agent Skills | 45 min |
| 2 | Connecting Infrastructure Context with MCP | 45 min |
| 3 | Hands-on: Automated RCA | 60 min |
| 4 | Governance, Permissions, and Safety | 30 min |

**Total Duration**: ~3.5 hours

---

## Prerequisites

Before starting the workshop, ensure you have:

- [ ] **Node.js**: v18 or later (`node --version`)
- [ ] **Atlassian Cloud Site**: Active instance with Jira, Confluence, and Compass
- [ ] **Grafana**: Version 9.0 or later
- [ ] **GitHub Copilot**: Configured and authenticated
- [ ] **Network Access**: Ability to reach MCP endpoints (check VPN if behind corporate firewall)

### Optional Tools

- `uvx` for running Python-based MCP servers: `pip install uvx`
- `pnpm` for skill management: `npm install -g pnpm`

---

## Quick Start

### 1. Clone Workshop Materials

```bash
git clone https://github.com/your-org/ai-devops-workshop.git
cd ai-devops-workshop
```

### 2. Setup Your MCP Servers

Follow the setup guides in each module:
- **Module 2**: [MCP Server Configuration](./Module-2-MCP-Context/INSTRUCTION.md)

### 3. Install Workshop Skills

```bash
# Install skills for the workshop
cd .claude/skills

# Each skill can be loaded independently
# See Module 1 for details on skill architecture
```

---

## Workshop Modules

### [Module 0: Environment Setup](./Module-0-Setup/INSTRUCTION.md)
Verify your environment and configure MCP servers.

### [Module 1: Mastering Agent Skills](./Module-1-Agent-Skills/INSTRUCTION.md)
Learn to write, discover, and use Agent Skills for DevOps workflows.

### [Module 2: MCP Infrastructure Context](./Module-2-MCP-Context/INSTRUCTION.md)
Connect Grafana, Jira, Confluence, and Compass via MCP.

### [Module 3: Automated RCA](./Module-3-Automated-RCA/INSTRUCTION.md)
Build automated root cause analysis workflows.

### [Module 4: Governance & Safety](./Module-4-Governance/INSTRUCTION.md)
Implement permission controls and safety guardrails.

---

## Workshop Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    START: Environment Check                     │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Module 0: Setup & Configuration                │
│  • Verify Node.js, Grafana, Atlassian access                     │
│  • Configure MCP servers (stdio transport for local)            │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│              Module 1: Agent Skills Architecture                  │
│  • SKILL.md structure and frontmatter                            │
│  • Skill discovery paths                                         │
│  • Hands-on: Write a log-diagnostic skill                        │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│              Module 2: MCP Context Management                    │
│  • Grafana MCP: Metrics, logs, dashboards                        │
│  • Atlassian Rovo: Jira, Confluence, Compass                     │
│  • Observation-to-Ticket workflow                                │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│              Module 3: Automated RCA                             │
│  • Three-Hat perspective (Build, Deploy, Ops)                    │
│  • Diagnostic workflow                                           │
│  • Sift tool for error pattern detection                         │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│              Module 4: Governance & Safety                       │
│  • Permission mapping in opencode.json                          │
│  • Read-only operations                                          │
│  • Must Do / Must Not Do framework                               │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    END: Workshop Complete                        │
└─────────────────────────────────────────────────────────────────┘
```

---

## Skills Reference

This workshop includes pre-built skills in `.claude/skills/`:

| Skill | Description | Module |
|-------|-------------|--------|
| `log-diagnostic` | Expert Loki LogQL analysis and error detection | 1, 3 |
| `mcp-grafana-setup` | Grafana MCP server configuration | 2 |
| `mcp-atlassian-setup` | Atlassian Rovo MCP configuration | 2 |

### Loading a Skill

When using GitHub Copilot, skills are discovered automatically from:
- `.claude/skills/<name>/SKILL.md`
- `.claude/skills/<name>/`

Reference a skill in your prompt:
```
@log-diagnostic Analyze these Loki logs for 5xx errors
```

---

## Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| Skill not appearing | Verify SKILL.md is capitalized and name matches directory |
| MCP connection failed | Check `--disable-write` flag if using read-only mode |
| API token error | Ensure Grafana service account has Editor role |

### Health Checks

For SSE/streamable-http transports:
```bash
curl https://your-mcp-server/healthz
# Expected: ok (200)
```

### Verification Commands

```bash
# Verify Node.js
node --version  # Should be v18+

# Verify uvx (for MCP servers)
uvx --version

# Check MCP server status
curl https://mcp.atlassian.com/healthz
```

---

## Next Steps

After completing the workshop:

1. **Adapt the skills** to your organization's infrastructure
2. **Configure production MCP servers** following Module 4 security guidelines
3. **Implement the RCA workflow** for your incident response process
4. **Share feedback** via the workshop survey

---

## Reference Links

- [MCP Documentation](https://modelcontextprotocol.io)
- [Atlassian Rovo MCP](https://developer.atlassian.com)
- [Grafana MCP Server](https://grafana.com/docs/grafana-cloud/machine-learning/)
- [GitHub Copilot Skills](https://docs.github.com/en/copilot/customizing-copilot/using-copilot-agent)

---

## License

Internal use only. See your organization for licensing details.
