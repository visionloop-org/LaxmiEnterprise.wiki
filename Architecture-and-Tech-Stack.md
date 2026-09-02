# 🏗️ Architecture & Technology Stack

The Laxmi Enterprise platform is engineered as a **100% serverless, zero-maintenance system** deployed globally via GitHub Pages with Google Sheets serving as the live transactional cloud database.

---

## 📐 System Architecture Diagram

```mermaid
flowchart TB
    subgraph ClientLayer["Frontend Client Layer (GitHub Pages)"]
        A["Supervisor Tablet PWA
(apps/supervisor)"]
        B["Admin Operations Portal
(apps/admin)"]
        C["Shared Core Library
(packages/shared)"]
    end

    subgraph StateLayer["Offline-First State Layer"]
        D["Local Storage Engine
(Instant Zero-Latency Read/Write)"]
        E["React Query v5 Cache
(Optimistic Updates & Query Deduplication)"]
    end

    subgraph CloudLayer["Google Cloud Serverless Infrastructure"]
        F["Google Apps Script REST API
(Code.gs Web App Endpoint)"]
        G["Google Spreadsheet Database
(15 Specialized Sheets)"]
        H["Google Drive Cloud Storage
(Root Backup Folder ID: 17ZL1U...)"]
    end

    A <--> C
    B <--> C
    C <--> E
    E <--> D
    C <-->|"HTTPS REST
(GET / POST JSON)"| F
    F <--> G
    F <--> H
```

---

## 🛠️ Technology Stack

| Layer | Technology | Version | Purpose |
| :--- | :--- | :---: | :--- |
| **Frontend Framework** | React | 19.x | High-performance reactive user interface. |
| **Build & Bundler** | Vite | 8.x | Ultra-fast HMR and minified ESM bundle generation. |
| **State Management** | TanStack Query | 5.x | Server-state caching, automatic refetching, and offline mutations. |
| **Database** | Google Sheets | Cloud | Real-time tabular database with 15 synchronized sheets. |
| **API Middleware** | Google Apps Script | V8 Engine | Serverless REST API with OAuth 2.0 access control. |
| **Cloud Storage** | Google Drive | Cloud | Automated PDF shift backups and contractor billing sheets. |
| **Hosting & CDN** | GitHub Pages | Global CDN | Free-forever high-availability global static hosting. |
| **Quality & CI/CD** | Husky + GitHub Actions | Latest | Automated pre-push compilation gates and deployment pipelines. |

---

## 📦 Monorepo Architecture

```
d:\VisionLoop\Projects\LaxmiEnterprise\
├── apps/
│   ├── admin/              # Admin Portal (Workforce, Wages, Fleet, Approvals)
│   │   ├── src/components/ # Modular components (<150 lines each)
│   │   └── .env            # Configured with live Web App URL
│   └── supervisor/         # Supervisor Tablet App (Field Attendance, Vehicles)
│       ├── src/components/ # Touch-optimized tablet components
│       └── .env            # Configured with live Web App URL
├── packages/
│   └── shared/             # Reusable Core Domain Services & UI
│       ├── components/     # StatusBadge, GoogleSheetsSyncModal, ErrorBoundary
│       ├── hooks/          # useEmployees, useVehicles, useTrips, useRates
│       ├── services/       # googleSheetsService, authService, restServices
│       └── utils/          # requestId, calculation helpers, formatters
├── google-sheets/          # Cloud Backend
│   ├── Code.gs             # Apps Script REST API & Database Setup Code
│   ├── README.md           # Deployment records and setup documentation
│   └── SHEET_STRUCTURE.md  # Column-by-column schema specifications
└── .husky/                 # Pre-push compilation and test verification hooks
```
