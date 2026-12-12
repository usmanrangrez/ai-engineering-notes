## What it is and why it matters
In Chapter `08`, parallel branches were **fixed at compile time**: you wrote `add_edge(START, "count_words")` and `add_edge(START, "count_characters")` because you knew ahead of time there would always be exactly **2** branches.

Real agent tasks rarely have a fixed branch count:
- A pull request might change **2 files** today and **14 files** tomorrow.
- An orchestrator LLM might break a research topic into **3 sub-questions** for one query and **7** for another.

Why not solve this with simpler alternatives?
- **Static parallel edges (Ch. `08`):** impossible when `N` is unknown until runtime.
- **A sequential `for` loop inside one node:** works, but `4` files × `1s` = `4s` (and `10` LLM calls × `2s` = `20s`), and a failure on item 8 forces all 10 to restart.
- **Manual `asyncio.gather(...)` inside one node:** runs concurrently, but LangGraph treats the whole node as one opaque black box — you lose per-worker checkpoints/pending writes, per-worker LangSmith traces, native per-worker streaming, and built-in `max_concurrency` throttling.

LangGraph's **`Send` API** solves dynamic **Map-Reduce** (also called the **Orchestrator–Worker** pattern) natively: a routing function spawns `N` parallel copies of **one worker node** at runtime — each with its own private input payload — and merges every worker's result through a reducer (`operator.add`) before a single reducer/combiner node finishes.

::: mental-model The Pizza Kitchen mental model
- **1 Recipe (`worker` node):** you register the worker function *once* with `add_node("review_file", review_file)`.
- **`N` Order Tickets (`[Send("review_file", {"file": f}) ...]`):** the dispatcher prints one ticket per item at runtime — whether `N = 2`, `4`, or `12`.
- **Serving Tray (`Annotated[list[str], operator.add]`):** every finished worker drops a **1-item list** (`{"findings": [finding]}`) onto the shared tray; the reducer merges them safely without collisions.
- **1 Waiter (`summarize` / `combine` node):** once all spawned tickets finish, one downstream node reads the full tray and produces the final answer.
:::

## First-principles theory: `Send`, `add_conditional_edges`, and Map-Reduce

Switch between **2 files** and **4 files** below and step through **Plan → Send Map → Parallel Workers → `operator.add` Reduce** to watch the exact payloads move through the graph:

::: visual send-map-reduce | Interactive walkthrough comparing 2-file vs 4-file dynamic Send fan-out, parallel workers, and operator.add reduction

### 1. What `add_conditional_edges` routing functions can return
In Chapter `06`, a conditional router returned a single string (`"account"`). In LangGraph, a conditional edge function actually supports **three** return shapes:

| Return shape | What LangGraph schedules | Typical use |
| --- | --- | --- |
| `str` (e.g., `"summarize"`) | **1** destination node | Exclusive branching (Ch. `06`) or empty-list fallback. |
| `list[str]` (e.g., `["node_a", "node_b"]`) | Multiple **named** nodes sharing parent state | Dynamic choice among known branches. |
| `list[Send]` (e.g., `[Send("worker", {"file": f}) for f in files]`) | `N` parallel instances of a worker node, each with **its own custom input dict** | Dynamic Map-Reduce / Orchestrator–Worker where `N` is only known at runtime. |

Notice the 3rd argument (`path_map`) of `add_conditional_edges(source, routing_fn, path_map)` is **optional** when returning `list[Send]` because each `Send(node_name, payload)` already carries the exact target node name. Passing a list of possible target names (e.g., `["review_file", "summarize"]`) is still helpful when you want `draw_mermaid()` to draw the outgoing edges cleanly.

### 2. Private worker state vs. parent reducer state (why `[finding]` is a 1-item list)
Each `Send("review_file", {"file": f})` hands the worker a **separate, narrow input dict** — not the entire parent state! When the worker finishes, it returns an update targeting a **reducer-backed key** on the parent state:

```python
class ParentState(TypedDict):
    files: list[str]
    findings: Annotated[list[str], operator.add]  # Reducer merges all N workers
    summary: str

class WorkerState(TypedDict):
    file: str  # Private per-worker input from Send(...)

def review_file(state: WorkerState) -> dict:
    finding = f"{state['file']}: checked OK"
    return {"findings": [finding]}  # MUST be a 1-item list for operator.add!
```

Why must `review_file` return `{"findings": [finding]}` instead of `{"findings": finding}`?
- Because `operator.add` concatenates the parent's `list[str]` with the worker's return value (`existing_list + update`).
- Returning a plain `str` triggers a `TypeError` (or splits characters if coerced), whereas returning a 1-item list `[finding]` cleanly appends one finding per worker.

### 3. The 2 critical production gotchas

::: warning Gotcha #1 — Throttle parallel workers with `config={"max_concurrency": N}`
If a PR touches 40 files or an LLM planner outputs 25 sub-questions, uncapped `Send` fires all workers simultaneously — slamming Groq/OpenAI rate limits (`HTTP 429`) or database connection pools. Pass **`config={"max_concurrency": 2}`** (or `5`) at invoke time to run workers in rolling batches with **zero graph code changes**.
:::

::: warning Gotcha #2 — Always guard against an empty list (`[]`)
If `state["files"]` is empty (`[]`) and your dispatcher returns `[]` (`[Send(...) for f in []]`), **zero workers run and LangGraph skips straight to `END`** — your `summarize` / `combine` node never executes! Always add an explicit empty-list fallback:
```python
def dispatch_workers(state: ParentState):
    if not state["files"]:
        return "summarize"  # Explicit fallback so downstream reduce still runs!
    return [Send("review_file", {"file": f}) for f in state["files"]]
```
:::

## Annotated code walkthrough

### Pattern 1 — Deterministic `Send` Map-Reduce (`33_send_map_reduce.py`)
```python
import operator
import time
from typing import Annotated, TypedDict
from langgraph.graph import START, END, StateGraph
from langgraph.types import Send


class ReviewState(TypedDict):
    files: list[str]
    findings: Annotated[list[str], operator.add]
    summary: str


class FileWorkerState(TypedDict):
    file: str


def dispatch_files(state: ReviewState):
    if not state["files"]:
        return "summarize"
    tasks = [Send("review_file", {"file": f}) for f in state["files"]]
    print(f"DISPATCHER CREATED {len(tasks)} SEND TASKS")
    return tasks


def review_file(state: FileWorkerState) -> dict:
    time.sleep(1)  # Simulated per-file I/O
    return {"findings": [f"{state['file']}: reviewed"]}


def summarize(state: ReviewState) -> dict:
    print(f"-> [SUMMARIZE] received {len(state['findings'])} findings")
    return {"summary": " | ".join(state["findings"])}


builder = StateGraph(ReviewState)
builder.add_node("review_file", review_file)
builder.add_node("summarize", summarize)
builder.add_conditional_edges(START, dispatch_files, ["review_file", "summarize"])
builder.add_edge("review_file", "summarize")
builder.add_edge("summarize", END)
graph = builder.compile()

# Uncapped (~1.01s for 4 x 1s workers):
result_fast = graph.invoke({"files": ["auth.py", "billing.py", "rag.py", "api.py"], "findings": []})

# Throttled to 2 concurrent workers (~2.01s, identical final state, 0 graph changes):
result_capped = graph.invoke(
    {"files": ["auth.py", "billing.py", "rag.py", "api.py"], "findings": []},
    config={"max_concurrency": 2},
)
```

### Pattern 2 — Live LLM Orchestrator–Worker (`33b_send_groq_orchestrator.py`)
Replace static `files` with a `planner` node using Pydantic structured output (`Plan(sub_questions: list[str])`), dispatch one Groq worker per sub-question via `Send`, and merge all sections cleanly in `combine`:

```python
from pydantic import BaseModel, Field

class Plan(BaseModel):
    sub_questions: list[str] = Field(description="3 focused sub-questions for the topic")

# planner (1 LLM call) -> dispatch_workers (N Send tickets) -> worker (N parallel LLM calls) -> combine (0 LLM calls)
```

## Historical learner lab record
Environment: `<PROJECT_ROOT>/support_ticket/` · Python `3.14.4`. All three receipts below were executed live by the learner.

### 1. `33_send_map_reduce.py` — Uncapped Parallel Fan-Out (`4` workers × `1s`)
| Observation | Verified live receipt |
| --- | --- |
| **Dispatcher** | `DISPATCHER CREATED 4 SEND TASKS` printed before any worker started |
| **Workers (`time.sleep(1)` each)** | `auth.py`, `billing.py`, `rag.py`, `api.py` all executed in parallel |
| **Reducer node** | `-> [SUMMARIZE] received 4 findings` |
| **Elapsed wall time** | **`ELAPSED: 1.01s`** (instead of `~4.0s` sequentially) |
| **Final state** | Merged all 4 findings via `operator.add` plus the joined `summary` string |

### 2. `33_send_map_reduce.py` — Rolling Concurrency Cap (`config={"max_concurrency": 2}`)
| Observation | Verified live receipt |
| --- | --- |
| **Graph code changes** | **Zero** — only passed `config={"max_concurrency": 2}` to `invoke()` |
| **Execution shape** | Same 4 workers ran in **2 rolling batches** of 2 |
| **Elapsed wall time** | **`ELAPSED: 2.01s`** (exact proof of 2 batches × `1s`) |
| **Final state** | Identical merged `findings` and `summary` |

### 3. `33b_send_groq_orchestrator.py` — Live Groq Orchestrator–Worker (`max_concurrency=2`)
Model: Groq `openai/gpt-oss-120b` (`reasoning_effort="low"`) with Pydantic `Plan` structured output.
- **Topic:** `"FastAPI security checklist"`
- **`planner` (Call #1):** generated `3` distinct FastAPI security sub-questions covering **auth/authz**, **security middleware/dependencies**, and **secrets/tokens**.
- **Fan-out:** printed `DISPATCHING 3 PARALLEL GROQ WORKERS` (`3` live Groq worker calls under `max_concurrency=2`).
- **Reduce:** printed `-> [COMBINE] merging 3 sections` (`0` extra LLM calls — pure Python merge).
- **Total elapsed wall time:** **`ELAPSED: 1.71s`** for **4 total Groq calls** (`1` planner + `3` workers + `0` combine).

## Mistakes and fixes
- **Forgetting `Annotated[list[...], operator.add]` on the collector key:** Spawning `N >= 2` workers writing to a plain `list[str]` raises `InvalidUpdateError` at the super-step barrier.
- **Returning a bare string instead of a 1-item list from a worker:** Always return `{"findings": [finding]}` so `operator.add` concatenates lists cleanly.
- **Ignoring the empty-list edge case:** If an LLM planner returns `sub_questions=[]`, returning `[]` skips `combine` and jumps straight to `END`. Return `"combine"` (or `"summarize"`) explicitly when the list is empty.
- **Spawning unbounded LLM workers without `max_concurrency`:** Always set `config={"max_concurrency": N}` in production so bursts never trip provider `429` rate limits.

## In production
::: tip Production Orchestrator–Worker checklist
1. **Cap both planner count AND concurrency:** Constrain the Pydantic `Plan` schema (e.g., `Field(min_length=1, max_length=6)`) *and* set `config={"max_concurrency": 3}` so a runaway LLM plan cannot spawn 50 concurrent API calls.
2. **Keep `combine` deterministic when possible:** In `33b_send_groq_orchestrator.py`, combining `3` well-structured sections in Python took `0` LLM calls and kept latency at `1.71s`. Only add a final synthesis LLM call if cross-section deduplication or rewriting is genuinely needed.
3. **Tag worker outputs for deterministic ordering:** Parallel workers can finish in any order; include an index or section title in each worker's payload if final report ordering matters.
:::

## Interview questions

::: question When do you need LangGraph `Send` instead of static parallel edges (`add_edge`)?
Use static parallel edges (Chapter `08`) when the exact branches are fixed at compile time (e.g., always Security Audit + Policy RAG Audit). Use **`Send`** when the number of parallel tasks (`N`) is only known at **runtime** — such as `N` changed files in a PR or `N` sub-questions generated by a planner LLM.
:::

::: question Why use `Send` instead of running `asyncio.gather()` inside one Python node?
`asyncio.gather()` hides all `N` tasks inside a single opaque node. `Send` makes each worker a first-class LangGraph execution task, giving you per-worker checkpoints and partial-failure pending writes, individual LangSmith traces, native per-worker streaming, and built-in `config={"max_concurrency": N}` throttling.
:::

::: question What happens if a `Send` dispatcher returns an empty list `[]`, and how do you handle it?
Returning `[]` schedules zero workers and jumps straight to `END`, skipping the downstream `summarize`/`combine` node. Guard with `if not state["items"]: return "summarize"` so the reduce node still runs cleanly and produces a valid fallback output.
:::

::: question How do you throttle `Send` fan-out in production without rewriting the graph?
Pass `config={"max_concurrency": N}` into `graph.invoke(...)` or `graph.ainvoke(...)`. LangGraph automatically runs the spawned `Send` workers in rolling batches of at most `N` concurrent tasks while producing the exact same reduced final state.
:::

## References
- [LangGraph Graph API — Map-Reduce & `Send`](https://docs.langchain.com/oss/python/langgraph/graph-api#send)
- [LangGraph Workflows & Agents (Orchestrator–Worker pattern)](https://docs.langchain.com/oss/python/langgraph/workflows-agents#orchestrator-worker)
- [Course repository](https://github.com/entbappy/Complete-Agentic-AI-Course)
