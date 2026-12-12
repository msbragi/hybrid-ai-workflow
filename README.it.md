# Hybrid AI Coding Workflow: Frontier (Architetto/Revisore) + Locale (OpenCode + Strata)

[English](README.md) | **Italiano**

Guida operativa, configurazioni pronte all'uso e template per sviluppare software con un flusso **ibrido**: un modello **Frontier** (**Antigravity `agy`**, **Claude Code** o **Codex CLI**) agisce da **Architetto e Senior Code Reviewer**, mentre un modello **locale** via **OpenCode + Strata** funge da **Builder** veloce a costo zero di token Frontier.

> **Case Study reale:** questo workflow nasce e viene validato sull'integrazione dell'engine `strata` in **[LLM-Manager](https://github.com/msbragi/LLM-Manager)** (1.600+ righe tra piano, 7 script bash, suite di 13 test mockati e documentazione), eseguita con **Antigravity (`agy`)** come Architetto/Revisore e **OpenCode + Qwen4-35B-A3B su Strata (Strix Halo)** come Builder locale a ~60–68 tok/s (GPU ~58°C).

---

## Perché `hybrid-ai-workflow`?

Chi sviluppa ogni giorno con agenti AI incontra presto il compromesso tra modelli Frontier e modelli locali:

- **100% Frontier brucia velocemente budget e rate-limit:** i modelli Frontier eccellono in architettura, edge case e code review, ma usare la loro risorsa più costosa (output token e contesto multi-turno crescente) per boilerplate, test unitari, refactoring e loop ripetitivi di `compile → fix → test` esaurisce rapidamente abbonamenti e quote API.
- **100% Locale soffre su sessioni lunghe senza supervisione:** i modelli locali MoE moderni (come `Qwen4-35B-A3B` su Strata) offrono ottimo throughput a costo zero, ma lasciati soli in chat lunghe tendono all'over-checking, degradano al crescere del contesto e lasciano passare bug sottili su edge case o contratti architetturali.
- **La soluzione ibrida usa ogni modello dove rende al massimo:**
  - L'**agente Frontier** gestisce architettura, piano a fasi atomiche, Senior Code Review e test di regressione completi.
  - Il **Builder locale** (`opencode run` in sessioni fresche e stateless da 0 token) scrive il grosso del codice, dei test e gestisce i loop di verifica locale.
  - **Risultato:** qualità da modello Frontier con **65%–85% di risparmio** su token e quote Frontier.

> **Quick Start (Auto-Setup con 1 Prompt):** Vuoi che il tuo agente Frontier (**Antigravity**, **Claude Code** o **Codex**) configuri automaticamente una codebase (installando `opencode` se manca, collegando **Strata / Ollama / vLLM / llama.cpp** o qualsiasi server locale OpenAI-compatibile, generando `AGENTS.md` + regole Supervisor ed eseguendo uno smoke test)? Apri l'agente nel workspace del progetto e incolla **[`templates/BOOTSTRAP_PROMPT.it.md`](templates/BOOTSTRAP_PROMPT.it.md)**.

### Indice
1. [Architettura del Flusso e Lezioni dal Campo](#1-architettura-del-flusso-e-lezioni-dal-campo)
2. [Stima dei Token Frontier Risparmiati (Case Study LLM-Manager)](#2-stima-dei-token-frontier-risparmiati-case-study-llm-manager)
3. [Walkthrough di Installazione (Windows Puro, Windows+WSL2 e Linux)](#3-walkthrough-di-installazione-windows-puro-windowswsl2-e-linux)
4. [Template di Progetto (`AGENTS.md` e `plan.md`)](#4-template-di-progetto-agentsmd-e-planmd)
5. [Configurazione degli Agenti Frontier (Antigravity, Claude Code, Codex CLI)](#5-configurazione-degli-agenti-frontier-antigravity-claude-code-codex-cli)
6. [Playbook Pratico: Greenfield e Brownfield](#6-playbook-pratico-greenfield-e-brownfield)
7. [Quando NON Delegare al Modello Locale](#7-quando-non-delegare-al-modello-locale)
8. [Struttura del Repository](#8-struttura-del-repository)

---

## 1. Architettura del Flusso e Lezioni dal Campo

### 1.1 Ciclo `Architect → Builder → Reviewer`

```mermaid
flowchart LR
    U["Utente (Obiettivo & Decisioni)"] --> F["Frontier: agy / claude / codex (Architetto & Revisore)"]
    F -->|"1. Brief / Piano a fasi"| L["OpenCode CLI (opencode run)"]
    L -->|"Inferenza locale (0 costi, ~68 tok/s)"| S["Strata + Qwen4-35B-A3B"]
    S --> L
    L -->|"2. Codice + verifica puntuale"| R["Repository (git diff)"]
    R -->|"3. Code Review + Test di regressione"| F
    F -->|"Bug trovati -> Fix mirato"| L
    F -->|"PASS -> Fase successiva / Commit"| U
```

### 1.2 Cosa funziona davvero sul campo

| Aspetto | Evidenza dal case study [LLM-Manager](https://github.com/msbragi/LLM-Manager) | Regola operativa |
|---|---|---|
| **Sessione unica lunga vs `opencode run` stateless** | In una singola sessione TUI (40k–55k token accumulati) i tempi degradano fino a 39 min con over-checking. Con `opencode run` (sessione fresca a 0 token per fase) i tempi scendono a **2m57s – 5m36s**. | **Una chiamata `opencode run` per fase** (oppure `/new` in TUI). La memoria di progetto vive nei file (`docs/*-plan.md`, `AGENTS.md`), mai nella chat del modello locale. |
| **`AGENTS.md` anti-overchecking** | Senza `AGENTS.md`, il modello locale rileggeva l'intero repo anche dopo aver passato i test. Con `AGENTS.md` (regole di scope + stop immediato) legge solo le righe esatte del piano e si ferma al primo PASS. | **Obbligatorio** in ogni repository: costa ~400 token e taglia del 70–80% i tempi morti. Usa [`templates/AGENTS.md.template`](templates/AGENTS.md.template). |
| **Thinking `--effort low`** | Su Qwen4-35B-A3B, `--effort low` mantiene ottimo tool-calling e genera a **60–68 tok/s** senza perdersi in ragionamenti lunghi. | Usa `effort=low` come default per il Builder; riserva il ragionamento profondo al Frontier. |
| **Valore della Review Frontier** | Su codice già funzionante, la review Frontier ha individuato **5 bug reali e sottili**: 2 nel piano (`jq` su `file_name: null`, `param()` chiuso in PowerShell) e 3 nel codice (`[ -n "$ids" ]` sempre vero su `"[]"`, flag booleani in `extra_params`, `if ! cmd; then rc=$?` che azzera `$?` a `0` in Bash). | Il modello locale eccelle su volume, boilerplate, test e iterazione veloce; il Frontier resta essenziale su **contratti architetturali, edge case e code review**. |
| **Progetti remoti vs test locali** | In `LLM-Manager` gli engine giravano su un PC remoto Windows, richiedendo mock di `curl`/`powershell.exe`/`wslpath`. | Su **progetti standard** (Node, Python, Go, Rust, ecc.) OpenCode può eseguire `pytest` / `npm test` / `go test` / `tsc` direttamente **in locale** e auto-correggersi prima di restituire il diff al Frontier: il guadagno è ancora più alto. |

---

## 2. Stima dei Token Frontier Risparmiati (Case Study LLM-Manager)

### 2.1 Numeri reali dal case study [LLM-Manager](https://github.com/msbragi/LLM-Manager)

| Artefatto prodotto | Righe | Chi ha scritto il grosso | Chi ha fatto Review / Fix |
|---|---|---|---|
| `docs/strata-integration-plan.md` | 428 | Locale (OpenCode) | Frontier (6 correzioni architetturali) |
| `strata/*.sh` (7 script) | 701 | Locale (OpenCode) | Frontier (3 bug sottili pescati in review) |
| `tests/test-strata-params.sh` (13 test) | 405 | Locale (OpenCode) | Frontier (esecuzione regressioni) |
| `engine.conf`, `engine-models.json`, `engine-models.sh`, `.ps1`, `README.md` | ~110 | Locale (OpenCode) | Frontier (diff review + polish) |
| `AGENTS.md` | 25 | Frontier | — |
| **Totale** | **~1.669 righe** | **~95% generato in locale** | **100% validato dal Frontier** |

### 2.2 Risparmio stimato sul budget Frontier

I modelli Frontier incidono soprattutto su due voci: **output token** (tipicamente 3x–5x più costosi degli input token) e **crescita del contesto multi-turno**.

| Voce Frontier | Flusso 100% Frontier | Flusso Ibrido (Frontier + `opencode run`) | Risparmio stimato |
|---|---|---|---|
| **Output token** (codice, test, piano, docs) | 100% sul Frontier (~18k–25k token output) | Solo review, prompt brevi e micro-polish (~3k–5k token) | **~75% – 85%** |
| **Input token** (esplorazione repo, loop errori) | 15–30 turni con contesto crescente | Solo lettura piano + diff finali (5–10 turni leggeri) | **~50% – 65%** |
| **Consumo complessivo** (progetti con target remoti/hardware) | 100% | **20% – 35%** | **~65% – 80%** |
| **Consumo complessivo** (progetti con test locali) | 100% (inclusi loop compile→fix→test) | **15% – 25%** (tutti i loop test/lint restano in locale) | **~75% – 85%** |

> **Nota pratica:** il risparmio massimo si ottiene quando il Frontier **non legge** file esplorativi non necessari e delega a `opencode run` sia implementazione sia test unitari, intervenendo solo su: (1) validazione del piano iniziale, (2) review dei diff, (3) bug architetturali o blocchi dopo 2 tentativi falliti del locale.

---

## 3. Walkthrough di Installazione (Windows Puro, Windows+WSL2 e Linux)

### 3.1 Prerequisiti e Link Ufficiali

| Componente | Ruolo | Installazione / Link |
|---|---|---|
| **Strata** | Server di inferenza locale OpenAI-compatibile (AMD ROCm / UMA es. Strix Halo, o NVIDIA) | Releases: https://github.com/Niko1221/Strata/releases <br>Windows (PowerShell): <br>`irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 \| iex` |
| **Modello locale consigliato** | Coding + Tool Calling (35B MoE, 3B attivi) | `strata-engine/Qwen4-35B-A3B-Strata` (pack `balanced` + `PLE-Q4` o `PLE-Q8`, scaricabile da UI/CLI Strata) |
| **OpenCode** | Harness agentico locale (TUI + `opencode run` headless) | Docs: https://opencode.ai/docs <br>**Linux / WSL2 / macOS:** `curl -fsSL https://opencode.ai/install \| bash` <br>**Windows puro (PowerShell):** `npm install -g opencode-ai` oppure `scoop install opencode` / `choco install opencode` |
| **Agente Frontier** | Architetto / Supervisore / Revisore | **Antigravity (`agy`)**, **Claude Code** (`npm i -g @anthropic-ai/claude-code`), oppure **OpenAI Codex CLI** (`npm i -g @openai/codex`) |
| **Utility base** | Parsing JSON e scripting | **Linux / WSL2:** `sudo apt install -y jq curl git` <br>**Windows puro:** `winget install jqlang.jq Git.Git` (`curl.exe` è già incluso in Windows 11) |

---

### 3.2 Avvio e Stop di Strata

#### Opzione A — Avvio diretto da CLI (`strata launch`)

```powershell
# Avvio diretto su porta 8082 con effort=low, parallel=1 e context=64k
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

> **Windows puro (stesso PC):** se OpenCode gira sulla stessa macchina Windows di Strata, usa `--access local` al posto di `--access lan` per non esporre la porta sulla rete locale.

#### Opzione B — Wrapper PowerShell inclusi nel repository (Windows)

Questo repository include due wrapper pronti all'uso in [`scripts/`](scripts/):
- [`scripts/strata-start-win.ps1`](scripts/strata-start-win.ps1): lancia Strata con parametri configurabili (`-StrataDir`, `-ModelsDir`, `-Model`, `-Family`, `-Context`, `-Effort`, `-Port`, `-Access`, `-NoTui`, `-Restart`, `-Preset`, `-ExtraParams`).
- [`scripts/strata-stop-win.ps1`](scripts/strata-stop-win.ps1): esegue `POST /unload` per liberare VRAM/RAM pinnata e poi `strata launch --stop`.

```powershell
# Esempio avvio su Windows puro (solo locale, headless)
.\scripts\strata-start-win.ps1 -StrataDir "C:\Strata" -ModelsDir "C:\Models\Strata" -Access local -NoTui

# Esempio avvio esposto in LAN (per macchina di sviluppo Linux o WSL2)
.\scripts\strata-start-win.ps1 -StrataDir "C:\Strata" -ModelsDir "C:\Models\Strata" -Access lan -NoTui

# Stop pulito con unload della memoria
.\scripts\strata-stop-win.ps1 -StrataDir "C:\Strata" -Port 8082
```

#### Verifica dell'endpoint (Linux / WSL2 / Windows)

```bash
# Sostituisci <IP_STRATA> con 127.0.0.1 (locale / WSL mirrored) o l'IP LAN della macchina Strata
curl -s http://<IP_STRATA>:8082/health | jq .
curl -s http://<IP_STRATA>:8082/v1/models | jq '.data[].id'
# Output atteso: "qwen4-35b-a3b-balanced"
```

> **Note di networking WSL2 → Windows (se Strata gira sullo stesso PC):**
> - Con `networkingMode=mirrored` in `%USERPROFILE%\.wslconfig`: usa `http://127.0.0.1:8082/v1`.
> - Con WSL2 NAT classico: usa l'IP del gateway Windows (`ip -4 route show default | awk '{print $3}'`) e avvia Strata con `--access lan`.
> - Se Strata gira su un **PC dedicato in LAN**: usa il suo IP LAN (es. `http://192.168.1.50:8082/v1`).

---

### 3.3 Configurazione di OpenCode

#### Percorsi dei file per sistema operativo

| Sistema | `auth.json` | `opencode.json` | `baseURL` tipico |
|---|---|---|---|
| **Linux / WSL2** | `~/.local/share/opencode/auth.json` | `~/.config/opencode/opencode.json` | `http://<IP_STRATA>:8082/v1` (o `127.0.0.1` in WSL mirrored) |
| **Windows puro (PowerShell)** | `%USERPROFILE%\.local\share\opencode\auth.json` | `%USERPROFILE%\.config\opencode\opencode.json` | `http://127.0.0.1:8082/v1` (stesso PC) o `http://<IP_LAN>:8082/v1` |

#### 1. Verifica che `opencode` sia nel `PATH`

**Linux / WSL2:**
```bash
export PATH="$HOME/.opencode/bin:$PATH"
which opencode && opencode --version
```
*(Aggiungi l'export in `~/.bashrc` o `~/.zshrc` se non presente.)*

**Windows puro (PowerShell):**
```powershell
Get-Command opencode
opencode --version
```

#### 2. Copia i file di configurazione da `configs/opencode/`

Usa i template inclusi nel repository:
- [`configs/opencode/auth.json.example`](configs/opencode/auth.json.example)
- [`configs/opencode/opencode.json.example`](configs/opencode/opencode.json.example)

**Linux / WSL2:**
```bash
mkdir -p ~/.local/share/opencode ~/.config/opencode
cp configs/opencode/auth.json.example ~/.local/share/opencode/auth.json
cp configs/opencode/opencode.json.example ~/.config/opencode/opencode.json
```

**Windows puro (PowerShell):**
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.local\share\opencode", "$env:USERPROFILE\.config\opencode" | Out-Null
Copy-Item configs\opencode\auth.json.example "$env:USERPROFILE\.local\share\opencode\auth.json"
Copy-Item configs\opencode\opencode.json.example "$env:USERPROFILE\.config\opencode\opencode.json"
```

> **Importante:**
> - Se Strata gira su un PC in LAN, aggiorna `"baseURL"` in `opencode.json` sostituendo `127.0.0.1` con l'IP del server Strata.
> - Mantieni `limit.output` almeno a **`16384`**: valori bassi come `4096` troncano i tool call lunghi quando il modello locale scrive file completi o suite di test.

#### 3. Smoke test di `opencode run`

Funziona in modo identico su **Linux**, **WSL2** e **Windows PowerShell**:

```bash
opencode run 'Reply with OK and nothing else.'
```

---

## 4. Template di Progetto (`AGENTS.md` e `plan.md`)

In ogni repository in cui vuoi usare il flusso ibrido, copia i due template da [`templates/`](templates/):

1. **[`templates/AGENTS.md.template`](templates/AGENTS.md.template)** → copia come `AGENTS.md` nella root del progetto.
   - OpenCode lo legge automaticamente a ogni `opencode run`.
   - Impone **strict scope**, **no full-doc rereads**, **verifica puntuale** e **stop immediato** appena i test della fase passano.
   - Personalizza solo la **Sezione 2 (`Project Contract`)** con stack, convenzioni e comandi di lint/test del progetto.
2. **[`templates/plan.md.template`](templates/plan.md.template)** → copia come `docs/<feature>-plan.md`.
   - Struttura il lavoro in fasi atomiche (1–3 file per fase), includendo una **Phase 0 opzionale** per catturare contratti reali (risposte JSON / flag CLI) prima di scrivere codice.

```bash
# Esempio rapido nel tuo progetto (Linux / WSL2)
cp /path/to/hybrid-ai-workflow/templates/AGENTS.md.template ./AGENTS.md
mkdir -p docs
cp /path/to/hybrid-ai-workflow/templates/plan.md.template ./docs/feature-plan.md
```

---

## 5. Configurazione degli Agenti Frontier (Antigravity, Claude Code, Codex CLI)

Il pattern è **agnostico rispetto al Frontier**: qualsiasi agente CLI in grado di eseguire comandi shell può orchestrare `opencode run`. In [`configs/`](configs/) trovi i file pronti all'uso per i tre agenti principali.

### 5.1 Antigravity (`agy`)

Copia la Skill [`configs/antigravity/opencode-supervisor/SKILL.md`](configs/antigravity/opencode-supervisor/SKILL.md):

- **Per singolo progetto (workspace):**
  ```bash
  mkdir -p .agents/skills/opencode-supervisor
  cp configs/antigravity/opencode-supervisor/SKILL.md .agents/skills/opencode-supervisor/SKILL.md
  ```
- **Globale (tutti i progetti su Linux / WSL2):**
  ```bash
  mkdir -p ~/.gemini/config/skills/opencode-supervisor
  cp configs/antigravity/opencode-supervisor/SKILL.md ~/.gemini/config/skills/opencode-supervisor/SKILL.md
  ```
- **Globale (Windows PowerShell):**
  ```powershell
  New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills\opencode-supervisor" | Out-Null
  Copy-Item configs\antigravity\opencode-supervisor\SKILL.md "$env:USERPROFILE\.gemini\config\skills\opencode-supervisor\SKILL.md"
  ```

**Note operative:** la Skill istruisce `agy` a lanciare `opencode run` con `NotificationTimeoutSeconds: 300`, usando l'esecuzione fuori sandbox **solo** per il singolo comando `opencode run` se Strata è su LAN, mantenendo `git diff` e test locali nel sandbox.

### 5.2 Claude Code (`claude`)

Claude Code legge `CLAUDE.md`, mentre OpenCode legge `AGENTS.md`: **zero conflitto** tra i due ruoli.

1. Copia [`configs/claude/CLAUDE.md.example`](configs/claude/CLAUDE.md.example) nella root del progetto come `CLAUDE.md` (o globalmente in `~/.claude/CLAUDE.md`).
2. Copia o integra [`configs/claude/settings.json.example`](configs/claude/settings.json.example) in `.claude/settings.json` per autorizzare `Bash(opencode run:*)` senza conferme a ogni fase:
   ```bash
   mkdir -p .claude
   cp configs/claude/CLAUDE.md.example ./CLAUDE.md
   cp configs/claude/settings.json.example ./.claude/settings.json
   ```

### 5.3 OpenAI Codex CLI (`codex`)

> **Attenzione:** sia **Codex CLI** sia **OpenCode** leggono `AGENTS.md` nella root del repository.
> Tieni in `AGENTS.md` del repo solo il contratto di progetto + Execution Discipline per il Builder locale, e assegna il ruolo di Architetto/Revisore a Codex tramite `AGENTS.override.md` (o `~/.codex/AGENTS.md`).

1. Copia [`configs/codex/AGENTS.override.md.example`](configs/codex/AGENTS.override.md.example) come `~/.codex/AGENTS.md` (globale) oppure `AGENTS.override.md` nel workspace.
2. Copia o integra [`configs/codex/config.toml.example`](configs/codex/config.toml.example) in `~/.codex/config.toml` (o `.codex/config.toml`) per abilitare `network_access = true` nella modalità `workspace-write`, così `opencode run` può raggiungere l'endpoint Strata dal sandbox:
   ```bash
   mkdir -p ~/.codex
   cp configs/codex/AGENTS.override.md.example ~/.codex/AGENTS.md
   cp configs/codex/config.toml.example ~/.codex/config.toml
   ```

---

## 6. Playbook Pratico: Greenfield e Brownfield

### Scenario A — Nuovo Progetto da Zero (Greenfield)

Qui i test reali girano subito in locale e il risparmio di token Frontier è massimo (**75–85%**).

| Step | Chi agisce | Cosa fa |
|---|---|---|
| **1. Visione & Piano** | **Tu + Frontier** | Definisci requisiti, stack e contratti. Il Frontier crea `AGENTS.md` e `docs/plan.md` in 4–6 fasi atomiche (scaffold → modelli → logica core + unit test → API/UI → E2E + docs). |
| **2. Phase 1 (Scaffold)** | **Locale (`opencode run`)** | Crea struttura, dipendenze, configurazione test e verifica che la build/test suite vuota parta verde. |
| **3. Review Phase 1** | **Frontier** | Verifica struttura, dipendenze e configurazione. Approva e lancia Phase 2. |
| **4. Sviluppo iterativo** | **Loop Frontier → `opencode run`** | Per ogni fase: `opencode run` scrive codice + unit test e itera in locale finché passano; il Frontier fa Senior Code Review del `git diff` e lancia la suite completa. |
| **5. Commit & Rilascio** | **Tu + Frontier** | Commit puliti per fase (o PR) con regressioni verdi. |

**Esempio di prompt iniziale per il Frontier:**
> *"Voglio creare un servizio CLI/API in Python per `<descrizione>`. Usa il flusso ibrido con `opencode run`: crea prima `AGENTS.md` e un piano a fasi in `docs/plan.md`, fammelo approvare, poi orchestra tu `opencode run` fase per fase facendo code review e test dopo ogni step."*

---

### Scenario B — Codebase Esistente (Brownfield)

#### Caso B1 — Progetto con test eseguibili in locale (Web, Backend, CLI, Librerie)
1. **Analisi & Piano (`OpenCode Plan → Review Frontier`):** fai esplorare il repo a OpenCode in modalità Plan (risparmiando token di lettura sul Frontier) per scrivere `docs/<feature>-plan.md`, poi fai revisionare il piano al Frontier contro il codice critico.
2. **`AGENTS.md`:** se assente, crealo dal template con i comandi esatti di test/lint.
3. **Implementazione a fasi:** il Frontier lancia `opencode run` su una fase alla volta; OpenCode modifica i file, scrive i test e si auto-corregge in locale.
4. **Review & Regressione:** il Frontier controlla `git diff`, lancia la suite completa di regressione e approva il commit.

#### Caso B2 — Progetto con dipendenze remote o hardware (come [LLM-Manager](https://github.com/msbragi/LLM-Manager))
Identico al Caso B1, con **2 accortezze chiave**:
1. **Phase 0 obbligatoria (Contratti reali):** prima di scrivere codice, raccogli 2–3 output reali dal target remoto (`curl /health`, `curl /v1/models`, output CLI) e salvali nel piano. Impedisce al modello locale di inventare campi JSON o flag inesistenti.
2. **Test mockati locali + Smoke test remoto finale:** fai generare al modello locale una suite di test con mock per validare il 100% della logica in sviluppo, lasciando alla macchina remota solo uno smoke test finale di 30 secondi dopo `git pull`.

#### Indicizzazione Semantica / AST su Repo Brownfield Grandi (MCP Opzionale)

Aggiungere un server MCP di indicizzazione **non** conviene sempre con un modello locale 35B in **64K di contesto**:

- **Repo piccoli (`<50` file) — evitala:** ogni server MCP attivo inietta nel prompt gli schemi dei propri tool, causando **tool bloat** che sottrae contesto utile nei 64K e può degradare la scelta dei tool sul modello 35B. I tool nativi di OpenCode + un `AGENTS.md` rigoroso sono più veloci e puliti.
- **Repo brownfield medio-grandi (`>100` file) — conviene:** gli strumenti simbolici/AST permettono al Builder locale di trovare direttamente definizioni e riferimenti senza sprecare contesto leggendo interi file.

**Le 3 opzioni in ordine di leggerezza (dalla più leggera alla più ricca):**

| Opzione | Peso | Quando usarla | Template |
|---|---|---|---|
| **1. LSP nativo di OpenCode** | Più leggera (0 tool MCP extra) | Navigazione simboli e diagnostica quotidiana quando il language server è installato | Integrato in OpenCode |
| **2. `mcp-server-tree-sitter`** | Leggera (query AST veloci) | Repo multi-linguaggio (`>100` file) che richiedono ricerca rapida di simboli e struttura AST | [`configs/opencode/opencode.brownfield-treesitter.json.example`](configs/opencode/opencode.brownfield-treesitter.json.example) |
| **3. `Serena`** | Più pesante (MCP semantico basato su LSP) | Codebase brownfield grandi/complessi che richiedono riferimenti cross-file ed editing a livello di simbolo | [`configs/opencode/opencode.brownfield-serena.json.example`](configs/opencode/opencode.brownfield-serena.json.example) |

**Istruzioni pratiche d'uso (solo per singolo progetto):**
1. **Prerequisito:** installa [`uv`](https://docs.astral.sh/uv/) (che fornisce `uvx`).
2. **Copia il file come `opencode.json` nella root del singolo progetto** — **NON** inserirlo in `~/.config/opencode/opencode.json` (o `%USERPROFILE%\.config\opencode\opencode.json`), per non appesantire i progetti piccoli con tool inutili. OpenCode unisce automaticamente l'`opencode.json` di progetto con la configurazione globale del provider Strata:
   ```bash
   # Opzione A: Tree-sitter (più leggero)
   cp /path/to/hybrid-ai-workflow/configs/opencode/opencode.brownfield-treesitter.json.example ./opencode.json

   # Opzione B: Serena (semantico completo / LSP)
   cp /path/to/hybrid-ai-workflow/configs/opencode/opencode.brownfield-serena.json.example ./opencode.json
   ```
3. **Toggle rapido:** imposta `"enabled": false` (o `true`) nell'`opencode.json` del progetto per disattivare/riattivare il server MCP senza eliminare il file.
4. *(Opzionale)* Decommenta la regola **Symbol-first navigation** nell'`AGENTS.md` del progetto (già inclusa in [`templates/AGENTS.md.template`](templates/AGENTS.md.template)).

---

## 7. Quando NON Delegare al Modello Locale

Gestisci **direttamente sul Frontier** questi 4 casi:
1. **Micro-fix da 1–3 righe:** costa meno in tempo e token editarli direttamente che lanciare un `opencode run` da 2 minuti.
2. **Race condition, concurrency complessa o bug di sicurezza sottili** su più servizi interconnessi.
3. **Decisioni architetturali ad alto impatto** (schemi DB, protocolli auth, contratti API pubblici).
4. **Loop bloccato:** se il modello locale fallisce lo stesso fix per **2 volte consecutive**, intervieni dal Frontier, sblocca il punto e riprendi la delega dalla fase successiva.

---

## 8. Struttura del Repository

```text
.
├── README.md                                  # Guida completa (Inglese)
├── README.it.md                               # Guida completa (Italiano)
├── LICENSE                                    # Licenza MIT
├── .gitignore                                 # Esclusione segreti locali, config reali e file OS/editor
├── scripts/
│   ├── strata-start-win.ps1                   # Launcher PowerShell configurabile per Strata (Windows)
│   └── strata-stop-win.ps1                    # Stop pulito con POST /unload + strata launch --stop
├── configs/
│   ├── opencode/
│   │   ├── opencode.json.example                       # Provider Strata (@ai-sdk/openai-compatible)
│   │   ├── opencode.brownfield-treesitter.json.example # MCP Tree-sitter opzionale per-progetto (repo grandi)
│   │   ├── opencode.brownfield-serena.json.example     # MCP Serena opzionale per-progetto (repo grandi)
│   │   └── auth.json.example                           # Chiave locale fittizia
│   ├── antigravity/
│   │   └── opencode-supervisor/
│   │       └── SKILL.md                       # Skill pronta per Antigravity CLI (agy)
│   ├── claude/
│   │   ├── CLAUDE.md.example                  # Istruzioni Architetto/Revisore per Claude Code
│   │   └── settings.json.example              # Permesso Bash(opencode run:*)
│   └── codex/
│       ├── AGENTS.override.md.example         # Istruzioni Architetto/Revisore per Codex CLI
│       └── config.toml.example                # Abilitazione network_access nel sandbox Codex
└── templates/
    ├── AGENTS.md.template                     # Disciplina di esecuzione Builder e report compatto
    ├── BOOTSTRAP_PROMPT.md                    # Prompt di auto-setup 1-click per qualsiasi codebase (Inglese)
    ├── BOOTSTRAP_PROMPT.it.md                 # Prompt di auto-setup 1-click per qualsiasi codebase (Italiano)
    └── plan.md.template                       # Template piano a fasi atomiche (Phase 0 -> N)
```

---

## Licenza

Distribuito con licenza **MIT**. Vedi [`LICENSE`](LICENSE) per i dettagli.
