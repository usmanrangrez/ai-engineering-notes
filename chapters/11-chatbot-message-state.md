## What it is and why it matters
An LLM API has zero memory of previous HTTP requests — it only sees the list of messages sent in *that* single call. Running `graph.invoke(...)` twice in a Python loop does not automatically hand Turn 1's messages to Turn 2. Building a real chatbot starts with understanding **message state**, the **`add_messages` reducer**, and the hard boundary between **in-run merging** and **cross-call persistence**.

::: mental-model LLMs are completely stateless HTTP functions
"Memory" in a chatbot simply means your application resends `[Human1, AI1, Human2]` on Turn 2. `MessagesState` uses the **`add_messages` reducer** so returning `{"messages": [response]}` appends new messages by ID — or replaces an existing message in place when IDs match.
:::

::: warning A reducer merges within one state — it is NOT cross-call persistence
`add_messages` merges updates *during* a graph run, but without a **checkpointer** (Chapter `12`) or manually passing prior messages back in, a second `graph.invoke(...)` call starts from an empty list.
:::

## First-principles theory: messages, `add_messages`, and stateless turns

Toggle between **Stateless Turn 1 → Turn 2** and **Same-ID Replacement** below to see why Turn 2 forgets `ORDER-EXAMPLE` without persistence and how `add_messages` differs from plain list concatenation:

::: visual chatbot-add-messages | Interactive walkthrough comparing stateless multi-turn invocations against add_messages ID-aware append and replacement

### 1. Typed message roles
A conversation is a list of typed LangChain message objects:
- `SystemMessage`: application instructions (usually prepended inside `chat_node`, not stored repeatedly in `state["messages"]`).
- `HumanMessage`: user input.
- `AIMessage`: assistant reply (and later, tool requests).

```python
system_instruction = "Use only the supplied conversation. Do not invent order details."
model_messages = [SystemMessage(content=system_instruction), *state["messages"]]
response = llm.invoke(model_messages)
return {"messages": [response]}  # Return ONLY the new AIMessage!
```
Notice `*state["messages"]` unpacks history after `SystemMessage`, and returning `{"messages": [response]}` keeps `SystemMessage` out of stored state while preserving `response`'s message metadata and ID.

### 2. Why `add_messages` beats plain `operator.add`
```python
from typing import Annotated, TypedDict
from langchain_core.messages import BaseMessage
from langgraph.graph.message import add_messages

class ChatState(TypedDict):
    messages: Annotated[list[BaseMessage], add_messages]
```
Plain `operator.add` only appends blindly. `add_messages` is **ID-aware**:
- **New message ID** → appends to the end of `state["messages"]`.
- **Existing message ID** → replaces that message in place without growing the list (the exact mechanism behind editing history in Chapter `15`).

*(Keep two IDs distinct: a **message ID** identifies one message inside the list; a **`thread_id`** identifies an entire saved conversation history in a checkpointer.)*

### 3. Why Turn 2 forgot the order ID without a checkpointer
```text
Turn 1 (no checkpointer): [Human1] ──▶ chat_node (sees 1) ──▶ [Human1, AI1] (2)
Turn 2 (no checkpointer): [Human2] ──▶ chat_node (sees 1) ──▶ [Human2, AI2] (2)
```
Ending a graph (`END`) does not "erase" Turn 1's returned dictionary — it simply finishes that invocation. Turn 2 starts fresh unless your application passes Turn 1's messages back in or attaches a checkpointer (Chapter `12`).

## Runnable offline example
Offline lab (no API key or model call required; [setup guide](../start.html)): [open `11_messages.py`](../examples/11_messages.py).

```bash
uv run examples/11_messages.py
```

::: question Complete runnable file — open after predicting Turn 2's message count and same-ID count
```python
"""Offline teaching example. Reconstructed and verified by the notes author.
No API key, model call, or external side effect is required.
"""
import time

T0 = time.perf_counter()
def log(message):
    print(f"[{time.perf_counter() - T0:6.2f}s] {message}", flush=True)

from typing import Annotated, TypedDict
from langchain_core.messages import BaseMessage, HumanMessage, AIMessage
from langgraph.graph import START, END, StateGraph
from langgraph.graph.message import add_messages

class State(TypedDict):
    messages: Annotated[list[BaseMessage], add_messages]

def chat(state):
    log(f"chat START messages={len(state['messages'])}")
    text = next(m.content for m in reversed(state["messages"]) if isinstance(m, HumanMessage))
    log("chat DONE returning_messages=1")
    return {"messages": [AIMessage(content=f"Received: {text}")]}

builder = StateGraph(State)
builder.add_node("chat", chat)
builder.add_edge(START, "chat")
builder.add_edge("chat", END)
graph = builder.compile()

if __name__ == "__main__":
    for text in ["My order ID is ORDER-EXAMPLE.", "What is my order ID?"]:
        result = graph.invoke({"messages": [HumanMessage(content=text)]})
        log(f"FINAL messages={len(result['messages'])}")
        assert len(result["messages"]) == 2
    old = [AIMessage(id="answer", content="old")]
    changed = add_messages(old, [AIMessage(id="answer", content="new")])
    assert len(changed) == 1 and changed[0].content == "new"
    log("SAME-ID replacement count=1 content='new'")
```
:::

Author verification output (elapsed times vary):
```text
[  0.22s] chat START messages=1
[  0.22s] chat DONE returning_messages=1
[  0.22s] FINAL messages=2
[  0.22s] chat START messages=1
[  0.22s] chat DONE returning_messages=1
[  0.22s] FINAL messages=2
[  0.22s] SAME-ID replacement count=1 content='new'
```

## Historical learner lab record
Lab run: `uv run 14_support_chatbot.py` (before adding persistence; real order ID replaced with `ORDER-EXAMPLE`):
```text
You: My order ID is ORDER-EXAMPLE.
chat_node START messages=1
graph DONE turn=1 messages=2
AI: Could you tell me what issue you’re experiencing with order ORDER-EXAMPLE?

You: What is my order ID?
chat_node START messages=1
graph DONE turn=2 messages=2
AI: Could you please provide your order ID so I can assist you further?
```
`chat_node START messages=1` on Turn 2 was the decisive receipt: the model did not "hallucinate amnesia" — the application simply never sent Turn 1.

## Mistakes and fixes
- **Expecting `add_messages` to remember across separate `invoke()` calls:** A reducer only defines *how updates merge* inside a state; use a checkpointer (Chapter `12`) to persist and restore state across turns.
- **Returning `state["messages"] + [response]` from `chat_node`:** Unnecessary and bug-prone with reducers. Return only the single new delta: `{"messages": [response]}`.

## In production
Keep three surfaces strictly separate: **system instructions** (injected per model call), **durable conversation storage** (checkpointer/database), and **UI display state** (e.g., Streamlit `session_state` or React state, which only lives in one frontend session and is never a durable backend).

## Interview questions

::: question Why should `chat_node` return `[response]` instead of the entire message history?
`add_messages` merges the new message into existing `state["messages"]` automatically. Returning only the new delta keeps node updates minimal and avoids duplicate or unintended accumulation.
:::

::: question How does `add_messages` differ from `operator.add`?
`operator.add` always appends lists blindly. `add_messages` inspects message IDs: new IDs append, while an update carrying an existing message ID replaces that message in place without growing the list.
:::

::: question Does reaching `END` erase the conversation state?
No. `END` simply finishes the current invocation and returns its final state dict. A future `invoke()` only receives earlier turns if your application passes them back in or restores them via a checkpointer.
:::

## References
- [LangGraph message state and reducers](https://docs.langchain.com/oss/python/langgraph/graph-api#working-with-messages-in-graph-state)
- [`add_messages` API reference](https://reference.langchain.com/python/langgraph/graph/message/add_messages)
