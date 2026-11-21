# TN-HDOS Operations & Startup Runbook

This runbook provides unambiguous, reproducible single-command procedures to initialize, seed, test, and run the **Tamil Nadu Highways Department Operations System (TN-HDOS)**.

---

## 1. Environment Prerequisites

- **Backend Runtime**: Python 3.12, 3.13, or 3.14.
- **Frontend Runtime**: Node.js v20.x or v24.x (v24.11.1 verified) with `npm` v10+.
- **Database**: SQLite (default local zero-config file `backend/tn_hdos.db`) or PostgreSQL 15+.
- **OS**: macOS / Linux compatible.

---

## 2. Backend Initialization & Startup

### Step A: Virtual Environment & Dependencies
```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Step B: Database Seeding (Deterministic Dependency Order)
Execute seed modules in their canonical order:
```bash
cd backend
source venv/bin/activate

# Master Foundation & Schemas
python -m app.seed

# Verified Cadres, CRIDP Master Data, and Land/Utility Fixtures
python -m app.seed_official_verification
python -m app.seed_cridp_verification
python -m app.seed_department_land_utility
python -m app.seed_sor_2026_data
```

### Step C: Launch Backend API Server
```bash
cd backend
source venv/bin/activate
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```
- API Documentation / Swagger: `http://localhost:8000/docs`
- Health check: `http://localhost:8000/health` or `http://localhost:8000/api/v1/health`

---

## 3. Frontend Initialization & Startup

### Step A: Install Dependencies
```bash
cd frontend
npm install
```

### Step B: Launch Development Server
```bash
cd frontend
npm run dev
```
- Development URL: `http://localhost:5173`

### Step C: Production Build Verification
```bash
cd frontend
npm run build
```
- Dist output: `frontend/dist/`
- Serves static assets, bundles CSS & JS with zero TypeScript errors.

---

## 4. Test Suite Execution

### Backend Pytest Suite
Run full test suite:
```bash
cd backend
venv/bin/pytest
```

Run targeted domain tests:
```bash
# SoR & Commercial Rate Calculator (26 tests)
venv/bin/pytest tests/test_sor_weci.py tests/test_rate_calculator.py

# Department, Land & Utility Shifting (18 tests)
venv/bin/pytest tests/test_department_land_utility.py

# Project 360° & Executive Dossier (9 tests)
venv/bin/pytest tests/test_project_360.py

# Authentication & RBAC (9 tests)
venv/bin/pytest tests/test_auth_and_rbac.py
```

---

## 5. Verified User Personas (Demonstration Baseline)

All personas use password: `password123` (or `admin123` for admin).

| Username | Role | Name & Title | Scope |
|---|---|---|---|
| `admin` | ADMIN | System Administrator | Statewide Master Control |
| `cm` | MINISTER | Hon'ble Chief Minister (Thiru C. Joseph Vijay) | State Policy & Strategic Command |
| `minister` | MINISTER | Hon'ble Minister (Thiru Aadhav Arjuna) | Highways & Public Works Portfolio |
| `secretary` | PRIN_SEC | Principal Secretary (Thiru Shunchonngam Jatak Chiru, IAS) | Administrative Sanctions & Concurrence |
| `chief_eng` | CHIEF_ENG | Chief Engineer (Er. S. Palanivel) | Construction & Maintenance (Chennai) |
| `se_chengalpattu` | SE_CIRCLE | Superintending Engineer (Er. M. Rajendran) | Chengalpattu Circle Jurisdiction |
| `ee_tambaram` | EE_DIV | Divisional Engineer (Er. P. Anandhan) | Tambaram Division Execution |
| `contractor_lt` | CONTRACTOR | Contractor Representative (L&T Construction) | PRJ-TN-2026-001 Scoped |
| `contractor_pst` | CONTRACTOR | Contractor Representative (PST Engineering) | PRJ-TN-2026-002 Scoped |

---

## 6. Honest Demonstration Architecture Notes

- **Offline / Demonstration Mode**: When the backend server is unreachable, the frontend transparently serves cached baseline demo data (`Demonstration Sample Baseline (March 2026)`).
- **Simulated Writes**: Any state change executed while offline returns `{ is_simulated: true, message: "Simulated (not saved) — Demonstration mode" }` and alerts the user.
- **Verification Status**: Uncertified proof records default to `"Unverified"` until statutory document evidence is attached.
- **Workflow Tasks**: Project actions persist directly into `WorkflowTask` entities with validated deadlines and unique references (`TSK-xxxxxxxx`).
- **Planned Modules**: Finance, Contractors, Citizen Services, and System Admin screens are honestly badged as `"Planned (Future Phase) — Specification in TN-HDOS Roadmap"`.
