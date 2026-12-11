## What it is and why it matters
Chapter `30` showed how `MCPAdapter` discovers remote and local MCP tools as standard LangChain `StructuredTool` objects. Chapter `31` answers the practical architecture question: **how do you wire those async MCP tools into a real LangGraph `StateGraph` with explicit routing, state updates, and Human-in-the-Loop safety — and when should you use `StateGraph` vs. `create_agent`?**

## First-principles theory: `MCPAdapter` + `StateGraph` + `Command`

### 1. Why `Command(goto=..., update=...)` simplifies MCP routing
In earlier chapters (`06`, `21`, `22`), a node returned a partial state dict and a *separate* conditional edge function inspected state to pick the next node. LangGraph's `Command` object lets a single node **update state AND declare the next node atomically**:

```python
from typing import Literal
from langgraph.types import Command

def router_node(state: AgentState) -> Command[Literal["mcp_tools", "approval", "__end__"]]:
    last_msg = state["messages"][-1]
    if not last_msg.tool_calls:
        return Command(goto="__end__")
    if is_sensitive_mcp_tool(last_msg.tool_calls[0]["name"]):
        return Command(update={"pending_tool": last_msg.tool_calls[0]}, goto="approval")
    return Command(goto="mcp_tools")
```

::: concept Why the `Command[Literal[...]]` return annotation matters
LangGraph inspects the `Literal["mcp_tools", "approval", "__end__"]` type annotation at compile time so graph visualization, static validation, and Studio/LangSmith traces still know every possible outgoing edge even without a separate `add_conditional_edges(...)` call.
:::

### 2. Tracing an MCP tool call with `Command` & `interrupt()` inside `StateGraph`
Step through the 4 frames below to compare a **safe read-only MCP tool** (`docs_search`) against a **sensitive external MCP tool** (`process_file` / write action) gated by `interrupt()`:

::: visual mcp-langgraph-command | Interactive 4-step trace of MCPAdapter tools inside LangGraph StateGraph with Command routing and HITL interrupt()

### 3. `StateGraph` + `Command` vs. `create_agent`: honest production trade-offs

| Dimension | Custom `StateGraph` + `Command` + `interrupt()` | `create_agent` (high-level LangChain wrapper) |
| --- | --- | --- |
| **Setup speed** | Medium — you define state schema, nodes, and routing explicitly. | Fast — pass `model` + `tools` (from `MCPAdapter`) and run in a few lines. |
| **State & routing control** | Full control: custom fields, parallel branches, surgical `Command` routing, custom retry/budget caps. | Standard ReAct loop; customization goes through middleware/hooks rather than arbitrary graph topology. |
| **HITL & guardrails** | Exact placement of `interrupt()` before specific MCP servers or arguments, custom edit/reject state updates. | Good for standard tool-approval middleware, harder when approval changes multi-step graph routing. |
| **When to choose it** | Production workflows with custom state, multi-step policies, parallel branches, or strict audit/HITL gates. | Quick prototypes, internal CLI assistants, or simple single-loop tool-calling chat. |

::: mental-model Async lifecycle rule for MCP in LangGraph
MCP tool calls are **asynchronous** (`await adapter.get_tools()`, `await graph.ainvoke(...)`). Always run MCP-backed graphs via `ainvoke` / `astream` inside an `async def` entrypoint — calling synchronous `.invoke()` on async MCP tools raises `NotImplementedError` or event-loop errors.
:::

## Annotated integration pattern (from `Ch-4_LangGraphMCP`)

```python
from typing import Annotated, Literal, TypedDict
from langchain.mcp import MCPAdapter
from langchain_core.messages import AnyMessage
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import START, StateGraph
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode
from langgraph.types import Command, interrupt


class MCPAgentState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]


SENSITIVE_TOOLS = {"process"}  # Example: gate mutating/file-access MCP tools


async def build_mcp_graph(llm, adapter: MCPAdapter):
    mcp_tools = await adapter.get_tools()
    llm_with_tools = llm.bind_tools(mcp_tools)
    tool_node = ToolNode(mcp_tools)

    async def ask_model(state: MCPAgentState) -> Command[Literal["gate_sensitive", "mcp_tools", "__end__"]]:
        response = await llm_with_tools.ainvoke(state["messages"])
        if not response.tool_calls:
            return Command(update={"messages": [response]}, goto="__end__")

        requested_names = {tc["name"] for tc in response.tool_calls}
        next_node = "gate_sensitive" if (requested_names & SENSITIVE_TOOLS) else "mcp_tools"
        return Command(update={"messages": [response]}, goto=next_node)

    def gate_sensitive(state: MCPAgentState) -> Command[Literal["mcp_tools", "ask_model"]]:
        last_ai = state["messages"][-1]
        decision = interrupt({"pending_tool_calls": last_ai.tool_calls})
        if decision.get("action") == "approve":
            return Command(goto="mcp_tools")
        # On reject, return to model or end with a clear rejection record
        return Command(goto="ask_model")

    builder = StateGraph(MCPAgentState)
    builder.add_node("ask_model", ask_model)
    builder.add_node("gate_sensitive", gate_sensitive)
    builder.add_node("mcp_tools", tool_node)
    builder.add_edge(START, "ask_model")
    builder.add_edge("mcp_tools", "ask_model")
    return builder.compile(checkpointer=InMemorySaver())
```

## Study & evidence status
- **Covered in `Ch-4_LangGraphMCP`:** `MCPAdapter` + LangGraph `StateGraph` + `Command(goto=..., update=...)` + `interrupt()` vs. `create_agent`.
- **Evidence distinction:** Live terminal receipts for `Ch-1` (`stdio` + `MCPAdapter`), `Ch-2` (`Streamable HTTP` + Inspector + multi-server `MCPAdapter`), and `Ch-3` (third-party `uvx` + remote HTTPS `docs.langchain.com/mcp`) are recorded in Chapter `30`. A live terminal execution receipt for `langgraph_mcp_agent.py` was **not logged** before advancing to Chapter `32`; the snippet above is an annotated reference pattern, not a fabricated terminal trace.

## In production
::: tip Production MCP + LangGraph checklist
1. **Use `ainvoke` / `astream` end-to-end:** Keep MCP session I/O non-blocking inside FastAPI or async workers.
2. **Gate by tool name AND server provenance:** External/community MCP servers can change schemas; allowlist approved tools and require `interrupt()` approval for write, payment, or filesystem tools.
3. **Bound tool loops & timeouts:** Combine per-call HTTP/MCP timeouts with an explicit tool-call budget (Chapter `22`) so a flaky remote MCP server cannot stall a user thread.
:::

## Interview questions

::: question When is `Command(goto=..., update=...)` better than `add_conditional_edges`?
When the same node needs to compute both a state update and the routing destination in one place (for example, deciding whether an LLM's requested MCP tool needs HITL approval before calling `ToolNode`). Keeping the update and transition together avoids duplicating parsing logic in a separate router function, and typing the return as `Command[Literal[...]]` preserves static graph structure.
:::

::: question Why should you gate sensitive MCP tools inside the LangGraph Host rather than trusting the remote MCP server alone?
An MCP server may be third-party or shared across multiple clients with different risk tolerances. Putting `interrupt()` inside your LangGraph Host guarantees that *your* application's checkpointer, audit log, and human approval policy run before any external side effect fires.
:::

::: question When would you reach for `create_agent` instead of a hand-wired `StateGraph` with `MCPAdapter`?
Use `create_agent` when a standard single-loop ReAct agent over MCP tools is all you need and fast iteration matters most. Switch to `StateGraph` as soon as you need custom state fields, parallel fan-out, subgraphs, or bespoke HITL/routing rules.
:::

## References
- [LangChain official MCP docs (`MCPAdapter`)](https://docs.langchain.com/oss/python/langchain/mcp)
- [LangGraph `Command` API](https://docs.langchain.com/oss/python/langgraph/use-graph-api#combine-control-flow-and-state-updates-with-command)
- [LangGraph interrupts & HITL](https://docs.langchain.com/oss/python/langgraph/interrupts)
- [Model Context Protocol specification](https://modelcontextprotocol.io/docs/getting-started/intro)
