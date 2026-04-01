# Plugin Structure & Manifest Reference

## What is a Plugin?

A plugin is a directory containing a `.claude-plugin/plugin.json` manifest and optional components (skills, agents, hooks, MCP servers, connectors). Plugins extend Claude Code and/or Claude Cowork with new capabilities.

## Directory Structure

```
my-plugin/
├── .claude-plugin/
│   ├── plugin.json          # REQUIRED: core manifest
│   └── marketplace.json     # Optional: marketplace metadata
├── skills/                  # Optional: skill workflows
│   └── my-skill/
│       ├── SKILL.md         # Skill definition
│       ├── agents/          # Skill-scoped agents
│       ├── scripts/         # Helper scripts
│       ├── references/      # Additional docs
│       └── assets/          # Binary/web assets
├── agents/                  # Optional: standalone agents
│   └── my-agent.md
├── connectors/              # Optional: service integrations
│   └── my-connector/
│       ├── CONNECTOR.md
│       └── config.json
├── .mcp.json                # Optional: MCP server config
├── CLAUDE.md                # Optional: contributor guidelines
├── README.md                # Optional: plugin overview
└── LICENSE                  # Optional: license file
```

## plugin.json Schema

### Required Fields

```json
{
  "name": "my-plugin",           // kebab-case, <50 chars, unique
  "description": "What it does"  // Non-empty, descriptive
}
```

### Full Schema

```json
{
  "name": "my-plugin",
  "description": "A complete description of what this plugin does",
  "version": "1.0.0",
  "author": {
    "name": "Your Name",
    "email": "you@example.com"
  },
  "homepage": "https://github.com/you/my-plugin",
  "repository": "https://github.com/you/my-plugin",
  "license": "MIT",
  "keywords": ["keyword1", "keyword2"],
  "skills": "./skills/",
  "mcpServers": "./.mcp.json",
  "hooks": {
    "SessionStart": [...],
    "PreToolUse": [...],
    "PostToolUse": [...]
  }
}
```

### Field Details

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Unique identifier, kebab-case |
| `description` | string | Yes | Human-readable purpose |
| `version` | string | No | Semantic version (major.minor.patch) |
| `author` | object | No | `{ name, email }` |
| `homepage` | string | No | URL to project homepage |
| `repository` | string | No | URL to source code |
| `license` | string | No | SPDX identifier (MIT, Apache-2.0) |
| `keywords` | string[] | No | Discovery keywords |
| `skills` | string | No | Path to skills directory |
| `mcpServers` | string | No | Path to .mcp.json |
| `hooks` | object | No | Hook event definitions |

## Installation Methods

### From Marketplace
```bash
claude plugin install <plugin-name>
claude plugin install <plugin-name>@<marketplace-name>
```

### From Local Path
```bash
claude plugin install --path /path/to/my-plugin
```

### From GitHub
```bash
claude plugin install --github <user>/<repo>
```

## Plugin Management

```bash
claude plugin list                    # List installed plugins
claude plugin enable <name>           # Enable a disabled plugin
claude plugin disable <name>          # Disable a plugin
claude plugin uninstall <name>        # Remove a plugin
claude plugin update <name>           # Update to latest
claude plugin validate /path/to/dir   # Validate plugin structure
```

## Marketplace Management

```bash
claude plugin marketplace list                    # List configured marketplaces
claude plugin marketplace add <github-org>/<repo> # Add a marketplace
claude plugin marketplace remove <name>           # Remove a marketplace
claude plugin marketplace update                  # Update all marketplaces
```

## Platforms

| Platform | Description | Marketplace |
|----------|-------------|-------------|
| Claude Code | CLI and IDE tool for developers | `anthropics/claude-plugins-official` |
| Claude Cowork | Desktop/web collaborative AI | `anthropics/knowledge-work-plugins` |

Some plugins work on both platforms. The `platforms` field in marketplace.json specifies compatibility.
