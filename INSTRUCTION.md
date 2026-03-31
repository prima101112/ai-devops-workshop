# 🤖 AI-Driven DevOps with MCP and Agent Skills

## Workshop Instructions

---

## 🚀 So You're Telling Me My AI Can Do DevOps Now?

Welcome, brave engineer! You've probably spent years manually clicking through dashboards, copy-pasting error logs into Jira tickets, and doing the "stop hitting yourself" dance with Kubernetes. **Today, that changes.**

In this workshop, you'll teach your AI assistant to:
- 🔍 Query your observability stack like a senior SRE
- 🎫 Create Jira tickets without opening Jira
- 🕵️ Play detective with log patterns (automated RCA)
- 🛡️ Do all of this **safely** (because we don't trust AI with production... yet)

By the end, you'll have the AI doing the boring stuff while you take credit for the creative thinking. Isn't that the dream? 💭

---

## ⏱️ Workshop at a Glance

| Module | Title | "Official" Duration | Real-World Duration |
|--------|-------|-------------------|---------------------|
| 0 | Environment Setup | 10 min | 🪄 5 min (if luck) |
| 1 | Mastering Agent Skills | 25 min | ⏱️ 20-30 min |
| 2 | MCP Infrastructure Context | 30 min | 🏃 25-35 min |
| 3 | Automated RCA | 40 min | 🎯 35-45 min |
| 4 | Governance & Safety | 15 min | 🛡️ 10-15 min |

**📅 Total: ~2 hours** (But let's be real, Plan for 2.5 hours with coffee runs ☕)

---

## 🤔 Why This Workshop Exists

Picture this: It's 2 AM. Your phone is buzzing. Production is on fire 🔥. You open Slack, then Jira, then Grafana, then Confluence, then... you fall asleep at your desk.

**What if your AI assistant could:**
1. Detect the issue from Grafana
2. Analyze the logs automatically
3. Create a Jira ticket with all the context
4. Link it to the relevant Compass component
5. Wake you up only when it really matters?

That's what MCP + Agent Skills give you. It's like having a very eager, very fast junior engineer who never complains and never sleeps. 👀

---

## 📋 Prerequisites

### What You Need (Don't Worry, We Check in Module 0)

- [ ] **Node.js**: v18 or later (`node --version` - should NOT see "command not found")
- [ ] **Atlassian Cloud Site**: Where Jira, Confluence, and Compass live
- [ ] **Grafana**: Version 9.0+ (so we can do cool stuff, not ancient stuff)
- [ ] **GitHub Copilot**: Configured and... you know... working
- [ ] **Network Access**: Because VPNs are like umbrellas - sometimes they help, sometimes they flip inside out

### Nice to Have (We'll Judge You a Little If Missing)

- `uvx` for running Python-based MCP servers: `pip install uvx`
- `pnpm` for skill management: `npm install -g pnpm`
- Coffee. Definitely coffee. You can't do DevOps without coffee. ☕

---

## 🗺️ Your Journey Through the Modules

### Module 0: Environment Setup 🛠️
*"Let's make sure your laptop actually works before we break it"* - 10 min

You'll verify everything is installed and configured. Think of it as the "are your shoelaces tied" check before the marathon.

### Module 1: Mastering Agent Skills 🎯
*"Teach your AI new tricks"* - 25 min

Learn how to write SKILL.md files that make AI agents actually useful. You'll create a `log-diagnostic` skill that would have saved you countless hours of `grep`ing through log dumps.

### Module 2: MCP Infrastructure Context 🔗
*"Connect all the things!"* - 30 min

This is where the magic happens. Connect Grafana, Jira, Confluence, and Compass via MCP. By the end, your AI will have eyes everywhere (but in a helpful, not creepy way).

### Module 3: Automated RCA 🔍
*"Be the detective, not the crime scene"* - 40 min

Learn the Three-Hat perspective (Build, Deploy, Ops) and use the Sift tool for automatic error clustering. This module is why you're here.

### Module 4: Governance & Safety 🛡️
*"With great power comes great responsibility"* - 15 min

Because letting AI run wild in production is... a storytime you'll share at conferences. Learn the Must Do / Must Not Do framework.

---

## 🗿 Workshop Flow (For the Visual Learners)

```
                    ┌─────────────────────────────────────────┐
                    │         START: Coffee? ☕               │
                    │    (Just kidding, let's begin!)        │
                    └──────────────────┬──────────────────────┘
                                       │
                    ┌──────────────────▼──────────────────────┐
                    │       Module 0: Setup Check            │
                    │   "Is this thing on?" (Yes, it is)    │
                    └──────────────────┬──────────────────────┘
                                       │
                    ┌──────────────────▼──────────────────────┐
                    │     Module 1: Agent Skills 🧠            │
                    │   "Learn to write skills, not just     │
                    │    complain about AI"                  │
                    └──────────────────┬──────────────────────┘
                                       │
                    ┌──────────────────▼──────────────────────┐
                    │    Module 2: MCP Context 🔗             │
                    │   "Now AI can see your stuff!"        │
                    └──────────────────┬──────────────────────┘
                                       │
                    ┌──────────────────▼──────────────────────┐
                    │      Module 3: Automated RCA 🔍          │
                    │   "The AI detective work begins"        │
                    └──────────────────┬──────────────────────┘
                                       │
                    ┌──────────────────▼──────────────────────┐
                    │     Module 4: Governance 🛡️             │
                    │   "Don't let AI burn production down"  │
                    └──────────────────┬──────────────────────┘
                                       │
                    ┌──────────────────▼──────────────────────┐
                    │       END: Workshop Complete! 🎉         │
                    │   "You're now an AI-Driven DevOps      │
                    │    Engineer (add it to LinkedIn)"       │
                    └─────────────────────────────────────────┘
```

---

## 🎒 Skills Reference

This workshop includes pre-built skills in `.claude/skills/`:

| Skill | What It Does | Module |
|-------|--------------|--------|
| `log-diagnostic` | Expert Loki LogQL analysis and error detection | 1, 3 |
| `mcp-grafana-setup` | Grafana MCP server configuration | 2 |
| `mcp-atlassian-setup` | Atlassian Rovo MCP configuration | 2 |

### Using a Skill

When your AI assistant supports skills, just reference them naturally:

```
@log-diagnostic Find all 5xx errors in the payment-service from the last hour
```

---

## 🔧 Troubleshooting (The "It Doesn't Work" Section)

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| Skill not loading | SKILL.md not capitalized right | It's `SKILL.md`, not `skill.md` or `Skill.md` |
| MCP connection failed | VPN blocking things | Check your corporate VPN (blame IT) |
| API token error | Grafana role insufficient | Service account needs Editor role |
| AI giving weird answers | Context window overloaded | Use `get_dashboard_summary` not full JSON |

---

## 🎯 After Today

You'll walk away with:
1. ✅ Skills to make AI actually useful for DevOps
2. ✅ MCP integrations with Grafana, Jira, Confluence, Compass
3. ✅ Automated RCA workflows (because manual RCA is so 2019)
4. ✅ Security mindset (AI in production needs guardrails)
5. ✅ Cool stories for standup ("I automated myself out of a job... partially")

---

## 📚 Reference Links (For the Curious)

- [MCP Documentation](https://modelcontextprotocol.io) - The boring but important stuff
- [Atlassian Rovo MCP](https://developer.atlassian.com) - Where the Jira magic lives
- [Grafana MCP Server](https://grafana.com/docs/grafana-cloud/machine-learning/) - Metrics and logs galore
- [GitHub Copilot Skills](https://docs.github.com/en/copilot/customizing-copilot/using-copilot-agent) - Make Copilot do your bidding

---

## License

Internal use only. Don't sell this workshop. We see you. 👀
