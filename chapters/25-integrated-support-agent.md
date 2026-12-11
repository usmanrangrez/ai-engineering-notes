## What it is and why it matters
Isolated scripts prove individual mechanics (RAG, parallel branches, checkpoints, streaming, HITL), but real AI engineering is **system integration**: wiring those mechanics behind a real HTTP API, persisting thread state across requests, streaming live progress to a browser, and pausing safely for human sign-off. **DevGuard** is the integrated full-stack milestone for this curriculum — an **AI PR & Engineering Policy Review Workbench** that combines every core LangGraph capability from Chapters `01–24` into one live application.

- **Live deployment:** [dev-guard-ecru.vercel.app](https://dev-guard-ecru.vercel.app/)
- **Source repository:** [github.com/usmanrangrez/DevGuard](https://github.com/usmanrangrez/DevGuard)

## Architecture overview: how the pieces fit together

Step through the 4 stages of a DevGuard PR review below to see how FastAPI, LangGraph, parallel audit branches, SQLite checkpoints, SSE streaming, and the React HITL panel coordinate:

::: visual devguard-architecture | Interactive 4-step DevGuard architecture walkthrough from PR submission through parallel audits, SSE streaming, and HITL resume

### Capability map (Chapters 01–24 in one system)

| Capability | Chapter(s) | Role inside DevGuard |
| --- | --- | --- |
| **Pydantic contracts** | Ch. `02`, `09` | Typed request/response schemas and structured audit outputs so the UI renders deterministic findings instead of brittle regex-parsed prose. |
| **Parallel fan-out & join** | Ch. `08–09` | Security audit branch and Engineering Policy RAG audit branch run concurrently and merge cleanly before synthesis. |
| **RAG over policy docs** | Ch. `23` | Retrieves grounded internal engineering policy rules so review comments cite actual policy rather than generic LLM advice. |
| **SQLite persistence** | Ch. `12–15`, `18` | Checkpoints each review `thread_id` so paused reviews survive page refreshes and server restarts. |
| **SSE streaming** | Ch. `16` | Streams live node status and tokens from FastAPI to the React frontend so reviewers see work in real time. |
| **Human-in-the-Loop (`interrupt`)** | Ch. `24` | Pauses before finalizing/posting high-impact review decisions so a human engineer can **Approve**, **Edit**, or **Reject** via `Command(resume=...)`. |

::: mental-model Backend-first separation of concerns
DevGuard keeps **all orchestration, state, persistence, and safety boundaries inside LangGraph + FastAPI**. The React frontend never talks directly to the LLM or mutates workflow state; it only submits PR inputs, renders the Server-Sent Events (SSE) stream, and posts structured human decisions back to the `/resume` endpoint with the active `thread_id`.
:::

## Core engineering patterns verified in DevGuard

### 1. Parallel audits without state collision
Running security analysis and policy RAG in parallel cuts wall-clock latency, but both branches must write to disjoint keys or reducer-backed lists (`Annotated[list[...], operator.add]`) so LangGraph does not raise `InvalidUpdateError` on concurrent writes.

### 2. Durable HITL across stateless HTTP requests
HTTP requests are short-lived, whereas human code reviews take minutes or hours. DevGuard splits execution into two clean HTTP calls tied together by `thread_id`:
1. **`POST /review` (start & stream):** Runs the graph until `interrupt(payload)` pauses execution and persists the snapshot to SQLite; SSE emits the pending review payload to React.
2. **`POST /resume` (human decision):** Loads the saved checkpoint for `thread_id` and invokes `Command(resume={"action": "approve" | "edit" | "reject", ...})` to finish the workflow.

::: warning Production boundary check
In a multi-user production deployment, a `thread_id` alone is not authorization. The `/resume` endpoint must verify the authenticated reviewer's identity and role before resuming a paused graph, and SQLite should be replaced with a managed database checkpointer (`PostgresSaver`) when scaling past a single instance.
:::

## Historical learner project record
- **Status:** Built and deployed live ([DevGuard live app](https://dev-guard-ecru.vercel.app/), [GitHub repo](https://github.com/usmanrangrez/DevGuard)).
- **Stack:** LangGraph (parallel security + RAG audits, Pydantic contracts, SQLite persistence, `interrupt()` HITL), FastAPI backend with SSE streaming, React frontend with Approve / Edit / Reject controls.
- **Scope note:** Chapters `26–29` (Docker/AWS/CI, Render, FastAPI+PostgreSQL, TripMate) were intentionally deferred for later after shipping DevGuard, advancing directly to MCP (Chapters `30–31`) and Subgraphs (Chapter `32`).

## Interview questions

::: question Why stream via SSE from FastAPI instead of waiting for one giant JSON response?
An LLM workflow with parallel audits and RAG takes several seconds. Waiting for one blocking HTTP response risks proxy timeouts and leaves the user staring at a blank spinner. Streaming node progress and tokens over Server-Sent Events (SSE) gives immediate feedback and cleanly delivers the `interrupt()` payload the moment human approval is required.
:::

::: question Why does DevGuard need a persistent checkpointer even if each PR review feels like a single session?
Because Human-in-the-Loop pauses execution between two completely separate HTTP requests. Without a durable checkpointer (`SqliteSaver` or `PostgresSaver`), the paused graph state lives only in RAM and disappears on worker recycle, deploy, or browser reload.
:::

::: question How do you prevent two parallel audit nodes from overwriting each other's findings?
Give each branch its own dedicated state key (e.g., `security_findings` and `policy_findings`) or declare a shared list field with a reducer (`Annotated[list[Finding], operator.add]`), then merge both outputs in an explicit downstream join node.
:::

## References
- [DevGuard repository](https://github.com/usmanrangrez/DevGuard)
- [DevGuard live application](https://dev-guard-ecru.vercel.app/)
- [LangGraph application structure](https://docs.langchain.com/oss/python/langgraph/application-structure)
- [LangGraph persistence & interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
