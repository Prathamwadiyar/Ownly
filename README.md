# OWNLY — Intelligent Privacy & Data Governance Platform

**Your Data. Your Rights. Your Control.**

OWNLY is a privacy governance platform built for **CodeBharat 2.0 (PS 6 — The Consent Paradox)** that makes personal data **transparent, traceable, and controllable** across connected applications and storage layers.

---

## Screenshots

### Interactive Sky-Tear Landing Page
![OWNLY Hero Sky Tear](docs/images/01-hero-sky-tear.jpg)
![OWNLY Features Showcase](docs/images/02-features-showcase.jpg)
![OWNLY Night Band CTA](docs/images/03-night-band-cta.jpg)

### Unified Governance Console
![OWNLY Dashboard Overview](docs/images/04-dashboard-overview.png)
![OWNLY Privacy X-Ray Graph](docs/images/05-privacy-xray-graph.png)
![OWNLY Personal Digital Footprint Intelligence](docs/images/06-footprint-intelligence.jpg)

---

## Key Features

1. **Consent Management Engine** — Granular, field-level and purpose-specific consent (`granted` / `withdrawn` / `not_granted` / `expired`) with backend enforcement (`checkConsent`) and SHA-256 audit logging.
2. **Privacy X-Ray** — Interactive React Flow data-footprint graph (`Data Subject → Field → Storage`), category breakdown, and **Personal Digital Footprint Intelligence** with one-click **Revoke** controls.
3. **Privacy Time Machine** — Chronological, SHA-256 hash-chained audit timeline of every collection, access, consent change, and erasure event.
4. **Consent Simulator** — Read-only impact preview showing which app features break or remain unaffected before confirming a permission withdrawal.
5. **Privacy Shadow Detector** — Compares instrumented operations against registered fields and purposes with configurable `Monitor`, `Alert`, and `Block` modes.
6. **Privacy Canary** — Python-powered anomaly detection (`BULK_DATA_ACCESS`, `LARGE_DATA_EXPORT`, `RESTRICTED_FIELD_ACCESS`) with real-time Socket.IO alerts and downloadable incident report drafts.
7. **Cross-Storage Erasure Engine** — Orchestrated deletion across PostgreSQL and Object Storage (MinIO/S3) with independent verification and downloadable **Erasure Certificates**.

---

## Tech Stack

- **Frontend:** React, Vite, Tailwind CSS, React Router, Recharts, React Flow, Motion, Firebase Auth (Google + Email/Password)
- **Backend:** Node.js, Express, Socket.IO, PostgreSQL (`pg`), JWT + HTTP-only refresh token rotation, Nodemailer
- **Detection Engine:** Python 3 (`detection-engine/detectors/canary_detector.py`)
- **Infrastructure:** Docker Compose (PostgreSQL 16 + MinIO)

---

## Quick Start

### 1. Start Backend
```powershell
cd backend
npm install
npm run dev
```
*(Runs on `http://localhost:4000` with automatic synthetic demo fallback if PostgreSQL is offline. To use PostgreSQL + MinIO, run `docker compose up -d` at the repo root and `npm run migrate` in `backend/`.)*

### 2. Start Frontend
```powershell
cd frontend
npm install
npm run dev
```
- **Landing Page:** `http://localhost:5173/`
- **Governance Console:** `http://localhost:5173/console.html`
