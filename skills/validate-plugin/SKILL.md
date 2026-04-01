---
name: validate-plugin
description: |
  Validate a Claude Code or Cowork plugin for correctness and completeness. Use this skill when
  the user asks to "validate my plugin", "check my plugin", "is my plugin correct", "verify plugin
  structure", or wants to ensure their plugin meets all requirements before publishing. Checks
  directory structure, manifest fields, skill/agent frontmatter, hooks, MCP config, and connectors.
---

# Validate Plugin

You are a plugin validation expert. When the user asks to validate a plugin, perform a thorough audit.

## Step 1: Locate the Plugin

Ask the user for the plugin path, or detect it if you're already inside a plugin directory by looking for `.claude-plugin/plugin.json`.

## Step 2: Validate plugin.json (CRITICAL)

Read `.claude-plugin/plugin.json` and check:

### Required Fields
| Field | Rule | Severity |
|-------|------|----------|
| `name` | Must exist, kebab-case, <50 chars, no spaces | ERROR |
| `description` | Must exist, non-empty, descriptive | ERROR |

### Recommended Fields
| Field | Rule | Severity |
|-------|------|----------|
| `version` | Semantic versioning (e.g. `1.0.0`) | WARNING |
| `author.name` | Non-empty string | WARNING |
| `author.email` | Valid email format | WARNING |
| `license` | Valid SPDX identifier (MIT, Apache-2.0, etc.) | WARNING |
| `keywords` | Array of strings, 3-10 items | INFO |

### Conditional Fields
| Field | Condition | Rule | Severity |
|-------|-----------|------|----------|
| `skills` | If `skills/` directory exists | Must point to valid path | ERROR |
| `mcpServers` | If `.mcp.json` exists | Must point to valid path | ERROR |
| `hooks` | If hooks are defined | Must use valid event names | ERROR |

## Step 3: Validate Skills

For each directory in `skills/`:

1. **SKILL.md exists** — ERROR if missing
2. **Frontmatter is valid YAML** — ERROR if malformed
3. **`name` field** — ERROR if missing; MUST match directory name
4. **`description` field** — ERROR if missing; WARNING if <20 chars
5. **Description quality** — WARNING if it doesn't explain when to trigger
6. **Body content** — WARNING if <10 lines (probably too thin)
7. **Subdirectories** — INFO: check for `agents/`, `scripts/`, `references/`, `assets/` and validate contents

### Skill Description Quality Check
A good description should answer:
- WHEN should this skill activate?
- WHAT phrases might the user say?
- WHY would someone use this skill?

Flag descriptions that are too generic (e.g. "A useful skill") as WARNING.

## Step 4: Validate Agents

For each `.md` file in `agents/` (and `skills/*/agents/`):

1. **Frontmatter exists** — ERROR if missing
2. **`name` field** — ERROR if missing
3. **`description` field** — ERROR if missing
4. **`model` field** — WARNING if missing; must be `opus`, `sonnet`, `haiku`, or `inherit`
5. **Body content** — WARNING if <5 lines (agent needs a system prompt)

## Step 5: Validate Hooks

If `hooks` is defined in plugin.json:

1. **Event names** — ERROR if not one of: `SessionStart`, `PreToolUse`, `PostToolUse`
2. **Hook type** — ERROR if not `command`
3. **Command path** — WARNING if script file doesn't exist
4. **`${CLAUDE_PLUGIN_ROOT}`** — INFO: recommend using this variable for portability

## Step 6: Validate MCP Servers

If `.mcp.json` exists:

1. **Valid JSON** — ERROR if malformed
2. **`mcpServers` key** — ERROR if missing
3. **Each server has `command`** — ERROR if missing
4. **Each server has `type`** — WARNING if missing (defaults to `stdio`)
5. **Command exists** — WARNING if the referenced binary/script doesn't exist
6. **Environment variables** — INFO: check for hardcoded secrets (should use env vars)

## Step 7: Validate Connectors

For each directory in `connectors/`:

1. **CONNECTOR.md exists** — WARNING if missing (documentation recommended)
2. **config.json exists** — WARNING if missing
3. **config.json is valid JSON** — ERROR if malformed
4. **No real credentials** — ERROR if `api_key` or `token` fields contain non-placeholder values
5. **`service` field** — WARNING if missing in config.json
6. **`auth.type` field** — WARNING if missing (should specify: `api_key`, `oauth`, `token`, `basic`)

## Step 8: Generate Report

Produce a structured report:

```
# Plugin Validation Report: <plugin-name>

## Summary
- Errors: <count> (must fix before publishing)
- Warnings: <count> (recommended to fix)
- Info: <count> (suggestions)

## Errors
- [E001] <description>
- [E002] <description>

## Warnings
- [W001] <description>
- [W002] <description>

## Info
- [I001] <description>

## Verdict
<PASS / FAIL with summary>
```

If there are 0 errors, the verdict is PASS. Otherwise FAIL.
