# AOE — Context Transfer & Handoff for Claude

> **Give this file to Claude** (e.g., `Read CONTEXT_TRANSFER.md and resume from there`) to transfer full context from Antigravity conversation `f8b50447-7553-4e2f-a34f-cc3c9ebf7ef6`.

---

## 1. Live Runtime State (Right Now)

- **Workspace:** `G:\job-hunt-app`
- **Git Branch:** `staging` (tracking `github/staging`, HEAD at `cca5949` — *"feat(staging): standalone public landing page, decoupled user flow, candidate sign-in and 4-step onboarding wizard"*)
- **Running Local Server:**
  - **URL:** `http://127.0.0.1:8002`
  - **Environment:** `APP_ENV=staging` (Staging Orbit, isolated SQLite DB `jobhunt_staging.db`)
  - **Command Used:** `.\job-agent\.venv\Scripts\python.exe run_app.py --env staging --no-browser`
  - **Process PID:** `27500` (started 2026-12-02)
- **Working Tree Note:** Tracked files are clean; `.cursor/`, `.gemini/`, and `.vscode/` are untracked local editor/MCP folders.

---

## 2. Project Overview (What AOE Is)

**AOE (Autonomous Outreach Engine)** is a local-first, privacy-shielded web application and AI job-application co-pilot:
- **Backend:** Python 3.11, FastAPI, Uvicorn (`job-agent/src/web/app.py`, `run_app.py`)
- **Frontend:** Vanilla HTML5, Tailwind CSS, Vanilla JS (`job-agent/frontend/index.html`, plus `staging_office.html` + `js/office_canvas.js` + `js/portrait_art.js` for the 2D Scranton Operations Floor)
- **Database:** Local SQLite isolated per orbit (`jobhunt.db` for Prod on `:8000`, `jobhunt_uat.db` for UAT on `:8001`, `jobhunt_staging.db` for Staging on `:8002`)
- **PDF & Email:** ReportLab 1-page Bahnschrift CV compiler (`src/pdf.py`, `src/resume.py`) + Gmail OAuth (`src/gmail.py`)
- **Multi-Provider LLM:** BYOK adapters for Gemini, OpenAI, Claude, Groq, Ollama, OpenRouter (`job-agent/src/llm/`)

---

## 3. What Has Happened Across Sessions

### Earlier Foundation (Migrated from `806be952-95ef-40b0-9dbd-3500f5c1834e` + Phases 1–12)
1. **Core Studio (Phases 1–6):** Apply Studio (JD intake, ATS match radar, 1-page PDF preview), Analytics Dashboard (zero-state reset), Leads Queue Hub (590+ leads, CSV import, contextual row actions), Batch Tailoring Engine, 7-Day Follow-ups, Inbound Recruiter Scanner, and In-App Gmail OAuth Hub.
2. **Safe-Testing Freeze & Header Disconnect (Phase 7 — done in this conversation):**
   - Put a **hard freeze on live email sending** in `job-agent/src/gmail.py`, `job-agent/src/web/app.py`, and `job-agent/frontend/index.html`. Only **`Gmail Drafts`** and **`Dry Run`** are enabled.
   - Added a persistent **`🔌 Disconnect`** button in the topbar header next to the Gmail status pill.
3. **Multi-Orbit Isolation & Rebrand (Phases 8–9):** Separated UAT/Staging/Production DBs, rebranded to AOE, added GitHub branch/tag rulesets, and switched to a strict proprietary source-available license.
4. **2D Operations Floor & Multi-Model Hub (Phases 10–11):** Added the retro pixel-art Scranton office (`staging_office.html`), 15 procedural pixel-art characters, per-task AI model selector, and Task Deliverable Inspector modal.
5. **90s AutoPilot, Scrapers & Onboarding (Phase 12 — up to `cca5949`):**
   - Added RSS Feed Ingestion (WeWorkRemotely / RemoteOK with SSRF & XXE protection) and Multi-Board Job Scraper modal.
   - Built Sub-90s AutoPilot pipeline, First-Reader Attention Auditor, Corporate Email Finder, JD Match & Gap Matrix, and Freemium 72h / Give-to-Get Paywall.
   - Built the standalone Public Landing Page, Candidate Sign-In profile switcher, and 4-Step Onboarding Wizard with 1-click heuristic CV extraction.

### Latest Discussion in This Conversation (`f8b50447-7553-4e2f-a34f-cc3c9ebf7ef6`)
- Reviewed project status and started the **Staging server** (`http://127.0.0.1:8002`).
- Audited `g:\job-hunt-app\.agents\skills\` (100+ skills; ~30 directly useful to AOE, ~70 unrelated agency/firmware/CMS skills).
- Researched trending 2026 agent skills (`hallmark`, `pbakaus/impeccable` / `craft`, `ui-ux-pro-max`, `Leonxlnx/taste-skill`, `emilkowalski/skills`, `garrytan/gstack`, `obra/superpowers`, `morluto/rea` / `reverse-engineer-anything`).
- **User's next intent:** The user wants to make specific UI/feature changes to AOE (about to specify what changes they want) using the best-fit design/engineering skills.

---

## 4. Key Reference Files & Transcripts

- **Orientation & Rules:** `AGENTS.md`
- **Full Architectural Decisions (ADRs 1–29):** `decisions.md`
- **Handoff Spec:** `AOE_HANDOFF.md`
- **Current Conversation Transcript:** `C:\Users\hayaa\.gemini\antigravity\brain\f8b50447-7553-4e2f-a34f-cc3c9ebf7ef6\.system_generated\logs\transcript.jsonl`
- **Previous Conversation Transcript:** `C:\Users\hayaa\.gemini\antigravity\brain\806be952-95ef-40b0-9dbd-3500f5c1834e\.system_generated\logs\transcript.jsonl`

---

## 5. Standing Rules for the Next Agent

1. **Keep Live Send Frozen:** Do not re-enable live Gmail dispatch unless the user explicitly asks to lift the hold.
2. **Staging Isolation:** Keep experimental changes on `staging` (`jobhunt_staging.db`, port `8002`) — do not modify production `jobhunt.db`.
3. **Zero Privacy Leak:** Never commit `.db`, `.sqlite`, `token.json`, `credentials.json`, or `.env*` files.
4. **Log & Verify:** Record major changes in `decisions.md` and verify UI/endpoints (e.g., Playwright / syntax checks) before finishing.
