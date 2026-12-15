# Alpine

Offline-first adaptive study planner and mastery tracking system. Alpine converts curriculum prerequisite graphs, weekly student availability, exam deadlines (UT1, UT2, End-Semester), and self-reported confidence ratings into a constraint-optimized, dynamically re-scheduled study plan.

---

## Architecture

Alpine runs locally with zero external cloud or API dependencies.

```
+-------------------------------------------------------------------+
|                     Frontend (Vite + React 19)                    |
|              http://localhost:5173  |  X-Student-Id               |
+---------------------------------+---------------------------------+
                                  | REST (/api/v1)
                                  v
+-------------------------------------------------------------------+
|                   Backend (FastAPI + SQLAlchemy 2.0)              |
|            http://127.0.0.1:8000  |  SQLite (alpine.db)           |
+---------------------------------+---------------------------------+
                                  | PlanRequest / ScheduleEntry
                                  v
+-------------------------------------------------------------------+
|                    Adaptive Engine (Pure Python)                  |
|   mastery/ (DAG, FSRS Memory, Reviews) -> scheduler/ (CP-SAT)     |
+-------------------------------------------------------------------+
```

### Technology Stack

| Layer | Technologies | Responsibility |
|---|---|---|
| Frontend | React 19, TypeScript, Vite 8, Tailwind CSS, React Router v7, Axios, Framer Motion | Onboarding wizard, daily focus dashboard, calendar, curriculum explorer, profile switcher, dev time-travel dock |
| Backend | FastAPI, Uvicorn, SQLAlchemy 2.0, Pydantic v2 | REST API, SQLite persistence, DB-to-engine data bridge, simulated clock management |
| Adaptive Engine | Python, Google OR-Tools (CP-SAT), NetworkX, Pydantic v2 | Prerequisite DAG validation, FSRS-inspired memory decay, dynamic review generation, constraint scheduling |
| Data & ML | SQLite (WAL mode), scikit-learn (Random Forest), pandas, joblib | Curriculum JSON seeding, SQL migrations, synthetic student generation, Random Forest topic hours/difficulty estimation |

---

## Repository Structure

| Path | Description |
|---|---|
| `backend/` | FastAPI application (`app/`), SQLAlchemy models, API v1 routers, engine bridge, and backend tests (`tests/`) |
| `engine/` | Decoupled scheduling and mastery engine (`mastery/`, `scheduler/`, `models.py`) and engine test suite (`tests/`) |
| `frontend/` | Vite + React + TypeScript SPA (`src/pages/`, `src/components/`, `src/hooks/`, `src/lib/`) |
| `database/` | SQL migrations (`migrations/`), curriculum JSON seeds (`seed/`), synthetic generators (`synthetic/`), and ML training/artifacts (`ml/`) |
| `docs/` | Product Requirements Document (`PRD.pdf`) and implementation handover (`FRONTEND_AND_BACKEND_HANDOVER.md`) |
| `Start-alpine.bat` | Windows one-command setup and launcher (venv, dependencies, backend, frontend) |
| `Start-Alpine.sh` | Linux/macOS one-command setup and launcher |
| `run-backend.bat` | Standalone Windows launcher for FastAPI on port `8000` |
| `run-frontend.bat` | Standalone Windows launcher for Vite on port `5173` |

---

## Quick Start

### Automated Launch

**Windows:**
```bat
Start-alpine.bat
```

**Linux / macOS:**
```bash
chmod +x Start-Alpine.sh
./Start-Alpine.sh
```

Both scripts automatically create/activate `.venv`, install Python and Node dependencies if missing, configure `PYTHONPATH`, and start both services:

| Service | URL |
|---|---|
| Frontend Application | `http://localhost:5173` |
| Backend API | `http://127.0.0.1:8000` |
| Swagger / OpenAPI Docs | `http://127.0.0.1:8000/docs` |

### Manual Launch

1. **Backend:**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   $env:PYTHONPATH = "backend;."
   python -m uvicorn app.main:app --reload --port 8000
   ```

2. **Frontend:**
   ```powershell
   cd frontend
   npm install
   npm run dev
   ```

On startup, FastAPI initializes `alpine.db` automatically via `Base.metadata.create_all` and `init_database_if_empty()`.

---

## Adaptive Engine (`engine/`)

The engine has no database or HTTP dependencies and communicates strictly through Pydantic models defined in `engine/models.py`.

### Core Modules

| Module | Function / Model | Mechanism |
|---|---|---|
| `mastery/dependency_dag.py` | `validate_dependency_dag` | Builds a `networkx.DiGraph` of topic prerequisites and rejects cycles |
| `mastery/confidence_model.py` | `compute_retrievability`, `update_memory_state` | FSRS-inspired two-component memory model tracking stability (`S`), difficulty (`D`), reps, and lapses; models spacing-effect consolidation on ratings `>= 3` and stability decay on lapses (`< 3`) |
| `mastery/review_generator.py` | `generate_pending_reviews` | Spawns lightweight review units (25% original hours, min `0.3h`, difficulty `- 1`) when topic retrievability drops below `0.75` |
| `scheduler/deadlines.py` | `resolve_deadlines`, `compute_priority` | Computes topic priority from UT1/UT2 soft targets, End-Sem hard deadlines, and current mastery weakness |
| `scheduler/baseline.py` | `build_schedule`, `slice_oversized_units` | Multi-objective Google OR-Tools CP-SAT solver with automatic topic slicing, subject interleaving (`<= 70%` of daily hours on `>= 1.5h` days), daily cognitive load cap (`<= 8` difficulty points), and soft slack triage |
| `scheduler/adaptive.py` | `recalculate_schedule` | Preserves completed entries (`status == "done"`), injects pending spaced-repetition reviews, decays retrievability to `today`, and re-solves the remaining horizon |

---

## Database & ML Layer (`database/`)

### SQLite Schema (`backend/app/db/models.py`)

| Table | Purpose |
|---|---|
| `subjects`, `modules`, `topics`, `subtopics` | Hierarchical curriculum structure with `UT1`/`UT2` assessment phase tagging |
| `topic_dependencies` | Directed prerequisite edges between topics |
| `exam_dates` | Subject-level `UT1`, `UT2`, and `END_SEM` exam dates |
| `students`, `student_subjects`, `availability` | Student profile metadata, enrolled subjects, and weekly hour budgets (`0` = Mon to `6` = Sun) |
| `topic_confidence` | Per-student ratings (`1-5`) and serialized FSRS memory state |
| `schedule_entries` | Scheduled study sessions (`planned`, `done`, `skipped`, `is_review`) |

### Random Forest Estimation Pipeline (`database/ml/`)

`train_models.py` trains `scikit-learn` pipelines on an 80/20 split of `database/datasets/synthetic_interaction_data.csv`, benchmarking `RandomForestRegressor` (`n_estimators=100`, `random_state=42`) against `LinearRegression` using MAE, MSE, RMSE, and R2. Preprocessing applies `OneHotEncoder` to categorical features (`student_archetype`, `topic_type`) and passes numerical features through directly (`historical_pace_factor`, `initial_confidence`, `prereq_depth`, `curriculum_base_hours`, `curriculum_base_diff`).

| Target | Algorithm | Saved Artifact | Inference Output |
|---|---|---|---|
| `actual_hours_taken` | `RandomForestRegressor(n_estimators=100)` | `database/ml/artifacts/actual_hours_model.joblib` | `est_hours` (clamped `>= 0.5h`) |
| `perceived_difficulty` | `RandomForestRegressor(n_estimators=100)` | `database/ml/artifacts/perceived_diff_model.joblib` | `est_difficulty` (rounded, clamped `1-5`) |

`database/ml/predict_estimates.py` exposes `estimate_unit_for_student(...)` to load both serialized Random Forest pipelines and return personalized `(est_hours, est_difficulty)` estimates for any schedulable unit.

---

## REST API (`backend/app/api/v1/`)

Active student context is resolved via the `X-Student-Id` request header (no JWT/cloud auth required).

| Group | Method & Endpoint | Description |
|---|---|---|
| Health | `GET /`, `GET /health` | Service and SQLite status check |
| Profiles | `GET /api/v1/profiles`, `POST /api/v1/profiles`, `DELETE /api/v1/profiles/{profile_id}` | List, create, and delete student profiles (also mounted at `/profiles`) |
| Students | `GET /api/v1/students`, `POST /api/v1/students`, `DELETE /api/v1/students/{student_id}` | Profile switcher CRUD endpoints |
| Student | `POST /api/v1/student/onboard`, `GET /api/v1/student/profile`, `PUT /api/v1/availability` | Onboarding, profile retrieval, and weekly availability updates |
| Curriculum | `GET /api/v1/curriculum/subjects`, `GET /api/v1/curriculum/tree` | Grouped subjects and full hierarchical curriculum tree |
| Schedule | `GET /api/v1/schedule`, `GET /api/v1/schedule/today`, `POST /api/v1/schedule/check-in`, `GET /api/v1/student/progress` | Full calendar, daily focus queue, confidence check-in + adaptive replan, and mastery progress |
| DevTools | `GET /api/v1/dev/status`, `POST /api/v1/dev/time-travel`, `POST /api/v1/dev/skip-days`, `POST /api/v1/dev/simulate-slacking`, `POST /api/v1/dev/reset-semester`, `POST /api/v1/dev/restore-real-clock` | Simulated clock controls (`.simulated_clock`) for testing decay and rescheduling |

---

## Frontend (`frontend/`)

| Route | Component | Function |
|---|---|---|
| `/onboarding` | `Onboarding.tsx` | Multi-step setup for profile creation, elective/honors selection, weekly availability, and initial confidence |
| `/dashboard` | `Dashboard.tsx` | Daily focus queue, check-in modal, and live mastery/readiness metrics |
| `/schedule` | `Schedule.tsx` | Full semester calendar view with planned, completed, and review sessions |
| `/curriculum` | `Curriculum.tsx` | Subject/module/topic hierarchy with decayed retrievability indicators |

---

## Testing & Verification

Run the engine and backend test suites from the project root:

```powershell
$env:PYTHONPATH = "backend;."
pytest engine/tests
pytest backend/tests
```

Check frontend build and linting from `frontend/`:

```powershell
cd frontend
npm run lint
npm run build
```
