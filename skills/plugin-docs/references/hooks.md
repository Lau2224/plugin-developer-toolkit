# Hooks Reference

## What are Hooks?

Hooks are automated actions that execute in response to system events. They run shell commands when specific events occur during a Claude session.

## Hook Events

| Event | When it Fires | Use Case |
|-------|--------------|----------|
| `SessionStart` | Conversation begins | Setup, loading context, initializing tools |
| `PreToolUse` | Before a tool is called | Validation, logging, permission checks |
| `PostToolUse` | After a tool completes | Cleanup, notifications, post-processing |

## Defining Hooks in plugin.json

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PLUGIN_ROOT}/scripts/on-start.sh",
            "async": true
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PLUGIN_ROOT}/scripts/pre-bash.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PLUGIN_ROOT}/scripts/post-write.sh",
            "async": true
          }
        ]
      }
    ]
  }
}
```

## Hook Object Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | Yes | Must be `"command"` |
| `command` | string | Yes | Shell command to execute |
| `async` | boolean | No | Run without blocking (default: false) |

## Event-Specific Fields

### PreToolUse / PostToolUse
| Field | Type | Description |
|-------|------|-------------|
| `matcher` | string | Tool name to match (e.g. `"Bash"`, `"Write"`, `"Edit"`) |

If `matcher` is omitted, the hook fires for ALL tool calls.

## Environment Variables

Hooks have access to these variables:

| Variable | Description |
|----------|-------------|
| `${CLAUDE_PLUGIN_ROOT}` | Absolute path to the plugin directory |

## Examples

### Example 1: Session Initialization
Run a setup script when a conversation starts:
```json
{
  "SessionStart": [
    {
      "hooks": [
        {
          "type": "command",
          "command": "${CLAUDE_PLUGIN_ROOT}/scripts/init.sh",
          "async": true
        }
      ]
    }
  ]
}
```

### Example 2: Pre-commit Validation
Check files before they're written:
```json
{
  "PreToolUse": [
    {
      "matcher": "Write",
      "hooks": [
        {
          "type": "command",
          "command": "${CLAUDE_PLUGIN_ROOT}/scripts/validate-write.sh"
        }
      ]
    }
  ]
}
```

### Example 3: Post-Bash Logging
Log all bash commands after execution:
```json
{
  "PostToolUse": [
    {
      "matcher": "Bash",
      "hooks": [
        {
          "type": "command",
          "command": "${CLAUDE_PLUGIN_ROOT}/scripts/log-bash.sh",
          "async": true
        }
      ]
    }
  ]
}
```

## Best Practices

1. **Use `async: true`** for non-blocking operations (logging, notifications)
2. **Use `async: false`** (default) for validation that must complete before proceeding
3. **Always use `${CLAUDE_PLUGIN_ROOT}`** for portable paths
4. **Keep scripts fast** — synchronous hooks block the conversation
5. **Handle errors gracefully** — a failing hook can block tool usage
6. **Test hooks locally** before publishing
