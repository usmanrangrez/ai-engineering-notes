## What it is and why it matters
Suppose Step 1 (`prepare_ticket` or `classify`) succeeds, and Step 2 (`check_tracking` or `draft_reply`) crashes because a downstream API has a temporary outage. Re-running the entire workflow from scratch wastes time, tokens, and money — and risks repeating side effects from Step 1. With a checkpointer, LangGraph saves every completed super-step so you can **resume directly from the failed boundary** via `graph.invoke(None, config=config)`.

::: concept Why `invoke(None, config)` resumes instead of restarting
Passing a new input dict (`{"ticket": "..."}`) starts a fresh turn from `START`. Passing **`None`** tells LangGraph *"no new input — continue this thread from its saved `snapshot.next`"* (skipping already-committed upstream nodes).
:::

::: warning Checkpointing does NOT guarantee exactly-once external side effects
When a crashed node restarts, it re-runs from its **first line**, not the exact failed statement. Protect external side effects (emails, refunds, job posts) with stable **idempotency keys** so replaying a failed node never duplicates business actions.
:::

## First-principles theory: continuation, replay, and idempotency

Step through all 4 frames below to watch `prepare` run **once**, `tracking` crash and re-run (**twice** total), and `finish` complete cleanly after `invoke(None, config)`:

::: visual recovery-replay-flow | 4-step interactive walkthrough of mid-graph crash recovery and invoke(None, config) continuation

### 1. Three distinct meanings of `graph.invoke(...)`
| Invocation | Starting point | What it does |
| --- | --- | --- |
| `invoke(new_input, config=thread_config)` | Latest state + new input | Applies `new_input` and starts a new run from `START`. |
| `invoke(None, config=thread_config)` | Latest saved checkpoint | Continues unfinished `snapshot.next` work with no new input. (If `next == ()`, nothing runs.) |
| `invoke(None, config=old_snapshot.config)` | Specific historical `checkpoint_id` | **Replays** execution from that earlier checkpoint (re-running downstream LLM/tool calls; outputs may differ). |

Note: `None` means *"no new input"* — it does **not** delete state or make the return value `None`. And for pausing/waking human approval (`interrupt()`), use `Command(resume=...)` (Chapter `24`), not `invoke(None)`.

### 2. Replaying from a specific historical checkpoint
```python
before_chat = None
for snapshot in chatbot.get_state_history(chat_config):
    if snapshot.next == ("chat_node",):
        before_chat = snapshot
        break

if before_chat is not None:
    # before_chat.config carries the exact checkpoint_id
    result = chatbot.invoke(None, config=before_chat.config)
```
A thread-only `config` targets the latest snapshot; a snapshot's `config` carries a specific `checkpoint_id` to replay from that exact boundary.

### 3. Pending writes and idempotent side effects
- **Parallel siblings:** If Sibling A succeeds and Sibling B fails in the same super-step, LangGraph's checkpoint **pending writes** can preserve Sibling A's output so recovery only re-runs Sibling B.
- **Within one failing node:** LangGraph checkpoints between super-steps, not between individual Python lines inside a node. If a node sends an email on line 2 and crashes on line 5, resuming re-executes line 2 — making **idempotency keys** (deduplicating repeated requests by a stable operation ID) an application-level responsibility.

## Runnable offline example
Offline lab (no API key or model call required; [setup guide](../start.html)): [open `14_recovery.py`](../examples/14_recovery.py).

```bash
uv run examples/14_recovery.py
```

::: question Complete runnable file — open after predicting the final counts for prepare, tracking, and finish
```python
"""Offline teaching example. Reconstructed and verified by the notes author.
No API key, model call, or external side effect is required.
"""
import time

T0 = time.perf_counter()
def log(message):
    print(f"[{time.perf_counter() - T0:6.2f}s] {message}", flush=True)

from typing import TypedDict, NotRequired
from langgraph.graph import START, END, StateGraph
from langgraph.checkpoint.memory import InMemorySaver

class State(TypedDict):
    ticket: str
    prepared: NotRequired[bool]
    tracking: NotRequired[str]
    resolution: NotRequired[str]

service = {"available": False}
counts = {"prepare": 0, "tracking": 0, "finish": 0}

def prepare(state):
    counts["prepare"] += 1
    log("prepare START")
    return {"prepared": True}

def tracking(state):
    counts["tracking"] += 1
    log(f"tracking START prepared={state['prepared']}")
    if not service["available"]:
        raise RuntimeError("Simulated tracking outage")
    return {"tracking": "IN_TRANSIT"}

def finish(state):
    counts["finish"] += 1
    log(f"finish START tracking={state['tracking']}")
    return {"resolution": "Ask the courier to investigate."}

builder = StateGraph(State)
for name, action in [("prepare", prepare), ("tracking", tracking), ("finish", finish)]:
    builder.add_node(name, action)
builder.add_edge(START, "prepare")
builder.add_edge("prepare", "tracking")
builder.add_edge("tracking", "finish")
builder.add_edge("finish", END)
graph = builder.compile(checkpointer=InMemorySaver())
config = {"configurable": {"thread_id": "recovery-demo"}}

if __name__ == "__main__":
    try:
        graph.invoke({"ticket": "My parcel is late."}, config=config)
    except RuntimeError as error:
        log(f"FAILED {error}")
    saved = graph.get_state(config)
    log(f"SAVED prepared={saved.values['prepared']} next={saved.next}")
    service["available"] = True
    log("RESUME")
    result = graph.invoke(None, config=config)
    assert counts == {"prepare": 1, "tracking": 2, "finish": 1}
    log(f"COUNTS {counts}")
    log(f"FINAL {result['resolution']}")
```
:::

Author verification output (elapsed times vary):
```text
[  0.23s] prepare START
[  0.23s] tracking START prepared=True
[  0.23s] FAILED Simulated tracking outage
[  0.23s] SAVED prepared=True next=('tracking',)
[  0.23s] RESUME
[  0.23s] tracking START prepared=True
[  0.23s] finish START tracking=IN_TRANSIT
[  0.23s] COUNTS {'prepare': 1, 'tracking': 2, 'finish': 1}
[  0.23s] FINAL Ask the courier to investigate.
```

## Historical learner lab record

### 1. Original recovery lab (`uv run 16_support_ticket_recovery.py`)
```text
▶ FIRST INVOCATION
prepare_ticket START
prepare_ticket DONE prepared=True
check_tracking START prepared=True
check_tracking FAILED simulated service outage
GRAPH STOPPED Simulated tracking service outage
SAVED STATE {'ticket': 'My parcel is late.', 'prepared': True}
NEXT NODES ('check_tracking',)
SERVICE RESTORED
▶ RESUME unfinished work
check_tracking START prepared=True
check_tracking DONE tracking='IN_TRANSIT'
finish_ticket START tracking='IN_TRANSIT'
finish_ticket DONE
FINAL STATE {'ticket': 'My parcel is late.', 'prepared': True, 'tracking': 'IN_TRANSIT', 'resolution': 'Ask the courier to investigate the delay.'}
```
`prepare_ticket` ran once; `check_tracking` ran twice; `finish_ticket` ran once. *(Note: this lab used `InMemorySaver` inside one Python process, not an OS process restart — see Chapter `13` for `SqliteSaver` across restarts.)*

### 2. Hands-on persistence redo receipt (2026-11-27: `28_persistence_basics.py`)
Simulating a `RuntimeError` inside `draft_reply` and resuming via `graph.invoke(None, config=config_crash)` again proved `classify` ran once while `draft_reply` ran twice:
```text
=== RUN 1 (simulated crash) ===
-> RUNNING classify
-> RUNNING draft_reply
CRASHED: Simulated API outage inside draft_reply!
SAVED AFTER CRASH -> next: ('draft_reply',) | values: {'ticket': 'Order ORD-42 is late', 'category': 'delivery'}

=== RUN 2 (outage fixed -> resume with None) ===
-> RUNNING draft_reply
RECOVERED: {'ticket': 'Order ORD-42 is late', 'category': 'delivery', 'reply': 'Handling delivery request for: Order ORD-42 is late'}
```

## Mistakes and fixes
- **Passing `{"ticket": ...}` again to recover from a crash:** Starts a new run from `START` and re-executes `prepare` / `classify`. Pass `None` with the same `thread_id` to continue from `snapshot.next`.
- **Confusing retry with semantic revision:** A retry re-runs a failed transient operation; a semantic revision (Chapter `10`) changes a candidate based on quality feedback.
- **Assuming checkpointing makes side effects exactly-once:** Because a failed node restarts from line 1, always attach idempotency keys to emails, payments, or mutations.

## In production
Pair durable checkpointers (`SqliteSaver` or `PostgresSaver`) with explicit idempotency keys and compensation logic for external actions. Keep operational retry state out of ad-hoc globals (the `service` dict in `14_recovery.py` is strictly an offline outage simulator).

## Interview questions

::: question What happens if you call `graph.invoke(None, config)` when the latest checkpoint has `next=()`?
There is no pending node to execute, so LangGraph simply returns the existing saved state without running any nodes or inventing a new turn.
:::

::: question Why is checkpoint recovery better than simply re-running the whole script after a mid-workflow outage?
Checkpointing preserves every committed super-step and records the exact unfinished node(s) in `snapshot.next`, so `invoke(None, config)` skips already-completed upstream work (saving LLM cost, latency, and avoiding duplicate upstream side effects).
:::

::: question Why do external API calls inside a recoverable node still need idempotency keys?
Checkpoints sit at super-step boundaries, not individual Python statements. If a node executes an external API call and crashes before returning, recovery restarts that node from line 1 and could trigger the API call a second time unless deduplicated by an idempotency key.
:::

## References
- [LangGraph checkpointers and replay](https://docs.langchain.com/oss/python/langgraph/checkpointers)
- [LangGraph time travel](https://docs.langchain.com/oss/python/langgraph/use-time-travel)
