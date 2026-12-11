## What it is and why it matters
In Chapters `21–24`, every `@tool` lived directly inside your agent's Python file. That works for one small script, but breaks down as soon as you have **N agents** (Claude Desktop, Cursor, your LangGraph support bot, DevGuard) that all need access to **M external systems** (GitHub, Postgres, Slack, internal docs, local files). Writing custom tool glue for every pair creates an **`N × M` integration explosion**.

**Model Context Protocol (MCP)** is an open JSON-RPC 2.0 protocol that standardizes how AI applications discover and invoke external tools, resources, and prompts. Each capability is wrapped once as an **MCP Server**, and any **MCP Client** inside an **MCP Host** can discover and call it — turning `N × M` custom connectors into **`N + M`**.

::: concept The 3 MCP roles (do not confuse them)
- **Host:** The user-facing AI application (your LangGraph app, Claude Desktop, IDE) that decides *which* servers to connect to and enforces policies/permissions.
- **Client:** The protocol connector living inside the Host (e.g., `mcp.ClientSession` or LangChain's `MCPAdapter`) that speaks JSON-RPC 2.0 to one or more servers.
- **Server:** A lightweight program (local subprocess or remote HTTP service) that exposes **Tools** (executable actions), **Resources** (read-only data), and **Prompts** (reusable templates).
:::

## First-principles theory: protocol lifecycle & transports

### 1. How a Host, Client, and Server actually talk (JSON-RPC 2.0)
Step through the 4-frame handshake below to see what happens *before* and *during* a single MCP tool call:

::: visual mcp-architecture | Interactive 4-step MCP handshake and tool-call walkthrough (Host, Client, Server, and LLM)

Notice the strict boundary:
1. **The LLM never connects to an MCP server.** Your Host/Client discovers tool schemas via `list_tools` and passes normal JSON tool definitions to the model (`bind_tools`).
2. **Protocol ≠ authorization.** MCP standardizes *how* a tool call travels over the wire; it does not replace business permissions, input validation, or Human-in-the-Loop approval.

### 2. Choosing a transport: `stdio` vs. `Streamable HTTP`
Toggle between local `stdio`, remote `Streamable HTTP`, and multi-server `MCPAdapter` below:

::: visual mcp-transports | Interactive comparison of MCP stdio transport, Streamable HTTP transport, and multi-server MCPAdapter

| Dimension | `stdio` transport | `Streamable HTTP` transport |
| --- | --- | --- |
| **How it runs** | Host spawns server as a local child subprocess (`stdin`/`stdout`). | Server runs as an HTTP/HTTPS service (e.g., `http://127.0.0.1:8000/mcp` or `https://docs.langchain.com/mcp`). |
| **Who can share it** | 1 Host process per subprocess. | Many remote clients concurrently over standard HTTP (`POST /mcp`, optional SSE streaming). |
| **Best for** | Local CLI tools, personal filesystem/dev utilities, `uvx` community servers. | Team/production microservices, SaaS APIs, cloud-hosted documentation or internal gateways. |
| **Critical gotcha** | **Never `print()` debug logs to `stdout`** — `stdout` carries raw JSON-RPC frames; log to `stderr` only. | Requires explicit auth headers (OAuth/API tokens), timeouts, and network error handling. |

::: warning Deprecated package warning: use `langchain[mcp]`, NOT `langchain-mcp-adapters`
The standalone `langchain-mcp-adapters` package (`MultiServerMCPClient`) is **archived/deprecated**. The current official LangChain integration is `langchain[mcp]` with:
```python
from langchain.mcp import MCPAdapter
```
Always install with `uv add "langchain[mcp]"` and verify against the official LangChain MCP docs.
:::

## Annotated code walkthrough (from `Ch-1` to `Ch-3`)

### 1. Building a minimal `FastMCP` server (`stdio` or `streamable-http`)
```python
from fastmcp import FastMCP

mcp = FastMCP("demo-tools")


@mcp.tool
def fetch(query: str) -> str:
    """Fetch a short summary for a topic."""
    return f"Fetched result for: {query}"


@mcp.tool
def process(path: str) -> str:
    """Inspect a file path string."""
    return f"Processed path: {path}"


if __name__ == "__main__":
    # Local subprocess transport (Ch-1):
    # mcp.run(transport="stdio")

    # Networked HTTP transport on http://127.0.0.1:8000/mcp (Ch-2):
    mcp.run(transport="streamable-http", host="127.0.0.1", port=8000)
```

### 2. Raw `mcp` Python client lifecycle (`Ch-1`)
Before using any framework adapter, inspect the raw protocol calls so nothing feels like magic:
```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

server_params = StdioServerParameters(command="uv", args=["run", "python", "server.py"])

async with stdio_client(server_params) as (read_stream, write_stream):
    async with ClientSession(read_stream, write_stream) as session:
        await session.initialize()                  # 1. Protocol handshake
        tools_response = await session.list_tools() # 2. Discover schemas
        result = await session.call_tool("fetch", {"query": "langgraph"})  # 3. Execute
```

### 3. Multi-server unification with official `MCPAdapter` (`Ch-2` & `Ch-3`)
`MCPAdapter` connects to both local `stdio` servers and remote `Streamable HTTP` servers through one config dict and converts every discovered MCP tool into a standard LangChain `StructuredTool`:
```python
from langchain.mcp import MCPAdapter

adapter = MCPAdapter(
    {
        "mcpServers": {
            "local_stdio": {
                "transport": "stdio",
                "command": "uv",
                "args": ["run", "python", "stdio_server.py"],
            },
            "local_http": {
                "transport": "streamable_http",
                "url": "http://127.0.0.1:8000/mcp",
            },
            "langchain_docs": {
                "transport": "streamable_http",
                "url": "https://docs.langchain.com/mcp",
            },
        }
    }
)

tools = await adapter.get_tools()  # list[StructuredTool] ready for bind_tools() or ToolNode()
```

## Historical learner lab record
Environment: `<MCP_PROJECT_ROOT>` · Python `3.14.4` · `fastmcp 4.2.7` · `langchain 1.5.2` (`langchain[mcp]`).

| Lab | What was built & run | Verified live observation |
| --- | --- | --- |
| **`Ch-1_CreateMCP`** | Local `stdio` `FastMCP` server (`fetch`, `process(path: str)`) + raw `mcp` client (`stdio_client`, `ClientSession`, `initialize`, `list_tools`, `call_tool`), then migrated off archived `langchain-mcp-adapters` to `from langchain.mcp import MCPAdapter`. | Handshake, schema discovery, and direct `call_tool` succeeded; `MCPAdapter` loaded the same tools as LangChain `StructuredTool`s. |
| **`Ch-2_StreamableHTTP`** | `FastMCP` server with `transport="streamable-http"` on `http://127.0.0.1:8000/mcp`, inspected in MCP Inspector UI (`npx @modelcontextprotocol/inspector`), then unified with a `stdio` server via multi-server `MCPAdapter({"mcpServers": ...})`. | Inspector discovered and invoked tools interactively; multi-server `MCPAdapter` exposed `4` `StructuredTool`s and completed a live `POST /mcp` call. |
| **`Ch-3_ThirdPartyMCP`** | Connected a community `uvx` server (`duckduckgo-mcp-server`) and a live remote HTTPS MCP server (`https://docs.langchain.com/mcp`). | `duckduckgo-mcp-server` returned a real HTML bot-block gracefully (no crash); `https://docs.langchain.com/mcp` discovered `3` docs tools and returned live `MCPAdapter` documentation. |

## Mistakes and fixes
- **Archived adapter package (`langchain-mcp-adapters` / `MultiServerMCPClient`):** Older tutorials still import `MultiServerMCPClient`. Migrating to official `langchain[mcp]` (`from langchain.mcp import MCPAdapter`) keeps the stack maintained and compatible with Python `3.14`.
- **Treating third-party MCP servers as infallible:** `duckduckgo-mcp-server` hit a live anti-bot HTML page instead of search results. **Rule:** Treat every external MCP tool response as untrusted external I/O — handle error strings, empty results, and timeouts explicitly in your agent.
- **Corrupting `stdio` framing with `print()`:** Printing anything to `stdout` inside a `stdio` MCP server breaks JSON-RPC parsing on the client. Always write server diagnostics to `sys.stderr`.

## In production
::: tip Production MCP checklist
1. **Debug with MCP Inspector first:** Test server schemas and error payloads in `npx @modelcontextprotocol/inspector` before blaming the LLM or LangGraph.
2. **Pin & scope servers:** Only connect the minimum MCP servers an agent needs; every extra tool bloats the system prompt and increases wrong-tool selection.
3. **Never confuse MCP transport with security:** Enforce server-side authentication on `Streamable HTTP`, restrict filesystem/DB scopes, and put HITL approval in front of destructive MCP tools (covered in Chapter `31`).
:::

## Interview questions

::: question What problem does MCP solve, and how is it different from plain LangChain `@tool` functions?
Plain `@tool` functions are local Python functions coupled to one codebase. MCP defines a standard JSON-RPC 2.0 client–server protocol so a capability can be exposed once as a reusable server (`stdio` or `Streamable HTTP`) and discovered dynamically by any compatible host — reducing `N × M` custom integrations to `N + M`.
:::

::: question When should you choose `stdio` vs. `Streamable HTTP` for an MCP server?
Use `stdio` for local single-user developer tools spawned as child processes (zero network setup, local filesystem access). Use `Streamable HTTP` when multiple clients, containers, or cloud services must share one networked server behind authentication and standard HTTP infrastructure.
:::

::: question Why must a `stdio` MCP server never `print()` logs to `stdout`?
In `stdio` transport, `stdout` is the JSON-RPC wire protocol channel between server and client. Any plain-text `print()` output injects non-JSON bytes into the stream and breaks protocol parsing. Logs must go to `stderr`.
:::

## References
- [Model Context Protocol specification & intro](https://modelcontextprotocol.io/docs/getting-started/intro)
- [LangChain official MCP documentation (`MCPAdapter`)](https://docs.langchain.com/oss/python/langchain/mcp)
- [FastMCP documentation](https://gofastmcp.com/)
- [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector)
