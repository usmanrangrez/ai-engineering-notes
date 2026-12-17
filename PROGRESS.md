# Learning progress

Last updated: 2026-12-17

## Current position
Core chatbot building blocks (Chapters `01–24`), the integrated resume project **DevGuard** (Chapter `25` — live), **Model Context Protocol (MCP)** fundamentals & LangGraph integration (Chapters `30–31`), **Subgraphs & State Boundaries** (Chapter `32` / `#29`), **`Send` / Dynamic Map-Reduce** (Chapter `33` / `#30`), **Guardrails & Action Constraints** (Chapter `35`), **Supervisor & Multi-Agent Orchestration** (Chapter `36`), **Memory across Conversations / Shared Long-Term Memory across Threads** (Chapter `39` / `#34`), and **Systematic AI Evaluation** (Chapter `40` / `#33`) are complete (`33` Read / `21` Planned):
- **RAG in LangGraph (Ch. `23` / Video 20 / Part 8):** `26_support_ticket_rag.py`
- **Human-in-the-Loop (Ch. `24` / Video 21 / Part 9 / `#28`):** `27_support_ticket_hitl.py` (safe tool vs. sensitive `issue_refund` with `interrupt()`, `Command(resume=...)`, and Approve / Edit / Reject paths)
- **Persistence (`#26` — redone hands-on, Ch. `12–15`):** `28_persistence_basics.py`, `29_persistence_time_travel.py` (`4 → 7` checkpoints fork), and `30_persistence_sqlite.py` (`SqliteSaver` across separate Python processes)
- **Streaming (`#27` — refreshed hands-on, Ch. `16`):** `31_streaming_modes.py` (`"messages"`, `get_stream_writer()` `"custom"`, combined modes, and `metadata["langgraph_node"]` filtering)
- **Integrated Resume Project — DevGuard (Ch. `25` — LIVE):** Full-stack AI PR & Engineering Policy Review Workbench combining parallel security + RAG audits, Pydantic contracts, SQLite persistence, SSE streaming, FastAPI backend, and React frontend with HITL Approve / Edit / Reject. Live: https://dev-guard-ecru.vercel.app/ · GitHub: https://github.com/usmanrangrez/DevGuard
- **MCP Fundamentals & LangGraph Integration (Ch. `30–31` — DONE):** Local `stdio` `FastMCP` server + raw `mcp` client (`Ch-1`), `Streamable HTTP` + MCP Inspector + multi-server `from langchain.mcp import MCPAdapter` (`Ch-2`), third-party `uvx` (`duckduckgo-mcp-server`) + remote HTTPS MCP (`https://docs.langchain.com/mcp`) (`Ch-3`), and LangGraph `StateGraph` + `Command(goto=..., update=...)` + `interrupt()` vs. `create_agent` (`Ch-4`; live run receipt for `langgraph_mcp_agent.py` was not logged).
- **Subgraphs & State Boundaries (Ch. `32` / `#29` — DONE):** Verified Pattern A (Shared Keys), Pattern B (Disjoint Wrapper), parent checkpointer inheritance + `interrupt()` replay (`32b_subgraph_interrupt.py`), and `Command.PARENT` fraud-escalation short-circuit (`32c_subgraph_command_parent.py`).
- **`Send` / Dynamic Map-Reduce (Ch. `33` / `#30` — DONE):** Verified uncapped `4`-worker parallel `Send` fan-out (`1.01s`), `config={"max_concurrency": 2}` rolling batches (`2.01s`, zero graph changes), and live Groq Orchestrator–Worker (`33b_send_groq_orchestrator.py`: `1` Pydantic `Plan` + `3` parallel workers + `0` combine calls in `1.71s`).
- **Guardrails & Action Constraints (Ch. `35` — DONE):** Verified deterministic (`0.01 ms`) vs. Groq judge (`1159.23 ms`) engines, `PIIMiddleware` (`redact`, `mask`, custom regex `block` -> `PIIDetectionError`), `@before_agent` / `@after_model` `can_jump_to` + `"jump_to"` pairing, live 4-hook firing order, `@wrap_model_call` timing + `@wrap_tool_call` `$500` refund cap (`0` executions), and `HumanInTheLoopMiddleware` (`approve` / `edit` via `edited_action` / `reject`).
- **Supervisor & Multi-Agent Orchestration (Ch. `36` — DONE):** Verified production split (~70–80% single agent/fixed workflow vs. ~20–30% multi-agent), idiomatic `create_agent` + `@tool` Subagents context firewall (`36a_supervisor_subagents.py`), stateful multi-turn `Command.PARENT` Handoffs with `[last_ai, transfer_msg]` pairing (`36b_handoffs_command.py`, `0` Triage calls on Turn 2), and `recursion_limit` + `GraphRecursionError` loop guard (`36c_loop_guard.py`).
- **Memory across Conversations / Shared Long-Term Memory (Ch. `39` / `#34` — DONE):** Verified Checkpointer (`thread_id`) vs. Store (`namespace`) vs. RAG distinction, `InMemoryStore` `put`/`get`/`search` overwrite & tenant isolation (`39a_store_basics.py`), `create_agent` cross-thread recall with server-injected `UserContext` + `ToolRuntime[UserContext]` (`39b_agent_cross_thread_memory.py`: Chat 1 saves `("users", "alex")`, brand-new Chat 2 recalls it with `0` prior thread messages, Sam's Chat 3 stays isolated at `0` items), and semantic memory search with `gemini-embedding-001` (`39c_semantic_memory.py`: zero-keyword allergy match `0.6746` + live `limit=2` unrelated filler `0.6129` motivating a minimum score threshold).
- **Systematic AI Evaluation (Ch. `40` / `#33` — DONE):** Verified local 7-case golden dataset with Code Grader + Pydantic `JudgeVerdict` catching both schema drift (`REJECT` vs. `DENY`, `3/7`) and missing policy rule (`6/7 -> 7/7` on `opened laptop`) (`40a_local_eval.py`); hosted EU LangSmith `client.evaluate` on `ch40-refund-demo` comparing `refund-demo-v1` (`0.67`, `0.58s`, `766` tokens, `$0.0004`, failed `"opened jacket"`) vs. `refund-demo-v2` (`1.00`, `0.21s` — **2.7x faster**) (`40b_langsmith_eval.py`); live `client.create_feedback` plotting `human_review = 1.0` in Monitoring (`40c_feedback.py`); and full EU LangSmith Production UI tour (`36a` waterfall trace, `handoff-demo-1` Threads replay, Monitoring dashboard).

**Next (Active Roadmap — Locked 8-Step High-ROI Order):**
1. **Ch. `36`** — Supervisor & Multi-Agent Orchestration *(DONE)*
2. **Ch. `39`** — Memory across Conversations (`#34`, LangGraph `Store`) *(DONE)*
3. **Ch. `40`** — Systematic AI Evaluation (`#33`, Hosted EU LangSmith Evals & Feedback) *(DONE)*
4. **Ch. `42` + `45` (combined)** — Corrective & Agentic RAG *(Next active milestone)*
5. **Ch. `28`** — FastAPI + PostgreSQL (`AsyncPostgresSaver`)
6. **Ch. `53`** — Production Operations *(folding in useful pieces of `37`, `38`, `41`)*
7. **Ch. `26`** — Docker + GitHub Actions CI/CD *(unit tests + Ch. `40` evals in CI)*
8. **Ch. `54`** — Capstone (`#35`)

*(Deferred / folded outside the active 8-step track: Chapters `27` [Render], `29` [TripMate], `34` [AgentWriter], standalone `37–38` & `41` [folded into Ch. `53`], `43–44`, and `46–52`.)*

Hosted EU LangSmith evaluation experiments (`refund-demo-v1` vs. `refund-demo-v2`) and live `human_review` feedback are now complete in Chapter `40`, closing Original Syllabus `#33`.

## Course backbone
DSwithBappy’s playlist: https://www.youtube.com/playlist?list=PLkz_y24mlSJZ9SFlc9O4Q4Grli5SQDbrB

Core backend coverage through numbered video 21 / chatbot Part 9, the integrated full-stack project (DevGuard, Ch. `25`), MCP (Ch. `30–31`), Subgraphs & State Boundaries (Ch. `32`), `Send` / Dynamic Map-Reduce (Ch. `33`), Guardrails & Action Constraints (Ch. `35`), Supervisor & Multi-Agent Orchestration (Ch. `36`), Memory across Conversations / LangGraph `Store` (Ch. `39`), and Systematic AI Evaluation (Ch. `40`) are complete (`33` Read / `21` Planned). Next is combined **Chapters `42` + `45` (Corrective & Agentic RAG)** in the locked 8-step high-ROI roadmap.

## Original syllabus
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
| 33 | LangSmith observability | Complete |
| 34 | Memory across threads | Complete |
| 35 | Recruitment capstone | Planned (Ch. 54) |

17/18 original topics fully complete (only `#35` Recruitment capstone in Ch. `54` remains). This is separate from the 54-chapter expanded roadmap.

## Notes chapters
- 01. Async Python for agents: Read — Prior completion recorded; original receipt unavailable
- 02. Pydantic contracts and structured output: Read — Completed hands-on
- 03. Model interfaces, tools, and framework roles: Read — Completed hands-on
- 04. State, nodes, edges, build and compile: Read — Completed hands-on
- 05. Sequential support-ticket workflow: Read — Completed hands-on
- 06. Conditional routing and nested decisions: Read — Completed hands-on
- 07. Bounded repair loops and runtime limits: Read — Completed hands-on
- 08. Parallel siblings, reducers, and AND-joins: Read — Completed hands-on
- 09. Parallel LLM reviews and structured-output failures: Read — Completed hands-on
- 10. Iterative refinement and hybrid evaluation: Read — Completed hands-on
- 11. Chatbot message state and add_messages: Read — Completed hands-on
- 12. Persistence, snapshots, and history: Read — Completed hands-on (redone visually with live receipts)
- 13. SQLite persistence across restarts: Read — Completed hands-on (redone across separate processes)
- 14. Recovery, continuation, and replay: Read — Completed hands-on (crash recovery verified live)
- 15. Edit messages and fork a checkpoint: Read — Completed hands-on (time-travel fork visual + receipt)
- 16. Streaming updates, state, text, and progress: Read — Completed hands-on (refreshed with combined modes + node filtering)
- 17. Conversation IDs, titles, and switching: Read — Completed hands-on
- 18. Durable directories and SQLite chat history: Read — Completed hands-on
- 19. LangSmith tracing and debugging: Read — Completed hands-on
- 20. Evaluation datasets and a local evaluator: Read — Introduced; dataset and local evaluator only
- 21. Tool calling in LangGraph: Read — Completed hands-on
- 22. Build the model–tool loop: Read — Completed hands-on
- 23. RAG in LangGraph: Read — Completed hands-on (with interactive visuals)
- 24. Human approval and interrupts: Read — Completed hands-on (Approve, Edit, Reject + interactive visuals)
- 25. Integrated project: DevGuard PR & Policy Workbench: Read — Completed hands-on (live full-stack app + interactive visual)
- 26. Docker, AWS, and GitHub Actions: Planned — Active roadmap (Step 7: Docker + GitHub Actions CI/CD)
- 27. A second deployment route: Render: Planned — Deferred for later
- 28. FastAPI and PostgreSQL application structure: Planned — Active roadmap (Step 5: AsyncPostgresSaver)
- 29. TripMate project study: Planned — Deferred for later
- 30. MCP fundamentals: stdio, Streamable HTTP & MCPAdapter: Read — Completed hands-on (Ch-1 to Ch-3 live receipts + interactive visuals)
- 31. MCP integration with LangGraph & HITL: Read — Architecture & code studied (live run receipt for `langgraph_mcp_agent.py` not logged)
- 32. Subgraphs and state boundaries: Read — Completed hands-on (4 live receipts + interactive visual)
- 33. Send and dynamic map-reduce: Read — Completed hands-on (3 live receipts + interactive visual)
- 34. AgentWriter project study: Planned — Deferred for later
- 35. Guardrails and action constraints: Read — Completed hands-on (6 lab receipts + interactive visual)
- 36. Supervisor and multi-agent orchestration: Read — Completed hands-on (3 live receipts + interactive visual)
- 37. Harness engineering: Planned — Folded into Ch. 53 (Production Operations)
- 38. Production loop engineering: Planned — Folded into Ch. 53 (Production Operations)
- 39. Memory across conversations: Read — Completed hands-on (3 live receipts + interactive visual)
- 40. Systematic AI evaluation: Read — Completed hands-on (3 live receipts + EU LangSmith UI verified + interactive visual)
- 41. LLM gateways and usage controls: Planned — Folded into Ch. 53 (Production Operations)
- 42. Corrective RAG: Planned — Next active milestone (Step 4: combined with Ch. 45)
- 43. Self-reflective RAG: Planned — Deferred for later
- 44. Self-correcting multi-agent deployment: Planned — Deferred for later
- 45. Agentic RAG with search tools: Planned — Next active milestone (Step 4: combined with Ch. 42)
- 46. FDE workflow and delivery project: Planned — Deferred for later
- 47. CloudOps Sentinel project study: Planned — Deferred for later
- 48. GraphRAG with Neo4j: Planned — Deferred for later
- 49. Multimodal RAG: Planned — Deferred for later
- 50. Production agentic RAG project: Planned — Deferred for later
- 51. Voice and vision project study: Planned — Deferred for later
- 52. Bedrock-based RAG integration: Planned — Deferred for later
- 53. Operate the application in production: Planned — Active roadmap (Step 6: folds in useful pieces of 37, 38, 41)
- 54. Recruitment-agent capstone: Planned — Active roadmap (Step 8: Capstone)

## Verified practical receipts
- Sequential ticket → policy → reply; category/policy mismatch diagnosed.
- Conditional clarification/account/negative-diagnosis/urgency branches and bounded repair; recursion-limit failure.
- Parallel siblings, concurrent-write error, reducer, explicit AND-join and unequal-depth dependencies.
- Parallel LLM reviews and case-sensitive structured-output tool-name failure.
- Iterative deterministic and semantic evaluation; paraphrase blind spot; history and bounded revision.
- InMemorySaver turns/history; SQLite restart; checkpoint inspection; failure recovery; edit/fork and replay concepts.
- Streaming updates/values/messages/custom, combined modes and saved final state.
- UUID directory, titles, switching, fresh chats, JSON directory restart and SQLite message restart.
- LangSmith live trace and exact prompt, names/tags/metadata, two-turn thread, failed node, traced Python helper, hidden payloads.
- Dataset two examples visible; local evaluator true/false. Full experiment pending.
- Tool calling (`24_support_ticket_tools.py`): `@tool`, `bind_tools`, `AIMessage.tool_calls`, `ToolMessage.tool_call_id`, `ToolNode`, `tools_condition`, and back edge; greeting 0 calls, `ORD-42` 1 lookup + second model call.
- ReAct loop (`25_support_ticket_react.py`): dependent two-tool chain `ORD-42` → `TRK-8317` → `IN_TRANSIT`; 3 model calls requesting `1, 1, 0` tools with `tools_enabled=False` on call 3.
- RAG in LangGraph (`26_support_ticket_rag.py`): `my_paper.pdf` (15 pages, 44 chunks, page-3 overlap `145` chars), `gemini-embedding-001` (`3072` dims), cosine similarity (`0.7528` rainfall vs `0.4796` pizza), `InMemoryVectorStore` JSON persistence (`my_paper_index.json`), `@tool def rag_tool`, and 3-path LangGraph execution citing `my_paper.pdf` pages 4 and 5.
- Human-in-the-Loop (`27_support_ticket_hitl.py`): 1-node `interrupt()` restart proof, structured dict Approve/Edit/Reject resumes, and 4-path Groq agent (`get_order_status` unpaused vs. `issue_refund` paused with Approve `$120`, Edit `$50`, Reject).
- Persistence redo (`28_persistence_basics.py`, `29_persistence_time_travel.py`, `30_persistence_sqlite.py`): 4-snapshot history & thread isolation, crash recovery via `invoke(None)` skipping `classify`, time-travel fork via `update_state` (`4 → 7` checkpoints), and `SqliteSaver` loading saved state across separate Python processes with 0 nodes run.
- Streaming refresh (`31_streaming_modes.py`): `45` live Groq token chunks, `get_stream_writer()` custom progress events, combined `["messages", "custom"]` stream, and `langgraph_node` filtering hiding internal `classify_node` tokens (`DEL`/`IVERY`).
- DevGuard (Ch. `25`): Live full-stack AI PR & Engineering Policy Review Workbench (LangGraph parallel security + RAG audits, Pydantic contracts, SQLite persistence, SSE streaming, FastAPI backend, React frontend with HITL Approve / Edit / Reject). Deployed at https://dev-guard-ecru.vercel.app/.
- MCP Fundamentals (Ch. `30`, `<MCP_PROJECT_ROOT>`, Python `3.14.4`, `fastmcp 4.2.7`, `langchain 1.5.2` with `langchain[mcp]`):
  - `Ch-1_CreateMCP`: Local `stdio` `FastMCP` server (`fetch`, `process(path: str)`), raw `mcp` client (`stdio_client`, `ClientSession`, `initialize`, `list_tools`, `call_tool`), migrated off archived `langchain-mcp-adapters` to official `from langchain.mcp import MCPAdapter`.
  - `Ch-2_StreamableHTTP`: `Streamable HTTP` server (`transport="streamable-http"` on `http://127.0.0.1:8000/mcp`), MCP Inspector UI (`npx @modelcontextprotocol/inspector`), multi-server `MCPAdapter({"mcpServers": ...})` combining `stdio` + HTTP (`4` `StructuredTool`s + live `POST /mcp` call).
  - `Ch-3_ThirdPartyMCP`: Community `uvx` server (`duckduckgo-mcp-server`, observed real HTML bot-block gracefully returned) + live remote HTTPS MCP (`https://docs.langchain.com/mcp`, discovered 3 docs tools and returned live `MCPAdapter` docs).
- MCP + LangGraph Integration (Ch. `31`, `Ch-4_LangGraphMCP`): Studied `MCPAdapter` + LangGraph `StateGraph` + `Command(goto=..., update=...)` + `interrupt()` vs. `create_agent`. Live run receipt for `langgraph_mcp_agent.py` was not logged and is marked accordingly.
- Subgraphs & State Boundaries (Ch. `32`, `<PROJECT_ROOT>/support_ticket/`, Python `3.14.4`):
  - `32_subgraphs.py` Pattern A (Shared Keys): `Subgraoh saw keys ['ticket', 'audit_verdict']`, private `raw_chunks` readable inside subgraph (`['Rule $4: 30-day refund window']`) and stripped from final parent state `{'ticket': 'Refund ORD-42', 'audit_verdict': 'ELIGIBLE', 'customer_tier': 'VIP'}`.
  - `32_subgraphs.py` Pattern B (Disjoint Wrapper): `Subgraph saw keys ['query']`, wrapper received `{'query': ..., 'internal_notes': [...], 'verdict': 'APPROVED: within 30-day return window'}` and projected `{'user_question': 'Can I return my order after 25 days?', 'final_answer': 'APPROVED: within 30-day return window'}`.
  - `32b_subgraph_interrupt.py`: Call 1 ran `check_amount` + `human_gate` and paused with `Interrupt(value={'order_id': 'ORD-42', 'amount': 120}, id='<INTERRUPT_ID>', response_schema=None)`; Call 2 skipped `check_amount` (`1` run total), replayed `human_gate` (`2` runs total), and returned `{'order_id': 'ORD-42', 'amount': 120, 'status': 'APPROVED'}`.
  - `32c_subgraph_command_parent.py`: TEST 1 (`$120`) ran `fraud_check -> issue_refund -> send_receipt` (`verdict='REFUND_ISSUED'`, `alert='RECEIPT_SENT'`); TEST 2 (`$5000`) jumped via `Command(goto='escalate_fraud', update={'alert': 'FRAUD_BLOCKED'}, graph=Command.PARENT)` skipping `issue_refund` and `send_receipt` (`verdict='ESCALATED_TO_SECURITY'`, `alert='FRAUD_BLOCKED'`).
- `Send` / Dynamic Map-Reduce (Ch. `33`, `<PROJECT_ROOT>/support_ticket/`, Python `3.14.4`):
  - `33_send_map_reduce.py` (uncapped): `DISPATCHER CREATED 4 SEND TASKS`, 4 parallel workers (`auth.py`, `billing.py`, `rag.py`, `api.py`, `time.sleep(1)` each) -> `-> [SUMMARIZE] received 4 findings`, `ELAPSED: 1.01s`, merged all 4 findings + joined summary.
  - `33_send_map_reduce.py` (`config={"max_concurrency": 2}`): same 4 workers in 2 rolling batches -> `ELAPSED: 2.01s`, identical final state, zero graph code changes.
  - `33b_send_groq_orchestrator.py` (Groq `openai/gpt-oss-120b`, `reasoning_effort="low"`, Pydantic `Plan`, `max_concurrency=2`): topic `"FastAPI security checklist"` -> `planner` generated 3 distinct sub-questions -> `DISPATCHING 3 PARALLEL GROQ WORKERS` -> `-> [COMBINE] merging 3 sections`, `ELAPSED: 1.71s` (`1` planner + `3` workers + `0` combine).
- Guardrails & Action Constraints (Ch. `35`, `<PROJECT_ROOT>/support_ticket/`, Python `3.14.4`, `langchain 1.6.0`, `langgraph 1.3.3`, Groq `openai/gpt-oss-120b` `reasoning_effort="low"`):
  - `35a_guardrail_engines.py`: Deterministic (`0.01 ms`) vs. Groq judge (`1159.23 ms`); both printed `[BLOCKED]` (`hack`), `[ALLOWED]` (`France`), `[BLOCKED]` (`malware` — demonstrating deterministic false positive + Fail Closed / `max_tokens=20` reasoning-model caveat).
  - `35b_pii_middleware.py`: `PIIMiddleware` redacted `<TEST_EMAIL>` to `[REDACTED_EMAIL]` and masked `4242-4242-4242-4242` to `****-****-****-4242` before Groq; custom `api_key` regex blocked with `PIIDetectionError` (`0` LLM calls).
  - `35c_before_agent.py` & `35c2_jump_to_model.py`: `@before_agent(can_jump_to=["end"])` live mistake/fix proved omitting `"jump_to": "end"` still ran Groq; `@after_model(can_jump_to=["model"])` caught Draft 1 missing `'30-day'`, teleported back to Groq (`TOTAL MESSAGES IN STATE: 4`), Draft 2 included `30-day` with `already_retried` safely handling Unicode non-breaking hyphen.
  - `35d_hook_timing.py`: Live firing order on `get_order_status('ORD-42')` (`1` tool call, `2` Groq calls): `BEFORE_AGENT` (`1x`), `BEFORE_MODEL` (`2x`, `messages` `1 -> 3`), `AFTER_MODEL` (`2x`, `tool_calls` `1 -> 0`), `AFTER_AGENT` (`1x`, stamping `[Checked by Support Guardrails]` once in place via `AIMessage(id=last.id, ...)`).
  - `35e_wrap_hooks.py`: `@wrap_model_call` timed Groq (`445 ms`, `519 ms`); `@wrap_tool_call` intercepted `issue_refund({'amount': 5000, 'order_id': 'ORD-42'})` and skipped `handler(request)` (`0` executions).
  - `35f_hitl_middleware.py`: `HumanInTheLoopMiddleware` — TEST 1 `get_order_status('ORD-42')` `PAUSED? False` (`in transit`); TEST 2 `issue_refund` `PAUSED? True` -> human `edit` via `edited_action` refunded `$50` instead of `$120`; TEST 3 `delete_records` `PAUSED? True` -> human `reject` (`0` executions, polite DBA refusal).
- Supervisor & Multi-Agent Orchestration (Ch. `36`, `<PROJECT_ROOT>/support_ticket/`, Python `3.14.4`, `langchain 1.6.0`, `langgraph 1.3.3`, Groq `openai/gpt-oss-120b` `reasoning_effort="low"`):
  - Environment check: `from langchain.agents import create_agent` succeeded; `langgraph.__version__` raised `AttributeError: module 'langgraph' has no attribute '__version__'` (use `importlib.metadata.version("langgraph")`).
  - `36a_supervisor_subagents.py` Layer 1 (standalone `billing_agent`): `lookup_invoice_dump('ORD-42')` + `issue_refund('ORD-42', amount=80)` -> 6 messages (`[0] HumanMessage (37 chars)`, `[1] AIMessage (0 chars)`, `[2] ToolMessage (866 chars)`, `[3] AIMessage (0 chars)`, `[4] ToolMessage (45 chars)`, `[5] AIMessage (30 chars)`), `FINAL REPLY: Refund processed, ref ID RF-9.`
  - `36a_supervisor_subagents.py` Layer 2 (`supervisor_agent` wrapping `billing_agent` and `warranty_agent` as `@tool`s): Billing used 6 internal messages -> returned ONLY 30 chars (`'Refund processed, ref ID RF-9.'`); Warranty used 4 internal messages -> returned ONLY 64 chars (`'Yes, the warranty covers a damaged replacement within 12 months.'`); Supervisor ended with 6 clean messages (`84`, `0`, `30`, `0`, `64`, `248` chars), proving raw 866-char ledger & boilerplate stayed isolated.
  - `36b_handoffs_command.py` (`SupportState(MessagesState)` with `active_agent: str`, `transfer_to_billing(runtime: ToolRuntime)` returning `Command(goto="billing", update={"active_agent": "billing", "messages": [last_ai, transfer_msg]}, graph=Command.PARENT)`, `InMemorySaver`, `thread_id="handoff-demo-1"`): Turn 1 printed `[ROUTER] active_agent='triage'` -> `[TRIAGE -> BILLING] Command.PARENT handoff!` -> Billing asked directly for last 4 digits; Turn 2 (`"The last 4 digits are 4242."`) printed `[ROUTER] active_agent='billing'` -> `[BILLING TOOL] refund_duplicate_charge(last4='4242')` -> `'Your duplicate charge has been refunded.'` (`0` Triage calls on Turn 2).
  - `36c_loop_guard.py` (deterministic ping-pong `billing` <-> `warranty` with `config={"recursion_limit": 4}` + `except GraphRecursionError:`): printed `[HOP 1]` through `[HOP 4]`, then `[GUARD TRIGGERED] Stopped ping-pong loop after 4 steps!` and `FALLBACK REPLY: Escalating your ticket to a human agent.` (clean exit, no traceback).
- Memory across Conversations / Shared Long-Term Memory (Ch. `39` / `#34`, `<PROJECT_ROOT>/support_ticket/`, Python `3.14.4`, `langchain 1.6.0`, `langgraph 1.3.3`, Groq `openai/gpt-oss-120b` `reasoning_effort="low"`, Google `gemini-embedding-001` `3072` dims):
  - `39a_store_basics.py`: `InMemoryStore` `put`/`get`/`search` on `("users", "alex")` vs. `("users", "sam")` — observed `EXACT GET: style -> {'text': 'Prefers short bullet answers'}`, `MISSING KEY: None`, `ALEX'S MEMORIES (2 total):` `[style] -> {'text': 'Prefers short bullet answers with code examples'}` and `[stack] -> {'text': 'Uses Python 3.14 and FastAPI'}` (in-place overwrite + tenant isolation).
  - `39b_agent_cross_thread_memory.py`: `create_agent` with `checkpointer=InMemorySaver()`, `store=store`, `context_schema=UserContext`, `ToolRuntime[UserContext]` — Chat 1 (`thread='chat-1'`, `alex`): `[STORE PUT] ns=('users', 'alex') key='answer_style' fact='User prefers short 2-bullet answers.'`, `[STORE SEARCH] ns=('users', 'alex') -> 1 item(s)`, replied in 2 concise bullets; Chat 2 (`thread='chat-2'`, `alex`, brand-new thread): `[STORE SEARCH] ns=('users', 'alex') -> 1 item(s)`, explained Docker container automatically in 2 bullets despite `0` prior thread messages; Chat 3 (`thread='chat-3'`, `sam`): `[STORE SEARCH] ns=('users', 'sam') -> 0 item(s)`, confirmed no saved preferences for Sam.
  - `39c_semantic_memory.py`: `InMemoryStore(index={"embed": GoogleGenerativeAIEmbeddings(model="gemini-embedding-001"), "dims": 3072, "fields": ["text"]})` with 4 unrelated memories `m1..m4`, `query='Which foods should we keep off the dinner menu?'`, `limit=2` — observed `score=0.6746 | [m3] -> Allergic to peanuts and avoids shellfish.` (zero shared keywords) and `score=0.6129 | [m1] -> Prefers short 2-bullet explanations.` (live production gotcha proving `limit=2` fills unrelated slots without a minimum score threshold such as `>= 0.65`).
- Systematic AI Evaluation (Ch. `40` / `#33`, `<PROJECT_ROOT>/support_ticket/`, Python `3.14.4`, `langchain 1.6.0`, `langgraph 1.3.3`, Groq `openai/gpt-oss-120b` `reasoning_effort="low"`, EU LangSmith `eu.smith.langchain.com` via `LANGSMITH_ENDPOINT=https://eu.api.smith.langchain.com`):
  - `40a_local_eval.py`: 7-case golden dataset (including learner-added 31-day boundary + `"Bought 5 days ago, opened jacket." -> APPROVE`) with Code Grader + Pydantic `JudgeVerdict` LLM Judge — caught two real bugs cleanly: (1) Schema/label contract drift (`got=REJECT` vs `expected=DENY` caused Code Grader `3/7` on both `PROMPT_V1` and `PROMPT_V2` while LLM Judge gave `PASS` on meaning), and (2) Policy bug on Case 3 (`"Bought 5 days ago, opened laptop."`: `PROMPT_V1` scored `LLM Judge: 6/7` -> `PROMPT_V2` fixed it to `7/7` without breaking Case 7 `opened jacket`).
  - `40b_langsmith_eval.py`: Hosted EU LangSmith dataset `ch40-refund-demo` (`3` examples, `Literal["APPROVE", "DENY"]`, `exact_decision` grader, `client.evaluate`) — `refund-demo-v1` (`3/3` runs, `0%` error rate): `exact_decision = 0.67` (`2/3`), P50/P99 Latency `0.58s`, `766` total tokens (`489` in / `277` out), `$0.0004` total cost, catching real live prompt ambiguity on Row 1 (`"Bought 5 days ago, opened jacket."` expected `APPROVE`, returned `DENY`); `refund-demo-v2` (2-line unambiguous prompt fix, `3/3` runs, `0%` error rate): `exact_decision = 1.00` (`3/3`), P50/P99 Latency dropped **2.7x** from `0.58s` to `0.21s`.
  - `40c_feedback.py`: Pre-generated `run_id = uuid4()` passed in `config={"run_id": run_id}` + `client.create_feedback(run_id=run_id, key="human_review", score=1.0, comment=...)` — verified live in EU LangSmith Monitoring Dashboard under `Feedback Scores`: brand-new `human_review` chart plotted `1.0` on `2026-12-17` (`Get started` `4/4`).
  - LangSmith Production UI Tour (`Support Ticket Learning`): inspected `36a` Supervisor tracing waterfall (`2.85s`, `3.047K` tokens, `$0.001122`, 26 nested steps, yellow `ChatGroq` calls, green nested tools `ask_billing` -> `lookup_invoice_dump` / `issue_refund`, `Attributes -> Invocation Params -> tools`, `Add to Dataset`, `Playground`), `Threads` multi-turn replay (`handoff-demo-1`, 2 turns, `1.046K` tokens, `$0.0003904`, visibly proving Turn 2 skipped Triage), and `Monitoring` (`Traces`, `LLM Calls`, `Cost & Tokens`, `Tools`, `Run Types`, `Feedback Scores`, `+ Alert`, `Online Evaluators`).

## Environment record
Use Python `3.14.x` (`3.14.4` verified) and `uv` in the learner's existing project. Public notes use `<PROJECT_ROOT>` / `<MCP_PROJECT_ROOT>`; no real local paths are published. Observed package checkpoints: `langchain-core 1.8.4`, `langsmith 0.16.0`, `langchain-groq 1.2.1` (LangSmith checkpoint); `fastmcp 4.2.7`, `langchain 1.5.2` with `langchain[mcp]` (MCP checkpoint); `langchain 1.6.0`, `langchain-core 1.9.4`, `langgraph 1.3.3` on Python `3.14.4` (Guardrails Ch. `35`, Supervisor Ch. `36`, Long-Term Memory Ch. `39`, & Systematic AI Evaluation Ch. `40` checkpoints; EU LangSmith `eu.api.smith.langchain.com`). Active verified models: Groq `openai/gpt-oss-120b` (`reasoning_effort="low"`) for chat and Google `gemini-embedding-001` (`3072` dims) for embeddings.

## Preferences
Read `TEACHING.md`. One action per teaching message; small steps; prediction before tests; receipts before advancing; complete files on request; explanation before code; direct respectful language; backend first; distinguish Bappy coverage from additions; prefer interactive visuals; avoid deprecated packages (`langchain-community`, archived `langchain-mcp-adapters`) and avoid temporary `uv run --with ...` commands (install needed packages normally with `uv add`).

## Publication
Public repository: `usmanrangrez/ai-engineering-notes`. Ask before every `git commit` and `git push`. Verify the remote commit and live GitHub Pages deployment before reporting publication complete.
