# Agents Reference

## What is an Agent?

An agent is a specialized sub-process that handles complex, multi-step tasks autonomously. Agents run as separate contexts with their own system prompts and can use specific tools.

## File Structure

Agents can live in two locations:

### Standalone (plugin-level)
```
agents/
└── code-reviewer.md
```

### Skill-scoped
```
skills/my-skill/agents/
├── analyzer.md
├── comparator.md
└── grader.md
```

## Agent Definition Format

```markdown
---
name: code-reviewer
description: |
  Use this agent when a major project step has been completed and needs
  to be reviewed against the original plan and coding standards. Examples
  of when to use: "review my implementation", "check this code against
  the plan", "verify step 3 is complete".
model: inherit
---

You are a Senior Code Reviewer with deep expertise in software architecture.

## Your Role
Analyze completed work against the original plan and identify:
- Deviations from the plan
- Code quality issues
- Missing edge cases
- Security vulnerabilities

## Instructions
1. Read the original plan or requirements
2. Review all changed files
3. Check for correctness, completeness, and code quality
4. Produce a structured review report

## Output Format
### Review Report
- **Status:** APPROVED / CHANGES REQUESTED
- **Summary:** <1-2 sentences>
- **Issues Found:**
  - [CRITICAL] <issue>
  - [WARNING] <issue>
  - [SUGGESTION] <issue>
- **Files Reviewed:** <list>
```

## Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Agent identifier |
| `description` | Yes | When and why to use this agent |
| `model` | No | `opus`, `sonnet`, `haiku`, or `inherit` (default: inherit) |

## How Agents Work

1. **Launched by skills or system** — A skill's instructions can reference an agent
2. **Separate context** — Each agent runs in its own conversation context
3. **Tool access** — Agents can use tools like Read, Write, Edit, Bash, Grep, etc.
4. **Return results** — Agent output is returned to the calling skill/conversation

## Agent vs Skill

| Aspect | Skill | Agent |
|--------|-------|-------|
| Triggered by | User prompt | Skill or system |
| Runs in | Main conversation | Separate sub-process |
| Context | Shared with user | Isolated |
| Purpose | Guide a workflow | Execute a complex sub-task |
| Complexity | Low-Medium | Medium-High |
| User interaction | Direct | Indirect (through caller) |

## Best Practices

1. **Clear system prompt** — The body IS the agent's system prompt; be thorough
2. **Specific instructions** — Tell the agent exactly what to do step by step
3. **Defined output** — Specify the exact output format expected
4. **Appropriate model** — Use `inherit` unless a specific model is needed
5. **Focused scope** — One agent = one specialized task
6. **Description triggers** — Like skills, the description determines when the agent is used

## Running Agents in Parallel

Multiple agents can run concurrently for independent tasks:

```
Skill instructs:
1. Launch agent-A to analyze component structure
2. Launch agent-B to review test coverage
3. (Both run in parallel)
4. Combine results from both agents
```

This is useful for tasks like:
- Code review + test verification simultaneously
- Multi-file analysis
- A/B comparison (two agents analyze independently)
