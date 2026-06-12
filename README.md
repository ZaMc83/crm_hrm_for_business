<p align="center">
   <img width="350" height="330" alt="image" src="https://github.com/user-attachments/assets/a9c1bd4b-1538-4378-81bd-a883175ac309" />
</p>

A self-hosted business platform — CRM, HRM, invoicing, agreements, documents, projects, file storage, and whiteboards in one workspace.

https://github.com/user-attachments/assets/8baaa7d3-4d8e-45ba-b769-73b3feabd58a

## Apps

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/crm.png" alt="CRM" /><br/>
      <b>CRM</b> — Pipeline, contacts, companies, deals, leads, forecasting, saved views, web-to-lead forms
    </td>
    <td width="50%">
      <img src="docs/screenshots/hr.png" alt="HR" /><br/>
      <b>HRM</b> — Employees, departments, org chart, leave management, attendance
    </td>
  </tr>
  <tr>
    <td>
      <img src="docs/screenshots/projects.png" alt="Work" /><br/>
      <b>Work</b> — Projects, tasks, time tracking, billing, reports, budgets
    </td>
    <td>
      <img src="docs/screenshots/calendar.png" alt="Calendar" /><br/>
      <b>Calendar</b> — Month/week/day/year/agenda views with Google Calendar sync
    </td>
  </tr>
  <tr>
    <td>
      <img src="docs/screenshots/invoices.png" alt="Invoices" /><br/>
      <b>Invoices</b> — Invoice creation, recurring billing, templates, payment tracking
    </td>
    <td>
      <img src="docs/screenshots/sign.png" alt="Agreements" /><br/>
      <b>Agreements</b> — PDF contracts with e-signatures, templates, counterparty linking, sequential signing, audit trail, reminders
    </td>
  </tr>
  <tr>
    <td>
      <img src="docs/screenshots/drive.png" alt="Drive" /><br/>
      <b>Drive</b> — File storage with versioning, sharing, comments, activity log, password-protected links
    </td>
    <td>
      <img src="docs/screenshots/write.png" alt="Write" /><br/>
      <b>Write</b> — Rich text editor with cover images, comments, templates
    </td>
  </tr>
  <tr>
    <td>
      <img src="docs/screenshots/system.png" alt="System" /><br/>
      <b>System</b> — CPU/memory/disk monitoring, email settings, role-based app permissions
    </td>
  </tr>
</table>

Also includes **Draw** — an Excalidraw-based canvas with PDF export, image insertion, and presentation mode.

**Data import.** It ships with an Odoo importer (Settings → Data import) that ingests `res.partner`, `crm.lead`, and CRM activity CSV exports — mapping companies, contacts, leads, deals, and activities in one pass, with per-row validation and a skipped-row report.

## Tech stack

- **Frontend**: React, TypeScript, Vite, TanStack Query, Zustand
- **Backend**: Express, TypeScript, Drizzle ORM, PostgreSQL
- **Infrastructure**: Docker, Redis, BullMQ

## Quick start (Docker)

**macOS / Linux:**
```bash
git clone https://github.com/ZaMc83/crm_hrm_for_business.git
cd crm_hrm_for_business
chmod +x setup.sh
./setup.sh
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/ZaMc83/crm_hrm_for_business.git
cd crm_hrm_for_business
powershell -ExecutionPolicy Bypass -File setup.ps1
```

This will generate secrets, start PostgreSQL, Redis, and Harbor, and wait for the service to be healthy. Then open **http://localhost:3001** and create your admin account.

## Manual Docker setup

```bash
git clone https://github.com/ZaMc83/crm_hrm_for_business.git
cd crm_hrm_for_business
docker compose -f docker-compose.production.yml up -d
```

Secrets are auto-generated on first run. To pin a specific version: `IMAGE_TAG=<version> docker compose -f docker-compose.production.yml up -d`

## HTTPS with Caddy (optional)

```bash
echo 'Harbor_DOMAIN=Harbor.yourdomain.com' >> .env
docker compose -f docker-compose.production.yml -f docker-compose.https.yml up -d
```

Point your domain's DNS A record to your server's IP. Caddy obtains and renews Let's Encrypt certificates automatically. Ports 80 and 443 must be open.

## Development setup

```bash
docker compose up -d          # start PostgreSQL and Redis
npm install
cp .env.example .env          # then edit .env (see below)
npm run dev
```

- Client: http://localhost:5180
- Server: http://localhost:3001

`.env` values for local dev:
```
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/Harbor
CLIENT_PUBLIC_URL=http://localhost:5180
CORS_ORIGINS=http://localhost:5180,http://localhost:3001
```

Generate the required secrets:
```bash
openssl rand -hex 32   # → JWT_SECRET
openssl rand -hex 32   # → JWT_REFRESH_SECRET
openssl rand -hex 32   # → TOKEN_ENCRYPTION_KEY
```

## API documentation

- **Raw spec:** `http://localhost:3001/api/v1/openapi.json`
- **Interactive reference** (Scalar): `http://localhost:3001/api/v1/reference`

## Environment variables

### Required

| Variable | Description |
|----------|-------------|
| `JWT_SECRET` | JWT signing key. Min 32 chars. |
| `JWT_REFRESH_SECRET` | Refresh-token signing key. Min 32 chars. |
| `TOKEN_ENCRYPTION_KEY` | 64-char hex string to encrypt OAuth tokens at rest. |

> The setup scripts generate all three automatically. You only need to set them manually outside Docker.

### Networking & database

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `postgresql://postgres:postgres@localhost:5432/Harbor` | PostgreSQL connection string |
| `POSTGRES_PASSWORD` | `Harbor` | Postgres password for the bundled Docker compose |
| `REDIS_URL` | *(unset)* | Required only for the Google sync background worker |
| `PORT` | `3001` | Server port |
| `SERVER_PUBLIC_URL` | `http://localhost:3001` | Publicly reachable API URL |
| `CLIENT_PUBLIC_URL` | `http://localhost:5180` in dev | Publicly reachable web app URL |
| `CORS_ORIGINS` | *(derived from `CLIENT_PUBLIC_URL`)* | Comma-separated allowed origins |
| `DISABLE_PUBLIC_SIGNUP` | `true` | Set to `false` to allow open self-registration |

### Optional integrations

| Variable | Needed for |
|----------|-----------|
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` / `SMTP_FROM` | Outgoing email |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` / `GOOGLE_REDIRECT_URI` | Google OAuth (Calendar, Gmail, Drive) |

### What needs what

| Feature | Requires |
|---------|----------|
| CRM, HRM, Work, Invoices, Agreements, Drive, Write, Draw, Calendar (local) | Nothing extra |
| Password-reset / invitation / reminder emails | SMTP |
| Google Calendar sync, Gmail in CRM, Google Drive | Google OAuth |
| Background Google sync worker | Redis + Google OAuth |

## SMTP setup

Common providers:

```env
# Gmail (App Password required)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=you@yourdomain.com
SMTP_PASS=your-16-char-app-password
SMTP_FROM=Harbor <you@yourdomain.com>

# SendGrid
SMTP_HOST=smtp.sendgrid.net
SMTP_PORT=587
SMTP_USER=apikey
SMTP_PASS=SG.your-api-key
SMTP_FROM=Harbor <noreply@yourdomain.com>

# Resend
SMTP_HOST=smtp.resend.com
SMTP_PORT=587
SMTP_USER=resend
SMTP_PASS=re_your-api-key
SMTP_FROM=Harbor <noreply@yourdomain.com>
```

Verify with **Settings → System → Send test email**.

## Google integration

1. Create an OAuth 2.0 client in [Google Cloud Console](https://console.cloud.google.com), enabling the Gmail, Calendar, and Drive APIs.
2. Set the redirect URI to `https://your-Harbor-domain/api/v1/auth/google/callback`.
3. Add to `.env`:

```env
GOOGLE_CLIENT_ID=xxxxxxxxxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=GOCSPX-xxxxxxxxxxxxxxx
```

Each user connects their own Google account via **Settings → Integrations**. Tokens are encrypted at rest with `TOKEN_ENCRYPTION_KEY`.

## Troubleshooting

**"network ... not found"**
```bash
docker compose -f docker-compose.production.yml down
docker compose -f docker-compose.production.yml up -d
```

**Port 3001 in use** — set `PORT=3002` in `.env`.

**Update**
```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

**Reset everything**
```bash
docker compose -f docker-compose.production.yml down -v
docker compose -f docker-compose.production.yml up -d
```

## System requirements

- 2 GB RAM (4 GB recommended), 1 vCPU, 10 GB disk
- Docker 20+ with Compose plugin

Supports amd64 and arm64 (including Apple Silicon and AWS Graviton). Windows requires WSL2 + Docker Desktop.

## License

[GNU Affero General Public License v3.0](LICENSE)
