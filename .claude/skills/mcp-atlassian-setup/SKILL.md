---
name: mcp-atlassian-setup
description: Expert guide for configuring Atlassian Rovo MCP server with OAuth 2.1 authentication.
---

## What I do
- Guide Atlassian Rovo MCP server installation
- Configure OAuth 2.1 authentication
- Set up Jira, Confluence, and Compass integrations
- Verify endpoint connectivity

## When to use me
- Setting up Atlassian Rovo MCP for the first time
- Troubleshooting Rovo MCP authentication issues
- Configuring Compass service component integration
- Setting up the Observation-to-Ticket workflow

## Important Notes

### Endpoint Reminder

| Endpoint | Status | Use Before |
|----------|--------|------------|
| `https://mcp.atlassian.com/v1/mcp` | RECOMMENDED | June 30, 2026 |
| `/v1/sse` | DEPRECATED | June 30, 2026 |

### Authentication Methods

1. **OAuth 2.1** (Recommended): Standard for Atlassian Rovo
2. **API Tokens**: Fallback if enabled by org admin
3. **Site Admin Consent**: Required for initial 3LO flow

## Environment Setup

### OAuth 2.1 Configuration

```bash
export ATLASSIAN_CLIENT_ID="your-client-id"
export ATLASSIAN_CLIENT_SECRET="your-client-secret"
```

### First-Time Setup

1. Site admin must complete OAuth 3LO consent flow
2. If you see "Your site admin must authorize this app", contact admin
3. Once authorized, OAuth tokens are automatically managed

## Required Permissions

### Jira
- Browse projects
- Create issues
- Edit issues
- Add comments

### Confluence
- View pages
- Edit pages
- Add comments

### Compass
- Read components
- Create components
- Manage relationships

## Tools Reference

### Jira Tools
- `searchJiraIssuesUsingJql`: Search with JQL
- `getJiraIssue`: Fetch issue details
- `createJiraIssue`: Create new issues
- `transitionJiraIssue`: Change issue status

### Confluence Tools
- `getConfluencePage`: Fetch page content
- `searchConfluenceUsingCql`: Search with CQL
- `createConfluencePage`: Create new pages

### Compass Tools
- `create_service_component`: Register microservices
- `getIssueLinkTypes`: Query dependencies

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Site admin must authorize" | Admin needs to approve OAuth |
| "Token expired" | Re-authenticate via OAuth flow |
| "IP not allowed" | Add IP to Atlassian Cloud allowlist |

## Example Usage
```
Configure Atlassian Rovo MCP with OAuth 2.1 authentication.
Create a Jira bug linking to the payment-service Compass component.
```
