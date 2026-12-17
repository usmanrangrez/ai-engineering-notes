## What it is and why it matters
Most developers test an LLM change by **"vibe checking"** — typing two or three prompts into a terminal, nodding when the replies look reasonable, and shipping to production. The moment you tweak a prompt, swap a model, or add a tool, a change that fixes one ticket silently breaks three edge cases you forgot to re-test.

**Systematic AI evaluation** replaces guesswork with a repeatable automated exam for your agent:

1. **Golden Dataset:** A curated set of realistic inputs paired with reference answers or rubrics (including boundary cases and past production bugs).
2. **Target Function:** A thin wrapper around your prompt, model, or LangGraph workflow that takes one dataset example and returns the agent's output.
3. **Graders (Evaluators):** Automated checks that score every output:
   - **Deterministic Code Graders** — fast, cheap, exact checks (schema/label match, valid JSON, tool call order, latency bounds).
   - **LLM-as-a-Judge** — a structured-output judge (e.g. Pydantic `JudgeVerdict`) that evaluates meaning, policy reasoning, tone, or faithfulness when exact string match is too brittle.
4. **Versioned Scorecard (`v1` vs. `v2`):** Run the exact same dataset before and after a change to compare accuracy, latency, token usage, and cost side by side instead of guessing whether `v2` actually improved.

::: concept Plain-English Production Reality (~60–75% Evals · ~50–65% User Feedback)
- **~60–75% of serious production AI teams** maintain golden datasets + automated graders (and increasingly run them on pull requests before shipping prompt or model changes).
- **~50–65% of production AI apps** attach live user feedback (thumbs up/down, accept/reject, human QA review scores) directly to traces via `client.create_feedback(run_id=...)` so real failures feed back into the golden dataset.
- **Evals vs. Fine-Tuning:** **Always build evals first.** Roughly **~90% of real agent bugs** are fixed faster and cheaper through clearer prompts, tighter Pydantic schemas, better tool descriptions, or improved RAG retrieval before you should ever consider fine-tuning. Even if you eventually fine-tune, you still need an eval dataset first to prove the fine-tuned model beat the base model.
- **EU Region, Project Separation, and Privacy:**
  - If your LangSmith workspace is hosted in the EU (`eu.smith.langchain.com`), set `LANGSMITH_ENDPOINT=https://eu.api.smith.langchain.com` in `.env` — omitting it sends SDK calls to the US default and fails with auth/tenant errors.
  - Always separate development experiments from production traffic using distinct `LANGSMITH_PROJECT` names (e.g. `support-ticket-dev` vs. `support-ticket-prod`).
  - Scrub or redact PII before traces and datasets leave your backend (pair with Chapter 35 `PIIMiddleware` or LangSmith anonymizers).
:::

::: mental-model Why You Need BOTH Code Graders AND an LLM Judge
| Grader type | What it checks | Speed & cost | Blind spot if used alone |
| --- | --- | --- | --- |
| **Deterministic Code Grader** | Exact label (`APPROVE` vs. `DENY`), JSON contract, regex, latency, required tool calls | Instant (`< 1 ms`), `$0` | Fails valid synonyms (e.g. `REJECT` vs. `DENY`) and cannot explain *why* reasoning was wrong |
| **LLM-as-a-Judge** (`JudgeVerdict`) | Policy correctness, semantic meaning, faithfulness, helpfulness, critique text | Extra LLM call per case | Can forgive schema/contract drift (marking `REJECT` as `PASS` when downstream code strictly expects `DENY`) |
| **Combined (Production Standard)** | Enforces strict machine contract **and** audits semantic policy reasoning | Fast triage + high signal | Catches **both** integration-breaking label drift and subtle policy bugs in the same run |
:::

## Interactive architecture walkthrough

Step through our verified EU LangSmith evaluation loop (`40b_langsmith_eval.py` + `40c_feedback.py`): `refund-demo-v1` catches a real prompt ambiguity (`0.67`, `0.58s`), a 2-line unambiguous prompt fix pushes `refund-demo-v2` to `1.00` while cutting P50/P99 latency **2.7x** (`0.21s`), and live `human_review` feedback closes the loop in Monitoring:

::: visual evaluation-experiment-loop | Interactive walkthrough of v1 vs v2 LangSmith experiments (0.67 -> 1.00, 0.58s -> 0.21s) and live human_review feedback loop

## First-principles theory: Datasets, Evaluators, Experiments, and Live Feedback

### 1. Local evaluation loop vs. Hosted LangSmith experiments
Running a quick local loop (`40a_local_eval.py`) is ideal when iterating on a prompt in seconds: loop over your golden list, run the target function, score each row with a deterministic grader and a Pydantic LLM judge, and inspect failing critiques immediately.

Hosted LangSmith experiments (`client.evaluate(...)` in `40b_langsmith_eval.py`) turn that one-off terminal printout into durable team infrastructure:
- **Versioned datasets (`ch40-refund-demo`):** Examples live in one shared place, and production bugs can be promoted straight from a live trace into the dataset with one click (**Add to Dataset**).
- **Side-by-side comparison (`refund-demo-v1` vs. `refund-demo-v2`):** Compare score deltas, P50/P99 latency, token counts, and dollar cost across prompt versions or model upgrades.
- **Row-level drill-down:** Click any failing row to open its full LLM trace, inspect exact messages, and iterate in the **Playground**.

### 2. Closing the loop from production back to evals (`client.create_feedback`)
Offline golden datasets only test failures you already imagined. Real users discover brand-new edge cases every day.

To connect a user's thumbs-up, thumbs-down, or QA reviewer score to the exact LangSmith trace that produced the answer:
1. Generate a deterministic `run_id = uuid4()` in your backend **before** invoking the model or graph.
2. Pass `config={"run_id": run_id}` into `.invoke(...)` so LangSmith records that exact ID on the trace.
3. Return `run_id` alongside the answer to your UI or QA pipeline.
4. When the user or reviewer submits feedback, call `client.create_feedback(run_id=run_id, key="human_review", score=1.0, comment="...")`.

LangSmith automatically aggregates that `key` into a live **Feedback Scores** chart under **Monitoring**, where you can attach **Online Evaluators** and **+ Alert** rules (for example, alerting when `human_review` drops below `0.85`).

### 3. Open-source evaluation ecosystem (verified live on GitHub)
Rather than reinventing every rubric from scratch, LangChain maintains three open-source repositories worth studying directly:
- **langchain-ai/agents-from-scratch** — clean, end-to-end reference implementation of dataset design (`eval/email_dataset.py`) and experiment notebooks (`notebooks/evaluation.ipynb`).
- **langchain-ai/openevals** — prebuilt off-the-shelf evaluators (correctness, conciseness, hallucination, RAG groundedness) ready for `client.evaluate(...)`.
- **langchain-ai/agentevals** — trajectory evaluators that grade **which tools an agent called and in what order** (strict match, unordered match, subset match, or LLM trajectory judge), essential when final text alone hides wasted or unsafe tool calls.

## Annotated code walkthrough

### 1. Local 7-case golden dataset with Code Grader + Pydantic LLM Judge (`40a_local_eval.py`)
```python
from pydantic import BaseModel, Field
from langchain_groq import ChatGroq

# 7-case golden dataset including boundary (31 days) and non-electronics (opened jacket)
GOLDEN_DATASET = [
    {"ticket": "Bought 10 days ago, unopened headphones.", "expected": "APPROVE"},
    {"ticket": "Bought 45 days ago, unopened headphones.", "expected": "DENY"},
    {"ticket": "Bought 5 days ago, opened laptop.", "expected": "DENY"},
    {"ticket": "Bought 30 days ago, unopened mouse.", "expected": "APPROVE"},
    {"ticket": "Bought 31 days ago, unopened mouse.", "expected": "DENY"},
    {"ticket": "Bought 2 days ago, damaged charger on arrival.", "expected": "APPROVE"},
    {"ticket": "Bought 5 days ago, opened jacket.", "expected": "APPROVE"},
]


class JudgeVerdict(BaseModel):
    passed: bool = Field(description="True if decision matches refund policy and expected outcome.")
    critique: str = Field(description="Short one-sentence reason for pass or fail.")


# Deterministic code grader: strict machine label check
def code_grader(got: str, expected: str) -> bool:
    return got.strip().upper() == expected


# LLM-as-a-Judge: structured Pydantic critique of policy meaning
judge_llm = llm.with_structured_output(JudgeVerdict)

def llm_judge(ticket: str, expected: str, model_reply: str) -> JudgeVerdict:
    judge_system = (
        "You are a strict refund policy QA judge. "
        "Policy: approve returns within 30 days; opened electronics are non-refundable "
        "unless damaged on arrival; opened non-electronics (like clothing) within 30 days are refundable."
    )
    judge_human = (
        f"Ticket: {ticket}\n"
        f"Expected decision: {expected}\n"
        f"Agent reply: {model_reply}\n"
        "Did the agent reach the right decision for the right policy reason?"
    )
    return judge_llm.invoke([("system", judge_system), ("human", judge_human)])
```

### 2. Hosted EU LangSmith experiment: `v1` vs. `v2` (`40b_langsmith_eval.py`)
```python
from typing import Literal
from dotenv import load_dotenv
from langsmith import Client
from pydantic import BaseModel
from langchain_groq import ChatGroq

load_dotenv()  # Requires LANGSMITH_ENDPOINT=https://eu.api.smith.langchain.com for EU accounts

client = Client()
DATASET_NAME = "ch40-refund-demo"


class RefundDecision(BaseModel):
    # Literal enforces the exact machine contract (eliminates REJECT vs DENY drift!)
    decision: Literal["APPROVE", "DENY"]
    reason: str


llm = ChatGroq(model="openai/gpt-oss-120b", reasoning_effort="low")
structured_llm = llm.with_structured_output(RefundDecision)

PROMPT_V1 = (
    "You are a refund specialist. Approve returns within 30 days if unopened electronics "
    "or damaged on arrival; deny otherwise."
)

# 2-line unambiguous policy fix: explicitly separate electronics vs non-electronics
PROMPT_V2 = (
    "You are a refund specialist. Approve returns within 30 days. "
    "Exception: DENY opened electronics unless damaged on arrival. "
    "Non-electronics (e.g., clothing/jackets) within 30 days are APPROVED even if opened."
)


def make_target(system_prompt: str):
    def target(inputs: dict) -> dict:
        result = structured_llm.invoke([
            ("system", system_prompt),
            ("human", inputs["ticket"]),
        ])
        return {"decision": result.decision, "reason": result.reason}
    return target


def exact_decision(outputs: dict, reference_outputs: dict) -> bool:
    return outputs["decision"] == reference_outputs["decision"]


# Run v1 and v2 against the exact same hosted dataset
v1_results = client.evaluate(
    make_target(PROMPT_V1),
    data=DATASET_NAME,
    evaluators=[exact_decision],
    experiment_prefix="refund-demo-v1",
)

v2_results = client.evaluate(
    make_target(PROMPT_V2),
    data=DATASET_NAME,
    evaluators=[exact_decision],
    experiment_prefix="refund-demo-v2",
)
```

### 3. Attach live user or QA feedback to a specific trace (`40c_feedback.py`)
```python
from uuid import uuid4
from dotenv import load_dotenv
from langsmith import Client
from langchain_groq import ChatGroq

load_dotenv()
client = Client()
llm = ChatGroq(model="openai/gpt-oss-120b", reasoning_effort="low")

# 1. Pre-generate run_id so we know which exact trace to score later
run_id = uuid4()

response = llm.invoke(
    [
        ("system", "Answer concisely according to the 30-day refund policy."),
        ("human", "I bought a jacket 5 days ago and opened it. Can I return it?"),
    ],
    config={"run_id": run_id},
)

# 2. Log human thumbs-up / QA review directly onto that LangSmith trace
client.create_feedback(
    run_id=run_id,
    key="human_review",
    score=1.0,
    comment="Accurate 30-day clothing return policy answer.",
)
```

## Historical learner lab record
Environment: `<PROJECT_ROOT>/support_ticket/` · Python `3.14.4` · `langchain==1.6.0` · `langgraph==1.3.3` · Groq `openai/gpt-oss-120b` (`reasoning_effort="low"`) · EU LangSmith (`eu.smith.langchain.com` via `LANGSMITH_ENDPOINT=https://eu.api.smith.langchain.com`). All three evaluation scripts and the live LangSmith UI tour were executed and verified by the learner.

### 1. `40a_local_eval.py` — 7-Case Local Eval (Code Grader + Pydantic `JudgeVerdict`)
The learner expanded the golden set to `7` cases — explicitly adding the **31-day boundary** (`"Bought 31 days ago, unopened mouse." -> DENY`) and the **non-electronics opened item** (`"Bought 5 days ago, opened jacket." -> APPROVE`) — and ran both `PROMPT_V1` and `PROMPT_V2` against both graders. Two distinct real bugs surfaced cleanly:

| Observed bug | Prompt / Case | Code Grader | LLM Judge (`JudgeVerdict`) | Causal diagnosis & lesson |
| --- | --- | --- | --- | --- |
| **Bug 1: Schema / Label Contract Drift** | `PROMPT_V1` & `PROMPT_V2` across DENY cases | **`3 / 7`** on both `v1` and `v2` (`got=REJECT` vs `expected=DENY`) | `PASS` on semantic meaning | Model output `REJECT` instead of `DENY`. The LLM judge forgave the synonym, while the deterministic code grader caught the downstream contract violation immediately — proving why **both** graders are mandatory and why `Literal["APPROVE", "DENY"]` belongs in the schema. |
| **Bug 2: Missing Policy Rule** | Case 3 (`"Bought 5 days ago, opened laptop."`) | Failed on `PROMPT_V1` | `PROMPT_V1`: **`6 / 7`** → `PROMPT_V2`: **`7 / 7`** | `PROMPT_V1` wrongly approved an opened laptop; `JudgeVerdict.critique` pinpointed the missing opened-electronics exception. Updating to `PROMPT_V2` fixed Case 3 to **`7 / 7`** without breaking Case 7 (`opened jacket`). |

### 2. `40b_langsmith_eval.py` — Hosted EU LangSmith `v1` vs. `v2` Scorecard
Hosted dataset `ch40-refund-demo` (`3` examples) on EU LangSmith using `Literal["APPROVE", "DENY"]` + `exact_decision` grader via `client.evaluate(...)`:

| Experiment | Runs / Error rate | `exact_decision` | P50 / P99 Latency | Tokens & Cost | Key finding |
| --- | --- | --- | --- | --- | --- |
| **`refund-demo-v1`** | `3/3` · `0%` errors | **`0.67` (`2/3`)** | **`0.58s`** | `766` tokens (`489` in / `277` out) · `$0.0004` | Caught real live prompt ambiguity on Row 1 (`"Bought 5 days ago, opened jacket."`): expected `APPROVE`, model returned `DENY` claiming the policy only approved unopened electronics. |
| **`refund-demo-v2`** | `3/3` · `0%` errors | **`1.00` (`3/3`)** | **`0.21s`** (**2.7x faster**) | Lower reasoning overhead | 2-line unambiguous policy prompt fixed Row 1 **and** cut reasoning latency from `0.58s` to `0.21s` because the reasoning model no longer spent extra thinking tokens wrestling with an ambiguous sentence. |

### 3. `40c_feedback.py` — Live Trace Feedback (`human_review`)
- Generated `run_id = uuid4()`, attached `config={"run_id": run_id}` to `llm.invoke(...)`, and called `client.create_feedback(run_id=run_id, key="human_review", score=1.0, comment=...)` (trace ID `<RUN_ID>`).
- Verified live in EU LangSmith **Monitoring -> Feedback Scores**: a brand-new `human_review` chart appeared and plotted **`1.0`** on `2026-12-17` (completing `Get started` `4/4` in the workspace).

### 4. LangSmith Production UI Tour Verified Live (`Support Ticket Learning`)
Beyond scripts, the learner inspected three live production views in EU LangSmith:
- **Tracing Waterfall Tree (`36a` Supervisor run):** `2.85s` total latency, `3.047K` tokens, `$0.001122`, **26 nested steps** — yellow `ChatGroq` LLM calls wrapping green nested tool spans (`ask_billing` -> `lookup_invoice_dump` / `issue_refund`), exact bound tool JSON schemas inspectable under **Attributes -> Invocation Params -> tools**, plus one-click **Add to Dataset** and **Playground** replay.
- **Threads Multi-Turn Replay (`handoff-demo-1`):** `2` turns, `1.046K` tokens, `$0.0003904` — visually proved Turn 2 routed straight to Billing and skipped Triage completely.
- **Monitoring Dashboard:** Live charts for **Traces**, **LLM Calls**, **Cost & Tokens**, **Tools**, **Run Types**, and **Feedback Scores**, alongside **+ Alert** thresholds and **Online Evaluators**.

## Mistakes and fixes
- **Forgetting `LANGSMITH_ENDPOINT` for an EU LangSmith account:** The Python SDK defaults to the US endpoint, causing authentication or workspace mismatch errors when your API key belongs to `eu.smith.langchain.com`. **Fix:** Set `LANGSMITH_ENDPOINT=https://eu.api.smith.langchain.com` explicitly in `.env`.
- **Relying only on an LLM judge without a deterministic contract check:** In `40a_local_eval.py`, the model output `REJECT` instead of `DENY`; the LLM judge marked it `PASS` on meaning while any downstream `if decision == "DENY":` branch would have failed silently. **Fix:** Run deterministic code graders alongside LLM judges **and** enforce exact machine tokens with Pydantic `Literal["APPROVE", "DENY"]`.
- **Underestimating how ambiguous prompt wording hurts latency as well as accuracy:** In `40b_langsmith_eval.py`, `refund-demo-v1` did not just fail Row 1 (`0.67`) — it also ran **2.7x slower** (`0.58s` vs. `0.21s`) because the reasoning model spent extra tokens debating an unclear rule. **Fix:** Write explicit rule-and-exception statements and verify both score and P50/P99 latency in a side-by-side experiment.
- **Mixing dev test traffic into the production LangSmith project:** Local experiments and noisy tests pollute production latency, error-rate, and feedback charts. **Fix:** Keep separate `LANGSMITH_PROJECT` names for local dev, CI, staging, and production, and scrub PII before logging traces or promoting examples to datasets.

## In production
::: tip Production Evaluation & Observability Checklist
1. **Start with 20–50 realistic golden cases before touching fine-tuning:** Include happy paths, boundary conditions (`30` vs. `31` days), tricky exceptions (`opened jacket` vs. `opened laptop`), and real production failures promoted via **Add to Dataset**.
2. **Pair deterministic graders with LLM judges:** Grade schema/labels, latency, and tool trajectories deterministically (`openevals` / `agentevals`), and use structured LLM judges (`JudgeVerdict`) for semantic policy correctness.
3. **Compare every prompt or model change side by side (`v1` vs. `v2`):** Track accuracy, error rate, P50/P99 latency, token count, and dollar cost — never ship on a two-prompt vibe check.
4. **Wire live user feedback to `run_id`:** Pass `config={"run_id": run_id}` on every request and log user thumbs/edits/QA scores with `client.create_feedback(...)` so Monitoring charts and **+ Alert** rules catch drift early.
5. **Isolate environments and protect privacy:** Configure the regional `LANGSMITH_ENDPOINT` (EU vs. US), split dev/staging/prod `LANGSMITH_PROJECT`s, and redact PII before traces or datasets are stored.
:::

## Interview questions

::: question Why do production AI teams need both deterministic code graders and LLM-as-a-Judge instead of picking just one?
Because each catches a failure class the other misses. In our live `40a_local_eval.py` lab, the model returned `REJECT` instead of `DENY`: the LLM judge marked it `PASS` on semantic meaning (missing a contract bug that would break downstream `if decision == "DENY"` code), whereas the deterministic code grader caught `3/7` immediately. Conversely, when `PROMPT_V1` wrongly approved an opened laptop, the structured LLM judge (`JudgeVerdict`) explained *which* policy rule was missing (`6/7 -> 7/7`). Production suites combine both.
:::

::: question Should you run evaluations before fine-tuning an LLM, or fine-tune first to improve accuracy?
Always build evaluations first. Without a golden dataset and baseline scorecard, you cannot even measure whether fine-tuning helped or introduced regressions. In practice, roughly ~90% of agent quality problems are solved faster and cheaper with clearer prompts, Pydantic `Literal` schemas, better tool definitions, or stronger RAG retrieval — fine-tuning is a later optimization once evals prove prompt/tool/retrieval fixes have plateaued.
:::

::: question How did a 2-line prompt fix in our LangSmith experiment improve both accuracy and latency?
In `40b_langsmith_eval.py`, `refund-demo-v1` had ambiguous wording about unopened electronics, causing `openai/gpt-oss-120b` to misclassify `"Bought 5 days ago, opened jacket."` as `DENY` (`exact_decision = 0.67`) and spend extra reasoning tokens (`0.58s` P50/P99). Replacing it with an unambiguous 2-line rule separating electronics from non-electronics raised `refund-demo-v2` to **`1.00` (`3/3`)** and dropped P50/P99 latency **2.7x to `0.21s`**.
:::

::: question How do you connect a user's thumbs-up or thumbs-down in your web UI to a specific LangSmith trace?
Generate a `run_id = uuid4()` in your backend before calling the model or LangGraph workflow, pass `config={"run_id": run_id}` into `.invoke(...)`, and return that `run_id` to the client. When the user clicks thumbs-up/down (or a human reviewer scores it), call `client.create_feedback(run_id=run_id, key="human_review", score=1.0, comment=...)`. LangSmith links the score to the exact trace and plots it in Monitoring -> Feedback Scores.
:::

::: question When evaluating multi-step tool-using agents, why is grading only the final text output insufficient?
An agent can stumble onto a plausible final answer after calling the wrong tools, retrying redundantly, or leaking sensitive actions. Evaluating **trajectories** (using libraries like `agentevals` or custom trace assertions) verifies that the agent invoked the right tools with valid arguments in a safe sequence — and inspecting the nested waterfall trace in LangSmith confirms tool schemas, latency, and token spend at each hop.
:::

## References
- [LangSmith Evaluation Documentation](https://docs.langchain.com/langsmith/evaluation)
- [LangSmith Evaluate API and Datasets](https://docs.langchain.com/langsmith/evaluation-concepts)
- [LangSmith Feedback and Monitoring](https://docs.langchain.com/langsmith/log-user-feedback)
- [LangSmith EU Region Configuration](https://docs.langchain.com/langsmith/eu-region)
- [GitHub: langchain-ai/agents-from-scratch (eval/email_dataset.py and evaluation.ipynb)](https://github.com/langchain-ai/agents-from-scratch)
- [GitHub: langchain-ai/openevals](https://github.com/langchain-ai/openevals)
- [GitHub: langchain-ai/agentevals](https://github.com/langchain-ai/agentevals)
- [Course repository](https://github.com/entbappy/Complete-Agentic-AI-Course)
