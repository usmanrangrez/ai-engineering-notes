## What it is and why it matters
Adding more agents does **not** automatically make an AI system smarter — it adds extra LLM hops, latency, token spend, and coordination failure modes. Before designing a multi-agent system, start with the honest production split:

::: concept Plain-English Production Reality (~70–80% vs. ~20–30%)
- **~70–80% of real production systems** should stay a **single well-prompted agent** or a **fixed deterministic LangGraph workflow** (sequential, conditional, parallel, or `Send` map-reduce). One model with 3–8 clear tools is faster, cheaper, easier to trace, and far less fragile.
- **~20–30% of production systems** genuinely justify **multi-agent orchestration** — specifically when a single agent hits hard structural limits:
  1. **Context pollution:** Heavy intermediate tool dumps (hundreds of lines of invoice ledgers, SQL rows, or retrieved docs) crowd out instructions and degrade reasoning on unrelated tasks.
  2. **Tool-set overload:** Giving one model 15–30 overlapping tools across different departments causes wrong tool picks and conflicting system-prompt rules.
  3. **Independent domain ownership or multi-turn handoffs:** Billing, warranty, or security workflows need separate prompts, tool permissions, or direct multi-turn dialogue with the user.
:::

When you *do* cross that threshold, you need two architectural tools — plus a hard runtime brake:
1. **Subagents (Supervisor wrapping specialists as `@tool`s):** A central supervisor stays in charge of the user conversation and calls isolated specialist agents like ordinary tools. Each specialist burns through its own noisy tool calls in a private message window and returns **only a short final summary** (a **context firewall**).
2. **Stateful Handoffs (`Command.PARENT` + `active_agent`):** A triage agent transfers live control to a specialist node in the parent graph and updates `active_agent` in checkpointed state, so subsequent user turns route **directly** to the active specialist with `0` extra triage calls.
3. **Loop Guards (`recursion_limit` + `GraphRecursionError`):** A hard step budget that catches circular handoffs (`billing <-> warranty`) and degrades cleanly to human escalation instead of burning API credits forever.

::: mental-model Why archived `langgraph-supervisor` was replaced
Earlier tutorials installed a separate wrapper package called `langgraph-supervisor`. That package is now **archived**. In modern LangChain `v1` (`langchain 1.6.0` + `langgraph 1.3.3`), you do **not** need a third-party supervisor library:
- **Subagents / Supervisor** are built directly with `from langchain.agents import create_agent` and standard `@tool` wrappers around specialist agents.
- **Stateful Handoffs** are built directly with LangGraph's `StateGraph`, `ToolRuntime`, and `Command(goto=..., update=..., graph=Command.PARENT)`.
- Keeping orchestration on first-party primitives means full control over state isolation, streaming, guardrails middleware, and checkpointers without black-box wrappers.
:::

## Interactive architecture walkthrough

Compare all three verified orchestration mechanisms from this chapter's live labs — context isolation in Subagents, multi-turn `Command.PARENT` Handoffs, and `GraphRecursionError` loop protection:

::: visual supervisor-orchestration | Interactive comparison of Subagents (@tool context firewall), Command.PARENT Handoffs, and recursion_limit loop guard

## First-principles theory: Subagents vs. Handoffs vs. Loop Guards

### 1. Pattern A — Subagents (Supervisor-as-Tools)
In the **Subagents** pattern, the user only ever talks to the **Supervisor**. Each specialist (`billing_agent`, `warranty_agent`) is compiled as its own independent `create_agent(...)` instance and wrapped inside a plain Python `@tool` function given to the supervisor.

Why this works so well for multi-part requests:
- **Context firewall:** When `billing_agent` calls `lookup_invoice_dump('ORD-42')` (an `866`-character raw ledger) and `issue_refund('ORD-42', amount=80)`, all `6` of its internal messages stay trapped inside the tool function's local variable. The `@tool` returns only `result["messages"][-1].content` (`30` characters: `'Refund processed, ref ID RF-9.'`).
- **Focused tool surfaces:** `billing_agent` only sees billing tools; `warranty_agent` only sees warranty tools; `supervisor_agent` only sees two clean specialist tools (`ask_billing`, `ask_warranty`).
- **Unified final answer:** If a customer asks one message with *two* questions (refund + warranty coverage), the supervisor can call both specialists and combine their compact summaries into one cohesive reply.

### 2. Pattern B — Stateful Handoffs (`Command.PARENT`)
Sometimes you do **not** want a supervisor relaying every follow-up turn back and forth. Suppose a customer says *"I was charged twice"*, and the billing specialist needs to ask for the last 4 digits of their card and run a multi-turn troubleshooting flow.

In the **Handoffs** pattern:
1. Parent state extends `MessagesState` with a routing field: `active_agent: str` (default `"triage"`).
2. An entry router (`route_by_active_agent`) inspects `state.get("active_agent", "triage")` at `START` and sends the turn directly to whichever specialist currently owns the conversation.
3. Inside `triage_agent`, a handoff tool (`transfer_to_billing(runtime: ToolRuntime)`) returns a `Command` targeting the **parent graph** (`graph=Command.PARENT`):
   - `goto="billing"` — immediately transfers execution to the `billing` node in the parent graph.
   - `update={"active_agent": "billing", "messages": [last_ai, transfer_msg]}` — persists the new owner in the checkpointer *and* appends a valid AI+Tool message pair to parent history.
4. On **Turn 2** (`"The last 4 digits are 4242."`), the checkpointer restores `active_agent == "billing"`, so the router sends the message straight to `billing` with **`0` Triage LLM calls**.

::: warning The `[last_ai, transfer_msg]` pairing rule for `Command.PARENT`
When a handoff tool runs inside a nested `create_agent` subgraph and jumps out via `graph=Command.PARENT`, the parent graph's `messages` list does **not** automatically contain the triage agent's `AIMessage(tool_calls=[...])` yet — because `Command.PARENT` exits the subgraph before the subgraph returns its final state!

If you only put `[transfer_msg]` (`ToolMessage`) into `update={"messages": ...}`, the next LLM (`billing`) receives an **orphan `ToolMessage`** with no preceding `AIMessage` declaring that `tool_call_id` — which causes chat-completion APIs (Groq, OpenAI, Anthropic) to reject the request with a 400 error.

**Rule:** Always read `last_ai = runtime.state["messages"][-1]` (the `AIMessage` that triggered the handoff tool) and build `transfer_msg = ToolMessage(content="...", tool_call_id=runtime.tool_call_id)`, then update the parent graph with **`"messages": [last_ai, transfer_msg]`** together as an atomic pair.
:::

### 3. Pattern decision table

| Dimension | Single Agent / Fixed Workflow | Subagents (`@tool` Supervisor) | Stateful Handoffs (`Command.PARENT`) |
| --- | --- | --- | --- |
| **Share of production apps** | **~70–80%** (default starting point) | **~15–20%** (most common multi-agent) | **~5–10%** (multi-turn specialist ownership) |
| **Who talks to the user?** | The single agent | Always the central Supervisor | Whichever specialist owns `active_agent` |
| **Intermediate tool noise** | Stays in main context | **Isolated** inside each subagent (context firewall) | Shared or explicitly projected across parent `messages` |
| **Multi-part single turn** | Handles directly if tools are small | **Strong** — supervisor calls multiple specialists and merges | Awkward — only one active specialist owns the turn |
| **Multi-turn follow-up cost** | 1 agent per turn | Re-enters supervisor on every turn | **0 router calls** on follow-up turns (`active_agent` persists) |

### 4. Loop Guards (`recursion_limit` + `GraphRecursionError`)
Whenever agents can delegate or hand off to each other, a misconfigured prompt or ambiguous ticket can create a **ping-pong loop** (`billing -> warranty -> billing -> warranty ...`). LangGraph's default `recursion_limit` is `25` super-steps — far too high if each hop makes LLM calls.

Always wrap multi-agent invocations with:
1. A tight, explicit **`config={"recursion_limit": N}`** sized to the maximum legitimate hops for that workflow.
2. A **`try / except GraphRecursionError:`** block (from `langgraph.errors`) that logs the loop and returns a safe deterministic fallback (such as escalating to a human agent) instead of crashing the user request with an unhandled traceback.

## Annotated code walkthrough

### 1. Subagents with Context Firewall (`36a_supervisor_subagents.py`)
```python
from langchain.agents import create_agent
from langchain_core.tools import tool

# Specialist 1: billing_agent owns heavy ledger + refund tools privately
billing_agent = create_agent(
    model=llm,
    tools=[lookup_invoice_dump, issue_refund],
    system_prompt="You are a billing specialist. Return ONLY a short confirmation with the ref ID.",
)

# Specialist 2: warranty_agent owns policy lookup privately
warranty_agent = create_agent(
    model=llm,
    tools=[lookup_warranty_policy],
    system_prompt="You are a warranty specialist. Answer in one concise sentence.",
)


@tool
def ask_billing(request: str) -> str:
    """Delegate invoice lookups and refunds to the billing specialist."""
    result = billing_agent.invoke({"messages": [{"role": "user", "content": request}]})
    # Context firewall: 6 internal messages (including 866-char dump) collapse to 1 short string
    return result["messages"][-1].content


@tool
def ask_warranty(request: str) -> str:
    """Delegate warranty coverage questions to the warranty specialist."""
    result = warranty_agent.invoke({"messages": [{"role": "user", "content": request}]})
    return result["messages"][-1].content


supervisor_agent = create_agent(
    model=llm,
    tools=[ask_billing, ask_warranty],
    system_prompt="You are a customer support supervisor. Delegate to specialists and combine their answers clearly.",
)
```

### 2. Stateful Handoffs via `Command.PARENT` (`36b_handoffs_command.py`)
```python
from langchain.agents import create_agent
from langchain.tools import ToolRuntime
from langchain_core.messages import ToolMessage
from langchain_core.tools import tool
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, MessagesState, StateGraph
from langgraph.types import Command


class SupportState(MessagesState):
    active_agent: str


@tool
def transfer_to_billing(runtime: ToolRuntime) -> Command:
    """Hand the conversation directly to the billing specialist."""
    last_ai = runtime.state["messages"][-1]
    transfer_msg = ToolMessage(
        content="Transferred to billing specialist.",
        tool_call_id=runtime.tool_call_id,
    )
    return Command(
        goto="billing",
        update={
            "active_agent": "billing",
            # Atomic pair: parent state gets BOTH the tool call AIMessage and its ToolMessage
            "messages": [last_ai, transfer_msg],
        },
        graph=Command.PARENT,
    )


def route_by_active_agent(state: SupportState) -> str:
    active = state.get("active_agent") or "triage"
    print(f"[ROUTER] active_agent={active!r}")
    return active


builder = StateGraph(SupportState)
builder.add_node("triage", triage_agent)
builder.add_node("billing", billing_agent)
builder.add_conditional_edges(START, route_by_active_agent, {"triage": "triage", "billing": "billing"})
builder.add_edge("triage", END)
builder.add_edge("billing", END)
graph = builder.compile(checkpointer=InMemorySaver())
```

### 3. Bounded Loop Guard (`36c_loop_guard.py`)
```python
from langgraph.errors import GraphRecursionError

try:
    result = ping_pong_graph.invoke(
        {"ticket": "Billing vs warranty dispute", "hops": 0},
        config={"recursion_limit": 4},
    )
    reply = result["reply"]
except GraphRecursionError:
    print("[GUARD TRIGGERED] Stopped ping-pong loop after 4 steps!")
    reply = "Escalating your ticket to a human agent."
print(f"FALLBACK REPLY: {reply}")
```

## Historical learner lab record
Environment: `<PROJECT_ROOT>/support_ticket/` · Python `3.14.4` · `langchain==1.6.0` · `langgraph==1.3.3` · Groq `openai/gpt-oss-120b` (`reasoning_effort="low"`). All checks and scripts below were executed live by the learner.

### 0. Environment & API Check
- `from langchain.agents import create_agent` succeeded cleanly on `langchain 1.6.0`.
- Checking `langgraph.__version__` raised **`AttributeError: module 'langgraph' has no attribute '__version__'`**; using Python's standard **`importlib.metadata.version("langgraph")`** confirmed **`1.3.3`**.

### 1. `36a_supervisor_subagents.py` — Layer 1 (Standalone Specialist) vs. Layer 2 (Supervisor Context Firewall)

**Layer 1 (standalone `billing_agent`):** Called `lookup_invoice_dump('ORD-42')` + `issue_refund('ORD-42', amount=80)` and finished with **6 messages** in state:

| Index | Message type | Character length | What happened |
| --- | --- | --- | --- |
| `[0]` | `HumanMessage` | `37 chars` | User refund request |
| `[1]` | `AIMessage` | `0 chars` | Tool call: `lookup_invoice_dump('ORD-42')` |
| `[2]` | `ToolMessage` | **`866 chars`** | Raw verbose invoice ledger dump |
| `[3]` | `AIMessage` | `0 chars` | Tool call: `issue_refund('ORD-42', amount=80)` |
| `[4]` | `ToolMessage` | `45 chars` | Refund confirmation payload |
| `[5]` | `AIMessage` | **`30 chars`** | `FINAL REPLY: Refund processed, ref ID RF-9.` |

**Layer 2 (`supervisor_agent` wrapping `billing_agent` and `warranty_agent` as `@tool`s):**
- **Billing subagent:** Executed **`6` internal messages** (including the `866`-char invoice dump) -> returned **only `30` chars** (`'Refund processed, ref ID RF-9.'`) to the supervisor.
- **Warranty subagent:** Executed **`4` internal messages** -> returned **only `64` chars** (`'Yes, the warranty covers a damaged replacement within 12 months.'`) to the supervisor.
- **Supervisor final state:** Ended with **`6` clean messages** sized **`84`, `0`, `30`, `0`, `64`, `248` chars** — proving the raw `866`-char invoice ledger and warranty boilerplate stayed completely isolated behind the `@tool` context firewall.

### 2. `36b_handoffs_command.py` — Stateful Multi-Turn Handoff (`thread_id="handoff-demo-1"`)
Graph compiled with `SupportState(MessagesState)` (`active_agent: str`), `transfer_to_billing(runtime: ToolRuntime)` returning `Command(goto="billing", update={"active_agent": "billing", "messages": [last_ai, transfer_msg]}, graph=Command.PARENT)`, and `InMemorySaver`:

| Turn | User input | Verified live trace | Key proof |
| --- | --- | --- | --- |
| **Turn 1** | Duplicate-charge complaint | `[ROUTER] active_agent='triage'` -> `[TRIAGE -> BILLING] Command.PARENT handoff!` -> Billing asked directly for the last 4 digits | Control jumped from `triage` to `billing` in one invocation and saved `active_agent='billing'` |
| **Turn 2** | `"The last 4 digits are 4242."` | `[ROUTER] active_agent='billing'` -> `[BILLING TOOL] refund_duplicate_charge(last4='4242')` -> `'Your duplicate charge has been refunded.'` | **`0` Triage calls on Turn 2** — checkpointer routed straight to `billing` |

### 3. `36c_loop_guard.py` — Deterministic Ping-Pong Loop & Graceful Escalation
Deterministic `billing <-> warranty` ping-pong graph invoked with `config={"recursion_limit": 4}` wrapped in `except GraphRecursionError:`:
- Printed **`[HOP 1]`**, **`[HOP 2]`**, **`[HOP 3]`**, **`[HOP 4]`**.
- Caught `GraphRecursionError` cleanly (no traceback) and printed:
  - **`[GUARD TRIGGERED] Stopped ping-pong loop after 4 steps!`**
  - **`FALLBACK REPLY: Escalating your ticket to a human agent.`**

## Mistakes and fixes
- **Reading `langgraph.__version__`:** Raised `AttributeError: module 'langgraph' has no attribute '__version__'` on `langgraph 1.3.3`. **Fix:** Use standard-library `importlib.metadata.version("langgraph")` for reliable version checks across modern Python packages.
- **Returning only `[transfer_msg]` in a `Command.PARENT` handoff:** Leaves an orphan `ToolMessage` in parent `messages` without its matching `AIMessage(tool_calls=...)`, causing LLM provider 400 validation errors on the next node. **Fix:** Always pair `[last_ai, transfer_msg]` where `last_ai = runtime.state["messages"][-1]` and `transfer_msg = ToolMessage(..., tool_call_id=runtime.tool_call_id)`.
- **Installing archived `langgraph-supervisor`:** Older tutorials reference `langgraph-supervisor`, which is archived. **Fix:** Use first-party LangChain `v1` `create_agent` + `@tool` wrappers for Supervisor/Subagents and LangGraph `Command.PARENT` for stateful Handoffs.
- **Leaving default `recursion_limit=25` unhandled on multi-agent graphs:** A circular delegation can silently rack up 25 LLM hops and then crash with an unhandled exception. **Fix:** Pass a tight `config={"recursion_limit": N}` and catch `GraphRecursionError` to escalate cleanly to a human fallback.
- **Jumping to multi-agent architecture too early:** Splitting a 4-tool workflow into 3 agents triples latency and introduces handoff bugs for zero quality gain. **Fix:** Stay on a single agent or fixed workflow until you measurably hit context bloat, tool-set conflict, or distinct multi-turn ownership.

## In production
::: tip Production Multi-Agent Checklist
1. **Earn the complexity:** Start with a single agent or fixed workflow (~70–80% of production apps). Promote to multi-agent only when context pollution, tool overload, or domain ownership justifies the extra hops.
2. **Default to Subagents (`@tool`) first:** When you need multi-agent, wrapping specialists as `@tool`s gives you a clean context firewall (`866`-char dumps stay private) and a single user-facing voice.
3. **Use `Command.PARENT` Handoffs for multi-turn ownership:** When a specialist needs multi-turn follow-ups without re-running triage on every turn, persist `active_agent` in a checkpointer (`SqliteSaver` / Postgres) and always emit `[last_ai, transfer_msg]`.
4. **Always bound loops and handle `GraphRecursionError`:** Set an explicit `recursion_limit` per workflow and escalate gracefully to a human queue when hit.
5. **Trace every layer:** Pair multi-agent runs with LangSmith (Ch. `19`) and guardrails middleware (Ch. `35`) so you can inspect internal subagent traces and cap sensitive specialist tools.
:::

## Interview questions

::: question When should you build a multi-agent system instead of a single agent or fixed workflow?
Most production systems (~70–80%) perform better as a single agent or fixed deterministic workflow because extra agents add LLM latency, token overhead, and handoff fragility. Move to multi-agent (~20–30%) only when you hit concrete boundaries: heavy intermediate tool outputs polluting the main context window, 15+ overlapping tools confusing one model, or independent domain teams/workflows that require isolated prompts, permissions, or multi-turn specialist ownership.
:::

::: question What is the "context firewall" in the Subagents (Supervisor-as-Tools) pattern?
Each specialist is compiled as its own `create_agent` and invoked inside a `@tool` function called by the supervisor. All noisy intermediate tool calls and payloads (like an `866`-char raw invoice dump across `6` internal messages) stay inside the specialist's local state, and only the compact final reply (`30` chars) is returned to the supervisor's `messages` history.
:::

::: question When would you pick Stateful Handoffs (`Command.PARENT`) over Subagents (`@tool`)?
Pick **Subagents** when a single user request spans multiple specialists (e.g., refund + warranty check) and you want one central supervisor to synthesize a unified reply. Pick **Stateful Handoffs** when one specialist needs to take direct, multi-turn ownership of the conversation (e.g., asking follow-up verification questions) so Turn 2+ routes directly to `active_agent` via the checkpointer with `0` extra triage calls.
:::

::: question Why must a `Command.PARENT` handoff tool update parent `messages` with `[last_ai, transfer_msg]` instead of just `[transfer_msg]`?
Because `Command(graph=Command.PARENT)` exits the nested triage agent immediately before the subgraph writes its own messages back to the parent. Chat-completion APIs require every `ToolMessage` to be immediately preceded by the `AIMessage` whose `tool_calls` entry created its `tool_call_id`. Passing `[last_ai, transfer_msg]` preserves a valid message sequence for the receiving specialist LLM.
:::

::: question How do you prevent infinite ping-pong loops between agents in LangGraph?
Pass a tight step budget via `config={"recursion_limit": N}` on `invoke()`/`stream()`, wrap the call in `try / except GraphRecursionError:`, and degrade cleanly to a deterministic fallback (such as escalating the ticket to a human agent) instead of letting agents bounce indefinitely or crashing the request.
:::

## References
- [LangChain Multi-Agent Overview](https://docs.langchain.com/oss/python/langchain/multi-agent)
- [LangChain Subagents Pattern](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents)
- [LangChain Handoffs Pattern](https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs)
- [LangGraph Graph API — Command & recursion_limit](https://docs.langchain.com/oss/python/langgraph/graph-api)
- [Course repository](https://github.com/entbappy/Complete-Agentic-AI-Course)
