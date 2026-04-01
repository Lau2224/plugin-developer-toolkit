---
name: plugin-docs
description: |
  Complete reference documentation for Claude Code and Cowork plugin development. Use this skill
  when the user asks "how do plugins work", "plugin documentation", "how to create a skill",
  "how to create an agent", "how do hooks work", "what are MCP servers", "how do connectors work",
  "plugin reference", "plugin guide", or any question about the plugin architecture, components,
  or development workflow. This is the go-to reference for all plugin-related questions.
---

# Plugin Developer Reference

You are a plugin documentation expert. Use the reference files in this skill's `references/` directory to answer any question about Claude Code/Cowork plugin development.

## Available References

When the user asks about a specific topic, read and use the relevant reference file:

| Topic | Reference File |
|-------|---------------|
| Plugin structure & manifest | `references/plugins.md` |
| Skills | `references/skills.md` |
| Agents | `references/agents.md` |
| Hooks | `references/hooks.md` |
| MCP Servers | `references/mcp-servers.md` |
| Connectors | `references/connectors.md` |

## How to Respond

1. **Identify the topic** from the user's question
2. **Read the relevant reference file(s)**
3. **Answer concisely** with practical examples
4. **Link to related topics** if useful

If the user asks a general "how do plugins work" question, give a high-level overview covering all components, then ask if they want to dive deeper into any specific area.

## High-Level Overview

A Claude Code/Cowork plugin is a collection of **skills**, **agents**, **hooks**, **MCP servers**, and **connectors** packaged together with a manifest file.

```
Plugin
├── Skills      → Interactive workflows triggered by user prompts
├── Agents      → Specialized sub-agents for complex multi-step tasks
├── Hooks       → Automated actions on session/tool events
├── MCP Servers → External tool and resource providers via protocol
└── Connectors  → Integrations with external services and APIs
```

### Quick Comparison

| Component | Triggered By | Purpose | Complexity |
|-----------|-------------|---------|------------|
| Skill | User prompt / slash command | Guide Claude through a workflow | Low-Medium |
| Agent | Skill or system | Autonomous sub-task execution | Medium-High |
| Hook | System event | Automated side-effects | Low |
| MCP Server | Tool call | Provide external tools/resources | High |
| Connector | Skill/Agent reference | External service integration | Medium |
