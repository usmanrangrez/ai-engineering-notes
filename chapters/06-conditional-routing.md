## What it is and why it matters
A fixed chain (Chapter `05`) sends every single message down the same pipeline. If a customer types *"Help me"* or *"I forgot my password"*, forcing that ticket through delivery-policy retrieval wastes LLM calls and produces a confident, irrelevant answer. **Conditional routing** lets a graph inspect committed state and execute *only* the branch a ticket actually needs.

::: concept Routers are pure Python decision functions
A conditional router reads committed `state` and returns a `Literal` route label (`"clarify"`, `"account"`, `"policy"`). The `path_map` translates that label into a registered node name (or `END`). Keep routers fast, deterministic, and side-effect-free — put LLM work in the upstream node, not inside the router.
:::

::: warning Never combine a conditional edge and an ordinary edge to the same skipped node
An ordinary `builder.add_edge("understand_ticket", "retrieve_policy")` **always** fires when `"understand_ticket"` completes — a conditional router does *not* cancel it. Use `add_conditional_edges` exclusively for branching exits.
:::

## First-principles theory: routers, `path_map`, and nested decisions

Switch between an **Account ticket**, **Vague ticket**, and **Delivery ticket** below and step through how the router label maps to exactly one branch while all other branches stay skipped:

::: visual conditional-routing-flow | Interactive conditional routing walkthrough showing router labels, path_map lookup, and skipped branches

### 1. A router is just `if / elif / else` over committed state
```python
from typing import Literal

def route(state: State) -> Literal["clarify", "account", "policy"]:
    category = state["category"]
    if category == "other":
        return "clarify"
    if category == "account":
        return "account"
    return "policy"
```
An upstream node (`understand_ticket`) does the classification work and saves `category` to state; the router simply reads that committed value and returns one label.

### 2. Route labels do not have to match node names (`path_map`)
```python
builder.add_conditional_edges(
    "understand_ticket",
    route,
    {
        "clarify": "ask_clarification",
        "account": "account_help",
        "policy": "retrieve_policy",
    },
)
```
- `"policy"` is the **decision label**; `"retrieve_policy"` is the **registered node name**.
- If a router returns a label not present in `path_map`, LangGraph raises a wiring error — not a model quality bug.
- When routing directly to termination without a map, annotate `Literal["repair_reply", "__end__"]` (string literal) and `return END` in Python, because `END` is a runtime constant.

### 3. Nested decisions mean a second router *after* new state is produced
```text
understand_ticket
  ├── positive feedback ─▶ acknowledge_feedback ─▶ END
  ├── negative ticket   ─▶ diagnose_issue
  │                          ├── high urgency ─▶ prepare_escalation ─▶ END
  │                          └── otherwise    ─▶ category route
  └── ordinary ticket   ─▶ category route

category route:
  account         ─▶ account_help ─▶ END
  other           ─▶ ask_clarification ─▶ END
  delivery/refund ─▶ retrieve_policy ─▶ draft_reply ─▶ END
```
"Nested" refers to **control flow**, not indenting one Python `def` inside another: the first router sends negative tickets to `diagnose_issue`, which creates new `urgency` state that a *second* router inspects to decide between `prepare_escalation` and normal policy drafting.

## Runnable offline example
Offline lab (no API key or model call required; [setup guide](../start.html)): [open `06_routing.py`](../examples/06_routing.py).

```bash
uv run examples/06_routing.py
```

::: question Complete runnable file — open after predicting which node runs for "I forgot my password"
```python
"""Offline teaching example. Reconstructed and verified by the notes author.
No API key, model call, or external side effect is required.
"""
import time

T0 = time.perf_counter()
def log(message):
    print(f"[{time.perf_counter() - T0:6.2f}s] {message}", flush=True)

import sys
from typing import Literal, NotRequired, TypedDict
from langgraph.graph import START, END, StateGraph

class State(TypedDict):
    ticket: str
    category: NotRequired[str]
    reply: NotRequired[str]

def understand(state):
    text = state["ticket"].casefold()
    category = "account" if "password" in text else "delivery" if "parcel" in text else "other"
    log(f"understand DONE category={category!r}")
    return {"category": category}

def route(state) -> Literal["clarify", "account", "policy"]:
    label = {"other": "clarify", "account": "account", "delivery": "policy"}[state["category"]]
    log(f"ROUTE {label}")
    return label

def ask_clarification(state):
    log("ask_clarification START")
    return {"reply": "What issue do you need help with?"}

def account_help(state):
    log("account_help START")
    return {"reply": "Use the official password-reset page."}

def retrieve_policy(state):
    log("retrieve_policy START")
    return {"reply": "Please provide your order ID."}

builder = StateGraph(State)
builder.add_node("understand_ticket", understand)
for name, action in [("ask_clarification", ask_clarification), ("account_help", account_help), ("retrieve_policy", retrieve_policy)]:
    builder.add_node(name, action)
    builder.add_edge(name, END)
builder.add_edge(START, "understand_ticket")
builder.add_conditional_edges("understand_ticket", route, {"clarify": "ask_clarification", "account": "account_help", "policy": "retrieve_policy"})
graph = builder.compile()

if __name__ == "__main__":
    ticket = sys.argv[1] if len(sys.argv) > 1 else "I forgot my password"
    result = graph.invoke({"ticket": ticket})
    log(f"FINAL {result['reply']}")
```
:::

Author verification output (elapsed times vary):
```text
[  0.22s] understand DONE category='account'
[  0.22s] ROUTE account
[  0.22s] account_help START
[  0.22s] FINAL Use the official password-reset page.
```
- `ROUTE account` selected only `account_help`; neither `ask_clarification` nor `retrieve_policy` ran.

## Historical learner lab record
Labs run:
```bash
uv run 09_support_ticket_conditional.py
uv run 10_support_ticket_bounded.py
```

Category routing receipts:
```text
category='other' -> ask_clarification
FINAL REPLY: Could you describe the issue you need help with? For example, is it about a delivery, a return, or access to your account?

category='account' -> account_help
FINAL REPLY: For help accessing your account, use the password-reset option on the official sign-in page. Do not share your password or verification codes.
```

Nested-branch receipt (negative delivery ticket → diagnosis → high-urgency escalation):
```text
[  0.73s] category='delivery' sentiment='negative' -> diagnose_issue
[  0.98s] diagnosis urgency='high'
[  0.98s] category='delivery' urgency='high' -> prepare_escalation
[  0.98s] prepare_escalation DONE status='prepared'
```
Notice `status='prepared'` — the escalation was prepared in state, not automatically sent to a real support team. A low-urgency ticket took `retrieve_policy` and continued drafting instead.

## Mistakes and fixes
- **Annotating `Literal["write", END]` instead of `Literal["write", "__end__"]`:** `END` is a runtime constant, not a static type literal. Use `"__end__"` in the `Literal[...]` annotation while returning `END` in the function body.
- **Leaving an ordinary `add_edge` alongside `add_conditional_edges`:** An unconditional edge still runs its target even when the router picks another branch. Inspect `draw_mermaid()`: dashed lines are conditional; solid lines always run. Remember a diagram shows *possible* paths, whereas a runtime trace proves the path actually executed.

## In production
Branch-specific diagnosis saves latency and tokens by avoiding expensive retrieval or escalation steps until the needed signal exists. Combine deterministic business rules (account flags, keywords, thresholds) with LLM classification — anger/negative sentiment alone should never automatically grant refunds or page on-call engineers.

## Interview questions

::: question Where is the "nested" decision in a multi-stage conditional graph?
The first router decides whether extra diagnosis is needed (e.g., negative ticket → `diagnose_issue`). That branch writes new state (`urgency`), which a *second* downstream router reads to choose between `prepare_escalation` and normal policy drafting.
:::

::: question Is a `path_map` label a graph node?
No. A `path_map` key is a decision label returned by the router function; LangGraph maps that label to a registered destination node name or `END`.
:::

::: question What happens if you attach both `add_edge("understand", "retrieve_policy")` and `add_conditional_edges("understand", route, ...)`?
The ordinary edge is never canceled by the conditional router, so `retrieve_policy` fires unconditionally on every run even when `route` selects `"clarify"` or `"account"`.
:::

## References
- [LangGraph control flow & conditional edges](https://docs.langchain.com/oss/python/langgraph/graph-api)
- [StateGraph API reference](https://reference.langchain.com/python/langgraph/graph/state/StateGraph)
