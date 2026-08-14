# Arogya Infrastructure Intelligence System (AIIS) - Project Measurements & Metrics

This document presents the complete storage breakdown, codebase measurements, data capacity metrics, and AI model parameters for the **Arogya Infrastructure Intelligence System (AIIS)** workspace after modular backend/frontend restructuring.

---

## 1. Directory Structure & Storage Breakdown

The project workspace is structured into a clean, industry-standard modular hierarchy:

```
aiis/
├── README.md                                   [Developer Onboarding & Architecture Guide]
├── PROJECT_MEASUREMENTS.md                     [Root Measurements & System Specs]
│
├── backend/                                    [Python Flask Server & ML Engine]
│   ├── app.py                                  (37.30 KB, 874 LOC)
│   ├── supabase_client.py                      (1.35 KB, 45 LOC)
│   ├── requirements.txt                        (0.24 KB, 13 LOC)
│   ├── .env / .env.example                     (0.45 KB)
│   ├── middleware/
│   │   ├── __init__.py                         (0.06 KB, 1 LOC)
│   │   └── auth.py                             (7.67 KB, 188 LOC)
│   └── model/
│       ├── model.pkl                           (92.33 KB - Binary ML Artifact)
│       └── train_model.py                      (1.12 KB, 40 LOC)
│
├── frontend/                                   [Web UI Presentation Layer]
│   ├── package.json                            (0.44 KB, 22 LOC)
│   ├── package-lock.json                       (6.05 KB, 180 LOC)
│   ├── tsconfig.json                           (0.35 KB, 20 LOC)
│   ├── src/
│   │   └── supabase.ts                         (0.52 KB, 15 LOC)
│   ├── static/
│   │   ├── css/style.css                       (Stylesheets)
│   │   ├── js/main.js                          (4.71 KB)
│   │   └── assets/
│   │       └── dashboard_bed_edit_1772250933665.webp (1,657.00 KB)
│   └── templates/                              [8 HTML Portal Views]
│       ├── admin_dashboard.html                (54.53 KB, 1,567 LOC)
│       ├── authority_dashboard.html            (105.03 KB, 2,731 LOC)
│       ├── hospital_dashboard.html             (56.94 KB, 1,617 LOC)
│       ├── hospital_details.html               (40.69 KB, 1,210 LOC)
│       ├── index.html                          (70.44 KB, 2,705 LOC)
│       ├── login.html                          (31.44 KB, 893 LOC)
│       ├── public_dashboard.html               (31.19 KB, 880 LOC)
│       └── register.html                       (29.42 KB, 818 LOC)
│
├── database/                                   [Database Schemas & Security Policies]
│   └── supabase_rls_policies.sql               (7.28 KB, 178 LOC)
│
├── data/                                       [Shared Operational Datasets]
│   └── hospitals.csv                           (8.88 KB, 37 lines)
│
├── scripts/                                    [Data Pipeline & Maintenance Utilities]
│   ├── convert_hospitals.py                    (4.93 KB, 70 LOC)
│   ├── generate_hospitals.py                   (1.11 KB, 28 LOC)
│   └── update_contacts.py                      (1.04 KB, 36 LOC)
│
└── docs/                                       [Documentation & Architecture Specs]
    └── Arogya_Infrastructure_Intelligence_System_AIIS.pdf (346.74 KB)
```

### Storage Measurements Summary
- **Total Project Size**: ~2.55 MB (2,605.20 KB)
- **Total Workspace Files**: 32 files across 9 directories
- **Largest Binary Assets**:
  - `dashboard_bed_edit_1772250933665.webp`: 1,657.00 KB
  - `Arogya_Infrastructure_Intelligence_System_AIIS.pdf`: 346.74 KB
  - `model.pkl` (Scikit-Learn Random Forest model): 92.33 KB

---

## 2. Codebase Line Count (LOC) Breakdown

| Language / File Type | File Count | Total Lines of Code (LOC) | Primary Purpose |
| :--- | :---: | :---: | :--- |
| **HTML (Jinja2 Templates)** | 8 | **12,421** | UI Dashboards (Public, Hospital Admin, State Authority, System Admin) |
| **Python (.py)** | 8 | **1,282** | Backend Flask API (`app.py`), Auth Middleware (`auth.py`), Utilities & Model Training |
| **JSON (.json)** | 3 | **222** | NPM configuration & TypeScript build config |
| **SQL (.sql)** | 1 | **178** | Supabase Row Level Security (RLS) policies & database tables schema |
| **TypeScript (.ts)** | 1 | **15** | Supabase client frontend bindings |
| **Configuration / Text** | 3 | **26** | Python dependencies (`requirements.txt`) & environment variables |
| **CSV Data** | 1 | **37** | Hospital infrastructure dataset (36 records) |
| **TOTAL** | **25 Code Files** | **14,174 LOC** | **Full-stack Predictive Public Health Grid** |

---

## 3. Data Infrastructure Capacity Measurements

- **Hospital Facilities Count**: **36 Healthcare Institutions**
- **Districts Covered (11 Districts)**:
  - *Bengaluru Urban, Bengaluru Rural, Mysuru, Belagavi, Dharwad, Dakshina Kannada, Kalaburagi, Davanagere, Ballari, Tumakuru, Shivamogga*
- **Infrastructure Resource Measurements**:
  - **Total Hospital Beds**: **21,526 Beds**
  - **Total ICU Beds**: **2,778 ICU Beds**
  - **Total Ventilator Units**: **1,581 Ventilators**
  - **Total Medical Staff (Doctors)**: **3,209 Doctors**
  - **Average Outpatient Wait Time**: **25.9 Minutes**

---

## 4. AI Strain Risk Index (SRI) Model Measurements

| Risk Classification Level | SRI Score Range | Operational Condition & Recommended Action |
| :--- | :---: | :--- |
| **Low Risk** 🟢 | **0 – 39** | Normal operational parameters. Standard resource monitoring. |
| **Medium Risk** 🟡 | **40 – 69** | Elevated OPD surge / rising bed utilization. Initiate pre-allocation of emergency supplies. |
| **High Risk** 🔴 | **70 – 100** | Impending overload (7–14 days foresight). Re-route non-critical admissions & alert regional grid. |

- **Algorithm**: `RandomForestRegressor` (100 Decision Trees, `n_estimators=100`, `random_state=42`)
- **Input Features**: `num_doctors`, `num_beds`, `avg_wait_time`, `rating`
- **Target Variable**: Hospital Strain & Capacity Score (`score`, 0-100)
- **Model Output Artifact**: [model.pkl](file:///c:/Users/ashii/OneDrive/Desktop/aiis/backend/model/model.pkl) (92.33 KB)
