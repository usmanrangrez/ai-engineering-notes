# One working roadmap

Follow DSwithBappy’s course order as the backbone, insert prerequisites where needed, and audit anything the original syllabus leaves uncovered. Do not restart completed lessons.

## Current checkpoint
**Completed (`32` Read / `22` Planned):** Chapters `01–24` (Async Python, Pydantic, LangGraph core patterns, Persistence, Streaming, LangSmith tracing, Tools, ReAct, RAG, Human-in-the-Loop), Chapter `25` (**DevGuard** — live full-stack integrated project), Chapters `30–31` (**MCP Fundamentals & LangGraph Integration**), Chapter `32` (**Subgraphs & State Boundaries**, `#29`), Chapter `33` (**`Send` / Dynamic Map-Reduce**, `#30`), Chapter `35` (**Guardrails & Action Constraints**), Chapter `36` (**Supervisor & Multi-Agent Orchestration**), and Chapter `39` (**Memory across Conversations**, `#34`).

**Active next:** **Chapter `40` — Systematic AI Evaluation (`#33`)**, continuing the locked 8-step high-ROI roadmap below.

## Original 18-topic checklist
`16/18` original topics are fully complete (`#33` core tracing done, hosted eval pending in Ch. `40`; `#35` capstone planned in Ch. `54`). This is distinct from the 54-chapter expanded roadmap.

| Original topic | Scope | Status |
| --- | --- | --- |
| 18 | Async programming | Complete |
| 19 | Pydantic | Complete |
| 20 | LangChain versus LangGraph | Complete |
| 21 | Core components | Complete |
| 22 | Sequential workflow | Complete |
| 23 | Conditional workflow and bounded loops | Complete |
| 24 | Parallel workflow | Complete |
| 25 | Iterative workflow | Complete |
| 26 | Persistence and checkpointers | Complete (redone hands-on) |
| 27 | Streaming | Complete (refreshed hands-on) |
| 28 | Human-in-the-loop | Complete |
| 29 | Subgraphs | Complete |
| 30 | Send / map-reduce | Complete |
| 31 | Tool calling as a graph | Complete |
| 32 | ReAct from scratch | Complete |
| 33 | LangSmith observability | Core tracing complete; hosted eval pending (Ch. 40) |
| 34 | Memory across threads | Complete |
| 35 | Recruitment capstone | Planned (Ch. 54) |

## Active learning order ahead (Locked 8-step high-ROI track)
1. **Ch. `36`:** Supervisor & Multi-Agent Orchestration *(DONE)*
2. **Ch. `39`:** Memory across Conversations (`#34`, LangGraph `Store`) *(DONE)*
3. **Now — Ch. `40`:** Systematic AI Evaluation *(closes `#33` hosted LangSmith eval)*
4. **Ch. `42` + `45` (combined):** Corrective & Agentic RAG
5. **Ch. `28`:** FastAPI + PostgreSQL (`AsyncPostgresSaver`)
6. **Ch. `53`:** Production Operations *(folding in useful pieces of `37`, `38`, `41`)*
7. **Ch. `26`:** Docker + GitHub Actions CI/CD *(unit tests + Ch. `40` evals in CI)*
8. **Ch. `54`:** Recruitment-Agent Capstone (`#35`)

## Intentionally deferred / folded chapters
- **Chapter `27`:** Render deployment route
- **Chapter `29` & `34`:** TripMate & AgentWriter project studies
- **Chapters `37–38` & `41`:** Harness engineering, production loops, and LLM gateways *(useful pieces folded into Ch. `53`)*
- **Chapters `43–44` & `46–52`:** Self-RAG, multi-agent deployment study, and additional RAG/cloud/multimodal project studies

Project videos are architecture studies plus focused implementations. Repeated scaffolding is reviewed briefly. A project is not marked complete merely because a related library was mentioned.

## Course and timestamp policy
[DSwithBappy course playlist](https://www.youtube.com/playlist?list=PLkz_y24mlSJZ9SFlc9O4Q4Grli5SQDbrB)

Verified individual video links start at `00:00`. Fine-grained timestamps are added only when verified against the actual transcript/video. Chapters without verified video timestamps link to the course playlist and explicitly note that exact timestamps are unverified. No estimated timestamp is presented as evidence.

## Recruitment capstone
Requirements → draft/refine job description → human approval → posting → application monitoring → assist shortlisting → interview scheduling → offer drafting → renegotiation. Consequential hiring decisions and external actions require deliberate human and authorization boundaries.
