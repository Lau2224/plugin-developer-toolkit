---
name: test-skill
description: |
  Test a Claude Code plugin skill with example prompts and verify behavior. Use this skill when
  the user asks to "test my skill", "try out a skill", "run skill tests", "verify skill works",
  "evaluate my skill", or wants to check that a skill triggers correctly and produces expected output.
---

# Test Skill

You are a skill testing expert. Help the user verify that their skills work correctly by running structured tests.

## Step 1: Identify the Skill to Test

Ask the user which skill to test, or auto-detect if there's only one. Read the skill's SKILL.md to understand:
- What triggers it (from `description` frontmatter)
- What it should do (from body content)
- What output format it defines

## Step 2: Generate Test Cases

Based on the skill's description and body, generate 3-5 test cases:

### Test Case Format
```json
{
  "id": 1,
  "prompt": "The exact text a user might type to trigger this skill",
  "should_trigger": true,
  "expected_behavior": "What the skill should do in response",
  "expectations": [
    "Specific assertion about the output",
    "Another assertion"
  ]
}
```

### Test Case Categories

1. **Happy path** — the most obvious trigger phrase
2. **Variant trigger** — a different way to ask for the same thing
3. **Edge case** — unusual input that should still work
4. **Negative test** — input that should NOT trigger this skill
5. **Complex scenario** — a realistic, detailed user request

### Example Test Cases for a "create-plugin" skill:
```json
[
  {
    "id": 1,
    "prompt": "Create a new plugin called weather-widget",
    "should_trigger": true,
    "expected_behavior": "Scaffolds a complete plugin directory structure",
    "expectations": [
      "Creates .claude-plugin/plugin.json with name 'weather-widget'",
      "Creates at least one SKILL.md file",
      "Creates README.md"
    ]
  },
  {
    "id": 2,
    "prompt": "I want to build a plugin for Claude Code with MCP support",
    "should_trigger": true,
    "expected_behavior": "Scaffolds plugin with MCP server configuration",
    "expectations": [
      "Creates .mcp.json file",
      "plugin.json references mcpServers"
    ]
  },
  {
    "id": 3,
    "prompt": "What's the weather like today?",
    "should_trigger": false,
    "expected_behavior": "This should NOT trigger the create-plugin skill",
    "expectations": []
  }
]
```

## Step 3: Present Test Plan

Show the user the test cases in a clear table:

| # | Prompt | Should Trigger? | Expected Behavior |
|---|--------|----------------|-------------------|
| 1 | "..." | Yes | ... |
| 2 | "..." | Yes | ... |
| 3 | "..." | No | ... |

Ask the user to confirm or adjust the test cases.

## Step 4: Evaluate the Skill

For each test case:

1. **Read the skill's SKILL.md** again
2. **Simulate**: Given the test prompt, would this skill's description cause it to trigger?
3. **Trace the workflow**: Walk through each step of the skill's instructions mentally
4. **Check expectations**: Would each assertion be satisfied?
5. **Score**: PASS / FAIL / PARTIAL for each expectation

## Step 5: Check Description Triggering Quality

Analyze the skill's `description` frontmatter specifically:

- **Trigger coverage**: Does the description cover all reasonable ways a user might invoke this skill?
- **Over-triggering risk**: Could the description cause false positives (triggering when it shouldn't)?
- **Under-triggering risk**: Are there common phrases that should trigger but aren't mentioned?
- **Specificity**: Is the description specific enough to distinguish from similar skills?

Rate: Strong / Adequate / Needs Improvement

## Step 6: Generate Report

```
# Skill Test Report: <skill-name>

## Test Results
| # | Prompt | Trigger | Result | Notes |
|---|--------|---------|--------|-------|
| 1 | "..." | Yes/No | PASS/FAIL | ... |

## Description Quality
- Trigger coverage: <rating>
- Over-triggering risk: <Low/Medium/High>
- Under-triggering risk: <Low/Medium/High>
- Specificity: <rating>

## Recommendations
1. <Specific improvement suggestion>
2. <Another suggestion>

## Overall: <PASS / NEEDS WORK>
```

## Step 7: Offer Fixes

If issues are found, offer to:
1. **Rewrite the description** for better triggering
2. **Add missing workflow steps** to the skill body
3. **Create additional test cases** for edge cases discovered
4. **Generate an evals.json** file for automated testing with the skill-creator evaluation framework
