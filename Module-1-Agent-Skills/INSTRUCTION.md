# Module 1: Mastering Agent Skills

## Objectives

- Understand Agent Skills architecture and discovery paths
- Learn SKILL.md frontmatter structure and validation rules
- Write a log-diagnostic skill for Loki LogQL analysis
- Practice using skills with GitHub Copilot

---

## What are Agent Skills?

Agent Skills are reusable operational logic modules discovered by AI agents at runtime. They provide:
- **Instructions**: How to perform specific DevOps workflows
- **Context**: Environment-specific knowledge and patterns
- **Tool Bindings**: MCP tool recommendations for the skill

---

## Skill Discovery Paths

GitHub Copilot searches for skills in the following order:

```
1. .claude/skills/<name>/SKILL.md      ← GitHub Copilot compatible
2. .opencode/skills/<name>/SKILL.md    ← OpenCode native
3. .agents/skills/<name>/SKILL.md      ← Agent compatible
4. ~/.config/opencode/skills/<name>/SKILL.md  ← Global config
```

For this workshop, we use `.claude/skills/` (GitHub Copilot compatible).

---

## SKILL.md Structure

### Required Frontmatter

Every skill must have YAML frontmatter:

```yaml
---
name: skill-name-here
description: Brief description of what this skill does.
---
```

### Frontmatter Validation Rules

| Field | Rules |
|-------|-------|
| `name` | 1-64 characters, lowercase letters, numbers, and hyphens only |
| `name` | Cannot have consecutive hyphens (e.g., `log--analyzer` is invalid) |
| `name` | Must match directory name exactly |
| `description` | Should explain when to use this skill |

### Valid Name Examples

```yaml
# ✓ Valid
name: log-diagnostic
name: grafana-query
name: jira-ticket-creator

# ✗ Invalid
name: Log-Diagnostic     # uppercase not allowed
name: log_diagnostic     # underscores not allowed
name: log--analyzer      # consecutive hyphens
name: a                  # too short (min 1 char but impractical)
```

---

## Skill Content Sections

After frontmatter, SKILL.md files typically include:

```markdown
---
name: my-skill
description: Description of what this skill does.
---

## What I do
- Explanation of the skill's purpose
- Key capabilities

## When to use me
- Scenario 1
- Scenario 2

## Tools I use
- Recommended MCP tools for this skill
```

---

## Hands-On: Write a Log Diagnostic Skill

### Task

Create a `log-diagnostic` skill for analyzing Loki logs and detecting error patterns.

### Steps

1. Create the skill directory:
   ```bash
   mkdir -p .claude/skills/log-diagnostic
   ```

2. Create `.claude/skills/log-diagnostic/SKILL.md`:

```markdown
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
```

3. Verify the skill is recognized by your AI assistant.

---

## Using Skills with GitHub Copilot

### Invoking a Skill

In your prompt, reference the skill naturally:

```
Use the log-diagnostic skill to analyze these Loki logs for 5xx errors
```

### Skill Fallback

If a skill isn't loaded, GitHub Copilot will:
1. Search for matching skills in discovery paths
2. Offer to load the skill if found
3. Provide guidance if skill is missing

---

## Best Practices

### DO

- ✓ Use descriptive `description` fields
- ✓ Match `name` to directory name exactly (lowercase)
- ✓ Include "When to use me" section
- ✓ List recommended MCP tools

### DON'T

- ✗ Use uppercase in skill names
- ✗ Use underscores in skill names
- ✗ Have consecutive hyphens
- ✗ Skip the description field

---

## Testing Your Skill

### Verification Checklist

```bash
# 1. Verify directory structure
ls -la .claude/skills/log-diagnostic/
# Should show: SKILL.md

# 2. Verify frontmatter
head -5 .claude/skills/log-diagnostic/SKILL.md
# Should show: name: and description:

# 3. Test with GitHub Copilot
# Ask: "Use log-diagnostic to analyze Loki logs"
```

---

## Next Steps

Proceed to [Module 2: MCP Infrastructure Context](../Module-2-MCP-Context/INSTRUCTION.md)

---

## Reference

- [MCP Specification](https://modelcontextprotocol.io)
- [GitHub Copilot Skills Documentation](https://docs.github.com/en/copilot/customizing-copilot/using-copilot-agent)
