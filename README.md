# AI_Agent_From_Scratch

Build AI agents from first principles — no frameworks, just Python + an LLM API + a loop. This repo walks through creating an intelligent agent step by step, starting from raw API calls and working up to planning, context management, multi-agent orchestration, and web browsing.

## What's in this repo

| Notebook | What it covers |
|---|---|
| `ai_agent_basics.ipynb` | Part 1: First API calls, temperature, conversation memory (re-sending history) |
| | Part 2: Function calling — the model requests tools, our code executes them |
| | Part 3: A ReAct agent from scratch (`THINK → ACT → OBSERVE → repeat`) with Wikipedia, calculator, and date tools |
| | Part 4: Tracing & analyzing the agent (token growth per iteration, the context engineering problem) |
| | Part 5: A code agent with file I/O + Python execution (`read_file`, `write_file`, `run_python`, `list_files`) |
| `ai_agent_2.ipynb` | Advanced AI Agent — context management with summarization, planning step (Plan→Execute), multi-agent orchestration (researcher + coder with an orchestrator), and web browsing (`fetch_webpage`) |

## Core concepts demonstrated

- **Inference** — Send tokens to the model, get tokens back. No training needed.
- **Temperature** — Controls randomness (`T=0` deterministic, `T=1` variety, `T=2` chaos).
- **Memory** — LLMs have no memory; chat history is re-sent in every request.
- **Function calling** — The model doesn't call tools; it generates JSON requesting a tool call that your code executes.
- **ReAct pattern** — `THOUGHT → ACTION → OBSERVATION → repeat until FINAL_ANSWER`.
- **Context engineering** — `prompt_tokens` grows every iteration because the full conversation is re-sent; solved here with summarization.
- **Planning** — Separate PLAN phase before EXECUTION phase for more reliable multi-step tasks.
- **Multi-agent** — Specialist agents (researcher, coder) routed by an orchestrator.
- **Web browsing** — The agent can fetch webpages and follow links.

## Tech stack

- **Language:** Python
- **LLM provider:** Google Gemini via the OpenAI-compatible endpoint (`generativelanguage.googleapis.com/v1beta/openai/`)
- **Model:** `gemini-2.5-flash`
- **Client library:** `openai` Python SDK
- **Other deps:** `requests`

## Setup

```bash
# Install dependencies
pip install -q -U google-genai requests openai

# Set your API key
export API_KEY="your-gemini-api-key"
```

Then open either notebook and run the cells sequentially.

## Example: ReAct agent loop (~60 lines)

```python
def run_agent(user_query, max_iterations=10):
    tool_desc = "\n".join(f"- {t['desc']}" for t in TOOLS.values())
    system = REACT_SYSTEM_PROMPT.format(tool_descriptions=tool_desc)

    messages = [
        {"role": "system", "content": system},
        {"role": "user", "content": user_query},
    ]

    for i in range(max_iterations):
        response = client.chat.completions.create(
            model=FREE_MODEL, messages=messages, temperature=0, max_tokens=800
        )
        text = response.choices[0].message.content or ""
        messages.append({"role": "assistant", "content": text})

        if "FINAL_ANSWER:" in text:
            return text.split("FINAL_ANSWER:")[-1].strip()

        # parse ACTION + ACTION_INPUT, execute the tool, feed OBSERVATION back
        # ...

    return "Max iterations reached."
```

## Key files

- `ai_agent_basics.ipynb` — Foundations: API calls → function calling → ReAct agent → tracing → code agent
- `ai_agent_2.ipynb` — Advanced: context summarization → planning → multi-agent → web browsing
- `README.md` — This file

## License

This project is for educational purposes — learning how AI agents work from scratch.

---

> Built while learning agent fundamentals: from raw API calls to a fully-featured, planning, summarizing, multi-agent system with web browsing — all without agent frameworks.