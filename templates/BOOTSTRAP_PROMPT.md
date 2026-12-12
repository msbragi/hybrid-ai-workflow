# 1-Prompt Auto-Setup (Bootstrap Prompt)

Open your Frontier coding agent (**Antigravity `agy`**, **Claude Code**, or **Codex CLI**) inside any target repository and paste the prompt below.

The agent will ask only for your local inference endpoint details (works with **Strata**, **llama.cpp**, **vLLM**, **Ollama**, **LM Studio**, or any OpenAI-compatible server), install `opencode` if missing, configure the workspace and supervisor rules non-destructively, and run a smoke test.

---

```text
Configure this repository for the Hybrid AI Coding Workflow (Frontier Architect/Reviewer + local OpenCode Builder) using the templates from:
https://github.com/msbragi/hybrid-ai-workflow

Follow these steps strictly in order:

1. GATHER REQUIRED INPUTS FIRST (ask me in a single concise message before changing any files):
   - Local OpenAI-compatible inference base URL (e.g. http://127.0.0.1:8082/v1 for Strata, http://127.0.0.1:11434/v1 for Ollama, http://127.0.0.1:8000/v1 for vLLM, or a LAN IP).
   - Model ID (note: if the server is already running, offer to auto-detect it via GET <baseURL>/models once I give you the URL).
   - Does the endpoint require an API key?
     - If NO (typical local server): use placeholder "sk-local".
     - If YES: ask whether to read it from an environment variable (e.g. LOCAL_LLM_API_KEY) or use a local-only key I provide. Never commit or store any key inside the repository—write it ONLY to user-level OpenCode auth.json.
   - Optional: is this a large brownfield repo that needs per-project MCP symbol navigation (none [default] / tree-sitter / serena)?

   Wait for my answers before proceeding to Step 2.

2. CHECK & INSTALL OPENCODE:
   - Detect OS (Linux / WSL2 / macOS / Windows PowerShell).
   - Check if `opencode` is installed (`opencode --version`, checking `~/.opencode/bin` on Unix).
   - If missing, install it using the appropriate command for this OS:
     - Linux / WSL2 / macOS: `curl -fsSL https://opencode.ai/install | bash` (and ensure `~/.opencode/bin` is in PATH).
     - Windows PowerShell: `npm install -g opencode-ai` (or `scoop install opencode` / `choco install opencode`).

3. CONFIGURE OPENCODE (USER-LEVEL, NON-DESTRUCTIVE):
   - Query `<baseURL>/models` to verify connectivity and auto-detect the model ID if not specified.
   - Configure user-level `opencode.json` (`~/.config/opencode/opencode.json` on Unix, `%USERPROFILE%\.config\opencode\opencode.json` on Windows) using `@ai-sdk/openai-compatible` with `baseURL`, selected model, `limit.context` (default 65536), and `limit.output` (>= 16384). Preserve any existing providers if the file already exists.
   - Write the API key (or `"sk-local"`) ONLY to user-level `auth.json` (`~/.local/share/opencode/auth.json` on Unix, `%USERPROFILE%\.local\share\opencode\auth.json` on Windows).

4. CONFIGURE THIS REPOSITORY (NON-DESTRUCTIVE & SECRETS-SAFE):
   - Fetch the latest templates from https://github.com/msbragi/hybrid-ai-workflow (raw GitHub URLs or temporary shallow clone in /tmp).
   - Inspect ONLY root manifest files (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `Makefile`, etc.) to detect language/runtime, lint/typecheck, and targeted test commands. NEVER read `.env`, credentials, or DB config files.
   - Create `AGENTS.md` in the repo root from `templates/AGENTS.md.template`, filling in Section 2 (Project Contract) for this repo. If `AGENTS.md` already exists, merge Section 1 (Execution Discipline) without losing existing project rules.
   - Install the supervisor config matching YOUR own agent identity:
     - Antigravity (`agy`): `.agents/skills/opencode-supervisor/SKILL.md` from `configs/antigravity/opencode-supervisor/SKILL.md`.
     - Claude Code: `CLAUDE.md` from `configs/claude/CLAUDE.md.example` (merge/append if `CLAUDE.md` exists) + `.claude/settings.json` allowing `Bash(opencode run:*)`.
     - Codex CLI: `AGENTS.override.md` from `configs/codex/AGENTS.override.md.example` (merge if existing) and remind me about `network_access = true` in `~/.codex/config.toml` if needed.
   - If I requested brownfield MCP (`tree-sitter` or `serena`), copy the matching `configs/opencode/opencode.brownfield-*.json.example` to `./opencode.json` in the repo root.

5. SMOKE TEST & FINAL REPORT:
   - Run: `opencode run 'Reply with OK and nothing else.'`
   - Run `git status --short` to confirm only the expected workspace files were added/updated.
   - Output a concise summary: OpenCode version, endpoint/model verified, files created/updated, and whether the smoke test passed.
```
