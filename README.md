# BusinessOS — Business Command Centre

A responsive front-end prototype for the integrated Business Intelligence & Management Control Dashboard described in the supplied master prompt.

## Run locally
1. Install Node.js 20+.
2. In this folder run `npm install`.
3. Run `npm run dev`.
4. Open the local URL printed by Vite.

To build for deployment: `npm run build` (output is in `dist/`).

## Included
- Owner / CEO overview with KPI cards, revenue/profit trend, department scorecard and management alerts.
- Sales, Operations, Marketing, Finance, People, Efficiency, Branches, Budgets & Goals, Reports and AI Analyst sections.
- Responsive sidebar navigation, date-period selector, CSV export of displayed KPI cards, and demo AI question interaction.
- Fictional sample data clearly identified in the UI.

## Important: prototype, not a live MIS
The supplied master prompt is a discovery questionnaire and product specification, not a completed business profile. This implementation therefore uses fictional demonstration values and a front-end-only data model. It does **not** connect to Tally, Zoho, ERP, CRM, payroll, Google Sheets, email, WhatsApp, or any production database. The refresh action is illustrative, and the AI Analyst is a demo interaction—not an AI model.

Before production use, confirm the business profile, KPI definitions, source systems, user roles, branch structure, fiscal year, tax/accounting rules and refresh requirements. Then add:
- Backend API and PostgreSQL database (e.g. Supabase/Postgres).
- Authentication, role-based access control and audit logs.
- Validated imports/connectors, scheduled synchronisation and data-quality monitoring.
- Server-side KPI calculations, reconciliation and report generation.
- Secure AI access with row-level permissions and citations to source records.
- Automated tests, backups, monitoring and deployment configuration.

## Suggested production architecture
- Front end: React + TypeScript (this starter is vanilla JavaScript + Vite for easy local running).
- Backend/data: Supabase or a managed PostgreSQL service with server-side functions.
- Integrations: connector/API layer per source system; CSV/XLSX import as a fallback.
- Security: least-privilege RBAC, tenant isolation, MFA, encrypted secrets, audit trail.
