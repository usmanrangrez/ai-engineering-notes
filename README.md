# AI Engineering Notes

A public study handbook for Python, LangGraph, RAG, Human-in-the-Loop, MCP, Subgraphs, `Send` Map-Reduce, Guardrails, and production-oriented AI engineering. **30 study chapters** (`01–25`, `30–33`, and `35`) explain definitions, mental models, interactive step-through visuals, small code steps, runnable examples, and self-check exercises for readers learning each topic from first principles. Based on DSwithBappy’s course and guided labs. Explanations are original; receipts are sanitized historical learner outputs.

Live teaching site: https://usmanrangrez.github.io/ai-engineering-notes/

## Start learning

Open [Start here](https://usmanrangrez.github.io/ai-engineering-notes/start.html) for prerequisites and setup. The [offline examples](examples/) make no model calls; [author verification receipts](examples/VERIFIED.md) distinguish new executed examples from historical learner runs. Planned chapters remain outlines.

## Current checkpoint
**DevGuard (Ch. `25`) is live**, **MCP (Ch. `30–31`)**, **Subgraphs (Ch. `32` / `#29`)**, **`Send` / Dynamic Map-Reduce (Ch. `33` / `#30`)**, and **Guardrails & Action Constraints (Ch. `35`) are complete**. **Chapter `36`: Supervisor & Multi-Agent Orchestration** is next (Ch. `34` AgentWriter is deferred for later). `15/18` original syllabus topics are fully complete (`#33` core tracing done; `#34` isolated threads done). Chapters `26–29` (deployment & TripMate) are intentionally deferred for later.

## Build locally
Requires Python 3.10+; no third-party build packages.
```bash
python3 build.py
python3 check.py
python3 -m http.server 8000 --directory site
```
Open http://localhost:8000. GitHub Pages serves the generated site with relative URLs, including under a repository subpath.

## Structure
```text
chapters/              Markdown teaching chapters
examples/              complete offline Python labs and verification receipts
START.md               independent-reader setup and study guide
chapters.json          order, status, course links and summaries
assets/                shared CSS, JavaScript and favicon
build.py               reusable static HTML generator
check.py               link, content, privacy and build checks
site/                  generated, ignored by Git
PROGRESS.md            learning state and preferences
TEACHING.md            filled-in teaching and notes agreement
ROADMAP.md             original and combined coverage
.github/workflows/     GitHub Pages build and deployment
```

## Publish after explicit approval
Create the public repository, commit the reviewed source on main and push only after user approval. In Settings → Pages choose GitHub Actions as the source. The workflow builds and checks the site, uploads site/, and deploys it. Future main pushes update it only after their own approval. Check workflow success and the live URL before reporting publication complete.

## Chapters
| Chapter | Status | Coverage |
| --- | --- | --- |
| [01. Async Python for agents](chapters/01-async-python.md) | Read | Prior completion recorded; original receipt unavailable |
| [02. Pydantic contracts and structured output](chapters/02-pydantic-contracts.md) | Read | Completed hands-on |
| [03. Model interfaces, tools, and framework roles](chapters/03-interfaces-and-tools.md) | Read | Completed hands-on |
| [04. State, nodes, edges, build and compile](chapters/04-graph-core.md) | Read | Completed hands-on |
| [05. Sequential support-ticket workflow](chapters/05-sequential-workflow.md) | Read | Completed hands-on |
| [06. Conditional routing and nested decisions](chapters/06-conditional-routing.md) | Read | Completed hands-on |
| [07. Bounded repair loops and runtime limits](chapters/07-bounded-loops.md) | Read | Completed hands-on |
| [08. Parallel siblings, reducers, and AND-joins](chapters/08-parallel-workflows.md) | Read | Completed hands-on |
| [09. Parallel LLM reviews and structured-output failures](chapters/09-parallel-llm-reviews.md) | Read | Completed hands-on |
| [10. Iterative refinement and hybrid evaluation](chapters/10-iterative-refinement.md) | Read | Completed hands-on |
| [11. Chatbot message state and add_messages](chapters/11-chatbot-message-state.md) | Read | Completed hands-on |
| [12. Persistence, snapshots, and history](chapters/12-checkpoints-and-history.md) | Read | Completed hands-on |
| [13. SQLite persistence across restarts](chapters/13-sqlite-persistence.md) | Read | Completed hands-on |
| [14. Recovery, continuation, and replay](chapters/14-recovery-and-replay.md) | Read | Tutor extension, learner-run recovery lab |
| [15. Edit messages and fork a checkpoint](chapters/15-edit-and-fork.md) | Read | Tutor extension, learner-run edit lab |
| [16. Streaming updates, state, text, and progress](chapters/16-streaming.md) | Read | Completed hands-on |
| [17. Conversation IDs, titles, and switching](chapters/17-conversation-management.md) | Read | Completed hands-on |
| [18. Durable directories and SQLite chat history](chapters/18-durable-conversations.md) | Read | Completed hands-on |
| [19. LangSmith tracing and debugging](chapters/19-langsmith-observability.md) | Read | Completed hands-on |
| [20. Evaluation datasets and a local evaluator](chapters/20-evaluation-introduction.md) | Read | Introduced; dataset and local evaluator only |
| [21. Tool calling in LangGraph](chapters/21-tool-calling.md) | Read | Completed hands-on |
| [22. Build the model–tool loop](chapters/22-react-loop.md) | Read | Completed hands-on |
| [23. RAG in LangGraph](chapters/23-rag-in-langgraph.md) | Read | Completed hands-on (with interactive visuals) |
| [24. Human approval and interrupts](chapters/24-human-in-loop.md) | Read | Completed hands-on (Approve, Edit, Reject + interactive visuals) |
| [25. Integrated project: DevGuard PR & Policy Workbench](chapters/25-integrated-support-agent.md) | Read | Completed hands-on (live full-stack app + interactive visual) |
| [26. Docker, AWS, and GitHub Actions](chapters/26-docker-aws-ci.md) | Planned | Deferred for later |
| [27. A second deployment route: Render](chapters/27-render.md) | Planned | Deferred for later |
| [28. FastAPI and PostgreSQL application structure](chapters/28-fastapi-postgres.md) | Planned | Deferred for later |
| [29. TripMate project study](chapters/29-tripmate.md) | Planned | Deferred for later |
| [30. MCP fundamentals: stdio, Streamable HTTP & MCPAdapter](chapters/30-mcp.md) | Read | Completed hands-on (Ch-1 to Ch-3 live receipts + interactive visuals) |
| [31. MCP integration with LangGraph & HITL](chapters/31-mcp-project.md) | Read | Architecture & code studied (live run receipt for `langgraph_mcp_agent.py` not logged) |
| [32. Subgraphs and state boundaries](chapters/32-subgraphs.md) | Read | Completed hands-on (4 live receipts + interactive visual) |
| [33. Send and dynamic map-reduce](chapters/33-send-map-reduce.md) | Read | Completed hands-on (3 live receipts + interactive visual) |
| [34. AgentWriter project study](chapters/34-agentwriter.md) | Planned | Deferred for later |
| [35. Guardrails and action constraints](chapters/35-guardrails.md) | Read | Completed hands-on (6 lab receipts + interactive visual) |
| [36. Supervisor and multi-agent orchestration](chapters/36-supervisor.md) | Planned | Next active chapter |
| [37. Harness engineering](chapters/37-harness.md) | Planned | Not started; scope only |
| [38. Production loop engineering](chapters/38-production-loops.md) | Planned | Not started; scope only |
| [39. Memory across conversations](chapters/39-long-term-memory.md) | Planned | Not started; scope only |
| [40. Systematic AI evaluation](chapters/40-evaluation-experiments.md) | Planned | Not started; scope only |
| [41. LLM gateways and usage controls](chapters/41-llm-gateway.md) | Planned | Not started; scope only |
| [42. Corrective RAG](chapters/42-corrective-rag.md) | Planned | Not started; scope only |
| [43. Self-reflective RAG](chapters/43-self-rag.md) | Planned | Not started; scope only |
| [44. Self-correcting multi-agent deployment](chapters/44-self-correcting-deployment.md) | Planned | Not started; scope only |
| [45. Agentic RAG with search tools](chapters/45-agentic-rag.md) | Planned | Not started; scope only |
| [46. FDE workflow and delivery project](chapters/46-fde.md) | Planned | Not started; scope only |
| [47. CloudOps Sentinel project study](chapters/47-cloudops.md) | Planned | Not started; scope only |
| [48. GraphRAG with Neo4j](chapters/48-graphrag.md) | Planned | Not started; scope only |
| [49. Multimodal RAG](chapters/49-multimodal-rag.md) | Planned | Not started; scope only |
| [50. Production agentic RAG project](chapters/50-production-rag.md) | Planned | Not started; scope only |
| [51. Voice and vision project study](chapters/51-voice-vision.md) | Planned | Not started; scope only |
| [52. Bedrock-based RAG integration](chapters/52-bedrock.md) | Planned | Not started; scope only |
| [53. Operate the application in production](chapters/53-production-operations.md) | Planned | Not started; scope only |
| [54. Recruitment-agent capstone](chapters/54-recruitment-capstone.md) | Planned | Not started; scope only |

## Sources and evidence
See [ABOUT.md](ABOUT.md) for provenance, sanitization and limitations, [ROADMAP.md](ROADMAP.md) for course mapping, and [PROGRESS.md](PROGRESS.md) for current status. Video links start at verified 00:00 where an individual video was resolved; missing precise chapter timestamps are explicitly marked unverified.

## Attribution
Course: [DSwithBappy Complete Agentic AI Course](https://www.youtube.com/playlist?list=PLkz_y24mlSJZ9SFlc9O4Q4Grli5SQDbrB). [Course repository](https://github.com/entbappy/Complete-Agentic-AI-Course).

Written with AI help. Documented lab receipts were run by hand by the learner; unavailable receipts, reconstructed snippets and planned work are labeled. Personal identifiers and credentials are placeholders.
