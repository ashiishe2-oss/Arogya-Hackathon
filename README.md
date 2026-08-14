# Arogya Infrastructure Intelligence System (AIIS) 🏥⚡

> **Predictive Public Hospital Capacity & Infrastructure Early Warning Framework for India**

AIIS forecasts hospital infrastructure strain and capacity overload **7–14 days in advance** by synthesizing bed occupancy velocities, outpatient growth trends, surveillance alerts, and weather surges into a unified **Strain Risk Index (SRI)**.

---

## 🌟 Developer Quick-Start Guide (1-Minute Overview)

### Directory Architecture

The repository is organized into a clean **Backend vs. Frontend** modular architecture:

```
aiis/
├── README.md                   ← [Developer Onboarding & Architecture Guide]
├── SCREENSHOTS.md              ← [Live Web App Visual Screenshots & UI Gallery]
├── PROJECT_MEASUREMENTS.md     ← [Storage, Line Counts & Dataset Capacity Metrics]
│
├── backend/                    ← 🐍 PYTHON FLASK SERVICE & ML ENGINE
│   ├── app.py                  │   - Main API Gateway & Flask Server
│   ├── supabase_client.py      │   - Supabase Database Integration
│   ├── requirements.txt        │   - Python Backend Dependencies
│   ├── .env / .env.example     │   - Environment Variables & Secrets
│   ├── middleware/             │   - Auth & Session Security Middleware (auth.py)
│   └── model/                  │   - ML Training Pipeline (train_model.py, model.pkl)
│
├── frontend/                   ← 🎨 WEB UI PRESENTATION LAYER
│   ├── templates/              │   - 8 Jinja2 HTML Dashboard Views (Admin, Authority, Public)
│   ├── static/                 │   - CSS stylesheets, JS scripts, images & visual assets
│   ├── src/                    │   - TypeScript Supabase client bindings (supabase.ts)
│   ├── package.json            │   - Frontend JS package management
│   └── tsconfig.json           │   - TypeScript configuration
│
├── database/                   ← 🗄️ DATABASE INFRASTRUCTURE
│   └── supabase_rls_policies.sql │   - PostgreSQL schema & Row-Level Security (RLS) policies
│
├── data/                       ← 📊 SHARED OPERATIONAL DATASETS
│   └── hospitals.csv           │   - 36-Hospital Infrastructure dataset
│
├── scripts/                    ← ⚙️ DATA PIPELINE AUTOMATION
│   ├── convert_hospitals.py    │   - Raw data transformation script
│   ├── generate_hospitals.py   │   - Synthetic metric generator
│   └── update_contacts.py      │   - Contact details generator
│
└── docs/                       ← 📜 ARCHITECTURE WHITEPAPERS
    └── Arogya_Infrastructure_Intelligence_System_AIIS.pdf
```

---

## 🚀 How to Run the Project locally

### Prerequisites
- Python 3.9+
- Node.js (optional, for frontend TS bindings)

### Step 1: Install Backend Dependencies
```bash
cd backend
pip install -r requirements.txt
```

### Step 2: Configure Environment Variables
Copy `.env.example` to `.env` inside `backend/`:
```bash
cp .env.example .env
```

### Step 3: Run the Server
```bash
python app.py
```
*Access the web portals at:* `http://localhost:5000`

---

## 🧠 System Architecture & Component Roles

```
 ┌─────────────────────────────────────────────────────────────┐
 │                     Public Health Data                      │
 │      (Beds, Doctor Staffing, Outpatient Wait Times)         │
 └──────────────────────────────┬──────────────────────────────┘
                                │
                                ▼
 ┌─────────────────────────────────────────────────────────────┐
 │               scripts/ Data Engineering Pipeline            │
 │               (Generates & updates data/hospitals.csv)      │
 └──────────────────────────────┬──────────────────────────────┘
                                │
                                ▼
 ┌─────────────────────────────────────────────────────────────┐
 │             backend/model/ Random Forest Engine             │
 │         (Feature Scoring & Strain Risk Index SRI)           │
 └──────────────────────────────┬──────────────────────────────┘
                                │
                                ▼
 ┌─────────────────────────────────────────────────────────────┐
 │              backend/app.py (Flask REST API)                │
 │         (Protected routes with middleware/auth.py)          │
 └──────────────────────────────┬──────────────────────────────┘
                                │
                                ▼
 ┌─────────────────────────────────────────────────────────────┐
 │            frontend/templates/ Jinja2 Dashboards            │
 │     (Public View, Hospital Admin, State Authority, Admin)   │
 └─────────────────────────────────────────────────────────────┘
```

---

## ⚡ Strain Risk Index (SRI) Metrics

AIIS classifies hospital strain into three actionable warning bands:

| Level | SRI Range | Meaning & Action |
| :--- | :---: | :--- |
| **Low Risk** 🟢 | `0 – 39` | Normal operations. Standard resource monitoring. |
| **Medium Risk** 🟡 | `40 – 69` | OPD acceleration. Pre-allocate emergency medicines & staff. |
| **High Risk** 🔴 | `70 – 100` | Impending overload (7–14 days foresight). Re-route non-critical admissions. |

---

## 👥 Role-Based Access Control (RBAC)

The system enforces role-based access via `backend/middleware/auth.py`:
- `public`: Access public dashboard & non-sensitive stats.
- `hospital_admin`: Manage capacity, doctor shifts, bed updates for assigned facility.
- `state_official`: Regional analytics, district overload warnings, SRI heatmaps.
- `system_admin`: Full platform administration & user management.

---

## 📄 Documentation Links
- Detailed storage, line counts, and data measurements: [PROJECT_MEASUREMENTS.md](file:///c:/Users/ashii/OneDrive/Desktop/aiis/PROJECT_MEASUREMENTS.md)
- System Architecture PDF: [Arogya_Infrastructure_Intelligence_System_AIIS.pdf](file:///c:/Users/ashii/OneDrive/Desktop/aiis/docs/Arogya_Infrastructure_Intelligence_System_AIIS.pdf)
- Database Security Policies: [supabase_rls_policies.sql](file:///c:/Users/ashii/OneDrive/Desktop/aiis/database/supabase_rls_policies.sql)
