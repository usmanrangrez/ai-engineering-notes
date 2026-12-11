## What it is and why it matters
Writing plain Python functions (`classify`, `retrieve_policy`, `draft_reply`) does not tell you which step runs next, what shared data flows between them, or where execution can pause and recover. A **LangGraph `StateGraph`** turns those functions into an explicit state machine: you declare the shared **state** schema, register **nodes** (work), wire **edges** (order), compile the blueprint once, and invoke it with real inputs.

::: mental-model Drawing the map (`compile`) vs. Walking the map (`invoke`)
`StateGraph(State)`, `add_node()`, `add_edge()`, and `compile()` **only draw and validate the map** — zero node functions execute during setup. Work begins only when you call `graph.invoke(initial_state)`, which steps through super-steps, merges each node's partial `dict` update into `state`, and stops at `END`.
:::

::: warning Always return partial updates — never mutate `state` in place
If `state` holds `{"ticket": "My parcel is late."}` and `classify` returns `{"category": "delivery"}`, LangGraph merges them into `{"ticket": "My parcel is late.", "category": "delivery"}`. Mutating `state` directly bypasses reducers, breaks checkpointing, and creates subtle parallel bugs.
:::

## First-principles theory: state, nodes, edges, and super-steps

Step through the 4-frame lifecycle below to see why `compile()` executes zero Python nodes and how a partial node update merges into full state without erasing existing keys:

::: visual graph-core-merge | 4-step interactive walkthrough of StateGraph definition, compile(), invoke(), and partial state merging

### 1. The 6 core terms in plain English
| Term | Plain-English meaning |
| --- | --- |
| **State** | Shared dictionary data carried between steps, typed with a `TypedDict`. |
| **Node** | A unit of work (usually a Python function, compiled subgraph, or `Runnable`) that reads `state` and returns a partial `dict` of changed keys. |
| **Edge** | A scheduling wire specifying which node can run after another finishes. |
| **`START` / `END`** | Built-in entry and exit sentinels — not customer messages or functions you write. |
| **Super-step** | One execution round of the graph. Nodes in the same round read the same snapshot; their returned writes commit together at the round boundary. |
| **Reducer** | Optional rule (`Annotated[list[str], operator.add]`) telling LangGraph how to combine updates instead of replacing the old value (covered in Chapter `08`). |

### 2. State schemas (`TypedDict` and `NotRequired`)
```python
from typing import NotRequired, TypedDict

class State(TypedDict):
    ticket: str
    category: NotRequired[str]
```
- `ticket` is required input; `category` may be absent until `classify` produces it.
- At runtime, `state` is still an ordinary Python dictionary. `TypedDict` does **not** enforce business rules or inject default values — reading `state["category"]` before it exists still raises `KeyError`.

### 3. Returning partial updates vs. returning full state
```python
def classify(state: State) -> dict:
    return {"category": "delivery"}
```
- Return **only the keys this node changed**. Omitting `ticket` does not delete `ticket` from state.
- Without a custom reducer, writing to an existing key replaces its prior value sequentially, while two parallel nodes writing to the same non-reducer key raises a conflict error.

### 4. Definition time vs. execution time
```python
from langgraph.graph import START, END, StateGraph

builder = StateGraph(State)
builder.add_node("classify", classify)
builder.add_edge(START, "classify")
builder.add_edge("classify", END)

graph = builder.compile()                           # Blueprint validated; 0 nodes run
result = graph.invoke({"ticket": "My parcel is late."})  # Runs classify -> merges state -> END
```
Keep `builder` and `compile()` **outside** request or chat loops so every turn invokes the same compiled graph (and shared checkpointer later). Note that `builder` is simply our variable name — there is no built-in LangGraph API called `build()`.

## Runnable offline example
Offline lab (no API key or model call required; [setup guide](../start.html)): [open `04_graph_core.py`](../examples/04_graph_core.py).

```bash
uv run examples/04_graph_core.py
```

::: question Complete runnable file — open after predicting whether ticket survives classify
```python
"""Offline teaching example. Reconstructed and verified by the notes author.
No API key, model call, or external side effect is required.
"""
import time

T0 = time.perf_counter()
def log(message):
    print(f"[{time.perf_counter() - T0:6.2f}s] {message}", flush=True)

from typing import NotRequired, TypedDict
from langgraph.graph import START, END, StateGraph

class State(TypedDict):
    ticket: str
    category: NotRequired[str]

def classify(state: State):
    log(f"classify START ticket={state['ticket']!r}")
    log("classify DONE category='delivery'")
    return {"category": "delivery"}

builder = StateGraph(State)
builder.add_node("classify", classify)
builder.add_edge(START, "classify")
builder.add_edge("classify", END)
log("COMPILE (node has not run)")
graph = builder.compile()

if __name__ == "__main__":
    log("INVOKE")
    result = graph.invoke({"ticket": "My parcel is late."})
    log(f"FINAL {result}")
    assert result == {"ticket": "My parcel is late.", "category": "delivery"}
```
:::

Author verification output (elapsed times vary):
```text
[  0.27s] COMPILE (node has not run)
[  0.27s] INVOKE
[  0.27s] classify START ticket='My parcel is late.'
[  0.27s] classify DONE category='delivery'
[  0.27s] FINAL {'ticket': 'My parcel is late.', 'category': 'delivery'}
```
- `COMPILE` logged before `classify START` proves registering and compiling execute zero node logic.
- `FINAL` contains both `ticket` and `category`, proving the partial return preserved untouched keys.

## Historical learner lab record
In the learner's sequential support-ticket run, returning only new keys from each node kept the original `ticket` intact all the way to `END`:
```text
[  0.90s] ■ graph DONE keys=['analysis', 'policy', 'reply', 'ticket']
```
The initial `ticket` survived while downstream nodes added `analysis`, `policy`, and `reply`.

## Mistakes and fixes
| Mistake | Fix |
| --- | --- |
| Expecting `add_node()` or `compile()` to run node code | Call `graph.invoke(...)` or consume `graph.stream(...)` to execute. |
| Returning the entire `state` dict from every node | Return only the keys this node changed (avoids overwriting unrelated keys or duplicating reducer lists). |
| Treating `NotRequired[str]` as a runtime default value | Guard reads with `state.get("category")` or enforce upstream edge order; `NotRequired` only tells type checkers the key may be absent. |

## In production
Align node boundaries with meaningful units of work, observability, and crash recovery. Remember that `compile()` validates graph wiring, not prompt quality, API availability, or business invariants (use Pydantic at untrusted boundaries as in Chapter `02`).

## Interview questions

::: question Does `compile()` validate every possible state value at runtime?
No. `compile()` validates graph structure (reachable edges and registered nodes) and produces the executable graph. `TypedDict` is a static schema — it does not enforce runtime domain validation.
:::

::: question What should a LangGraph node normally return, and what happens to untouched keys?
A node should return a partial dictionary containing only the keys it updated. LangGraph merges those updates into the existing state (replacing non-reducer keys or applying the key's reducer) while leaving untouched keys intact.
:::

::: question Why must you avoid reading an optional `NotRequired` key before its producing node runs?
`NotRequired` tells type checkers that a key may be omitted from the dictionary; it does not populate a default value at runtime. Subscripting `state["category"]` before it is written raises `KeyError`.
:::

## References
- [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)
- [Graph API method reference](https://reference.langchain.com/python/langgraph/graphs)
