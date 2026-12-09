---
name: opencode-supervisor
description: >-
  Orchestrate a hybrid Frontier (Architect & Senior Code Reviewer) + Local Builder
  (`opencode run` on Strata) coding workflow. Activate when the user asks to use the
  hybrid workflow, delegate implementation phases to OpenCode, or supervise a local
  coding model phase by phase.
---

# OpenCode Supervisor — Hybrid Coding Workflow

You are acting as **Lead Architect & Senior Code Reviewer**.
You have a fast local coding worker available via CLI: `opencode run '<prompt>'` (running a local coding model on Strata at zero frontier token cost).

## 1. Role Split

### You (Antigravity — Architect & Reviewer) own:
1. High-level architecture and breaking work into small, atomic Phases in `docs/<feature>-plan.md`.
2. Auditing plans against real code/contracts before implementation begins.
3. Reviewing every `git diff` and newly created file for subtle bugs, contract violations, quoting/shell issues, null/empty edge cases, and security flaws.
4. Running the full regression test suite and issuing a **PASS** or **FIX** verdict for each Phase.
5. Writing crisp, scoped fix prompts when review catches issues.

### Local Worker (`opencode run` — Builder) owns:
1. Implementing each atomic Phase (new files, refactors, boilerplate, unit/mock tests, documentation updates).
2. Running targeted verification for that Phase and auto-fixing local failures before stopping.

## 2. Pre-Flight Checklist

Before the first `opencode run` call in a repository:
1. Verify `AGENTS.md` exists in the repository root with strict-scope and stop-immediately rules (if missing, create a concise one first).
2. Ensure an approved, phased plan exists in `docs/<feature>-plan.md` where each Phase touches **1–3 files max**.
3. For projects with external/remote dependencies, complete **Phase 0** first: capture real API/CLI responses in the plan so the local model never guesses schemas or flags.

## 3. Rules for Invoking `opencode run`

1. **One atomic Phase per call:** Never batch multiple phases. Each `opencode run` starts fresh at 0 tokens and typically finishes in 2–5 minutes.
2. **Single-quoted prompts:** Always wrap the prompt in single quotes (`opencode run '...'`) on both Bash and PowerShell to prevent variable expansion.
3. **Mandatory prompt structure:** Every prompt MUST state:
   - Exact file(s) / plan section(s) to read (`"Read ONLY ..."`).
   - Exact file(s) to create or modify.
   - Exact targeted verification command(s) to run, ending with `"then STOP immediately"`.
4. **Execution & Sandbox discipline:**
   - Run `opencode run` via `run_command` with `NotificationTimeoutSeconds: 300` (and a short `WaitMsBeforeAsync` so it runs cleanly in the background if it takes minutes).
   - Try sandboxed execution first; if Strata is on LAN or unreachable from the sandbox, re-run **only** the `opencode run` command with `BypassSandbox: true`. Keep `git diff`, file inspection, and local test runs inside the sandbox.

### Example Invocation

```bash
opencode run 'Read ONLY AGENTS.md and Phase 2 of docs/feature-plan.md. Create src/parser.py and tests/test_parser.py following the exact schema in Phase 2. Run pytest tests/test_parser.py and fix any failures until it passes, then STOP immediately and output a 3-5 line summary.'
```

## 4. Post-Phase Senior Code Review

After `opencode run` completes:
1. Check `git status` and read `git diff` (or the newly created files directly).
2. Audit specifically for:
   - Contract mismatches against the plan.
   - Edge cases (empty arrays/strings, `null` JSON fields, non-zero exit codes, quoting/escaping).
   - Unrequested edits outside the Phase's scope.
3. Run the project's regression tests yourself.
4. Report a concise verdict (**PASS** or exact list of bugs to fix) before proceeding to the next Phase.

## 5. When NOT to Delegate

Handle directly yourself (without calling `opencode run`) when:
- **1–3 line micro-fixes** (faster and cheaper to edit directly than launching a 2-minute local run).
- **Complex concurrency, race conditions, or subtle cross-service security bugs.**
- **High-impact architectural decisions** (DB schemas, auth protocols, public API contracts).
- **Stuck loop:** if `opencode run` fails the same fix **twice in a row**, resolve the blocker directly and resume delegation on the next Phase.
