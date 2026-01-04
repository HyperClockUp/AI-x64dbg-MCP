# AI-x64dbg-MCP

x64dbg plugin that provides MCP (Model Context Protocol) interface for AI assistants.

## Features

- **MCP Protocol Support**: Exposes x64dbg debugging capabilities via JSON-RPC 2.0 over HTTP
- **Multi-Instance Support**: Automatically coordinates multiple x64dbg instances (x32/x64) through a single router port
- **Comprehensive Tool Set**: 12 tool categories covering all major debugging operations

### Supported Tools

| Category | Description |
|----------|-------------|
| Breakpoint | Set, remove, enable/disable breakpoints |
| Execution | Run, step into, step over, pause, stop |
| Register | Read/write CPU registers |
| Memory | Read/write memory, allocate, protect |
| Disasm | Disassemble instructions at address |
| Symbol | Resolve symbols, get module info |
| Search | Pattern search in memory |
| Trace | Instruction tracing |
| Patch | Patch bytes/instructions in memory |
| Script | Execute x64dbg commands |
| Stack | Stack frame analysis |
| Process | Process and thread information |

## Installation

1. Download the plugin from [Releases](https://github.com/HyperClockUp/AI-x64dbg-MCP/releases)
2. Copy `x64dbg_mcp.dpx64` to `x64dbg/x64/plugins/`
3. Copy `x32dbg_mcp.dpx32` to `x64dbg/x32/plugins/`
4. Restart x64dbg

## Usage

### MCP Endpoint

The plugin starts an HTTP server on port `13333` (configurable via `X64DBG_MCP_PORT` environment variable).

```
POST http://127.0.0.1:13333/mcp
Content-Type: application/json
```

### Example Request

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list"
}
```

### Multi-Instance Mode

When multiple x64dbg instances are running:
- First instance becomes **MASTER** and hosts the router
- Additional instances register as **SLAVE**
- All requests go through the master's router port
- Use `client_id` parameter to target specific instance


### Targeting Specific Instance

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "client_id": "client_2",
    "name": "get_registers",
    "arguments": {}
  }
}
```

### List All Instances

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "instances/list"
}
```

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `X64DBG_MCP_PORT` | `13333` | Router port for MCP requests |

## MCP Client Configuration

### Claude Desktop / Cursor / Kiro

Add to your MCP configuration:

```json
{
  "mcpServers": {
    "x64dbg": {
      "url": "http://127.0.0.1:13333/mcp"
    }
  }
}
```

## License

Proprietary - Binary distribution only.

## Author

[HyperClockUp](https://github.com/HyperClockUp)
