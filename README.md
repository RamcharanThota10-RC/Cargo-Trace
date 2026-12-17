# CargoTrace AI – Lost and Misrouted Cargo Recovery

**Track. Detect. Recover.**

CargoTrace AI is an intelligent logistics operations and cargo recovery platform designed to track shipments across warehouses, detect delayed/lost/misrouted shipments, process package label images with OCR, match unidentified packages against shipment manifests, and recommend recovery actions.

---

## Repository Structure & Ownership

```
.
├── ai_modules/                 # [Developer 1 - AI/ML] Core intelligence modules
│   ├── anomaly.py              # Delayed, missing scan, misrouted, inactive & unclaimed detection
│   ├── data_processing.py      # Dataset loading & normalization
│   ├── matching.py             # Explainable package-to-shipment similarity scoring
│   ├── ocr.py                  # Package label image OCR extraction
│   └── recovery.py             # Problem classification & corrective action recommendations
├── dataset/                    # [Developer 1 - AI/ML] Structured CSV datasets
│   ├── shipments.csv
│   ├── tracking_events.csv
│   ├── unidentified_packages.csv
│   └── warehouses.csv
├── tests/ai/                   # [Developer 1 - AI/ML] AI/ML module unit tests
│
├── backend/                    # [Developer 2 - Full-Stack] Python FastAPI + MySQL
│   ├── app/
│   │   ├── ai_integration/     # Clear contracts, placeholder bridge & HTTP service bridge
│   │   ├── models/             # SQLAlchemy ORM models
│   │   ├── routers/            # Shipments, warehouses, routes, images, recovery, AI contracts
│   │   ├── schemas/            # Structured APIResponse[T] & Pydantic schemas
│   │   └── services/           # File storage & idempotent seeder
│   ├── sql/                    # MySQL schema.sql & seed.sql
│   └── tests/                  # FastAPI integration tests
├── frontend/                   # [Developer 2 - Full-Stack] React.js + Vite + Tailwind CSS
│   └── src/pages/              # Overview, Shipments, Package Upload, Network, Recovery, AI Contracts
├── .github/CODEOWNERS          # GitHub ownership protection
└── TEAM_WORKFLOW.md            # Two-developer collaboration guide
```

---

## Setup & Local Development

### 1. MySQL Database
Run `backend/sql/schema.sql` against your MySQL instance, or configure `backend/.env` (from `backend/.env.example`) with `AUTO_INIT_DB=true` and `AUTO_SEED_DEMO_DATA=true`.

### 2. FastAPI Backend
```powershell
cd backend
cp .env.example .env
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```
API docs: `http://127.0.0.1:8000/docs`

### 3. React + Vite + Tailwind Frontend
```powershell
cd frontend
npm install
npm run dev
```
App URL: `http://127.0.0.1:5173`

### 4. Running Tests
```powershell
# Developer 1 AI/ML module tests (from repo root)
pytest tests/ai

# Developer 2 Backend API tests
cd backend
pytest tests
```
