# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

AgentDroid is an AI-driven mobile device automation platform built with FastAPI + Python. It uses multimodal AI models to control Android devices via ADB through natural language instructions.

### Running the development server

```bash
cd /workspace
PYTHONPATH=/workspace python3 -m uvicorn main:app --host 0.0.0.0 --port 9777
```

The server starts on `http://localhost:9777`. The web UI is at `/static/index.html` (auto-redirected from `/`), Swagger docs at `/docs`.

### Running tests

Tests are script-based (not pytest). Run them with `PYTHONPATH=/workspace`:

```bash
PYTHONPATH=/workspace python3 tests/test_agent_factory.py
PYTHONPATH=/workspace python3 tests/test_logging.py
```

### Important caveats

- **PYTHONPATH**: Must set `PYTHONPATH=/workspace` when running tests or the server outside the workspace root, since there is no `setup.py` or `pyproject.toml`.
- **No linter configuration**: The project has no configured linter (no flake8, ruff, pyright, or mypy config). Basic Python syntax checks can be done with `python3 -m py_compile <file>`.
- **Heavy dependencies**: `torch` and `torchvision` are in `requirements.txt`. Initial install takes ~2 minutes.
- **`agent_outputs/` directory**: Must exist before the server runs. Create with `mkdir -p agent_outputs`.
- **External services**: Full agent functionality requires an Android device with ADB and an OpenAI-compatible LLM API key. The FastAPI server itself starts and serves all endpoints without these.
- **`~/.local/bin` on PATH**: pip installs executables to `~/.local/bin`; ensure it is on `PATH` (already configured in the VM's `~/.bashrc`).
