# Auto-Setup con 1 Prompt (Bootstrap Prompt)

Apri il tuo agente Frontier (**Antigravity `agy`**, **Claude Code** o **Codex CLI**) dentro qualsiasi repository di progetto e incolla il prompt qui sotto.

L'agente ti chiederà solo i parametri del tuo server di inferenza locale (funziona con **Strata**, **llama.cpp**, **vLLM**, **Ollama**, **LM Studio** o qualsiasi endpoint OpenAI-compatibile), installerà `opencode` se manca, configurerà workspace e regole Supervisor in modo non distruttivo ed eseguirà uno smoke test finale.

---

```text
Configura questo repository per l'Hybrid AI Coding Workflow (Frontier Architect/Reviewer + local OpenCode Builder) usando i template da:
https://github.com/msbragi/hybrid-ai-workflow

Segui questi passaggi rigorosamente in ordine:

1. RACCOGLI PRIMA I DATI NECESSARI (chiedimeli in un unico messaggio conciso prima di modificare qualsiasi file):
   - URL base del server di inferenza locale OpenAI-compatibile (es. http://127.0.0.1:8082/v1 per Strata, http://127.0.0.1:11434/v1 per Ollama, http://127.0.0.1:8000/v1 per vLLM, oppure un IP in LAN).
   - Model ID (nota: se il server è già attivo, offriti di rilevarlo automaticamente via GET <baseURL>/models appena ti fornisco l'URL).
   - L'endpoint richiede una API key?
     - Se NO (tipico server locale): usa il placeholder "sk-local".
     - Se SÌ: chiedi se leggerla da una variabile d'ambiente (es. LOCAL_LLM_API_KEY) o usare una chiave locale che ti fornisco. Non salvare né committare mai chiavi dentro il repository: scrivila SOLO nell'auth.json a livello utente di OpenCode.
   - Opzionale: è un repository brownfield grande che richiede navigazione simbolica MCP per-progetto (nessuno [default] / tree-sitter / serena)?

   Attendi le mie risposte prima di passare allo Step 2.

2. VERIFICA E INSTALLA OPENCODE:
   - Rileva il sistema operativo (Linux / WSL2 / macOS / Windows PowerShell).
   - Controlla se `opencode` è già installato (`opencode --version`, verificando `~/.opencode/bin` su Unix).
   - Se manca, installalo col comando adatto al sistema operativo:
     - Linux / WSL2 / macOS: `curl -fsSL https://opencode.ai/install | bash` (assicurandoti che `~/.opencode/bin` sia nel PATH).
     - Windows PowerShell: `npm install -g opencode-ai` (oppure `scoop install opencode` / `choco install opencode`).

3. CONFIGURA OPENCODE (LIVELLO UTENTE, NON DISTRUTTIVO):
   - Interroga `<baseURL>/models` per verificare la connettività e rilevare automaticamente il model ID se non specificato.
   - Configura `opencode.json` a livello utente (`~/.config/opencode/opencode.json` su Unix, `%USERPROFILE%\.config\opencode\opencode.json` su Windows) usando `@ai-sdk/openai-compatible` con `baseURL`, modello scelto, `limit.context` (default 65536) e `limit.output` (>= 16384). Se il file esiste già, preserva eventuali altri provider presenti.
   - Scrivi la API key (o `"sk-local"`) SOLO nell'`auth.json` a livello utente (`~/.local/share/opencode/auth.json` su Unix, `%USERPROFILE%\.local\share\opencode\auth.json` su Windows).

4. CONFIGURA QUESTO REPOSITORY (NON DISTRUTTIVO E SECRETS-SAFE):
   - Scarica i template aggiornati da https://github.com/msbragi/hybrid-ai-workflow (URL raw GitHub o clone shallow temporaneo in /tmp).
   - Ispeziona SOLO i file manifest in root (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `Makefile`, ecc.) per rilevare linguaggio/runtime, lint/typecheck e comandi di test mirati. NON leggere mai `.env`, credenziali o file di configurazione DB.
   - Crea `AGENTS.md` nella root del repo da `templates/AGENTS.md.template`, compilando la Sezione 2 (Project Contract) per questo progetto. Se `AGENTS.md` esiste già, integra la Sezione 1 (Execution Discipline) senza perdere le regole esistenti.
   - Installa la configurazione Supervisor corrispondente alla TUA identità di agente:
     - Antigravity (`agy`): `.agents/skills/opencode-supervisor/SKILL.md` da `configs/antigravity/opencode-supervisor/SKILL.md`.
     - Claude Code: `CLAUDE.md` da `configs/claude/CLAUDE.md.example` (merge/append se `CLAUDE.md` esiste già) + `.claude/settings.json` con permesso `Bash(opencode run:*)`.
     - Codex CLI: `AGENTS.override.md` da `configs/codex/AGENTS.override.md.example` (merge se esiste già) e ricordami di impostare `network_access = true` in `~/.codex/config.toml` se serve.
   - Se ho richiesto MCP brownfield (`tree-sitter` o `serena`), copia il relativo `configs/opencode/opencode.brownfield-*.json.example` in `./opencode.json` nella root del repo.

5. SMOKE TEST E REPORT FINALE:
   - Esegui: `opencode run 'Reply with OK and nothing else.'`
   - Esegui `git status --short` per confermare che siano stati aggiunti/modificati solo i file attesi nel workspace.
   - Restituisci un riepilogo compatto: versione di OpenCode, endpoint/modello verificati, file creati/aggiornati ed esito dello smoke test.
```
