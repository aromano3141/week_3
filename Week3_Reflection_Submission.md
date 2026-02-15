# Week 3 Reflection: Prompt Engineering and Agent Improvements

## 1) How I Updated the Prompts

I updated the agent’s prompts to improve reliability and output quality using three explicit prompt patterns: Persona, Decomposition, and Reflection.

First, I applied the **Persona pattern** so the model consistently behaves like a senior engineer or strict reviewer rather than a generic assistant. I rewrote planning prompts to frame the model as a principal engineer and architecture planner, and scaffold/reflection prompts to frame the model as a release-quality validator.

Second, I applied the **Decomposition pattern** to force clearer intermediate reasoning and structure. In planning prompts, I required explicit sections: scope, file/module breakdown, implementation order, and validation checklist. In scaffolding prompts, I required strict JSON output with file-level decomposition (`path` + `content`) instead of open-ended prose.

Third, I applied the **Reflection pattern** in two places:
- A single-module reflection pass (`code_reflection.yaml`) that asks the model to remove unnecessary code/imports and verify constraints before returning final code.
- A scaffold reflection pass (`project_reflection.yaml`) that retries generation when validation fails (invalid JSON, bad paths, duplicate files, missing required files, or likely hallucinated internal imports).

These updates were implemented in:
- `code_generation_agent/src/code_generation_cli_agent/prompts/planning.yaml`
- `code_generation_agent/src/code_generation_cli_agent/prompts/code_generation.yaml`
- `code_generation_agent/src/code_generation_cli_agent/prompts/code_reflection.yaml`
- `code_generation_agent/src/code_generation_cli_agent/prompts/project_scaffolding.yaml`
- `code_generation_agent/src/code_generation_cli_agent/prompts/project_reflection.yaml`

## 2) How I Updated the Agent Tooling/Logic

The baseline agent generated only one module. I extended the CLI and agent runtime to support multi-file scaffold generation and post-generation validation.

Main logic updates:
- Added `--scaffold`, `--out-dir`, and `--max-reflections` to the `create` command in `cli.py`.
- Added `create_scaffold(...)` in `agent.py`:
  - Plan generation
  - Scaffold generation as strict JSON
  - Validation checks
  - Reflection retries if invalid
  - File writes only after output passes checks
- Added robust JSON extraction (`extract_json_object`) in `utils.py`.
- Added tooling helpers in `tools.py` (`exists`, `list_tree`) for scaffold context and checks.
- Added safety/quality checks:
  - Path sanitization (no absolute paths, no `..`)
  - Duplicate path detection
  - Internal import consistency check (reduce hallucinated file references)
  - Ensure `README.md` and `requirements.txt` exist in scaffold outputs

This changed the agent from “single-file code writer” to a more practical project scaffold agent with validation loops.

## 3) Before vs After Comparison

I evaluated on three tasks:
1. Streamlit weather app
2. LRU cache implementation
3. Flask To-Do REST API with multi-file structure

**Before (baseline):**
- All tasks generated only `src/main.py`.
- No `README.md` or `requirements.txt`.
- Flask task produced imports to non-existent internal files (hallucinated structure).
- Constraint-following was partial for multi-file requests.

**After (improved):**
- Streamlit task generated `app.py`, `README.md`, `requirements.txt`.
- LRU task generated `lru_cache.py`, `README.md`, `requirements.txt`.
- Flask task generated multi-file structure:
  - `app/__init__.py`, `app/config.py`, `app/models.py`, `app/routes.py`, `app/services.py`, `README.md`, `requirements.txt`
- No unresolved internal imports in improved Flask output.
- Constraint adherence improved significantly for structure and required artifacts.

Net result: the improved agent is more consistent, less hallucination-prone for project layout, and better aligned with real coding workflows.

## 4) Future Updates (for Building More Agents)

If I continue building this and future agents, I would prioritize:

1. **Automated verification pipeline**
- Add generated-project checks: `pytest`, `ruff`, `mypy`, import/runtime smoke tests.
- Feed failures back into a repair loop.

2. **Schema-enforced generation**
- Move from prompt-only JSON constraints to strict schema validation (e.g., Pydantic).
- Reject invalid payloads deterministically before file writes.

3. **Tool-use expansion**
- Add optional commands for test generation, execution, coverage reporting, and changelog generation.
- Add artifact quality scoring (completeness, runnable status, style issues).

4. **Memory and planning improvements**
- Add lightweight task memory (recent decisions, constraints used).
- Improve planning to generate dependency-aware file DAGs for larger projects.

5. **Evaluation harness**
- Build a standard benchmark set of tasks and metrics (pass/fail, hallucination rate, repair rate, latency).
- Track performance across prompt and logic versions.

## 5) GitHub Coding Agent Repo

Repository URL: **`https://github.com/aromano3141/week_3`**

Suggested contents for submission:
- Source code changes
- Prompt files
- Evaluation outputs (baseline vs improved)
- Reflection document (this file)
