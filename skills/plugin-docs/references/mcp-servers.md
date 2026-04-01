# MCP Servers Reference

## What is MCP?

MCP (Model Context Protocol) is a standard protocol for providing external tools and resources to Claude. An MCP server exposes tools (functions Claude can call) and resources (data Claude can read) over a standardized interface.

## How MCP Works

```
Claude ←→ MCP Client ←→ MCP Server ←→ External Service
                              │
                         Provides:
                         - Tools (callable functions)
                         - Resources (readable data)
```

## Configuring MCP in a Plugin

Create `.mcp.json` in the plugin root:

```json
{
  "mcpServers": {
    "my-server": {
      "type": "stdio",
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/mcp/server.js"],
      "env": {
        "API_KEY": "${MY_API_KEY}"
      }
    }
  }
}
```

Then reference it in `plugin.json`:
```json
{
  "mcpServers": "./.mcp.json"
}
```

## .mcp.json Schema

```json
{
  "mcpServers": {
    "<server-name>": {
      "type": "stdio",              // Transport type
      "command": "<executable>",     // Command to start the server
      "args": ["<arg1>", "<arg2>"], // Command arguments
      "env": {                       // Environment variables
        "KEY": "value"
      }
    }
  }
}
```

### Server Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | No | Transport: `"stdio"` (default) or `"sse"` |
| `command` | string | Yes | Executable to run |
| `args` | string[] | No | Arguments for the command |
| `env` | object | No | Environment variables |
| `url` | string | Only for SSE | URL for SSE transport |

## Transport Types

### stdio (Standard I/O)
The server communicates via stdin/stdout. Most common for local servers.
```json
{
  "type": "stdio",
  "command": "node",
  "args": ["server.js"]
}
```

### SSE (Server-Sent Events)
The server runs as an HTTP service. Used for remote servers.
```json
{
  "type": "sse",
  "url": "https://my-mcp-server.com/sse"
}
```

## Common MCP Server Examples

### Node.js Server
```json
{
  "mcpServers": {
    "my-tools": {
      "type": "stdio",
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/mcp/index.js"]
    }
  }
}
```

### Python Server
```json
{
  "mcpServers": {
    "my-tools": {
      "type": "stdio",
      "command": "python",
      "args": ["${CLAUDE_PLUGIN_ROOT}/mcp/server.py"]
    }
  }
}
```

### npx Package
```json
{
  "mcpServers": {
    "github": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

## Building an MCP Server

### Minimal Node.js Server

```javascript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new Server({
  name: "my-server",
  version: "1.0.0"
}, {
  capabilities: { tools: {} }
});

// Define a tool
server.setRequestHandler("tools/list", async () => ({
  tools: [{
    name: "my_tool",
    description: "Does something useful",
    inputSchema: {
      type: "object",
      properties: {
        input: { type: "string", description: "The input" }
      },
      required: ["input"]
    }
  }]
}));

// Handle tool calls
server.setRequestHandler("tools/call", async (request) => {
  if (request.params.name === "my_tool") {
    const result = `Processed: ${request.params.arguments.input}`;
    return { content: [{ type: "text", text: result }] };
  }
});

// Start
const transport = new StdioServerTransport();
await server.connect(transport);
```

### Minimal Python Server

```python
from mcp.server import Server
from mcp.server.stdio import stdio_server

app = Server("my-server")

@app.list_tools()
async def list_tools():
    return [{
        "name": "my_tool",
        "description": "Does something useful",
        "inputSchema": {
            "type": "object",
            "properties": {
                "input": {"type": "string"}
            },
            "required": ["input"]
        }
    }]

@app.call_tool()
async def call_tool(name, arguments):
    if name == "my_tool":
        return f"Processed: {arguments['input']}"

async def main():
    async with stdio_server() as (read, write):
        await app.run(read, write)

import asyncio
asyncio.run(main())
```

## Tools vs Resources

| Aspect | Tools | Resources |
|--------|-------|-----------|
| Purpose | Actions Claude can perform | Data Claude can read |
| Direction | Claude → Server | Server → Claude |
| Examples | Send email, query DB | List of files, config values |
| Schema | Input/output JSON Schema | URI-based access |

## Best Practices

1. **Use `${CLAUDE_PLUGIN_ROOT}`** for all file paths
2. **Never hardcode secrets** — use environment variables
3. **Provide clear tool descriptions** — Claude uses these to decide when to call tools
4. **Define input schemas** — helps Claude provide correct arguments
5. **Handle errors gracefully** — return error messages, don't crash
6. **Keep servers lightweight** — they run for the entire session
