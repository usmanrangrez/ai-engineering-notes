## What it is and why it matters
An LLM reply can violate a hard requirement (for example, exceeding a 25-word limit). One repair call might still come back too long, so the workflow needs a **cycle** that sends the repaired draft back to a deterministic checker. Without an explicit cap, a stubborn failure can spin forever, burning tokens and latency.

::: concept Two separate safety bounds: Business Counter vs. Runtime `recursion_limit`
- **Business counter (`attempts < max_repairs`):** checked in your router *after* the success check — produces a clean, normal exit with an explicit `unresolved` status when exhausted.
- **`config={"recursion_limit": 20}`:** LangGraph's hard runtime super-step ceiling — raises `GraphRecursionError` to catch infinite-loop bugs.
:::

::: warning Stopping because a budget ran out is NOT approval
Always check the **success condition before the budget-exhausted condition**, and record an explicit unresolved/escalation status when exiting on budget exhaustion so a non-compliant draft is never mistaken for an approved reply.
:::

## First-principles theory: cycles, counter ordering, and `recursion_limit`

Toggle between **Clean repair (`max_repairs=2`)**, **Budget exhausted (`max_repairs=0`)**, and **Runtime backstop (`recursion_limit=1`)** below to trace every counter and exit path:

::: visual bounded-loop-limit | Interactive walkthrough comparing clean bounded repair, budget exhaustion, and GraphRecursionError

### 1. A graph loop is a backward edge plus a router
```text
                     valid ────────────────────▶ END
START ─▶ check ─┬─── too long (budget left) ──▶ repair ──┐
                │                                        │
                ◀────────────────────────────────────────┘
                └─── budget exhausted ─────────▶ END (unresolved)
```
This is a **workflow cycle**, not recursive Python function calls. Each time `repair` runs, it must increment `attempts` and return the updated `reply` so the next `check` evaluates fresh data.

### 2. Order the router checks deliberately
Let `attempts = 0` mean the initial draft has not been repaired yet. With `max_repairs = 2`, at most two repairs can execute (and up to three `check` runs: initial, after repair 1, after repair 2):

```python
def route(state: State) -> Literal["finish", "repair", "limit_exceeded"]:
    if state["words"] <= state["word_limit"]:      # 1. Check SUCCESS first!
        return "finish"
    if state["attempts"] >= state["max_repairs"]:  # 2. Then check BUDGET
        return "limit_exceeded"
    return "repair"                                # 3. Otherwise retry
```
Checking success *first* guarantees that if the final permitted repair succeeds, it exits as `"finish"` rather than `"limit_exceeded"`. Mapping both `"finish"` and `"limit_exceeded"` to `END` is valid, as long as your state or logs preserve *why* execution stopped.

### 3. `recursion_limit` counts super-steps, not repair attempts
Passing `config={"recursion_limit": 20}` caps **total graph super-steps** across all nodes — not words, tokens, seconds, or Python call-stack depth. Even a straight sequential graph with no loop will raise `GraphRecursionError` if `recursion_limit` is smaller than its node count.
- **Without a checkpointer:** hitting `GraphRecursionError` aborts `invoke()` without returning a final state dict.
- **With a checkpointer:** committed checkpoints from earlier super-steps remain saved for inspection and recovery.

### 4. Prompt invariant for LLM-backed repairs
When an LLM performs `repair`, always feed it the **current reply** and the **exact violations** (e.g., *"35 words; limit is 25"*). Logging a short `prompt_hash` of the repair prompt confirms input bytes actually changed between attempts (an inspection aid, not proof that the edit improved quality).

## Runnable offline example
Offline lab (no API key or model call required; [setup guide](../start.html)): [open `07_bounded.py`](../examples/07_bounded.py). It shortens a reply by one word per repair so loop counters are deterministic without LLM variance (mechanical truncation is for testing control flow, not real writing).

```bash
uv run examples/07_bounded.py
```

::: question Complete runnable file — open after predicting how many times check and repair run
```python
"""Offline teaching example. Reconstructed and verified by the notes author.
No API key, model call, or external side effect is required.
"""
import time

T0 = time.perf_counter()
def log(message):
    print(f"[{time.perf_counter() - T0:6.2f}s] {message}", flush=True)

from typing import Literal, NotRequired, TypedDict
from langgraph.graph import START, END, StateGraph

class State(TypedDict):
    reply: str
    attempts: int
    max_repairs: int
    word_limit: int
    words: NotRequired[int]

def check(state):
    words = len(state["reply"].split())
    log(f"check words={words}/{state['word_limit']} attempts={state['attempts']}/{state['max_repairs']}")
    return {"words": words}

def route(state) -> Literal["finish", "repair", "limit_exceeded"]:
    if state["words"] <= state["word_limit"]:
        label = "finish"
    elif state["attempts"] >= state["max_repairs"]:
        label = "limit_exceeded"
    else:
        label = "repair"
    log(f"ROUTE {label}")
    return label

def repair(state):
    attempt = state["attempts"] + 1
    log(f"repair START attempt={attempt}")
    # Artificial mechanical repair, not safe production writing.
    reply = " ".join(state["reply"].split()[:-1])
    log(f"repair DONE reply={reply!r}")
    return {"reply": reply, "attempts": attempt}

builder = StateGraph(State)
builder.add_node("check", check)
builder.add_node("repair", repair)
builder.add_edge(START, "check")
builder.add_conditional_edges("check", route, {"finish": END, "repair": "repair", "limit_exceeded": END})
builder.add_edge("repair", "check")
graph = builder.compile()

if __name__ == "__main__":
    result = graph.invoke({"reply": "Please provide your order ID now", "attempts": 0, "max_repairs": 2, "word_limit": 5}, config={"recursion_limit": 20})
    assert result["attempts"] == 1 and result["words"] == 5
    log(f"FINAL acceptable={result['words'] <= result['word_limit']}")
```
:::

Author verification output (elapsed times vary):
```text
[  0.23s] check words=6/5 attempts=0/2
[  0.23s] ROUTE repair
[  0.23s] repair START attempt=1
[  0.23s] repair DONE reply='Please provide your order ID'
[  0.23s] check words=5/5 attempts=1/2
[  0.23s] ROUTE finish
[  0.23s] FINAL acceptable=True
```

## Historical learner lab record
Lab run: `uv run 10_support_ticket_bounded.py`.

1. **Successful 1-attempt repair:**
```text
[  1.11s] check_reply DONE words=35/25 repairs=0/2 too_long=True
[  1.11s] route_reply words=35 repairs=0 -> repair
[  1.11s] repair_reply START attempt=1/2 prompt_hash=df4d5ebe
[  2.17s] repair_reply DONE words=24/25
[  2.17s] check_reply DONE words=24/25 repairs=1/2 too_long=False
[  2.17s] route_reply words=24 repairs=1 -> finish
```

2. **Budget-exhausted exit (`max_repairs=0`, impossible 1-word target):**
```text
check_reply DONE words=46/1 repairs=0/0 too_long=True
route_reply words=46 repairs=0 -> limit_exceeded
FINAL WORD COUNT: 46/1
```
Zero repairs ran, and the final word count (`46/1`) confirmed stopping ≠ compliance.

3. **Runtime backstop (`config={"recursion_limit": 1}`):**
```text
understand_ticket DONE category='delivery' sentiment='negative'
route_after_understanding -> diagnose_issue
✖ graph STOP: runtime step limit reached
GraphRecursionError: Recursion limit of 1 reached without hitting a stop condition.
```

## Mistakes and fixes
- **Checking budget before checking success:** Causes a valid final repair to be falsely rejected as `limit_exceeded`. Always evaluate the success condition first.
- **Treating `recursion_limit` as a business stop condition:** Increasing `recursion_limit` never fixes a missing counter or broken exit branch; it only delays `GraphRecursionError`.
- **Claiming `recursion_limit` erases all state:** Without a checkpointer, `invoke()` raises before returning a dict; with a checkpointer, previously committed checkpoints remain preserved for inspection/recovery.

## In production
Pair a state-based attempt cap (explicit exit reason + preserved violations) with a runtime `recursion_limit` backstop underneath. Keep transient network/provider retries separate from semantic revision loops — and remember `max_retries=1` on an LLM client still permits a retry, so assign backoff ownership to one layer deliberately.

## Interview questions

::: question Can a purely sequential graph (with zero loops) hit `GraphRecursionError`?
Yes. `recursion_limit` counts graph super-steps across all nodes, not loop iterations or Python recursion depth. Setting `recursion_limit=1` on a 3-node sequential graph will raise `GraphRecursionError` after step 1.
:::

::: question Why must a budget-exhausted exit record an explicit status rather than simply routing to `END`?
Stopping because `attempts >= max_repairs` means the workflow ran out of budget, not that the output passed validation. Preserving an explicit exit reason and remaining violations prevents downstream code from sending an invalid reply as approved.
:::

::: question Why do we check `words <= word_limit` before `attempts >= max_repairs` in the router?
So that if the last allowed repair succeeds (`attempts == max_repairs`), the router recognizes the passing result and exits cleanly as `"finish"` instead of misclassifying it as `"limit_exceeded"`.
:::

## References
- [LangGraph `GRAPH_RECURSION_LIMIT` error reference](https://docs.langchain.com/oss/python/langgraph/errors/GRAPH_RECURSION_LIMIT)
- [LangGraph checkpointers and recovery](https://docs.langchain.com/oss/python/langgraph/checkpointers)
