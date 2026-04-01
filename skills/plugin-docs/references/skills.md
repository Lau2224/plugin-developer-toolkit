# Skills Reference

## What is a Skill?

A skill is an interactive workflow that Claude follows when triggered by a user prompt or slash command. Skills are defined in `SKILL.md` files with YAML frontmatter.

## File Structure

```
skills/my-skill/
├── SKILL.md           # REQUIRED: main definition
├── agents/            # Optional: sub-agents used by this skill
│   └── analyzer.md
├── scripts/           # Optional: helper scripts (Python, bash)
│   └── helper.py
├── references/        # Optional: additional documentation
│   └── api-guide.md
└── assets/            # Optional: HTML, images, icons
    └── template.html
```

## SKILL.md Format

```markdown
---
name: my-skill
description: |
  When to use this skill. Be specific and list trigger phrases.
  Use this when the user says "create a widget", "new widget",
  "scaffold widget", or wants to generate widget components.
compatibility: ["Python 3.8+"]    # Optional: requirements
model: opus                         # Optional: force model
---

# My Skill Title

## Overview
What this skill does and why.

## Workflow

### Step 1: Gather Input
Ask the user for required information.

### Step 2: Execute
Perform the main action.

### Step 3: Output
Present the results.

## Examples

### Example 1
**User:** "Create a widget called FooBar"
**Result:** Generates FooBar component with tests
```

## Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Must match parent directory name |
| `description` | Yes | Trigger conditions — the most important field |
| `compatibility` | No | System requirements |
| `model` | No | Force model: `opus`, `sonnet`, `haiku` |

## Progressive Disclosure

Skills load in three levels to minimize context usage:

1. **Level 1 (always loaded):** Name + description (~100 words) — used for triggering
2. **Level 2 (on trigger):** Full SKILL.md body — loaded when skill activates
3. **Level 3 (as needed):** Referenced files in scripts/, references/, assets/ — loaded on demand

This means the `description` is critical — it's the ONLY thing Claude sees before deciding to trigger the skill.

## Writing Good Descriptions

### DO
```yaml
description: |
  Generate a complete REST API from a database schema. Use this when the user
  asks to "generate API", "create endpoints", "scaffold REST API", "API from
  schema", "create CRUD endpoints", or wants to automatically build API routes
  from their database models.
```

### DON'T
```yaml
description: "A useful skill for APIs"
```

### Tips
- Be "pushy" — list many trigger phrases
- Include the WHY (what problem it solves)
- Mention specific keywords the user might say
- Distinguish from similar skills

## Writing Good Skill Bodies

- Use **imperative voice**: "Create a file" not "Creating a file"
- **Number your steps** clearly
- **Define output formats** explicitly
- Include **examples** with input/output pairs
- Keep under **500 lines** ideally
- Reference scripts/docs with relative paths

## Invoking Skills

Users can trigger skills two ways:

1. **Natural language** — Claude matches the prompt against skill descriptions
2. **Slash command** — `/skill-name` or `/plugin-name:skill-name`

## Referencing Other Files

From within SKILL.md, reference:
- Agents: `agents/my-agent.md`
- Scripts: `scripts/helper.py`
- References: `references/guide.md`

Claude will read these files on demand when the skill instructions reference them.
