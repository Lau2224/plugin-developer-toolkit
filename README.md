# Plugin Developer Toolkit

A complete toolkit for building, testing, validating, and publishing Claude Code and Cowork plugins.

## Features

- **create-plugin** — Scaffold a new plugin with full directory structure
- **validate-plugin** — Validate plugin structure, manifest, and all components
- **test-skill** — Test skills with example prompts and evaluate trigger quality
- **package-plugin** — Prepare and package plugins for marketplace publication
- **plugin-docs** — Complete reference for plugins, skills, agents, hooks, MCP servers, and connectors

## Installation

```bash
claude plugin install --path /path/to/plugin-developer-toolkit
```

## Skills

| Skill | Trigger | Description |
|-------|---------|-------------|
| `create-plugin` | "create a plugin", "new plugin", "scaffold plugin" | Generates complete plugin structure |
| `validate-plugin` | "validate my plugin", "check plugin", "verify plugin" | Audits plugin for errors and warnings |
| `test-skill` | "test my skill", "try out skill", "evaluate skill" | Runs structured tests on skills |
| `package-plugin` | "package plugin", "publish plugin", "prepare for marketplace" | Packages for distribution |
| `plugin-docs` | "how do plugins work", "plugin reference", "what are hooks" | Reference documentation |

## Documentation Topics

The `plugin-docs` skill covers:
- Plugin structure and manifest (`plugin.json`)
- Skills (SKILL.md, frontmatter, workflows)
- Agents (sub-agents, system prompts, parallel execution)
- Hooks (SessionStart, PreToolUse, PostToolUse)
- MCP Servers (stdio, SSE, tools, resources)
- Connectors (API integrations, auth types, config templates)

## License

MIT
