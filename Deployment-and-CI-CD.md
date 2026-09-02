# 🚀 Deployment & CI/CD Pipeline

The Laxmi Enterprise platform employs automated continuous integration and deployment pipelines to ensure code reliability and global availability.

---

## 🌐 Free-Forever Production Architecture

```mermaid
flowchart LR
    Dev["Developer Git Push"] --> Husky["Local Husky Pre-Push Gate
(Build & Tests)"]
    Husky --> GitHub["GitHub Repository
(visionloop-org/LaxmiEnterprise)"]
    GitHub --> Action["GitHub Actions Workflow
(.github/workflows/deploy.yml)"]
    Action --> Build["Build Vite Admin & Supervisor Apps"]
    Build --> Pages["Deploy to GitHub Pages CDN
(Global HTTPS)"]
    Pages --> Live["Live Users Worldwide"]
```

---

## 🛡️ Pre-Push Quality Gate

To enforce code quality and prevent broken code from ever reaching production, a mandatory Git pre-push hook is installed at `.husky/pre-push`:

```bash
#!/bin/sh
# 1. Build all workspaces to verify zero syntax/compilation errors
npm run build --workspaces

# 2. Run shared package unit tests
npm run test:gsheets --workspace=packages/shared
npm run test:utils --workspace=packages/shared
```

If any app fails to build or any test fails, the push is **aborted automatically**.

---

## ⚙️ Environment Variables

Both `apps/admin` and `apps/supervisor` configure the live Google Sheets Web App endpoint:

```env
# .env
VITE_GOOGLE_SHEETS_WEBAPP_URL=https://script.google.com/macros/s/AKfycbwVjlUPjX59Oy5G7nruqE_5iR5iKy0mevyHZuA0r_twa3UCx0Jc2QkYtMaWBjIwRNx4/exec
VITE_GOOGLE_SHEET_ID=1VHvHCOzwzMhkG5K4NfE8BHNF-KGzgG4IVedN-Jr4tCI
VITE_GOOGLE_SHEET_URL=https://docs.google.com/spreadsheets/d/1VHvHCOzwzMhkG5K4NfE8BHNF-KGzgG4IVedN-Jr4tCI/edit
```
