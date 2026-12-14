# Dhrishyam

**Pre-publication brand governance, powered by grounded AI agents.**

Dhrishyam checks content **before it is published** against an organisation's approved brand
guidelines, facts and terminology. It flags off-brand tone, banned wording, unsupported claims,
accessibility problems and visual issues in images. Each issue comes with an explanation and a
citation to the rule or fact it relies on, plus a minimal suggested fix that keeps the creator's
meaning.

**People make every decision.** The AI never edits, approves or publishes anything on its own.

| | |
|---|---|
| **Live app** | `https://dhrishyam-quad-robots.vercel.app` |
| **API** | https://dhrishyam-quadrobots.onrender.com (`/healthz`, `/docs`) |
| **Team** | QuadRobots |

---

## Contents

- [Try it](#try-it)
- [Features](#features)
- [How it works](#how-it-works)
- [The AI layer](#the-ai-layer)
- [Tech stack](#tech-stack)
- [Repository layout](#repository-layout)
- [Run it locally](#run-it-locally)
- [Environment variables](#environment-variables)
- [Deploy](#deploy)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Team](#team)

---

## Try it

The login page lists these demo accounts. Click one to sign in.

| Role | Email | Password | Lands on |
|---|---|---|---|
| Creator | `creator@example.com` | `dhrish@creat112` | My Content |
| Reviewer | `reviewer@example.com` | `dhrish@rev235` | Review Queue |
| Admin | `admin@example.com` | `dhrish@adm358` | Insights |

> **These accounts are public.** Anyone with the link can sign in, as admin too. Don't put real or
> confidential content in the demo, and change these passwords in Supabase after the event.

**A two-minute tour**

1. Sign in as **Creator** → **New Review** → **Load Sample Draft** → **Run brand check**.
2. Open the result: each highlight is a finding with its cited rule. **Accept** a suggestion to see
   a new version created.
3. Try **Review an Image** with a social-post image.
4. **Submit for approval**, then sign in as **Reviewer** and approve it from the **Review Queue**.
5. Sign in as **Admin** to see **Insights**, the **Brand Library** and the **Audit Log**.

---

## Features

**Review**

- **Text drafts:** paste text, or upload a `.txt` or `.docx` file (up to 2,000 words).
- **Images:** upload JPEG, PNG or WebP files (up to 5 MB) for a chosen platform.
  - Metadata is stripped and oversized images are scaled down.
  - Size, aspect ratio, blur and brightness are checked for that platform.
  - The AI reads the image's text and visual elements, and findings are drawn as boxes on the image.
  - Revised designs can be uploaded as new versions.

**Checks**

- **Rule-based checks:** banned terms, claim patterns (rankings, superlatives, guarantees,
  statistics, dates), all-caps text, vague link text and reading level.
- **AI agent review:** an orchestrator plans the check, three specialists investigate in parallel
  (claims and evidence, brand consistency, accessibility), and a critic verifies every finding.

**Grounded or silent**

- **Citations required:** every confirmed finding cites an approved rule or fact, and code checks
  block anything uncited or unsupported.
- **Unsure findings are labelled:** claims that can't be confirmed are marked
  *needs human verification*, never "false".

**Fixes and approval**

- **Checked suggestions:** each fix is shown as before and after. Code makes sure it adds no new
  claim, number, banned term or all-caps text.
- **Human decisions:** creators accept, edit or dismiss each finding, and need a reason to dismiss a
  High one.
- **Approval workflow:** submit, review queue, approve or request changes, comments and
  notifications. Content with undecided High findings can't be submitted.

**Library, insights and audit**

- **Brand library:** tone and messaging rules, approved facts, preferred and banned terms, and claim
  rules. Every entry is versioned, and each check records the library version it used.
- **Insights:** most-violated rules, category trends, accept and dismiss rates, and a **Clarity
  Score** that points at rules people keep dismissing, which may be unclear.
- **Audit trail:** version history, a decision log and a step-by-step trace of every check. These
  records are append-only, so they can't be edited or deleted.

**Accounts and reliability**

- **Brands and workspaces:** anyone can register a brand and becomes its admin, optionally starting
  with general starter rules. People in several brands switch between them, and each brand's data is
  kept separate.
- **Roles:** Creator, Reviewer and Admin, signed in through Supabase.
- **Fallback:** if the AI is unavailable, rule-based checks still run, and the check says why.

---

## How it works

```mermaid
flowchart LR
    U[Browser] --> FE["Frontend<br/>React + Vite<br/>(Vercel)"]
    FE -- sign in --> SA[Supabase Auth]
    FE -- "REST /api/v1<br/>Bearer token + X-Org-Id" --> BE["Backend<br/>FastAPI<br/>(Render)"]
    BE --> DB[("Supabase<br/>PostgreSQL")]
    BE --> H["AI harness<br/>LangGraph"]
    H --> LLM["OpenAI<br/>gpt-4o-mini"]
```

**Starting a check:** `POST /api/v1/content/{id}/checks` returns `202` straight away. The check runs
as a background job, saving each step as it goes.

**Getting the result:** the frontend polls `GET /api/v1/checks/{id}` until the check finishes. The
full trace is at `GET /api/v1/checks/{id}/steps`.

**Signing in:** the frontend signs in with Supabase and sends its access token to the backend. The
backend checks the token and looks up the person's role in its own `memberships` table, never in the
token itself.

---

## The AI layer

The harness (`codebase/harness/`, `codebase/gates/`) follows one rule: **the AI proposes, code
decides.**

```mermaid
flowchart LR
    A[1 intake guard] --> B[2 rule-based checks] --> C[3 orchestrator plan]
    C --> D1[4a claims & evidence]
    C --> D2[4b brand consistency]
    C --> D3[4c accessibility]
    D1 & D2 & D3 --> E[5 critic]
    E -- reinvestigate --> D1
    E --> F[6 aggregate + gates] --> G[7 corrector]
```

| Step | Kind | What it does |
|---|---|---|
| 1. Intake guard | Code | Refuses empty, too-long or non-English drafts and screens for prompt injection. Strips byte-order marks and splits the draft into sentences with exact character positions. |
| 2. Rule-based checks | Code | Banned terms, claim patterns, all-caps, link text and reading level (syllables counted with pyphen). These findings are labelled `rule_based`. |
| 3. Orchestrator | LLM | Works out the creator's intent and writes an investigation plan of tasks. Code adds tasks for any claims the model missed. |
| 4. Specialists (parallel) | LLM | Investigate against evidence from the brand library and must cite entry IDs (`FACT-001`, `TONE-003`). Code refuses multi-sentence quotes and out-of-scope findings, and fixes categories. |
| 5. Critic | LLM | Checks each finding's evidence, highlight, severity and whether it's a real violation. Verdicts: confirm, reject, reinvestigate or needs_human. |
| 6. Aggregate + gates | Code | Merges duplicates, then runs four gates. **Schema**: valid. **Citation**: real entry, version and quote. **Span**: the text is at that position. **Wording**: never calls a claim "false". |
| 7. Corrector | LLM + code | Proposes minimal fixes. `check_fix` refuses any fix that adds a claim, a number missing from the evidence, a banned term or all-caps text. |

**Library search:** keyword matching on each entry's text and keyword list, not embeddings, so
results are predictable and explainable. At most 20 searches per check, shared between the
specialists.

**Limits:** re-investigation stops after 3 rounds, 20 tool calls or 25 seconds.

**Structured output:** `ChatOpenAI.with_structured_output(method="json_schema")` with Pydantic
models, temperature 0 and one retry. The draft is wrapped in an `<untrusted_draft>` block so the
model treats it as data, not instructions.

**Prompts:** versioned files such as `harness/prompts/critic.v4.md`. The highest version is loaded,
and its name is recorded on every check.

**Fallback:** if the AI is off, has no key or fails, the check finishes with rule-based findings and
records why in `degraded_reason` (`AI_TURNED_OFF`, `AI_UNAVAILABLE`, `CRITIC_UNAVAILABLE`, …).

**Images:** Pillow and NumPy measure the image. The vision prompt (`image_reader.v1.md`) returns
every text block and visual element with box coordinates. That reading goes through the same
pipeline, and the findings are drawn back onto the image.

**Safety nets in the database:**
- A deferred trigger refuses any confirmed finding without a citation.
- Versions, citations, suggestions and run steps are append-only.

---

## Tech stack

| Area | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, lucide-react, `@supabase/supabase-js` |
| Backend | Python 3.12+, FastAPI, Pydantic v2, pydantic-settings |
| AI | LangGraph 1.2, LangChain OpenAI, OpenAI gpt-4o-mini (text and vision) |
| Analysis | pyphen (reading level), Pillow and NumPy (images), python-docx (Word files) |
| Database | PostgreSQL (Supabase), SQLAlchemy 2, Alembic migrations, psycopg 3 |
| Auth | Supabase Auth (JWT, checked on the backend) |
| Testing | pytest, Node test runner (`tsx --test`), Playwright browser checks |
| Hosting | Vercel (frontend), Render with Docker (backend), Supabase (database and auth) |

---

## Repository layout

```
.
├── codebase/                    Backend, AI harness and database (Python)
│   ├── app/
│   │   ├── api/                 Routes: session, library, content, checks, findings,
│   │   │                        workflow, comments, insights, members, audit
│   │   ├── brand_check.py       Runs a check in the background and stores the findings
│   │   ├── images.py            Image intake and measurements
│   │   ├── auth.py              Supabase token checks, roles, demo mode
│   │   ├── models.py            SQLAlchemy models
│   │   └── seed_loader.py       Loads the sample brand kit and links users to organisations
│   ├── harness/                 The AI layer
│   │   ├── graph.py             LangGraph wiring, limits and fallback
│   │   ├── orchestrator.py  specialists.py  critic.py  aggregate.py  corrector.py
│   │   ├── deterministic.py     Intake guard and rule-based checks
│   │   ├── tools.py             Rule-based tools and library search
│   │   ├── llm.py               OpenAI adapter (structured output, retries, logging)
│   │   ├── vision.py            Image reader
│   │   ├── schemas.py           Shared contracts (Finding, Citation, Suggestion, …)
│   │   ├── seed.py              Sample brand kit ("Lumio")
│   │   └── prompts/             Versioned prompts
│   ├── gates/core.py            Schema, citation, span and wording gates
│   ├── alembic/versions/        0001 core tables, 0002 harness findings, 0003 image versions
│   ├── schema.sql               Full schema for a new database
│   ├── migration_0002.sql       Manual upgrades, for use instead of Alembic
│   ├── migration_0003.sql
│   ├── scripts/smoke_api.py     End-to-end API walk-through
│   ├── tests/                   pytest suite
│   └── Dockerfile               Used by Render
└── frontend/                    React app
    └── src/
        ├── services/            api.ts (all backend calls), supabase.ts
        ├── context/             Signed-in user, workspaces, app state
        ├── pages/               Login, My Content, New Review, Review Workspace,
        │                        Review Queue, Brand Library, Insights, Admin pages
        └── components/          Layout, workspace panels, image review, shared UI
```

---

## Run it locally

**You need:** Python 3.12+, Node.js 20+, and either a Supabase project or Docker for a local
PostgreSQL.

### 1. Backend

```bash
cd codebase
python -m venv .venv
# Windows: .venv\Scripts\Activate.ps1     macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env            # Windows: copy .env.example .env
```

Fill in `codebase/.env` (see [Environment variables](#environment-variables)), then run:

```bash
alembic upgrade head            # creates or updates the tables; safe to run again
uvicorn app.main:app --port 8000
```

Check it's running:
- http://localhost:8000/healthz should return `{"status":"ok"}`.
- http://localhost:8000/readyz should return `{"status":"ready"}`, meaning the database is connected.

**Without Supabase:** run `docker compose up -d` in `codebase/`, keep the default `DATABASE_URL` and
set `DEMO_MODE=true`. The backend then creates a demo workspace with the Lumio brand kit and three
demo accounts that need no password.

### 2. Accounts (with Supabase)

1. Create users in Supabase under **Authentication → Users → Add user**.
2. Link each one to an organisation and role, using the user's UID from that page:

   ```bash
   python -m app.seed_loader --member <uid>,<email>,creator --member <uid>,<email>,reviewer --member <uid>,<email>,admin
   ```

This also loads the Lumio brand kit, and it's safe to run more than once.

### 3. Frontend

```bash
cd frontend
npm install
cp .env.example .env
npm run dev                     # http://localhost:3000
```

**Sign-in mode:** with `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` set, the login page
uses Supabase. With both empty, it shows the backend's demo accounts.

---

## Environment variables

Real values go only in `.env` files (git-ignored), in Render and in Vercel. The `.env.example` files
hold placeholders only. **Never commit a key.**

### Backend (`codebase/.env`, Render)

| Variable | Example | Notes |
|---|---|---|
| `ENV` | `local` | `production` on Render. |
| `DEMO_MODE` | `false` | `true` only on your own computer. The app refuses to start with `DEMO_MODE=true` in production. |
| `DATABASE_URL` | `postgresql://postgres.<ref>:<password>@aws-0-<region>.pooler.supabase.com:5432/postgres` | Use Supabase's **Session pooler** string, not `db.<ref>.supabase.co`, which needs IPv6. URL-encode `@ # / :` in the password. |
| `CORS_ORIGINS` | `https://<app>.vercel.app,http://localhost:3000` | Exact addresses, comma-separated, no slash at the end. |
| `SUPABASE_URL` | `https://<ref>.supabase.co` | Used to check sign-in tokens. |
| `SUPABASE_JWT_AUDIENCE` | `authenticated` | Always this value. |
| `SUPABASE_JWT_SECRET` | *(empty)* | Only for older projects that use the legacy shared secret. |
| `LLM_ENABLED` | `true` | `false` runs rule-based checks only. |
| `LLM_PROVIDER` / `LLM_MODEL` | `openai` / `gpt-4o-mini` | |
| `OPENAI_API_KEY` | `sk-...` | Secret. |
| `LLM_TIMEOUT_SECONDS`, `LLM_TEMPERATURE` | `20`, `0` | Optional. |

The backend doesn't use `SUPABASE_SECRET_KEY`, so leave it out everywhere.

### Frontend (`frontend/.env`, Vercel)

| Variable | Example |
|---|---|
| `VITE_API_URL` | `http://localhost:8000` locally; the Render URL on Vercel (no `/api/v1`, no slash at the end) |
| `VITE_SUPABASE_URL` | `https://<ref>.supabase.co` |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | `sb_publishable_...` |

Every `VITE_` value is built into the public site, so never put a secret in one. Vite reads them at
build time, so redeploy after changing them.

---

## Deploy

1. **Backend on Render:** New → **Web Service** → this repo, branch `main`.
   - **Settings:** Root Directory `codebase`, Runtime **Docker**, Health Check Path `/healthz`.
   - **Environment:** add the backend variables, with `ENV=production` and `DEMO_MODE=false`.
   - **Migrations:** the container runs `alembic upgrade head` on every start.
2. **Frontend on Vercel:** Add New → **Project** → this repo.
   - **Settings:** Root Directory `frontend`, framework **Vite** (build `npm run build`, output `dist`).
   - **Environment:** add the three frontend variables.
3. **Connect them:**
   - In Render, set `CORS_ORIGINS` to the Vercel address.
   - In Supabase → Authentication → URL Configuration, set the Site URL and Redirect URLs to the
     Vercel address.

**GitHub access:** Render and Vercel only see repos owned by the connected GitHub account. Deploy from
the owner's account, or from a fork that you sync after each merge.

**Vercel's free plan** may not auto-deploy merges made by other accounts. If so, use **Deployments →
Create Deployment → `main`**.

**Render's free plan** sleeps after 15 minutes without traffic. Open `/healthz` a minute before a
demo.

**Database changes:** each migration is applied either by Alembic (automatic on Render) or by
running its `migration_000N.sql` file by hand, never both. The SQL files record their version, so
Alembic won't apply them twice.

---

## Testing

| What | How |
|---|---|
| Unit tests (about 475) | `pytest -q` in `codebase/`. Covers the gates, rule-based tools, every agent (with a fake chat model, so no OpenAI calls), suggestion checks and image intake. |
| Database tests | Run against a local PostgreSQL: append-only tables, required citations, organisation isolation, token checks, brand registration. They're skipped when `DATABASE_URL` points anywhere else, so live data is never touched. |
| End-to-end API | `python scripts/smoke_api.py` with the backend running in demo mode. It ends with `SMOKE OK`. |
| Frontend | `npm test` (13 workspace tests) and `npm run build`. |
| Real AI runs | Three seeded drafts on gpt-4o-mini. Failures were fixed in code or in new prompt versions. The final run caught 14 of 14 planted issues in draft 2. |

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `connection timeout` to `localhost:5432` | `DATABASE_URL` is missing or still the local example. Set the Supabase pooler string and restart. |
| `failed to resolve host 'db.<ref>.supabase.co'` | That's the direct connection, which needs IPv6. Use the **Session pooler** string. |
| `WITHIN GROUP is required for ordered-set aggregate mode` | Migration 0002 is missing. Run `alembic upgrade head`. |
| Render: `relation "version_images" already exists` | Migration 0003 was applied by hand but not recorded. Run `alembic stamp 0003`, then redeploy. |
| "Your account is not linked to an organisation yet" | Run `python -m app.seed_loader --member ...`, or register a brand. |
| 401 on `/api/v1/me` after signing in | `SUPABASE_URL` and `VITE_SUPABASE_URL` don't match exactly, or the backend wasn't restarted. |
| CORS error in the browser console | The frontend address is missing from `CORS_ORIGINS`, misspelt, or has a slash at the end. |
| A check ends as `degraded` | Read `degraded_reason`, for example a missing `OPENAI_API_KEY`. Rule-based findings are still shown. |
| Image upload says the AI is unavailable | Image review needs `LLM_ENABLED=true` and a valid `OPENAI_API_KEY`. |
| The site shows an old version | Check Vercel's Deployments for the latest commit, then reload with Ctrl+Shift+R. |

---

## Known limitations

- **Small test set:** accuracy was measured on three hand-made drafts, not a labelled benchmark.
- **English only.** Images are read and checked, but not judged for artistic quality.
- **Visual checks are partial:**
  - brand colours are judged from the AI's description, not measured against the palette;
  - only overall image contrast is flagged, not per-element WCAG contrast;
  - alt text isn't checked.
- **Formats:** HTML and Markdown aren't supported.
- **Confidential material:** no redaction happens before text is sent to the AI.
- **Guideline import:** splits pasted text by keywords, not with AI, and doesn't read PDF or Word
  files.
- **Drafts can't be deleted:** content history is append-only by design.
- **Offline fallback:** when the backend can't be reached, the frontend shows sample data, which can
  hide connection problems.

---

## Roadmap

1. **Trust and production:**
   - redact personal data and confidential terms before any AI call;
   - a per-draft "do not send to AI" option;
   - a record of exactly what was sent to the AI;
   - a job queue, spending caps, and removing the public demo accounts.
2. **Proof of accuracy:** a labelled benchmark of 100 drafts, run on every pull request.
3. **Complete visual checks:** alt text, per-element WCAG contrast, palette checks against hex
   codes, and HTML and Markdown input.
4. **Guideline import v2:** upload a brand PDF or Word file and get AI-proposed entries with source
   quotes, plus detection of contradictory and vague rules.
5. **Integrations:** a Google Docs add-on, a browser extension, a CMS pre-publish webhook and Slack
   alerts.
6. **Learning:** fewer repeat false flags, Hindi and Bengali support, and dashboards across brands
   for agencies.

---

## Team

**Team QuadRobots**

| Member | Contribution |
|---|---|
| **Ankit** | AI layer: agent graph, gates, rule-based tools, LLM and vision adapter, prompts, real-model testing. Also connected the frontend, backend and AI, set up Supabase sign-in in the frontend, and handled deployment. |
| **Shreya** | Repository owner. Database schema, original backend (FastAPI, auth, organisations, seeding), Supabase project and accounts. |
| **Rohan** | First frontend prototype and its API routes, and brand registration. |
| **Samiran** | Demo access and frontend work. |
