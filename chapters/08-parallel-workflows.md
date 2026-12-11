## What it is and why it matters
Checking a support reply's word count and character count (or running an independent Security Audit and Policy RAG Audit in DevGuard) both read the same input and do not depend on each other. Running them one after another wastes wall-clock time. **Parallel fan-out** schedules independent sibling nodes in the same super-step, **reducers** safely merge concurrent writes to shared keys, and an explicit **AND-join** ensures the combining node waits for *every* required branch endpoint.

::: mental-model Super-step snapshots: siblings read the same frozen photo
Every sibling node in a parallel fan-out reads the **exact same committed state snapshot** from the start of the super-step. Even if Branch A finishes 200ms before Branch B, Branch B cannot see Branch A's update until the super-step **barrier** commits both writes.
:::

::: warning Concurrent writes to the same key require a Reducer
If two parallel nodes both return `{"events": [...]}` without a reducer (`Annotated[list[str], operator.add]`), LangGraph raises `InvalidUpdateError`. And with a reducer, each branch must return only its **new delta** (`["words checked"]`) — never `state["events"] + ["words checked"]` (which duplicates history).
:::

## First-principles theory: fan-out, reducers, and AND-joins

Toggle between **With `operator.add` + AND-join** and **Without reducer (Crash)** below to trace frozen snapshots, the super-step barrier, and why concurrent writes conflict:

::: visual parallel-reducer-join | Interactive walkthrough of parallel fan-out frozen snapshots, operator.add reducer vs InvalidUpdateError, and explicit AND-join

### 1. Fan-out schedules siblings in one super-step
```python
builder.add_edge(START, "count_words")
builder.add_edge(START, "count_characters")
```
Note the API rule: the **destination** of `add_edge` is always one string. Fan-out uses separate `add_edge` calls (`add_edge("x", ["a", "b"])` is invalid).

### 2. Wall-clock speed is NOT a data dependency
```text
Super-step 1 input: {reply}
   count_words (0.1s) ──────────▶ {words, events: ["words checked"]}
   count_characters (0.2s) ─────▶ {chars, events: ["characters checked"]}
               ──── super-step barrier: apply both updates ────
Super-step 2 input: {reply, words, chars, events}
   combine
```
Because both siblings read Super-step 1's frozen input, `count_characters` cannot read the newly computed `words` even though `count_words` finished first. If one node needs another node's output, connect them with an edge so they run in sequential super-steps.

### 3. Reducers merge data; AND-joins coordinate control
- **Data merge (`Annotated[list[str], operator.add]`):** tells LangGraph to concatenate returned deltas instead of raising `InvalidUpdateError`. Reducers are also useful across sequential steps whenever you want accumulation instead of replacement.
- **Control join (`add_edge([branch_a, branch_b], "combine")`):** placing a **list in the first argument** creates an explicit **AND-join** that waits for *all* listed branch endpoints before scheduling `combine`.

This matters most with **unequal branch depths**:
```text
START ─┬─▶ count_words ─▶ evaluate_word_limit ─┬─▶ combine_checks ─▶ END
       └─▶ count_characters ───────────────────┘
```
```python
builder.add_edge("count_words", "evaluate_word_limit")
builder.add_edge(["evaluate_word_limit", "count_characters"], "combine_checks")
```
Using separate single-source edges instead of `["evaluate_word_limit", "count_characters"]` can schedule `combine_checks` in the *same* super-step as `evaluate_word_limit`, before `word_limit_passed` exists — a topology bug, not just a timing race.

## Runnable offline example
Offline lab (no API key or model call required; [setup guide](../start.html)): [open `08_parallel.py`](../examples/08_parallel.py).

```bash
uv run examples/08_parallel.py
```

::: question Complete runnable file — open after predicting whether events matches finish timestamps
```python
"""Offline teaching example. Reconstructed and verified by the notes author.
No API key, model call, or external side effect is required.
"""
import time

T0 = time.perf_counter()
def log(message):
    print(f"[{time.perf_counter() - T0:6.2f}s] {message}", flush=True)

import operator
from typing import Annotated, NotRequired, TypedDict
from langgraph.graph import START, END, StateGraph

class State(TypedDict):
    reply: str
    words: NotRequired[int]
    chars: NotRequired[int]
    summary: NotRequired[str]
    events: Annotated[list[str], operator.add]

def count_words(state):
    log("count_words START")
    time.sleep(.1)
    words = len(state["reply"].split())
    log(f"count_words DONE words={words}")
    return {"words": words, "events": ["words checked"]}

def count_characters(state):
    log("count_characters START")
    time.sleep(.2)
    chars = len(state["reply"])
    log(f"count_characters DONE chars={chars}")
    return {"chars": chars, "events": ["characters checked"]}

def combine(state):
    log(f"combine START words={state['words']} chars={state['chars']}")
    return {"summary": f"{state['words']} words; {state['chars']} characters"}

builder = StateGraph(State)
for name, action in [("count_words", count_words), ("count_characters", count_characters), ("combine", combine)]:
    builder.add_node(name, action)
builder.add_edge(START, "count_words")
builder.add_edge(START, "count_characters")
builder.add_edge(["count_words", "count_characters"], "combine")
builder.add_edge("combine", END)
graph = builder.compile()

if __name__ == "__main__":
    result = graph.invoke({"reply": "Please provide your order ID.", "events": []})
    assert result["words"] == 5 and len(result["events"]) == 2
    log(f"FINAL {result['summary']} events={result['events']}")
```
:::

Author verification output (elapsed times vary):
```text
[  0.22s] count_characters START
[  0.22s] count_words START
[  0.33s] count_words DONE words=5
[  0.43s] count_characters DONE chars=29
[  0.43s] combine START words=5 chars=29
[  0.43s] FINAL 5 words; 29 characters events=['characters checked', 'words checked']
```
Notice `events` listed `'characters checked'` before `'words checked'` even though `count_words` finished earlier — never trust parallel list order as a chronological timestamp log.

## Historical learner lab record
Lab run: `uv run 11_support_ticket_parallel.py`.

1. **Overlapping 1s and 4s siblings (total wall time ~4s, not 5s):**
```text
[  0.00s] ▶ count_characters START
[  0.00s] ▶ count_words START
[  1.01s] ■ count_words DONE words=24
[  4.01s] ■ count_characters DONE characters=133
[  4.01s] ▶ combine_checks START words=24 characters=133
```

2. **Observed concurrent-write error before adding `Annotated[list[str], operator.add]`:**
```text
InvalidUpdateError: At key 'check_events': Can receive only one value per step. Use an Annotated key to handle multiple values.
```

## Mistakes and fixes
- **Missing reducer on a shared list key:** Raises `InvalidUpdateError` at the super-step barrier. Fix by annotating `Annotated[list[str], operator.add]` and returning only the new delta (`{"check_events": ["count_words completed"]}`).
- **Returning `state["events"] + [new_item]` with `operator.add`:** Duplicates all prior history on every step. Always return only the delta.
- **Joining unequal branches with separate `add_edge` calls:** Can trigger the join node early before the deeper branch finishes. Always pass the true branch endpoints as a list in the first argument: `add_edge(["evaluate_word_limit", "count_characters"], "combine_checks")`.
- **Trying `add_edge("x", ["a", "b"])` for fan-out:** Invalid; use two separate `add_edge` calls.

## In production
Parallelize genuinely independent I/O or evaluation branches, but remember concurrent LLM branches share the same provider rate-limit bucket (cap fan-out width). Tag reducer-merged items with explicit identifiers (or timestamps) rather than relying on list index order.

## Interview questions

::: question What does `builder.add_edge(["a", "b"], "join")` do?
It creates an explicit **AND-join**: LangGraph waits until both `"a"` and `"b"` have completed before scheduling `"join"`.
:::

::: question Why can't a slower parallel sibling read a field written by a faster sibling in the same super-step?
Every sibling in a super-step reads the same frozen state snapshot from the start of that round. Returned updates are only committed and made visible at the super-step barrier, regardless of wall-clock completion order.
:::

::: question Why does returning `state["events"] + [item]` break when `events` uses `operator.add`?
LangGraph's `operator.add` reducer already concatenates the existing `state["events"]` with the node's returned list. Returning the full history plus the new item appends the entire old list a second time, duplicating entries.
:::

## References
- [LangGraph Graph API: super-steps, reducers, and edges](https://docs.langchain.com/oss/python/langgraph/graph-api)
