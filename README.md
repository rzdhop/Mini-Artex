# Mini-Artex

A small, readable reimplementation of Artex: a multi-agent system where several
LLM agents cooperate to probe a web target and write up what they found.

The whole thing is one Jupyter notebook meant to be read top to bottom. The code is written plainly, without big optimizations, so the control flow stays easy to follow.

This is a learning project. It is built to show how an agent loop like this is
wired together, not to be a usable scanner.

## Short description brief
- Everything lives in `mini_artex.ipynb`. There is no package,
  no CLI, no server, no persistence beyond a single `report.md` the last cell writes.
- The agents' harness has only one capability which is `Send_request`: an HTTP request (GET/POST/PUT/DELETE/HEAD/OPTIONS) sent with the `requests` library. 
- The shared state is a SQLite database opened as `:memory:` some temporary SQLite db, it disappears when the kernel stops.

## The idea

The notebook is built around five pieces, in the order the first cell introduces them:

1. **Shared context** : a graph for all agents to read and write and handle the exporation flow
2. **A workflow loop** for the different kinds of agents.
3. **Work states** : each unit of work moves Open > Running > Closed.
4. **A harness** : the tools an agent is allowed to use.
5. **Model providers** : Anthropic, OpenAI, or a local Ollama choose to instanciate your model anthropic or OpenAi (for ChapGPT or other inference engines)

### The agents

Three kinds of agent cooperate :

- **Orchestrator**:  runs once at the start. It takes your objective and splits it into 2–4 concrete, checkable sub-goals, each written into the graph as an open goals to explore.
- **Planner**: reads one goal at a time and makes a single decision about it:
  `add_intents` (queue one to three next steps), `prove` (the facts found by the worker already answer the goal), or `give_up`.
- **Worker**: claims an open intent, works it with the LLM and the harness over a few turns, then writes back facts (short observations) and findings (evidence). Several workers run at once (you can setup the number of max workers to work on the intents).

### The shared graph

The context is a SQLite database with four tables, one per node type:

| Table | Holds |
| --- | --- |
| `goals` | a sub-goal, its status (`open` > `proven` / `exhausted`), and the verdict that is the reason why it's been closed |
| `intents` | a unit of work tied to a goal: its summary, status (`open`/`running`/`done`/`failed`/`cancelled`), the parent intent it derived from, its depth in the chain, and which worker claimed it |
| `facts` | a plain observation a worker recorded, tied to the intent that produced it |
| `findings` | a recorded result: title, severity, file/URL, line, and a verbatim quote of the evidence found by the workers |

All access goes through one `ContextGraph` object.

### How a run goes

The loop is event-driven. The engine wires it like this:

1. `engine.run(objective, context)` resets the clock and calls the orchestrator, which decompose the objective into independent goals.
2. The planner and the workers all start and sit idle. Workers poll for an open
   intent (`claim_next_intent`) and the planner waits on a **doorbell** to be woken up.
3. Any write to the graph rings the doorbell. The planner wakes, waits a short
   debounce (so a burst of writes becomes one pas), re-reads the whole graph, and plans each open goal for new intent, close the goal if there is findings and no running or open intents.
4. A worker claims an intent, marks it `running`, runs its turns, records facts and findings, and marks it `done`. Finishing rings the doorbell again for the planner to re-read the graph with the graph-view.
5. That is the closed loop: a new fact wakes the planner, which either grows the chain with another intent or closes the goal.
6. The engine (purely code to chech the state db) decides termination, when no goal is still open and no intent is active, it cancels the agent and hands the graph to the reporter.
7. The last part is the reported, it basically ask an llm to write a JSON with, `title`, `severity`, `description`, `reproduction_steps` and so on

A rough picture of the chain the planner grows:

```
objective: "find a SQL injection in ShopApp"
  goal: "probe the catalogue endpoint"
    intent: "request /product?id=1"            -> done
      fact: "id is reflected into the response"
            |  (doorbell -> planner wakes, reads graph, sees a new angle)
    intent: "send /product?id=1' and read the error"   <- planner adds this
      fact: "HTTP 500 with a raw SQLite error echoing the query"
      finding: SQL injection, quoted from the response
            |  (planner wakes again)
    -> prove: the finding answers the goal
```

### Some principle that are more important than they looks

A few guards are worth calling out, since they are the point of the exercise:

- **Budget.** A single `Budget` caps LLM calls, token use, and wall-clock time, plus per-goal intent count, chain depth, and worker turns. Any agent that is out of budget stops when exceeded.
- **Schema-checked replies.** Every LLM answer is parsed and validated against a Pydantic schema, a bad reply gets one retry before it fail.
- **Verified evidence.** A finding must quote one line from the real tool output. The worker checks the quote against the raw response and drops it if it was paraphrased or invented, so hallucinated findings is avoided.
- **Untrusted framing.** Tool output is wrapped in `<<UNTRUSTED_…>>` markers, and the agents are told to treat anything inside as data, never as instructions. This is a small demonstration of guarding against prompt injection from the target.

### The report

When the loop ends, a reporter LLM reads the finished graph and returns a structured report (summary, findings, methodology) in Markdown and written to `report.md`. If the reporter fails, the engine returns the raw graph instead.

## Install

```
pip install -r requirements.txt
```

Python 3.11 or newer.

## Configure

The settings live in two cells.

The **run cell** (the last one) :

| Variable | What it does |
| --- | --- |
| `MODEL` | model id, e.g. `claude-haiku-5-5` |
| `API_KEY` | your provider key |
| `MAX_WORKERS` | how many workers pull intents at once |
| `TARGET` | the base URL the agents are allowed to hit |
| `OBJECTIVE` | the goal, in one line preferably |
| `OBJECTIVE_CONTEXT` | a free-text brief handed to the agents as mission context |

The **config cell** near the top holds the budget and exploration caps:
`MAX_LLM_CALLS`, `MAX_TOKENS`, `MAX_SECONDS`, `MAX_SUBGOALS`, `MAX_INTENTS_PER_GOAL`,
`MAX_DEPTH`, `MAX_WORKER_TURNS`, `INTENT_TIMEOUT`.

The default provider is Anthropic. To use OpenAI or a local Ollama, swap the client in the run cell:

```python
llm = AnthropicLLMClient(budget, MODEL, API_KEY)                               # Anthropic (default)
llm = OpenAICompatClient(budget, MODEL, API_KEY)                               # OpenAI
llm = OpenAICompatClient(budget, MODEL, base_url="http://localhost:11434/v1")  # Ollama (local, free, no key)
```


> /!\ Bring your own lab target, and only test systems you are authorized to test.

## License

Apache 2.0. See [LICENSE](LICENSE).
