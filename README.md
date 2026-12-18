# RECALLOPS AI

**Building an AI Incident Response Agent That Learns From Past Failures Using Hindsight**

RECALLOPS AI is an end-to-end AI incident response and SRE operations platform that combines **Groq LLM reasoning**, **Hindsight persistent memory (`retain`, `recall`, `reflect`)**, **FastAPI**, **PostgreSQL**, and a **React + TypeScript + Tailwind CSS** dashboard.

Unlike stateless AI chatbots that treat every outage independently, RECALLOPS AI remembers past incidents, recalls proven fixes, warns engineers against previously failed mitigations, and compounds operational knowledge across restarts.

---

## Problem Statement

Engineering and IT operations teams repeatedly lose hours during production incidents because:
1. Post-mortem lessons stay buried in chat threads or static docs.
2. Ordinary AI assistants have zero persistent memory across incidents or restarts.
3. Engineers risk repeating mitigations that already failed in previous outages.

## Proposed Solution

RECALLOPS AI implements a **6-stage closed-loop incident learning workflow**:

```
New Incident -> Hindsight Memory Recall -> Multi-Stage Groq AI Analysis
     -> Human Engineer Approval -> Resolution Feedback -> Hindsight Retain -> Future Learning
```

---

## Key Features

- **Persistent Operational Memory (Hindsight SDK `1.3.2`)**: Isolated memory banks using `create_bank`, `retain` (with `document_id` deduplication, metadata, and tags), `recall` (TEMPR retrieval), and `reflect` (cross-incident pattern synthesis).
- **Multi-Stage AI Incident Agent (Groq `llama-3.3-70b-versatile`)**: Structured JSON analysis separating **Verified Historical Facts** from **Unverified AI Hypotheses**, with immediate steps, verification checks, rollback plans, and failed-fix warnings.
- **First-Time vs. Memory-Assisted Comparison**: Side-by-side endpoint and UI showing cold-start analysis vs. Hindsight-assisted analysis.
- **Human-in-the-Loop Approval Gate**: Engineers approve, modify, or reject recommendations—never blind automated production execution.
- **Live Operations Dashboard & Analytics**: Real metrics computed strictly from PostgreSQL records (`Incidents`, `AIAnalyses`, `ResolutionFeedback`), with CSV export and print/PDF report support.
- **Synthetic Demonstration Dataset**: One-click clearly labeled `[SYNTHETIC DEMO]` dataset covering DB timeouts, HTTP 500s, release crashes, CPU saturation (including a `Failed` scale-only attempt), OOMKilled leaks, DNS failures, and slow queries.
- **Enterprise Auth & Security**: `bcrypt` password hashing, JWT authentication, per-user resource isolation, attachment validation, audit logging, and honest Hindsight health reporting.

---

## Technology Stack

- **Frontend**: React 19, Vite, TypeScript, Tailwind CSS, Recharts, Lucide React
- **Backend**: Python 3.14, FastAPI, Pydantic v2, SlowAPI
- **AI Inference**: Groq Python SDK (`llama-3.3-70b-versatile`)
- **Persistent Memory**: Hindsight Python SDK (`hindsight-client`)
- **Database**: PostgreSQL (production) / SQLite (local dev fallback), SQLAlchemy ORM, Alembic migrations
- **Deployment**: Vercel (Frontend), Render (Backend + Managed PostgreSQL), Hindsight Cloud

---

## Project Structure

```
hackthon/
├── backend/
│   ├── alembic/                 # Alembic database migrations
│   ├── app/
│   │   ├── routers/             # auth, incidents, ai, memory, analytics
│   │   ├── services/            # hindsight_service.py, ai_agent.py, seed_service.py
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── main.py
│   │   ├── models.py
│   │   ├── schemas.py
│   │   └── security.py
│   ├── tests/                   # Pytest unit, contract & E2E tests
│   ├── Procfile
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   └── types/
│   ├── vercel.json
│   └── package.json
├── docs/
│   └── ARCHITECTURE.md
├── .env.example
├── .gitignore
└── render.yaml
```

---

## Environment Configuration

Copy `.env.example` to `.env` in the project root (never commit `.env`):

```bash
cp .env.example .env
```

Set your credentials:
- `SECRET_KEY`: Random 64-char secret for JWT signing
- `DATABASE_URL`: PostgreSQL connection string (`postgresql+psycopg://user:pass@host:5432/recallops`) or `sqlite:///./recallops.db` for local dev
- `GROQ_API_KEY`: Your Groq API key from https://console.groq.com/keys
- `HINDSIGHT_API_KEY`: Your Hindsight API key
- `HINDSIGHT_BASE_URL`: `https://api.hindsight.vectorize.io` (or self-hosted URL)

> Note: If `HINDSIGHT_API_KEY` or `GROQ_API_KEY` is missing or returns HTTP 401, RECALLOPS AI reports the exact status honestly in `/api/memory/health` and the Memory Center UI, and operates in safe development mode (`ALLOW_SAFE_DEV_FALLBACK=true`) without faking Hindsight memories.

---

## Local Execution

### 1. Backend Setup

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m alembic upgrade head
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```

### 2. Frontend Setup

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. FastAPI Swagger docs are available at `http://127.0.0.1:8000/docs`.

---

## Key API Endpoints

| Group | Method & Path | Description |
|---|---|---|
| Auth | `POST /api/auth/register` | Register engineer account |
| Auth | `POST /api/auth/login` | Authenticate & issue JWT |
| Auth | `GET /api/auth/me` | Current user profile |
| Incidents | `POST /api/incidents` | Create incident (+ optional log) |
| Incidents | `GET /api/incidents` | Search & filter incidents |
| Incidents | `GET /api/incidents/{id}` | Incident + analyses + feedbacks |
| Incidents | `PUT /api/incidents/{id}` | Update incident fields/status |
| Incidents | `DELETE /api/incidents/{id}` | Delete incident |
| Incidents | `POST /api/incidents/seed-demo` | Load labeled synthetic demo data |
| Incidents | `POST /api/incidents/{id}/feedback` | Save outcome & retain in Hindsight |
| AI | `POST /api/ai/analyze/{incident_id}` | Run 4-stage AI analysis |
| AI | `GET /api/ai/analysis/{incident_id}` | List analyses for incident |
| AI | `POST /api/ai/analysis/{analysis_id}/approve` | Approve / modify / reject fix |
| AI | `POST /api/ai/compare/{incident_id}` | First-time vs. memory-assisted comparison |
| Memory | `GET /api/memory/health` | Verify Hindsight auth & bank |
| Memory | `POST /api/memory/recall` | Semantic recall query |
| Memory | `POST /api/memory/retain` | Retain operational memory |
| Memory | `POST /api/memory/reflect` | Synthesize cross-incident lessons |
| Memory | `GET /api/memory/insights` | Memory stats, fixes & patterns |
| Analytics | `GET /api/analytics/overview` | Live KPIs & distributions |
| Analytics | `GET /api/analytics/trends` | Daily trends & MTTR by severity |
| Analytics | `GET /api/analytics/root-causes` | Top causes & effective fixes |
| Analytics | `GET /api/analytics/export` | Export CSV report |

---

## Testing

Run the backend unit, SDK contract, and 7-stage E2E learning loop tests:

```powershell
cd backend
.\.venv\Scripts\python.exe -m pytest -v
```

Build and type-check the frontend:

```powershell
cd frontend
npm run build
```

---

## Deployment Instructions

### Backend + PostgreSQL (Render)
1. Push this repository to GitHub.
2. In Render, select **New + -> Blueprint** and point to `render.yaml`.
3. Provide secret environment variables in Render Dashboard:
   - `GROQ_API_KEY`
   - `HINDSIGHT_API_KEY`
   - `CORS_ORIGINS` (your Vercel production URL, e.g. `https://recallops-ai.vercel.app`)
4. Render automatically provisions `recallops-db` (PostgreSQL), runs `alembic upgrade head`, starts Uvicorn, and monitors `/health`.

### Frontend (Vercel)
1. Import the repository into Vercel with Root Directory set to `frontend`.
2. Set `VITE_API_BASE_URL` to your deployed Render backend URL.
3. Deploy (`vercel.json` handles SPA routing rewrites).

---

## Hackathon Demonstration Script

1. Register an engineer account and open **Memory Center** to verify Hindsight bank connection.
2. Report Incident #1 (`PostgreSQL connection pool timeout on checkout-api`) with Memory On — observe **0 historical matches** and `Unverified AI Hypothesis`.
3. Approve the recommendation, then submit Stage 6 Resolution Feedback (`Success`: increased PgBouncer pool + `idle_in_transaction_session_timeout`) — verify **Retained in Hindsight**.
4. Report Incident #2 (similar `PgBouncer PoolTimeout` on `checkout-api`) and click **Compare First-Time vs Memory** — observe Hindsight retrieving Incident #1 and tagging the root cause as a **Verified Historical Fact**.
5. Report an incident with a `Failed` resolution (e.g., scaling CPU-bound pods without fixing regex backtracking) — verify future recall warns against repeating the failed fix.

---

## Screenshots

*Capture screenshots of Overview Dashboard, Incident AI Analysis (6-Stage Workflow), Memory Center, and Analytics after configuring your live `.env` keys.*

## Future Enhancements

- Slack / PagerDuty webhook ingestion for automated incident creation.
- OpenTelemetry trace & Prometheus metric attachment enrichment.
- Multi-user organization RBAC & team-shared approval policies.
#   a g e n t  
 