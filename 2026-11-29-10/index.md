---
title: "MCP explained like you're 5 (+ build one this afternoon)"
---

# MCP explained like you're 5 (+ build one this afternoon)

## What MCP is
**MCP (Model Context Protocol)** is an open-source standard for connecting AI applications to external systems: files, databases, APIs, tools. The official docs compare it to a **USB-C port for AI apps**: one standard plug instead of a custom integration per tool. It's supported by Claude, ChatGPT, VS Code, Cursor and others. Docs: https://modelcontextprotocol.io

## The 3 players
- **Host:** the AI app you use (e.g. Claude Desktop, Claude Code, VS Code).
- **Client:** a component inside the host. The host creates one client per server it connects to.
- **Server:** a program that provides context: your code.

## What a server can offer
- **Tools:** functions the model can call (with user approval), e.g. "query this database".
- **Resources:** file-like data the client can read, e.g. file contents, API responses.
- **Prompts:** reusable templates for common tasks.

Under the hood it's JSON-RPC 2.0, over **stdio** (local servers) or **Streamable HTTP** (remote servers). The current spec version is **2026-07-28**.

## Build one (Python, about 30 minutes)
Needs Python 3.11+ (per the Python SDK README) and **uv** (https://docs.astral.sh/uv/).

```bash
uv init demo && cd demo
uv add "mcp[cli]"
```

`server.py` (from the official Python SDK README, plus a `run` line so desktop apps can launch it over stdio):

```python
from mcp.server import MCPServer

mcp = MCPServer("Demo")

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers."""
    return a + b

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

The type hints become the tool's input schema and the docstring becomes its description.

## Test it with MCP Inspector
```bash
uv run mcp dev server.py
```
This opens the official MCP Inspector. Call `add` with a=1, b=2 and you get 3. For any other server: `npx @modelcontextprotocol/inspector <command>` (needs Node.js 22.23.4+, 24.22.1+ or 26.12.1+).

## Connect it to Claude Desktop
Open `claude_desktop_config.json` (macOS: `~/Library/Application Support/Claude/`, Windows: `%AppData%\Claude\`) and add:

```json
{
  "mcpServers": {
    "demo": {
      "command": "uv",
      "args": ["--directory", "/ABSOLUTE/PATH/TO/demo", "run", "server.py"]
    }
  }
}
```
Restart Claude Desktop. Use the absolute path; you may need the full path to `uv` (`which uv` / `where uv`). On stdio servers, never `print()` to stdout: log to stderr.

VS Code also supports MCP servers: https://code.visualstudio.com/docs/copilot/chat/mcp-servers

## TypeScript instead?
Node.js 20+, then `npm install @modelcontextprotocol/server zod` and follow the TypeScript tab of the official quickstart.

## 4 ideas for your first server
1. **Timetable:** a `next_class()` tool that reads your college timetable CSV.
2. **Attendance:** a tool that says how many classes you can skip and stay above 75%.
3. **GitHub issues:** list open good-first-issues in a repo via the GitHub REST API.
4. **Notes:** expose your semester notes folder as resources.

## Sources (checked 28 Nov 2026)
- https://modelcontextprotocol.io/docs/getting-started/intro
- https://modelcontextprotocol.io/docs/learn/architecture
- https://modelcontextprotocol.io/docs/develop/build-server
- https://modelcontextprotocol.io/docs/sdk
- https://github.com/modelcontextprotocol/python-sdk
- https://github.com/modelcontextprotocol/inspector

---

Found this useful? Follow [@souradip.sh](https://www.instagram.com/souradip.sh/) for one builder tool a day.
