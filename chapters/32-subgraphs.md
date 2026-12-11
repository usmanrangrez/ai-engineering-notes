## What it is and why it matters
As an agentic workflow grows, stuffing every step and temporary scratchpad key (retrieved chunks, retry counters, intermediate audit notes) into one giant flat `ParentState` causes three headaches:
1. **State pollution & key collisions:** internal scratchpad fields leak across unrelated nodes, and two sub-workflows accidentally overwrite the same key.
2. **Poor reuse:** a multi-step policy audit or refund pipeline cannot be dropped into a second application without copying nodes, edges, and state fields by hand.
3. **Harder testing:** you cannot compile and unit-test a multi-step sub-workflow in isolation.

A **subgraph** is simply a compiled LangGraph (`CompiledStateGraph`) nested inside a parent graph so a multi-step workflow executes behind an explicit **state boundary**.

::: concept What `builder.add_node(...)` actually accepts (and when NOT to use `@tool`)
`StateGraph.add_node(name, action)` does not only take Python functions. It accepts three things:
- **A plain Python function** (`def node(state): ...`)
- **A compiled subgraph** (`child_builder.compile()`)
- **Any LangChain `Runnable`** (such as `ToolNode` or a runnable chain)

Do not confuse a subgraph with `@tool`:
- Use **`@tool`** *only* when the **LLM** decides at runtime whether to call a capability and chooses its arguments via `tool_calls`.
- Use a **node or subgraph** when **your application's graph topology** deterministically decides to run a step or multi-step workflow.
:::

## First-principles theory: state boundaries, checkpoints & `Command.PARENT`

Step through all four patterns below to see exactly which keys cross the parent–child boundary, how checkpoints and `interrupt()` replay inside a subgraph, and how `Command.PARENT` short-circuits back to the parent:

::: visual subgraphs-boundaries | Interactive walkthrough comparing Pattern A (Shared Keys), Pattern B (Disjoint Wrapper), Checkpoints & interrupt(), and Command.PARENT

### 1. Pattern A — Shared Keys (`add_node("audit", child_graph)`)
When you pass a compiled subgraph directly to `parent_builder.add_node("audit", child_graph)`, LangGraph enforces a strict **key-intersection boundary**:
- **Entering the subgraph:** only keys declared in *both* `ParentState` and `SubgraphState` are copied in. Parent-private keys (like `customer_tier`) stay invisible to the child.
- **Inside the subgraph:** child nodes freely read and write child-private keys (like `raw_chunks`) across internal steps.
- **Exiting the subgraph:** only keys shared with `ParentState` (like `audit_verdict`) merge back. Child-private keys are automatically stripped so they never pollute the parent.

### 2. Pattern B — Disjoint Wrapper (`def call_child(state: ParentState)`)
When the parent (`user_question`, `final_answer`) and child (`query`, `internal_notes`, `verdict`) share **zero** keys, you invoke the compiled subgraph inside a small wrapper node:
1. Map parent fields into the child's input schema (`{"query": state["user_question"]}`).
2. Run `sub_result = child_graph.invoke(...)` — the wrapper receives the child's full output dict, including internal fields if you need to log or inspect them.
3. Explicitly return only the exact parent key(s) you want (`{"final_answer": sub_result["verdict"]}`).

Because nothing is coupled by shared key names, two teams can rename or extend either schema independently without breaking the other graph.

### 3. Checkpointer inheritance & `interrupt()` inside a subgraph
You compile the checkpointer (`InMemorySaver`, `SqliteSaver`, `PostgresSaver`) **only on the parent graph**. The child subgraph automatically inherits the parent's checkpointer and `thread_id`.
- When a node inside the subgraph calls `interrupt(payload)`, execution pauses cleanly and the **parent** call returns `result["__interrupt__"]`.
- When you later call `parent.invoke(Command(resume=decision), config=config)` with the same `thread_id`:
  - Already-completed subgraph nodes *before* the interrupt (`check_amount`) are **skipped** (loaded from checkpoint).
  - The paused subgraph node (`human_gate`) **replays from line 1**, receives `decision` from `interrupt(...)`, and completes the rest of the workflow.

::: warning `Command(goto=..., update=...)` does NOT require `interrupt()` or a checkpointer
`Command` serves two distinct roles in LangGraph — do not mix them up:
- **Control flow + state update (`Command(goto=..., update=...)`, including `graph=Command.PARENT`):** pure in-run routing. Works **with zero `interrupt()` calls and zero checkpointer**.
- **Waking a paused interrupt (`Command(resume=...)`):** resumes a frozen `interrupt()`. This is the **only** form that requires a checkpointer and `thread_id`.
:::

### 4. Escaping a subgraph early: `Command.PARENT`
Normally, a subgraph runs to its own `END` and hands control back to the parent's next edge. If a child node detects an emergency (for example, a `$5,000` fraud anomaly inside a refund subgraph), it can jump directly to a node in the parent graph and update parent state at the same time:

```python
return Command(
    goto="escalate_fraud",
    update={"alert": "FRAUD_BLOCKED"},
    graph=Command.PARENT,
)
```

That immediately exits the subgraph, skips remaining refund/receipt nodes, writes `alert` into `ParentState`, and enters the parent's `escalate_fraud` node.

## Annotated code walkthrough

### Pattern A (Shared Keys) vs. Pattern B (Disjoint Wrapper)
```python
from typing import TypedDict
from langgraph.graph import START, END, StateGraph


# --- Pattern A: Shared keys ('ticket', 'audit_verdict') ---
class ParentState(TypedDict):
    ticket: str
    audit_verdict: str
    customer_tier: str  # Parent-private: subgraph never sees this


class AuditSubState(TypedDict):
    ticket: str
    raw_chunks: list[str]  # Subgraph-private: stripped before returning to parent
    audit_verdict: str


# Parent wires the compiled subgraph directly as a node:
# parent_builder.add_node("audit", audit_subgraph)


# --- Pattern B: Disjoint schemas (0 shared keys) ---
class ChatParentState(TypedDict):
    user_question: str
    final_answer: str


class PolicySubState(TypedDict):
    query: str
    internal_notes: list[str]
    verdict: str


def run_policy_wrapper(state: ChatParentState) -> dict:
    # 1. Explicitly translate parent input -> child input
    sub_result = policy_subgraph.invoke({"query": state["user_question"]})
    # 2. Explicitly project child output -> parent output
    return {"final_answer": sub_result["verdict"]}
```

### Checkpointer inheritance + `interrupt()` inside a subgraph
```python
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command, interrupt


def human_gate(state: RefundSubState) -> dict:
    # Put interrupt() before side effects — this node replays from line 1 on resume.
    decision = interrupt({"order_id": state["order_id"], "amount": state["amount"]})
    return {"status": "APPROVED" if decision == "approve" else "REJECTED"}


# Compile child WITHOUT a checkpointer; compile parent WITH the checkpointer:
child_graph = child_builder.compile()
parent_graph = parent_builder.compile(checkpointer=InMemorySaver())

config = {"configurable": {"thread_id": "refund-1"}}
paused = parent_graph.invoke({"order_id": "ORD-42", "amount": 120}, config=config)
final = parent_graph.invoke(Command(resume="approve"), config=config)
```

### Cross-boundary jump with `Command.PARENT`
```python
from typing import Literal
from langgraph.types import Command


def fraud_check(state: RefundSubState) -> Command[Literal["issue_refund"]] | dict:
    if state["amount"] > 1000:
        return Command(
            goto="escalate_fraud",
            update={"alert": "FRAUD_BLOCKED"},
            graph=Command.PARENT,
        )
    return Command(goto="issue_refund")
```

## Historical learner lab record
Environment: `<PROJECT_ROOT>/support_ticket/` · Python `3.14.4`. All four receipts below were executed live by the learner.

### 1. `32_subgraphs.py` — Pattern A (Shared Keys)
Observed output (exact logged output preserved):
```text
Subgraoh saw keys ['ticket', 'audit_verdict']
SUBGRAPH READ PRIVATE raw_chunks: ['Rule $4: 30-day refund window']
Final state after running the parent graph: {'ticket': 'Refund ORD-42', 'audit_verdict': 'ELIGIBLE', 'customer_tier': 'VIP'}
```
**What this proves:**
- `customer_tier` never crossed into the subgraph (`['ticket', 'audit_verdict']` only).
- `raw_chunks` worked internally across subgraph nodes (`['Rule $4: 30-day refund window']`) and was automatically stripped before returning to `ParentState`.

### 2. `32_subgraphs.py` — Pattern B (Disjoint Wrapper)
Observed output:
```text
Subgraph saw keys ['query']
WRAPPER RECEIVED FROM SUBGRAPH: {'query': 'Can I return my order after 25 days?', 'internal_notes': ['Looked up: Can I return my order after 25 days?', 'Matched Rule §4 (30-day window)'], 'verdict': 'APPROVED: within 30-day return window'}
Final state after running the chat parent graph: {'user_question': 'Can I return my order after 25 days?', 'final_answer': 'APPROVED: within 30-day return window'}
```
**What this proves:**
- Zero overlapping keys between parent and child; the subgraph saw only `['query']`.
- The wrapper node received the complete child output (including `internal_notes`) and projected only `final_answer` back into `ChatParentState`.

### 3. `32b_subgraph_interrupt.py` — Checkpointer Inheritance + `interrupt()`
| Call | Nodes executed | Observed receipt |
| --- | --- | --- |
| **Call 1 (initial run)** | `check_amount` (`1st` time) → `entering human_gate` (`1st` time) | Paused with `Interrupt(value={'order_id': 'ORD-42', 'amount': 120}, id='<INTERRUPT_ID>', response_schema=None)` |
| **Call 2 (`Command(resume="approve")`)** | `check_amount` **skipped** (still `1` time total) → `entering human_gate` replayed (`2` times total) | Printed `resumed with decision: approve` and returned `{'order_id': 'ORD-42', 'amount': 120, 'status': 'APPROVED'}` |

**What this proves:**
- Compiling the checkpointer on the parent automatically persisted the child subgraph's execution progress.
- Resuming skipped completed upstream subgraph nodes (`check_amount` ran `1` time total) and replayed only the paused `human_gate` node (`2` times total).

### 4. `32c_subgraph_command_parent.py` — `Command.PARENT` Escape Hatch
| Test case | Execution path | Final parent state |
| --- | --- | --- |
| **TEST 1 (`$120`)** | `fraud_check` → `issue_refund` → `send_receipt` | `{'amount': 120, 'verdict': 'REFUND_ISSUED', 'alert': 'RECEIPT_SENT'}` |
| **TEST 2 (`$5000`)** | `fraud_check` → `Command(goto='escalate_fraud', update={'alert': 'FRAUD_BLOCKED'}, graph=Command.PARENT)` (skipped `issue_refund` and `send_receipt`) | `{'amount': 5000, 'verdict': 'ESCALATED_TO_SECURITY', 'alert': 'FRAUD_BLOCKED'}` |

**What this proves:**
- `Command(goto=..., update=..., graph=Command.PARENT)` aborted the normal refund chain immediately, updated parent state, and transferred control to `escalate_fraud` without needing `interrupt()` or a checkpointer.

## Mistakes and fixes
- **Creating a subgraph when a plain Python function is enough:** If a helper has no internal graph routing, no parallel branches, and no `interrupt()`/checkpoint boundaries, wrapping it in a `StateGraph` adds boilerplate with zero benefit.
- **Compiling a separate checkpointer on the child by default:** Let the parent's checkpointer propagate down automatically. Only set `checkpointer=True` on a child when you deliberately want that subgraph to maintain its own separate cross-invocation memory namespace.
- **Confusing `Command(goto=...)` with `Command(resume=...)`:** `Command(goto=..., update=...)` (including `Command.PARENT`) needs neither `interrupt()` nor a checkpointer; `Command(resume=...)` requires both.
- **Overusing `Command.PARENT`:** Jumping directly to a parent node hardcodes the parent's node names and state keys inside the child, breaking reusability across different parents.

## In production: honest architecture ranking
When deciding how to structure modular agent code in production, reach for these options in order from **most common** to **rarest**:

| Rank | Approach | When to use in production | Trade-off |
| --- | --- | --- | --- |
| **1 (Most common)** | **Plain Python helper function** | Single-step logic, formatting, API calls, validation, or pure data transforms. | Simplest to test and read; no graph overhead. |
| **2 (Default subgraph)** | **Pattern B — Disjoint Wrapper node** | True multi-step reusable workflow (loops, retries, parallel branches, or separate team ownership). | Explicit input/output contract; zero accidental key collisions. |
| **3 (Durable HITL module)** | **Inherited checkpointer + `interrupt()`** | A reusable subgraph contains a sensitive action that must pause durably for human approval. | Parent owns persistence (`SqliteSaver`/`PostgresSaver`); resume replays only the paused node. |
| **4 (Tightly coupled)** | **Pattern A — Shared Keys** | Small internal sub-workflow owned by the same team that intentionally shares the parent's core schema. | Less glue code, but refactoring shared key names affects both graphs. |
| **5 (Rare escape hatch)** | **`Command.PARENT`** | High-severity short-circuit (e.g., fraud escalation) that must immediately abort the child and jump to a specific parent handler. | Tightly couples child to parent node names/keys; prefer returning a status field (`verdict="FRAUD"`) + parent router when reuse matters. |

::: tip Rule of thumb before creating a subgraph
Ask: *"Does this module need its own multi-node graph topology (branching, loops, parallel fan-out, sub-step streaming, or durable `interrupt()` checkpoints)?"* If **no**, write a normal Python function. If **yes**, start with **Pattern B (Disjoint Wrapper)** so the state boundary stays explicit.
:::

## Interview questions

::: question When should you use a LangGraph subgraph instead of a plain Python function or an `@tool`?
Use a **plain Python function** for deterministic helper logic that doesn't need graph checkpoints, sub-step streaming, or multi-node control flow. Use **`@tool`** only when the LLM decides at runtime whether to call it. Use a **subgraph** when your graph topology deterministically runs a reusable multi-step workflow (loops, parallel branches, private scratchpad state, or durable `interrupt()` checkpoints) that should be isolated behind a state boundary.
:::

::: question Compare Pattern A (Shared Keys) and Pattern B (Disjoint Wrapper) for calling a subgraph.
In **Pattern A**, you pass the compiled subgraph directly to `parent.add_node(...)`; only overlapping keys cross in and out, while private keys stay hidden on each side. In **Pattern B**, parent and child share zero keys and a thin wrapper node explicitly maps parent keys to `child.invoke(...)` and projects the child's output back. Pattern B is preferred in production because schemas can evolve independently without silent key collisions.
:::

::: question Where should you attach the checkpointer when a subgraph calls `interrupt()`, and what happens on resume?
Attach the checkpointer to the **parent** graph only; the child inherits it automatically along with `thread_id`. On `parent.invoke(Command(resume=...), config)`, already-completed subgraph nodes before the interrupt are skipped from checkpoint, while the paused subgraph node replays from line 1 and receives the resume payload from `interrupt()`.
:::

::: question Does `Command(goto=..., update=..., graph=Command.PARENT)` require `interrupt()` or a checkpointer, and why should it be used sparingly?
No — `Command(goto=..., update=...)` is pure in-run routing and state update, so it works without `interrupt()` or a checkpointer (only `Command(resume=...)` requires them). Use `Command.PARENT` sparingly because hardcoding parent node names and state keys inside a child subgraph tightly couples the child to one specific parent, reducing reusability compared to returning a status value for the parent to route on.
:::

## References
- [LangGraph official Subgraphs guide](https://docs.langchain.com/oss/python/langgraph/use-subgraphs)
- [LangGraph `Command` API & `Command.PARENT`](https://docs.langchain.com/oss/python/langgraph/use-graph-api#combine-control-flow-and-state-updates-with-command)
- [LangGraph interrupts & persistence](https://docs.langchain.com/oss/python/langgraph/interrupts)
- [Course repository](https://github.com/entbappy/Complete-Agentic-AI-Course)
