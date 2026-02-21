## Quick context

- This repository is a small CLI research agent built with LangChain. The entrypoint is [main.py](main.py#L1-L99); tools are defined in [tools.py](tools.py#L1-L200). Output is appended to `research_output.txt` by the `save_to_txt` tool.

## Big picture

- Purpose: run a chat model (Claude via `ChatAnthropic`) to answer a user query, call web/Wikipedia search tools, and return a structured Pydantic response (`ResearchResponse`). See `ResearchResponse` in [main.py](main.py#L6-L14).
- Data flow: user input -> `agent_executor.invoke` in [main.py](main.py#L40-L60) -> agent uses `tools` (from [tools.py](tools.py#L1-L120)) -> model returns text -> `PydanticOutputParser` parses to `ResearchResponse` -> optionally saved via `save_tool`.

## Key files and patterns

- [main.py](main.py#L1-L99): orchestration. Note the prompt uses `parser.get_format_instructions()` and therefore the model must return only the structured format expected by the Pydantic parser (see system message that includes `{format_instructions}`).
- [tools.py](tools.py#L1-L200): defines three tools:
  - `search_tool` using `DuckDuckGoSearchRun` (web search)
  - `wiki_tool` using `WikipediaQueryRun` with `WikipediaAPIWrapper(top_k_results=1, doc_content_chars_max=100)`
  - `save_tool` writes appended text to `research_output.txt` via `save_to_txt`
- [requirements.txt](requirements.txt#L1-L40): runtime deps include `langchain`, `langchain-community`, `langchain-anthropic`, `langchain-openai`, `python-dotenv`, `pydantic`. Ensure API keys in environment (.env loaded by `load_dotenv()` in `main.py`).

## Behavior the agent must preserve

- Always preserve the exact structured output format. `PydanticOutputParser` is used in [main.py](main.py#L14-L22) and parsing expects fields `topic`, `summary`, `sources`, `tools_used`.
- The prompt instructs the model to emit only the structured output (no extra commentary). Changing the prompt must preserve the `{format_instructions}` injection point.

## Running & debugging

- Install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

- Run the agent interactively:

```bash
python main.py
```

- For debugging, set `AgentExecutor(..., verbose=True)` is already enabled in [main.py](main.py#L46-L50) so agent traces print to stdout. When parsing fails the code prints the raw response in the catch block — inspect that output to adjust parser/format.

## Conventions & decisions

- Structured-first: outputs are validated via Pydantic. Prefer changing the Pydantic model when adding fields rather than post-processing free text.
- Tools are plain `Tool` instances (see [tools.py](tools.py#L10-L40)). If adding tools follow the same pattern: provide a `name`, `func`, and `description` and append to the `tools` list in `main.py`.
- Minimal local persistence: `save_to_txt` appends to a plain text file; do not assume a DB. Consumers expect `research_output.txt` at repo root.

## Integrations & sensitive settings

- Model providers: Claude via `langchain-anthropic` is currently used. There is an unused `ChatOpenAI` import in `main.py` — do not remove it without checking intent.
- API keys/config: `python-dotenv` loads `.env` in `main.py`. Ensure keys for Anthropic/OpenAI (if used) are present as environment variables.

## Examples agents should follow

- Given query: "summarize recent advances in battery tech" the model output should parse into `ResearchResponse.topic` ~"battery tech", `summary` a concise paragraph, `sources` containing URLs or citations, and `tools_used` listing `search` and/or `wiki` as appropriate.

## What not to change without confirmation

- The prompt structure around `{format_instructions}` and the Pydantic model fields. Changing them breaks parsing and downstream save/consumption.
- `WikipediaAPIWrapper` settings in [tools.py](tools.py#L18-L20) (`top_k_results`, `doc_content_chars_max`) — tuned deliberately to keep outputs small.

---

If anything here is unclear or you want expanded examples (sample prompts, more line-linked references, or a short test harness), tell me which part and I'll iterate.
