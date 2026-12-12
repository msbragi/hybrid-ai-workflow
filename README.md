# Hybrid AI Coding Workflow: Frontier (Architect/Reviewer) + Local (OpenCode + Strata)

**English** | [Italiano](README.it.md)

Operational guide, ready-to-use configurations, and project templates for **hybrid AI-assisted software development**: a **Frontier** coding agent (**Antigravity `agy`**, **Claude Code**, or **Codex CLI**) acts as **Lead Architect & Senior Code Reviewer**, while a **local** coding model powered by **OpenCode + Strata** acts as a fast, zero-frontier-cost **Builder**.

> **Real-world Case Study:** this workflow was battle-tested during the `strata` engine integration in **[LLM-Manager](https://github.com/msbragi/LLM-Manager)** (1,600+ lines across an architectural plan, 7 Bash scripts, a 13-test mocked suite, and documentation), executed with **Antigravity (`agy`)** as Architect/Reviewer and **OpenCode + Qwen4-35B-A3B on Strata (Strix Halo)** as the local Builder at ~60–68 tok/s (GPU ~58°C).

---

## Why `hybrid-ai-workflow`?

If you code with AI agents daily, you quickly hit the trade-off between Frontier models and local models:

- **100% Frontier burns budget and rate limits fast:** Frontier models are outstanding at architecture, edge cases, and code review, but spending their most expensive resource (output tokens and growing multi-turn context) on boilerplate, unit tests, refactors, and repetitive `compile → fix → test` loops drains subscriptions and API quotas rapidly.
- **100% Local struggles with long-horizon discipline:** Modern local MoE models (like `Qwen4-35B-A3B` on Strata) deliver impressive coding throughput at zero API cost, but left unsupervised in long sessions they tend to over-check, degrade as context grows, and miss subtle contract or edge-case bugs.
- **The Hybrid solution plays to each model's strength:**
  - The **Frontier agent** owns architecture, small atomic phases, Senior Code Review, and full regression verification.
  - The **Local Builder** (`opencode run` in fresh, stateless 0-token sessions) owns writing the bulk of the code, tests, and local verification loops.
  - **Result:** Frontier-grade code quality with **65%–85% fewer Frontier tokens/quota consumed**.

> **Quick Start (1-Prompt Auto-Setup):** Want your Frontier agent (**Antigravity**, **Claude Code**, or **Codex**) to configure any codebase automatically (install `opencode` if missing, wire up **Strata / Ollama / vLLM / llama.cpp** or any OpenAI-compatible local server, generate `AGENTS.md` + supervisor rules, and run a smoke test)? Open your agent in the target repo and paste **[`templates/BOOTSTRAP_PROMPT.md`](templates/BOOTSTRAP_PROMPT.md)**.

### Table of Contents
1. [Workflow Architecture & Field Lessons](#1-workflow-architecture--field-lessons)
2. [Frontier Token Savings (LLM-Manager Case Study)](#2-frontier-token-savings-llm-manager-case-study)
3. [Setup Walkthrough (Pure Windows, Windows+WSL2, Linux)](#3-setup-walkthrough-pure-windows-windowswsl2-linux)
4. [Project Templates (`AGENTS.md` and `plan.md`)](#4-project-templates-agentsmd-and-planmd)
5. [Configuring Frontier Agents (Antigravity, Claude Code, Codex CLI)](#5-configuring-frontier-agents-antigravity-claude-code-codex-cli)
6. [Practical Playbook: Greenfield & Brownfield](#6-practical-playbook-greenfield--brownfield)
7. [When NOT to Delegate to the Local Model](#7-when-not-to-delegate-to-the-local-model)
8. [Repository Structure](#8-repository-structure)

---

## 1. Workflow Architecture & Field Lessons

### 1.1 The `Architect → Builder → Reviewer` Loop

```mermaid
flowchart LR
    U["User (Goal & Decisions)"] --> F["Frontier: agy / claude / codex (Architect & Reviewer)"]
    F -->|"1. Brief / Phased plan"| L["OpenCode CLI (opencode run)"]
    L -->|"Local inference (0 cost, ~68 tok/s)"| S["Strata + Qwen4-35B-A3B"]
    S --> L
    L -->|"2. Code + targeted verification"| R["Repository (git diff)"]
    R -->|"3. Code Review + Regression tests"| F
    F -->|"Bugs found -> Scoped fix"| L
    F -->|"PASS -> Next phase / Commit"| U
```

### 1.2 What Actually Works in Practice

| Aspect | Evidence from [LLM-Manager](https://github.com/msbragi/LLM-Manager) case study | Operational rule |
|---|---|---|
| **Long single session vs stateless `opencode run`** | In a single TUI session (40k–55k accumulated tokens), turn times degraded up to 39 min due to over-checking. With `opencode run` (fresh 0-token session per phase), runtimes dropped to **2m57s – 5m36s**. | **One `opencode run` call per phase** (or `/new` in TUI). Project memory lives in files (`docs/*-plan.md`, `AGENTS.md`), never in the local model's chat history. |
| **Anti-overchecking `AGENTS.md`** | Without `AGENTS.md`, the local model re-read the whole repo even after tests passed. With `AGENTS.md` (strict scope + stop immediately), it reads only the exact plan lines and stops on the first PASS. | **Mandatory** in every repository: costs ~400 tokens and cuts local idle/over-checking time by 70–80%. Use [`templates/AGENTS.md.template`](templates/AGENTS.md.template). |
| **Thinking `--effort low`** | On `Qwen4-35B-A3B`, `--effort low` keeps strong tool-calling reliability while generating at **60–68 tok/s** without endless reasoning loops. | Use `effort=low` as the Builder default; reserve deep reasoning for the Frontier model. |
| **Real value of Frontier Code Review** | On seemingly working code, Frontier review caught **5 real, subtle bugs**: 2 in the plan (`jq` on `file_name: null`, premature `param()` close in PowerShell) and 3 in the code (`[ -n "$ids" ]` always true on `"[]"`, boolean flags in `extra_params`, `if ! cmd; then rc=$?` resetting `$?` to `0` in Bash). | Local models excel at volume, boilerplate, tests, and fast iteration; Frontier models remain essential for **architectural contracts, edge cases, and code review**. |
| **Remote targets vs local tests** | In `LLM-Manager`, inference engines ran on a remote Windows PC, requiring mocked `curl`/`powershell.exe`/`wslpath` tests. | On **standard projects** (Node, Python, Go, Rust, etc.), OpenCode runs `pytest` / `npm test` / `go test` / `tsc` **locally** and self-corrects before returning the diff to the Frontier: savings are even higher. |

---

## 2. Frontier Token Savings (LLM-Manager Case Study)

### 2.1 Real Numbers from [LLM-Manager](https://github.com/msbragi/LLM-Manager)

| Artifact produced | Lines | Primary author | Review / Fix |
|---|---|---|---|
| `docs/strata-integration-plan.md` | 428 | Local (OpenCode) | Frontier (6 architectural fixes) |
| `strata/*.sh` (7 scripts) | 701 | Local (OpenCode) | Frontier (3 subtle bugs caught in review) |
| `tests/test-strata-params.sh` (13 tests) | 405 | Local (OpenCode) | Frontier (regression verification) |
| `engine.conf`, `engine-models.json`, `engine-models.sh`, `.ps1`, `README.md` | ~110 | Local (OpenCode) | Frontier (diff review + polish) |
| `AGENTS.md` | 25 | Frontier | — |
| **Total** | **~1,669 lines** | **~95% generated locally** | **100% validated by Frontier** |

### 2.2 Estimated Frontier Budget Savings

Frontier usage is driven primarily by **output tokens** (typically 3x–5x more expensive than input tokens) and **multi-turn context growth**.

| Frontier resource | 100% Frontier workflow | Hybrid workflow (Frontier + `opencode run`) | Estimated savings |
|---|---|---|---|
| **Output tokens** (code, tests, plan, docs) | 100% on Frontier (~18k–25k output tokens) | Reviews, short prompts, and micro-polish only (~3k–5k tokens) | **~75% – 85%** |
| **Input tokens** (repo exploration, error loops) | 15–30 turns with growing context | Plan review + final diffs only (5–10 light turns) | **~50% – 65%** |
| **Overall quota** (remote/hardware-dependent projects) | 100% | **20% – 35%** | **~65% – 80%** |
| **Overall quota** (projects with local tests) | 100% (including compile→fix→test loops) | **15% – 25%** (all test/lint loops stay local) | **~75% – 85%** |

> **Practical tip:** maximum savings happen when the Frontier **never reads** unnecessary exploratory files and delegates both implementation and unit tests to `opencode run`, stepping in only for: (1) initial plan validation, (2) diff review, (3) architectural issues or a local loop stuck after 2 failed attempts.

---

## 3. Setup Walkthrough (Pure Windows, Windows+WSL2, Linux)

### 3.1 Prerequisites & Official Links

| Component | Role | Installation / Link |
|---|---|---|
| **Strata** | Local OpenAI-compatible inference server (AMD ROCm / UMA e.g. Strix Halo, or NVIDIA) | Releases: https://github.com/Niko1221/Strata/releases <br>Windows (PowerShell): <br>`irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 \| iex` |
| **Recommended local model** | Coding + Tool Calling (35B MoE, 3B active) | `strata-engine/Qwen4-35B-A3B-Strata` (`balanced` pack + `PLE-Q4` or `PLE-Q8`, downloadable via Strata UI/CLI) |
| **OpenCode** | Local agentic harness (TUI + headless `opencode run`) | Docs: https://opencode.ai/docs <br>**Linux / WSL2 / macOS:** `curl -fsSL https://opencode.ai/install \| bash` <br>**Pure Windows (PowerShell):** `npm install -g opencode-ai` or `scoop install opencode` / `choco install opencode` |
| **Frontier Agent** | Architect / Supervisor / Reviewer | **Antigravity (`agy`)**, **Claude Code** (`npm i -g @anthropic-ai/claude-code`), or **OpenAI Codex CLI** (`npm i -g @openai/codex`) |
| **Base utilities** | JSON parsing and scripting | **Linux / WSL2:** `sudo apt install -y jq curl git` <br>**Pure Windows:** `winget install jqlang.jq Git.Git` (`curl.exe` is built into Windows 11) |

---

### 3.2 Starting & Stopping Strata

#### Option A — Direct CLI launch (`strata launch`)

```powershell
# Direct launch on port 8082 with effort=low, parallel=1, and 64k context
strata launch `
  --model balanced `
  --family qwen4-35b-a3b `
  --ple q4 `
  --vision off `
  --context 64k `
  --parallel 1 `
  --effort low `
  --port 8082 `
  --access lan `
  --no-api-key `
  --no-tui `
  --yes
```

> **Pure Windows (same PC):** if OpenCode runs on the same Windows machine as Strata, use `--access local` instead of `--access lan` so the port is not exposed to your LAN.

#### Option B — Included PowerShell Wrappers (Windows)

This repository includes two ready-to-use wrappers in [`scripts/`](scripts/):
- [`scripts/strata-start-win.ps1`](scripts/strata-start-win.ps1): launches Strata with configurable parameters (`-StrataDir`, `-ModelsDir`, `-Model`, `-Family`, `-Context`, `-Effort`, `-Port`, `-Access`, `-NoTui`, `-Restart`, `-Preset`, `-ExtraParams`).
- [`scripts/strata-stop-win.ps1`](scripts/strata-stop-win.ps1): calls `POST /unload` to cleanly release VRAM/pinned RAM, then runs `strata launch --stop`.

```powershell
# Pure Windows (localhost only, headless)
.\scripts\strata-start-win.ps1 -StrataDir "C:\Strata" -ModelsDir "C:\Models\Strata" -Access local -NoTui

# Exposed on LAN (for a Linux or WSL2 dev machine)
.\scripts\strata-start-win.ps1 -StrataDir "C:\Strata" -ModelsDir "C:\Models\Strata" -Access lan -NoTui

# Clean stop with memory unload
.\scripts\strata-stop-win.ps1 -StrataDir "C:\Strata" -Port 8082
```

#### Verify the endpoint (Linux / WSL2 / Windows)

```bash
# Replace <STRATA_IP> with 127.0.0.1 (local / WSL mirrored) or your Strata machine's LAN IP
curl -s http://<STRATA_IP>:8082/health | jq .
curl -s http://<STRATA_IP>:8082/v1/models | jq '.data[].id'
# Expected output: "qwen4-35b-a3b-balanced"
```

> **WSL2 → Windows networking notes (when Strata runs on the same PC):**
> - With `networkingMode=mirrored` in `%USERPROFILE%\.wslconfig`: use `http://127.0.0.1:8082/v1`.
> - With classic WSL2 NAT: use the Windows gateway IP (`ip -4 route show default | awk '{print $3}'`) and start Strata with `--access lan`.
> - If Strata runs on a **dedicated LAN PC**: use its LAN IP (e.g. `http://192.168.1.50:8082/v1`).

---

### 3.3 Configuring OpenCode

#### Config file locations by OS

| OS | `auth.json` | `opencode.json` | Typical `baseURL` |
|---|---|---|---|
| **Linux / WSL2** | `~/.local/share/opencode/auth.json` | `~/.config/opencode/opencode.json` | `http://<STRATA_IP>:8082/v1` (or `127.0.0.1` in WSL mirrored) |
| **Pure Windows (PowerShell)** | `%USERPROFILE%\.local\share\opencode\auth.json` | `%USERPROFILE%\.config\opencode\opencode.json` | `http://127.0.0.1:8082/v1` (same PC) or `http://<LAN_IP>:8082/v1` |

#### 1. Verify `opencode` is in `PATH`

**Linux / WSL2:**
```bash
export PATH="$HOME/.opencode/bin:$PATH"
which opencode && opencode --version
```
*(Add the `export` line to `~/.bashrc` or `~/.zshrc` if needed.)*

**Pure Windows (PowerShell):**
```powershell
Get-Command opencode
opencode --version
```

#### 2. Copy the config templates from `configs/opencode/`

Use the templates included in this repo:
- [`configs/opencode/auth.json.example`](configs/opencode/auth.json.example)
- [`configs/opencode/opencode.json.example`](configs/opencode/opencode.json.example)

**Linux / WSL2:**
```bash
mkdir -p ~/.local/share/opencode ~/.config/opencode
cp configs/opencode/auth.json.example ~/.local/share/opencode/auth.json
cp configs/opencode/opencode.json.example ~/.config/opencode/opencode.json
```

**Pure Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.local\share\opencode", "$env:USERPROFILE\.config\opencode" | Out-Null
Copy-Item configs\opencode\auth.json.example "$env:USERPROFILE\.local\share\opencode\auth.json"
Copy-Item configs\opencode\opencode.json.example "$env:USERPROFILE\.config\opencode\opencode.json"
```

> **Important:**
> - If Strata runs on a remote LAN machine, update `"baseURL"` in `opencode.json` from `127.0.0.1` to the Strata server's LAN IP.
> - Keep `limit.output` at **`16384` or higher**: low values like `4096` truncate long tool calls when the local model writes complete source files or test suites.

#### 3. Smoke-test `opencode run`

Identical on **Linux**, **WSL2**, and **Windows PowerShell**:

```bash
opencode run 'Reply with OK and nothing else.'
```

---

## 4. Project Templates (`AGENTS.md` and `plan.md`)

In any repository where you use this hybrid workflow, copy the two templates from [`templates/`](templates/):

1. **[`templates/AGENTS.md.template`](templates/AGENTS.md.template)** → copy as `AGENTS.md` in your repository root.
   - Automatically loaded by OpenCode on every `opencode run`.
   - Enforces **strict scope**, **no full-doc rereads**, **targeted verification**, and **stop immediately** as soon as the phase's verification passes.
   - Customize only **Section 2 (`Project Contract`)** with your repo's stack, conventions, and lint/test commands.
2. **[`templates/plan.md.template`](templates/plan.md.template)** → copy as `docs/<feature>-plan.md`.
   - Breaks work into small atomic phases (1–3 files each), including an optional **Phase 0** to capture real external contracts (JSON responses / CLI flags) before writing code.

```bash
# Quick copy into your target project (Linux / WSL2)
cp /path/to/hybrid-ai-workflow/templates/AGENTS.md.template ./AGENTS.md
mkdir -p docs
cp /path/to/hybrid-ai-workflow/templates/plan.md.template ./docs/feature-plan.md
```

---

## 5. Configuring Frontier Agents (Antigravity, Claude Code, Codex CLI)

The pattern is **Frontier-agnostic**: any CLI agent capable of running shell commands can orchestrate `opencode run`. Ready-to-use configs for the three major Frontier agents are in [`configs/`](configs/).

### 5.1 Antigravity (`agy`)

Copy the Skill [`configs/antigravity/opencode-supervisor/SKILL.md`](configs/antigravity/opencode-supervisor/SKILL.md):

- **Project-level (workspace):**
  ```bash
  mkdir -p .agents/skills/opencode-supervisor
  cp configs/antigravity/opencode-supervisor/SKILL.md .agents/skills/opencode-supervisor/SKILL.md
  ```
- **Global (all projects on Linux / WSL2):**
  ```bash
  mkdir -p ~/.gemini/config/skills/opencode-supervisor
  cp configs/antigravity/opencode-supervisor/SKILL.md ~/.gemini/config/skills/opencode-supervisor/SKILL.md
  ```
- **Global (Windows PowerShell):**
  ```powershell
  New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills\opencode-supervisor" | Out-Null
  Copy-Item configs\antigravity\opencode-supervisor\SKILL.md "$env:USERPROFILE\.gemini\config\skills\opencode-supervisor\SKILL.md"
  ```

**Operational note:** the Skill instructs `agy` to run `opencode run` with `NotificationTimeoutSeconds: 300` and bypass the sandbox **only** for `opencode run` when Strata is on LAN, keeping `git diff` and local tests inside the sandbox.

### 5.2 Claude Code (`claude`)

Claude Code reads `CLAUDE.md` while OpenCode reads `AGENTS.md`: **zero conflict** between the two roles.

1. Copy [`configs/claude/CLAUDE.md.example`](configs/claude/CLAUDE.md.example) to your repository root as `CLAUDE.md` (or globally to `~/.claude/CLAUDE.md`).
2. Copy or merge [`configs/claude/settings.json.example`](configs/claude/settings.json.example) into `.claude/settings.json` to pre-approve `Bash(opencode run:*)`:
   ```bash
   mkdir -p .claude
   cp configs/claude/CLAUDE.md.example ./CLAUDE.md
   cp configs/claude/settings.json.example ./.claude/settings.json
   ```

### 5.3 OpenAI Codex CLI (`codex`)

> **Important:** both **Codex CLI** and **OpenCode** read `AGENTS.md` in a repository root.
> Keep `AGENTS.md` in the repo focused strictly on the shared Project Contract + Execution Discipline for the local Builder, and assign the Architect/Reviewer role to Codex via `AGENTS.override.md` (or `~/.codex/AGENTS.md`).

1. Copy [`configs/codex/AGENTS.override.md.example`](configs/codex/AGENTS.override.md.example) to `~/.codex/AGENTS.md` (global) or `AGENTS.override.md` in your workspace.
2. Copy or merge [`configs/codex/config.toml.example`](configs/codex/config.toml.example) into `~/.codex/config.toml` (or `.codex/config.toml`) to enable `network_access = true` in `workspace-write` sandbox mode so `opencode run` can reach Strata:
   ```bash
   mkdir -p ~/.codex
   cp configs/codex/AGENTS.override.md.example ~/.codex/AGENTS.md
   cp configs/codex/config.toml.example ~/.codex/config.toml
   ```

---

## 6. Practical Playbook: Greenfield & Brownfield

### Scenario A — New Project from Scratch (Greenfield)

Real tests run locally from day one, delivering maximum Frontier token savings (**75–85%**).

| Step | Actor | Action |
|---|---|---|
| **1. Vision & Plan** | **You + Frontier** | Define requirements, stack, and contracts. Frontier creates `AGENTS.md` and `docs/plan.md` split into 4–6 atomic phases (scaffold → models → core logic + unit tests → API/UI → E2E + docs). |
| **2. Phase 1 (Scaffold)** | **Local (`opencode run`)** | Creates directory layout, dependencies, test config, and verifies the empty build/test suite passes. |
| **3. Review Phase 1** | **Frontier** | Checks structure, dependencies, and config. Approves and triggers Phase 2. |
| **4. Iterative build** | **Frontier → `opencode run` loop** | For each phase: `opencode run` writes code + unit tests and iterates locally until green; Frontier performs Senior Code Review on `git diff` and runs the full suite. |
| **5. Commit & Release** | **You + Frontier** | Clean commits per phase (or PR) with all regressions passing. |

**Example opening prompt for your Frontier agent:**
> *"I want to build a Python CLI/API service for `<description>`. Use the hybrid workflow with `opencode run`: first create `AGENTS.md` and a phased plan in `docs/plan.md`, get my approval, then orchestrate `opencode run` phase by phase with code review and tests after each step."*

---

### Scenario B — Existing Codebase (Brownfield)

#### Case B1 — Projects with local tests (Web, Backend, CLI, Libraries)
1. **Analysis & Plan (`OpenCode Plan → Frontier Review`):** let OpenCode explore the repo in Plan mode (saving Frontier input tokens) to draft `docs/<feature>-plan.md`, then have the Frontier review the plan against critical files.
2. **`AGENTS.md`:** if missing, create it from the template with exact lint/test commands.
3. **Phased implementation:** Frontier delegates one phase at a time to `opencode run`; OpenCode edits files, writes tests, and self-corrects locally.
4. **Review & Regression:** Frontier audits `git diff`, runs the full regression suite, and approves the commit.

#### Case B2 — Projects with remote or hardware dependencies (like [LLM-Manager](https://github.com/msbragi/LLM-Manager))
Same as Case B1, with **2 essential additions**:
1. **Mandatory Phase 0 (Real contracts):** before writing code, capture 2–3 real outputs from the remote target (`curl /health`, `curl /v1/models`, CLI help) and paste them into the plan. This prevents the local model from hallucinating JSON schemas or flags.
2. **Local mocked tests + final remote smoke test:** have the local model generate a mocked test suite to validate 100% of the logic locally, leaving only a 30-second live smoke test on the remote machine after `git pull`.

#### Semantic / AST Indexing on Large Brownfield Repos (Optional MCP)

Adding an indexing MCP server is **not** always a win with a local 35B model running in a **64K context window**:

- **Small repos (`<50` files) — avoid MCP indexing:** every enabled MCP server injects its tool schemas into the prompt, causing **tool bloat** that consumes precious context and can degrade tool selection on a 35B model. Stick to OpenCode's built-in tools + strict `AGENTS.md`.
- **Medium-to-large brownfield repos (`>100` files) — indexing pays off:** symbol/AST tools let the local Builder locate definitions and references directly instead of burning context reading entire files.

**3 options in order of lightness (lightest → heaviest):**

| Option | Weight | Best for | Template |
|---|---|---|---|
| **1. OpenCode native LSP** | Lightest (0 extra MCP tools) | Everyday symbol/diagnostics navigation when a language server is installed | Built-in to OpenCode |
| **2. `mcp-server-tree-sitter`** | Light (fast AST queries) | Multi-language repos (`>100` files) needing fast AST structure and symbol lookup | [`configs/opencode/opencode.brownfield-treesitter.json.example`](configs/opencode/opencode.brownfield-treesitter.json.example) |
| **3. `Serena`** | Heavier (full LSP-backed semantic MCP) | Large/complex brownfield repos needing deep cross-file references and symbol-level edits | [`configs/opencode/opencode.brownfield-serena.json.example`](configs/opencode/opencode.brownfield-serena.json.example) |

**How to enable (per-project only):**
1. **Prerequisite:** install [`uv`](https://docs.astral.sh/uv/) (which provides `uvx`).
2. **Copy into the target project root as `opencode.json`** — **do NOT** add it to your global `~/.config/opencode/opencode.json` (or `%USERPROFILE%\.config\opencode\opencode.json`), so small projects stay fast and free of tool bloat. OpenCode automatically merges project-level `opencode.json` with your global Strata provider config:
   ```bash
   # Option A: Tree-sitter (lighter)
   cp /path/to/hybrid-ai-workflow/configs/opencode/opencode.brownfield-treesitter.json.example ./opencode.json

   # Option B: Serena (deep semantic / LSP-backed)
   cp /path/to/hybrid-ai-workflow/configs/opencode/opencode.brownfield-serena.json.example ./opencode.json
   ```
3. **Toggle anytime:** set `"enabled": false` (or `true`) inside the project's `opencode.json` to disable/re-enable the MCP server without removing the file.
4. *(Optional)* Uncomment the **Symbol-first navigation** rule in your project's `AGENTS.md` (included in [`templates/AGENTS.md.template`](templates/AGENTS.md.template)).

---

## 7. When NOT to Delegate to the Local Model

Handle these 4 cases **directly on the Frontier**:
1. **1–3 line micro-fixes:** faster and cheaper to edit directly than launching a 2-minute `opencode run`.
2. **Complex concurrency, race conditions, or subtle cross-service security bugs.**
3. **High-impact architectural decisions** (DB schemas, auth protocols, public API contracts).
4. **Stuck loops:** if the local model fails the same fix **twice in a row**, fix the blocker directly on the Frontier and resume delegation on the next phase.

---

## 8. Repository Structure

```text
.
├── README.md                                  # Complete guide (English)
├── README.it.md                               # Complete guide (Italian)
├── LICENSE                                    # MIT License
├── .gitignore                                 # Ignores local secrets, real configs, and OS/editor files
├── scripts/
│   ├── strata-start-win.ps1                   # Configurable PowerShell launcher for Strata (Windows)
│   └── strata-stop-win.ps1                    # Clean stop with POST /unload + strata launch --stop
├── configs/
│   ├── opencode/
│   │   ├── opencode.json.example                       # Strata provider (@ai-sdk/openai-compatible)
│   │   ├── opencode.brownfield-treesitter.json.example # Optional per-project Tree-sitter MCP (large repos)
│   │   ├── opencode.brownfield-serena.json.example     # Optional per-project Serena MCP (large repos)
│   │   └── auth.json.example                           # Dummy local API key
│   ├── antigravity/
│   │   └── opencode-supervisor/
│   │       └── SKILL.md                       # Ready-to-use Skill for Antigravity CLI (agy)
│   ├── claude/
│   │   ├── CLAUDE.md.example                  # Architect/Reviewer instructions for Claude Code
│   │   └── settings.json.example              # Bash(opencode run:*) permission
│   └── codex/
│       ├── AGENTS.override.md.example         # Architect/Reviewer instructions for Codex CLI
│       └── config.toml.example                # Enables network_access in Codex sandbox
└── templates/
    ├── AGENTS.md.template                     # Builder execution discipline & compact report template
    ├── BOOTSTRAP_PROMPT.md                    # 1-prompt auto-setup for any codebase (English)
    ├── BOOTSTRAP_PROMPT.it.md                 # 1-prompt auto-setup for any codebase (Italian)
    └── plan.md.template                       # Atomic phased plan template (Phase 0 -> N)
```

---

## License

Released under the **MIT** License. See [`LICENSE`](LICENSE) for details.
