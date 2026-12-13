# Business Idea Evaluator (LangGraph + Groq)

A notebook that takes a startup idea, asks the user follow-up questions until the model says it has enough information, then sends the idea to four advisor roles in parallel and combines their reports into one evaluation.

The graph is built with LangGraph and every model call goes to Groq through `langchain_groq.ChatGroq` with `model="openai/gpt-oss-120b"` and `temperature=0`.

## Graph

```text
Entry point: decide_node

Reply is not DONE:
  decide_node ──route()──▶ ask_user_node ──▶ decide_node   (loops)

Reply is DONE:
  decide_node ──route()──▶ fanout ──┬──▶ market_analyst_advisor ──┐
                                    ├──▶ legal_advisor ──────────┤
                                    ├──▶ technical_advisor ──────┤──▶ collect_and_report ──▶ END
                                    └──▶ strategist_advisor ─────┘
```

`fanout` is a hub, not a decision node: it is an empty lambda that exists so the four advisor nodes can share one incoming edge.

### State

`State` is a `TypedDict` with four keys:

| Key | Type | Purpose |
| :--- | :--- | :--- |
| `idea` | `str` | The business idea as entered. |
| `messages` | `Annotated[List[BaseMessage], add_messages]` | The conversation: the idea, the model's questions, the user's answers. |
| `advisor_reports` | `Annotated[Dict[str, str], operator.or_]` | Advisor name to report text. The `operator.or_` reducer merges the four branches into one dictionary. |
| `final_report` | `str` | The combined report. |

### Nodes

- **`decide_node`** prepends a system prompt to the conversation and calls the model with it. The system prompt tells the model to ask one precise follow-up question if it needs more information, and to reply `DONE` if it has enough. The node returns the model's reply as an `AIMessage`.
- **`route()`** reads the last AI message. If its text, stripped and upper-cased, starts with `DONE`, routing goes to `fanout`; otherwise it goes to `ask_user_node`.
- **`ask_user_node`** prints the model's question, reads an answer with `input()`, and appends it to `messages` as a `HumanMessage`. The graph then returns to `decide_node`, so the question-and-answer loop continues until the model replies `DONE`.
- **`fanout`** is a pass-through hub: it is a lambda that returns an empty dict, and the graph adds four edges from it, one to each advisor. It carries no logic of its own.
- **The four advisors** are `market_analyst_advisor`, `legal_advisor`, `technical_advisor` and `strategist_advisor`. Each builds a role prompt that embeds the conversation, calls the model with that prompt as a single system message, and writes its answer into `advisor_reports` under its own name (`Market Analyst`, `Legal Advisor`, `Technical Advisor`, `Business Strategist`). The strategist prompt asks for business model viability and revenue streams, competitive advantages and strategic positioning, risks, scaling opportunities and go-to-market strategy.
- **`collect_and_report`** checks how many reports it received. If fewer than four are present it returns an empty update and produces no report. With all four it combines them in a consultant prompt, calls the model once, shows the result in the notebook with `display(Markdown(...))` and stores it in `final_report`.

## Requirements

- Python 3.10 or newer with Jupyter
- A Groq API key

## Install

```bash
pip install langgraph langchain-groq langchain-core langsmith langchain-openai
```

`openai` is pulled in as a dependency of `langchain-openai`. The first notebook cell also imports `OpenAI` and `ChatOpenAI` from those two packages; the graph itself does not use them, but the cell will not run without them installed.

## Set the API key

Export the key before you run the model cell, or set it in the notebook above the `ChatGroq(...)` line:

```bash
export GROQ_API_KEY="your_groq_api_key"
```

## Run

```bash
jupyter notebook business_idea_evaluator.ipynb
```

Run the cells in order. The cell after the graph builder renders it as a Mermaid diagram. The last cell prompts `What is your business idea?`, reads your answer, and invokes the graph with a `thread_id` of `run-1`. Answer the follow-up questions as they appear; when the model replies `DONE` the four advisors run and the combined report is printed in the notebook.

## Files

| File | Contents |
| :--- | :--- |
| `business_idea_evaluator.ipynb` | The whole implementation: state, nodes, graph, and a sample run. |

## Behaviour and limits

- **No retry and no error handling.** Each model call is a plain `llm.invoke`. There is no retry, no timeout handling and no fallback, so a failed Groq call raises and ends the run.
- **No checkpointing.** `MemorySaver` is imported but not used: the graph is compiled without a checkpointer, so state is not saved between runs and the `thread_id` does not persist anything.
- **The report depends on all four advisors.** `collect_and_report` produces nothing when it holds fewer than four reports, so a run where one branch is missing ends without a final report.
- **The question loop is open ended.** It stops only when the model replies `DONE`; there is no limit on the number of follow-up questions.
- **Advisor output is used as written.** Each advisor's reply goes into the report prompt without validation or scoring.
