# Arogya Infrastructure Intelligence System (AIIS) - Screenshots & Visual Gallery 📸

This document contains visual previews and screenshots captured from the live **AIIS** application.

---

## 1. Secure Login & Access Portal 🔐
> **URL**: `http://localhost:5000/login`

![Login Portal](docs/screenshots/login_portal.png)

- Multi-role login gateway (Public Citizen, Hospital Admin, State Authority, System Admin).
- Session authentication powered by Supabase & security middleware.

---

## 2. State Authority Early Warning Dashboard 🚨
> **URL**: `http://localhost:5000/authority_dashboard`

![State Authority Dashboard](docs/screenshots/authority_dashboard.png)

- **Strain Risk Index (SRI) Gauge**: Real-time regional risk score calculation.
- **Top 5 High-Risk Hospitals**: Early capacity overload warnings.
- **GIS Strain Heatmap & 7-Day Trend Chart**: AI forecasting with confidence bounds.
- **Automated Overload Alerts**: Triggered when bed occupancy exceeds 90% or OPD volume spikes.

---

## 3. Public Hospital Intelligence Portal (Grid View) 🏥
> **URL**: `http://localhost:5000/public`

![Public Citizen Portal Grid](docs/screenshots/public_portal_grid.png)

- Live search across 36 government medical institutions by name, city, or specialty.
- Real-time strain risk badges (**High Risk 🔴**, **Medium Risk 🟡**, **Low Risk 🟢**).
- Bed availability, doctor counts, and estimated outpatient wait times.

---

## 4. Interactive GIS Hospital Map View 🗺️
> **URL**: `http://localhost:5000/public` (Map View)

![Public Portal Map](docs/screenshots/public_portal_map.png)

- Interactive Leaflet map with color-coded markers matching facility risk status across Karnataka.

---

## 5. Victoria Hospital Facility Details View 🏥
> **URL**: `http://localhost:5000/hospital/1`

![Victoria Hospital Details](docs/screenshots/hospital_details.png)

- Facility operational breakdown (Total beds: 1,000 | Open beds: 272 | Active Doctors: 163).
- Individual AI Strain Score card (39/100 - Low Risk).
- Direct facility location map and contact details.
