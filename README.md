# Agentic World

A distributed [AutoGen](https://microsoft.github.io/autogen/) demo from `5_autogen/`. A **Creator** agent reads the `Agent` template, generates new agent Python files (`agent1.py`, `agent2.py`, …), registers them on a gRPC runtime, and each agent produces a business idea (sometimes refined by another agent).


## What it does

1. Starts a gRPC agent runtime host on `localhost:50051`
2. Registers the **Creator** agent
3. Spawns `HOW_MANY_AGENTS` workers (default **20** in `world.py`)
4. Each worker asks the Creator to generate `agentN.py`, register it, and return an idea saved to `ideaN.md`

## Prerequisites

- **Python** 3.12 (`>=3.12,<3.14`)
- **[uv](https://docs.astral.sh/uv/)** — `pip install uv`
- **`OPENAI_API_KEY`** in `.env` (all agents use `gpt-4o-mini`)

## Setup

From `autogen_agents/agentic_world`:

```bash
cp .env.example .env
# Add your OPENAI_API_KEY

uv sync
```

## Run

```bash
uv run python world.py
```

Output: generated `agent1.py` … `agentN.py` and `idea1.md` … `ideaN.md` in this directory.

**Tip:** For a quicker/cheaper test, lower `HOW_MANY_AGENTS` in `world.py` (e.g. `3`) before running.

## Project layout

| File | Role |
|------|------|
| `world.py` | Entry point — gRPC host, workers, orchestration |
| `creator.py` | Generates new agent modules from the template |
| `agent.py` | Template agent (entrepreneur persona) |
| `messages.py` | Message type and peer-selection helper |

## Customize

- **Agent count** — `HOW_MANY_AGENTS` in `world.py`
- **Template persona** — `system_message` in `agent.py`
- **Creator behavior** — `system_message` and prompts in `creator.py`

## Troubleshooting

| Issue | What to try |
|-------|-------------|
| gRPC / connection errors | Ensure port `50051` is free; stop other AutoGen runs |
| OpenAI errors | Set `OPENAI_API_KEY` in `.env` |
| `import agentN` fails | Run from this directory; check Creator output for valid Python (no markdown fences) |
| High cost / long run | Reduce `HOW_MANY_AGENTS` |

## Links

- [AutoGen docs](https://microsoft.github.io/autogen/)
