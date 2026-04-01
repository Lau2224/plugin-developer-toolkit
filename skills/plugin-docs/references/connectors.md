# Connectors Reference

## What is a Connector?

A connector is an integration module that bridges a plugin with an external service (API, database, SaaS tool, or any third-party system). Connectors provide a standardized way to configure, authenticate, and interact with external services from within skills and agents.

## Why Connectors?

Without connectors, each skill hardcodes API URLs, credentials, and request logic. Connectors centralize this:

```
Before (scattered):
  skill-A/SKILL.md → hardcoded API calls to Slack
  skill-B/SKILL.md → hardcoded API calls to Slack (duplicated)

After (centralized):
  connectors/slack/config.json → single config
  skill-A/SKILL.md → references connector
  skill-B/SKILL.md → references connector
```

## Directory Structure

```
connectors/
├── slack/
│   ├── CONNECTOR.md       # Documentation and usage guide
│   └── config.json        # Configuration template
├── postgres/
│   ├── CONNECTOR.md
│   └── config.json
├── github-api/
│   ├── CONNECTOR.md
│   └── config.json
└── custom-rest/
    ├── CONNECTOR.md
    └── config.json
```

## CONNECTOR.md Format

```markdown
# Slack Connector

## Service
Slack — team messaging and collaboration platform.

## Authentication
This connector uses a Bot Token for authentication.

### Setup
1. Go to https://api.slack.com/apps
2. Create a new app or select existing
3. Navigate to "OAuth & Permissions"
4. Copy the "Bot User OAuth Token" (starts with `xoxb-`)
5. Paste it in `config.json` as the `api_key` value

## Configuration
Copy `config.json` and fill in your credentials:
- `api_key` — Bot User OAuth Token from Slack
- `base_url` — Slack API endpoint (default: https://slack.com/api)

## Available Operations
- **send_message**: Post a message to a channel
- **list_channels**: List all accessible channels
- **read_history**: Read recent messages from a channel
- **upload_file**: Upload a file to a channel

## Usage in Skills
Reference this connector from any skill:

\`\`\`
Read the connector config: connectors/slack/config.json
Use the api_key and base_url to make API calls to Slack.
\`\`\`

## Rate Limits
- Tier 2: 20 requests per minute for most methods
- See https://api.slack.com/docs/rate-limits
```

## config.json Format

```json
{
  "service": "slack",
  "version": "1.0",
  "auth": {
    "type": "bearer_token",
    "api_key": "<YOUR_BOT_TOKEN>"
  },
  "base_url": "https://slack.com/api",
  "options": {
    "timeout_ms": 30000,
    "retry_count": 3
  },
  "endpoints": {
    "send_message": {
      "method": "POST",
      "path": "/chat.postMessage",
      "required_params": ["channel", "text"]
    },
    "list_channels": {
      "method": "GET",
      "path": "/conversations.list"
    }
  }
}
```

## config.json Fields

### Top-Level

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `service` | string | Yes | Service identifier |
| `version` | string | No | Config version |
| `auth` | object | Yes | Authentication configuration |
| `base_url` | string | Yes | Base URL for API calls |
| `options` | object | No | Connection options |
| `endpoints` | object | No | Pre-defined API endpoint mappings |

### Auth Types

| Type | Fields | Example Service |
|------|--------|-----------------|
| `api_key` | `api_key` | OpenAI, fal.ai, Wavespeed |
| `bearer_token` | `api_key` | Slack, GitHub |
| `basic` | `username`, `password` | JIRA (legacy) |
| `oauth` | `client_id`, `client_secret`, `token` | Google, Microsoft |
| `custom_header` | `header_name`, `header_value` | Runway (`X-Runway-Version`) |
| `connection_string` | `connection_string` | PostgreSQL, MongoDB |

### Auth Examples

```json
// API Key (header: Authorization: Bearer <key>)
{
  "auth": {
    "type": "bearer_token",
    "api_key": "<YOUR_KEY>"
  }
}

// Basic Auth
{
  "auth": {
    "type": "basic",
    "username": "<USER>",
    "password": "<PASS>"
  }
}

// OAuth
{
  "auth": {
    "type": "oauth",
    "client_id": "<CLIENT_ID>",
    "client_secret": "<CLIENT_SECRET>",
    "token": "<ACCESS_TOKEN>",
    "refresh_token": "<REFRESH_TOKEN>",
    "token_url": "https://oauth.service.com/token"
  }
}

// Custom Header
{
  "auth": {
    "type": "custom_header",
    "header_name": "X-API-Key",
    "header_value": "<YOUR_KEY>"
  }
}

// Database Connection String
{
  "auth": {
    "type": "connection_string",
    "connection_string": "postgresql://user:pass@host:5432/dbname"
  }
}
```

## Common Connector Templates

### REST API
```json
{
  "service": "my-rest-api",
  "auth": { "type": "bearer_token", "api_key": "<KEY>" },
  "base_url": "https://api.example.com/v1",
  "options": { "timeout_ms": 30000 }
}
```

### Database
```json
{
  "service": "postgres",
  "auth": {
    "type": "connection_string",
    "connection_string": "postgresql://user:pass@localhost:5432/mydb"
  },
  "options": { "pool_size": 5, "ssl": true }
}
```

### GraphQL API
```json
{
  "service": "github-graphql",
  "auth": { "type": "bearer_token", "api_key": "<GITHUB_TOKEN>" },
  "base_url": "https://api.github.com/graphql",
  "options": { "content_type": "application/json" }
}
```

### WebSocket
```json
{
  "service": "realtime-feed",
  "auth": { "type": "api_key", "api_key": "<KEY>" },
  "base_url": "wss://stream.example.com/v1",
  "options": { "reconnect": true }
}
```

## Using Connectors in Skills

In a skill's SKILL.md, reference a connector like this:

```markdown
## Step 1: Load Configuration
Read the connector configuration from `connectors/slack/config.json`.
Extract the `api_key` and `base_url`.

## Step 2: Make API Call
Using the connector's `base_url` and `auth`, call the Slack API:
- POST to `{base_url}/chat.postMessage`
- Header: `Authorization: Bearer {api_key}`
- Body: `{ "channel": "<channel>", "text": "<message>" }`
```

## Security Best Practices

1. **NEVER commit real credentials** — config.json should contain placeholders
2. **Use environment variables** — reference `${ENV_VAR}` in configs
3. **Document setup steps** — tell users exactly where to get credentials
4. **Principle of least privilege** — request only the permissions needed
5. **Rotate credentials** — include instructions for token refresh
6. **Validate on load** — check that required auth fields are present before using

## Connectors vs MCP Servers

| Aspect | Connector | MCP Server |
|--------|-----------|------------|
| Complexity | Low (config + docs) | High (running server) |
| Runtime | No process needed | Runs as a separate process |
| Protocol | Direct HTTP/DB calls | Model Context Protocol |
| Tools provided | None (config only) | Named, callable tools |
| Best for | Simple API integrations | Complex tool providers |
| Setup effort | Copy config, add key | Install, configure, run |

**Use a Connector when:** You need a simple API integration with config and documentation.
**Use an MCP Server when:** You need named tools with schemas that Claude can call directly.
