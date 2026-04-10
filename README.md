# Agents SDK - Agentic AI - Lab 04

Hands-on lab focused on mastering tools in agentic workflows using the OpenAI Agents SDK.

## What This Lab Covers

This lab demonstrates how to build increasingly capable agents with tools:

- `@function_tool` basics
- Pydantic-validated tool inputs
- Async tools for API/database-style workflows
- Multi-tool orchestration patterns
- Agent-as-tool (nested specialist agents)
- Practical, real-world tool design patterns

The main learning content is in the notebook:

- `notebook/04_tools_mastery.ipynb`

## Project Structure

```text
.
|- main.py
|- pyproject.toml
|- README.md
`- notebook/
	`- 04_tools_mastery.ipynb
```

## Requirements

- Python 3.11+
- `uv` (recommended) or `pip`
- Optional: Ollama running locally at `http://localhost:11434` if using local models

## Dependencies

This project uses:

- `openai-agents`
- `openai`
- `ollama`
- `python-dotenv`
- `ipykernel`

Defined in `pyproject.toml`.

## Setup

### Option 1 (Recommended): `uv`

```powershell
uv sync
```

### Option 2: `pip`

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .
```

## Run the Lab Notebook

1. Open `notebook/04_tools_mastery.ipynb` in VS Code.
2. Select your Python kernel (the environment where dependencies are installed).
3. Run cells top-to-bottom.

## Model Configuration

The notebook is configured to use Ollama-style chat completions by default:

```python
MODEL = get_ollama_model()  # uses AsyncOpenAI(base_url="http://localhost:11434/v1")
```

If you want to use OpenAI cloud models instead, switch to:

```python
# MODEL = "gpt-4.1-mini"
```

and ensure your OpenAI API key is available in your environment.

## Quick Run (Script)

`main.py` currently contains a placeholder function. You can run it with:

```powershell
python main.py
```

## Troubleshooting

- If imports fail in the notebook, confirm the selected kernel matches the environment where you installed dependencies.
- If local model calls fail, verify Ollama is running and reachable at `http://localhost:11434`.
- If cloud model calls fail, confirm API key configuration and internet access.

## Learning Goal

By the end of this lab, you should be comfortable designing robust tools that let agents perform reliable, structured actions rather than only generating text.
