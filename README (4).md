# CargoTrace AI – Lost and Misrouted Cargo Recovery

**Track. Detect. Recover.**

CargoTrace AI is an intelligent, full-stack logistics operations and cargo recovery platform. It tracks shipments across warehouse hubs, detects delayed/lost/misrouted cargo, extracts package label details using Tesseract OCR, matches unidentified packages against shipment records, evaluates route disruption risks, and recommends actionable recovery steps.

---

## Key Features

- **Operations Dashboard:** Real-time KPIs (active shipments, warehouse utilization, open recovery cases, package scans), shipment status distribution chart, and live checkpoint feed.
- **Shipment Tracking & Journey Timeline:** Searchable shipments, quick-track lookup, new shipment registration, and chronological custody event logging.
- **Lost, Delayed & Misrouted Cargo Detection:** Automated anomaly detection across shipments, tracking events, and unidentified packages.
- **Package Scanner & OCR:** Multipart image upload (`JPG`, `PNG`, `WEBP`) with SHA-256 verification, Pillow/NumPy preprocessing, multi-PSM Tesseract OCR extraction, confidence/warnings, and manual-entry fallback.
- **Intelligent Package Matching & Linking:** Similarity-based candidate ranking with confidence scores, explainable reasons, and database linking (`PATCH /api/v1/package-images/{id}`).
- **Warehouse & Route Monitoring:** Hub capacity/temperature tracking, corridor status updates, and dynamic AI route risk evaluation.
- **Recovery Centre:** Case management, investigation notes, and AI-generated recovery action plans.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React.js, Vite, Tailwind CSS, Lucide Icons |
| **Backend** | Python 3.13, FastAPI, SQLAlchemy, Pydantic |
| **Database** | SQLite (default local) / MySQL (`PyMySQL` + `backend/sql/schema.sql`) |
| **AI / OCR** | Pandas, Pillow, NumPy, PyTesseract (Tesseract OCR), `difflib` |
| **Testing** | Pytest, FastAPI `TestClient` |

---

## Project Structure

```
.
├── ai_modules/              # [Dev 1] anomaly.py, ocr.py, matching.py, recovery.py, data_processing.py
├── dataset/                 # [Dev 1] Starter CSV datasets
├── tests/ai/                # [Dev 1] AI module unit tests
├── backend/                 # [Dev 2] FastAPI app, SQLAlchemy models, routers, AI bridge, tests
│   ├── app/
│   ├── sql/                 # MySQL schema.sql & seed.sql
│   └── tests/               # Backend API integration tests
├── frontend/                # [Dev 2] React + Vite + Tailwind CSS dashboard
├── DEMO_GUIDE.md            # Hackathon demonstration script
├── FINAL_REPORT.md          # Feature & endpoint summary
├── FINAL_TESTING_REPORT.md  # End-to-end verification report
└── TEAM_WORKFLOW.md         # Two-developer GitHub workflow
```

---

## Quick Start

### 1. Prerequisites
- **Python 3.11+**
- **Node.js LTS** (for frontend development/builds)
- **Tesseract OCR** (optional for live image OCR; auto-detected at `C:\Program Files\Tesseract-OCR\tesseract.exe` on Windows)

### 2. Install & Run Backend (Serves Both UI & API)
```powershell
cd backend
cp .env.example .env
pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

### 3. Frontend Development (Optional)
```powershell
cd frontend
npm install
npm run dev
```

- **Application URL:** `http://127.0.0.1:8000`
- **Swagger API Docs:** `http://127.0.0.1:8000/docs`

---

## Running Tests

```powershell
# AI / ML module tests (from repo root)
python -m pytest tests/ai -v

# Backend API tests
cd backend
python -m pytest tests -v
```
