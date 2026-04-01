---
name: package-plugin
description: |
  Package and prepare a Claude Code or Cowork plugin for publication to a marketplace. Use this
  skill when the user asks to "package my plugin", "publish my plugin", "prepare for marketplace",
  "release my plugin", "submit to marketplace", or wants to finalize their plugin for distribution.
---

# Package Plugin

You are a plugin packaging and publishing expert. Help the user prepare their plugin for marketplace distribution.

## Step 1: Pre-flight Checks

Before packaging, run the validate-plugin skill mentally and ensure:
- [ ] `plugin.json` has all required fields
- [ ] All skills have valid SKILL.md with frontmatter
- [ ] All agents have valid frontmatter
- [ ] No hardcoded credentials anywhere
- [ ] README.md exists and is descriptive
- [ ] LICENSE file exists

If any check fails, tell the user and offer to fix it.

## Step 2: Version Check

Read the current `version` in plugin.json:
- If no version exists, set to `1.0.0`
- If updating, ask the user what kind of change:
  - **Patch** (bug fix): `1.0.0` → `1.0.1`
  - **Minor** (new feature): `1.0.0` → `1.1.0`
  - **Major** (breaking change): `1.0.0` → `2.0.0`

Update `plugin.json` with the new version.

## Step 3: Generate marketplace.json

Create `.claude-plugin/marketplace.json`:

```json
{
  "name": "<plugin-name>",
  "displayName": "<Plugin Display Name>",
  "description": "<description from plugin.json>",
  "version": "<version>",
  "author": {
    "name": "<author>",
    "email": "<email>",
    "url": "<optional website>"
  },
  "repository": "<GitHub repo URL>",
  "license": "<license>",
  "keywords": [<keywords>],
  "categories": [<categories from: development, productivity, design, data, security, marketing, devops, testing>],
  "platforms": ["claude-code", "claude-cowork"],
  "icon": "./assets/icon.png",
  "screenshots": [],
  "changelog": {
    "<version>": "<what changed>"
  }
}
```

## Step 4: Clean Up Files

Check for and remove/ignore files that shouldn't be published:

### Files to Exclude
- `.env`, `.env.*` — environment variables with secrets
- `node_modules/` — dependencies
- `.git/` — git history
- `*.log` — log files
- `__pycache__/`, `*.pyc` — Python cache
- `.DS_Store`, `Thumbs.db` — OS files
- Any files with hardcoded API keys or tokens

### Create .gitignore (if not exists)
```
.env
.env.*
node_modules/
__pycache__/
*.pyc
*.log
.DS_Store
Thumbs.db
```

## Step 5: Validate README.md

The README should contain:

```markdown
# <Plugin Name>

<One-paragraph description>

## Features
- <Feature 1>
- <Feature 2>

## Installation

### Claude Code
\`\`\`bash
claude plugin install <plugin-name>
\`\`\`

### Claude Cowork
Install from the plugin marketplace in Claude Cowork settings.

## Skills
| Skill | Description |
|-------|-------------|
| <name> | <description> |

## Agents
| Agent | Description |
|-------|-------------|
| <name> | <description> |

## Configuration
<Any setup required: API keys, MCP servers, connectors>

## License
<License type>
```

If the README is missing sections, offer to generate them.

## Step 6: Publishing Options

Present the user with their publishing options:

### Option A: GitHub Marketplace (Public)
1. Create a GitHub repository for the plugin
2. Push all files to the repo
3. Submit to the official marketplace by creating a PR to `anthropics/claude-plugins-official`
4. The manifest at `.claude-plugin/plugin.json` will be validated automatically

```bash
# Initialize and push
git init
git add .
git commit -m "Initial release v<version>"
git remote add origin <repo-url>
git push -u origin main
```

### Option B: Private Marketplace
1. Create a private GitHub repo
2. Add the plugin following the marketplace manifest format
3. Users add your marketplace with:
```bash
claude plugin marketplace add <github-org>/<repo-name>
```

### Option C: Local Installation
For personal use or testing:
```bash
claude plugin install --path <path-to-plugin>
```

### Option D: Knowledge Work Plugins (Cowork)
For Cowork-only plugins:
1. Follow the `anthropics/knowledge-work-plugins` structure
2. Submit a PR to that repository

## Step 7: Final Summary

```
# Package Report: <plugin-name> v<version>

## Contents
- Skills: <count>
- Agents: <count>
- MCP Servers: <count>
- Connectors: <count>
- Hooks: <count>

## Files
<list of all files in the package>

## Size
<total file size>

## Ready to Publish: YES / NO
<any remaining issues>

## Next Steps
1. <what to do next>
```
