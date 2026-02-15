# Week 3 - Agent Understanding and Evaluation Report

## Part 1: Current Agent Understanding

### Current architecture (`code_generation_agent`)
- `src/code_generation_cli_agent/cli.py`
  - CLI entrypoint for `create`, `commit`, `list-prompts`, interactive mode.
- `src/code_generation_cli_agent/agent.py`
  - Core orchestration.
  - Baseline behavior: planning prompt -> code generation prompt -> write single module.
- `src/code_generation_cli_agent/prompt_manager.py`
  - Loads YAML/JSON prompt files and variants.
- `src/code_generation_cli_agent/llm.py`
  - Calls Ollama `/api/generate`.
- `src/code_generation_cli_agent/tools.py`
  - Safe file read/write and git operations.
- `src/code_generation_cli_agent/prompts/*.yaml`
  - Prompt templates and variant definitions.

### Baseline limitation observed
- `create` produced only one file (`src/main.py`) even for multi-file app requests.
- Multi-file requests could lead to hallucinated imports for files that were never created.

## Part 2: Baseline Agent Evaluation

### Baseline commands used
```bash
python -m code_generation_cli_agent.cli --repo output/baseline_streamlit_weather create "Create a Streamlit weather app with city input and 5-day forecast display" --module src/main.py --planning default --codegen default

python -m code_generation_cli_agent.cli --repo output/baseline_lru_cache create "Implement an in-memory LRU cache with put/get operations and capacity eviction" --module src/main.py --planning default --codegen default

python -m code_generation_cli_agent.cli --repo output/baseline_flask_todo create "Create a Flask To-Do REST API app with routes, models, and services split across multiple files, plus README and requirements.txt" --module src/main.py --planning default --codegen default
```

### Baseline observations
- `baseline_streamlit_weather`: generated only `src/main.py`.
- `baseline_lru_cache`: generated only `src/main.py`.
- `baseline_flask_todo`: generated only `src/main.py`, but imported:
  - `src.models.todo`
  - `src.services.todo_service`
  - `src.routes.todo_routes`
  These files did not exist (hallucinated internal imports).

### Baseline evaluation against rubric
- Hallucinated files: **Yes** (Flask task).
- Respected repo structure: **Partially** (single file only; ignored requested multi-file structure).
- Followed constraints: **Partially** (single-module constraints followed, but user requested multi-file scaffold).
- Unnecessary code: **Present** (e.g., unused imports in generated weather/flask baseline modules).

## Part 3: Prompt Engineering + Agentic Improvements

### Prompt patterns applied
- Persona Pattern:
  - Added explicit roles (principal engineer, strict reviewer, release engineer).
- Decomposition Pattern:
  - Planning prompts now require file/module decomposition and implementation order.
  - Scaffold prompt requires structured file-by-file output in strict JSON schema.
- Reflection Pattern:
  - Added single-module reflection pass (`code_reflection` prompt).
  - Added scaffold reflection/repair pass (`project_reflection` prompt) with validation issues fed back to model.

### Logic updates implemented
- `create` supports multi-file scaffold mode:
  - New CLI flags: `--scaffold`, `--out-dir`, `--max-reflections`.
- Added `Agent.create_scaffold(...)`:
  - planning -> scaffold generation -> validation -> reflection retries -> write files.
- Added scaffold validations:
  - strict JSON extraction/parsing,
  - path safety checks (no absolute paths, no `..`),
  - duplicate-path detection,
  - internal import hallucination check for `from src...` / `from app...`.
- Added deterministic fallback files for scaffold mode:
  - ensure `README.md`,
  - ensure `requirements.txt` (with inferred dependencies from imports).

### Files changed
- `code_generation_agent/src/code_generation_cli_agent/cli.py`
- `code_generation_agent/src/code_generation_cli_agent/agent.py`
- `code_generation_agent/src/code_generation_cli_agent/tools.py`
- `code_generation_agent/src/code_generation_cli_agent/utils.py`
- `code_generation_agent/src/code_generation_cli_agent/__init__.py`
- `code_generation_agent/pyproject.toml`
- `code_generation_agent/src/code_generation_cli_agent/prompts/planning.yaml`
- `code_generation_agent/src/code_generation_cli_agent/prompts/code_generation.yaml`
- Added:
  - `code_generation_agent/src/code_generation_cli_agent/prompts/code_reflection.yaml`
  - `code_generation_agent/src/code_generation_cli_agent/prompts/project_scaffolding.yaml`
  - `code_generation_agent/src/code_generation_cli_agent/prompts/project_reflection.yaml`

## Improved Evaluation (Post-Change)

### Improved commands used
```bash
python -m code_generation_cli_agent.cli --repo output/improved_streamlit_weather create "Create a Streamlit weather app with city input and 5-day forecast display" --scaffold --planning default --codegen default

python -m code_generation_cli_agent.cli --repo output/improved_lru_cache create "Implement an in-memory LRU cache with put/get operations and capacity eviction" --scaffold --planning default --codegen default

python -m code_generation_cli_agent.cli --repo output/improved_flask_todo create "Create a Flask To-Do REST API app with routes, models, and services split across multiple files, plus README and requirements.txt" --scaffold --planning default --codegen default
```

### Improved outputs
- `improved_streamlit_weather`:
  - `app.py`, `README.md`, `requirements.txt`
- `improved_lru_cache`:
  - `lru_cache.py`, `README.md`, `requirements.txt`
- `improved_flask_todo`:
  - `app/__init__.py`, `app/config.py`, `app/models.py`, `app/routes.py`, `app/services.py`, `README.md`, `requirements.txt`

### Post-change evaluation against rubric
- Hallucinated files: **Reduced/blocked**
  - Flask scaffold contained matching internal modules for imports.
- Respected repo structure: **Improved**
  - Multi-file scaffold generated with docs and dependency file.
- Followed constraints: **Improved**
  - JSON-structured file generation + safety checks.
- Unnecessary code: **Still present in some outputs**
  - Example: minor unused imports in generated weather/flask code remain possible.
  - Reflection helps but does not fully eliminate all extra code.

## Summary
- Baseline agent was effective for single-module generation but weak for requested multi-file projects.
- Prompt + logic updates (Persona + Decomposition + Reflection) improved scaffold quality and reduced hallucinated internal imports.
- The upgraded agent now supports assignment-style multi-file outputs with README/requirements generation and validation feedback loops.
