# BadNorth‑Planner

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-1d4ed8?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-9333ea?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-4f46e5?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-16a34a?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

**BadNorth‑Planner** is a modern, extensible project management and scheduling tool designed for teams that need a lightweight, yet powerful, solution to plan, track, and deliver complex initiatives. Built with a focus on usability, flexibility, and developer friendliness, it offers a web‑based UI, a robust RESTful API, and a set of command‑line utilities that can be integrated into existing CI/CD pipelines or automated workflows.

> **Why BadNorth‑Planner?**
> The name reflects our commitment to breaking the conventional “north‑star” approach to planning: instead of forcing teams into rigid templates, we give them a clean slate that adapts to their own processes, cultures, and tooling ecosystem.

---

## Overview

BadNorth‑Planner is a full‑stack application written in **TypeScript** (frontend), **Node.js** (backend), and **PostgreSQL** (data store). It follows a modular architecture that separates concerns between:

- **Presentation Layer** – a responsive SPA built with React and Material‑UI.
- **API Layer** – an Express.js server exposing GraphQL endpoints for fine‑grained access control.
- **Business Logic Layer** – pure TypeScript services that enforce rules, calculate metrics, and orchestrate background jobs.
- **Data Persistence Layer** – a set of TypeORM entities that map to PostgreSQL tables, with migrations managed via TypeORM CLI.

The project is designed to be **deploy‑ready** for Docker, Kubernetes, and serverless environments. It includes:

- Automatic JWT‑based authentication with support for SSO via OAuth2 (Google, Azure AD, GitHub).
- Role‑based permissions (Admin, Project Manager, Developer, Viewer).
- Real‑time updates via WebSocket (Socket.io) for live task status changes.
- Export/Import of project data in JSON and CSV formats.
- Integration hooks for Slack, Microsoft Teams, and email notifications.

---

## Key Features

- **Dynamic Project Templates** – Create reusable templates that define default phases, task types, and workflows. Templates can be shared across teams or kept private.
- **Advanced Dependency Graph** – Visualize and manage complex task dependencies (predecessors, successors, blockers). The UI supports drag‑and‑drop re‑ordering with automatic critical path recalculation.
- **Resource Allocation & Utilization** – Assign team members, set availability windows, and view utilization heatmaps. The system warns about over‑allocations and suggests rebalancing.
- **Milestone & Release Planning** – Define milestones, attach tasks, and generate release notes automatically from completed tasks.
- **Time Tracking & Reporting** – Track time spent per task, generate burndown charts, velocity reports, and custom KPI dashboards.
- **Custom Workflows** – Define state machines for task lifecycles. Each state can have custom entry/exit actions, notifications, and required approvals.
- **Audit Trail** – Every change is logged with timestamp, user, and diff snapshot. The audit log can be exported for compliance.
- **Extensible Plugin System** – Add new features via npm packages that plug into the API or UI. Plugins are sandboxed and can declare routes, GraphQL types, or React components.
- **Multi‑Tenant Support** – Each organization is isolated at the database level. Data is partitioned by tenant ID, ensuring strict separation.
- **Offline Mode** – The web app caches data locally (IndexedDB) and syncs when connectivity returns.
- **Localization** – Built‑in i18n support. Add new language packs by dropping JSON files into `public/locales`.

---

## Configuration

BadNorth‑Planner relies on environment variables for configuration. The following table lists all required and optional variables. You can create a `.env` file at the project root for local development.

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `PORT` | HTTP port for the server | `3000` | No |
| `DATABASE_URL` | PostgreSQL connection string | `postgres://user:pass@localhost:5432/badnorth` | Yes |
| `JWT_SECRET` | Secret key for JWT signing | *none* | Yes |
| `JWT_EXPIRES_IN` | Token lifetime | `1h` | No |
| `OAUTH_GOOGLE_CLIENT_ID` | Google OAuth client ID | *none* | No |
| `OAUTH_GOOGLE_CLIENT_SECRET` | Google OAuth client secret | *none* | No |
| `OAUTH_GITHUB_CLIENT_ID` | GitHub OAuth client ID | *none* | No |
| `OAUTH_GITHUB_CLIENT_SECRET` | GitHub OAuth client secret | *none* | No |
| `SLACK_WEBHOOK_URL` | Incoming webhook for notifications | *none* | No |
| `MAIL_HOST` | SMTP host | `localhost` | No |
| `MAIL_PORT` | SMTP port | `587` | No |
| `MAIL_USER` | SMTP username | *none* | No |
| `MAIL_PASS` | SMTP password | *none* | No |
| `NODE_ENV` | Application mode (`development`, `production`, `test`) | `development` | No |
| `LOG_LEVEL` | Logging verbosity (`debug`, `info`, `warn`, `error`) | `info` | No |

### Loading Configuration

The application uses the `dotenv` package to load `.env` files automatically. In production, you should provide environment variables directly via your container orchestration system or cloud provider.

### Database Migrations

Run migrations with:

```bash
npm run migration:run
```

To generate a new migration after changing the schema:

```bash
npm run migration:generate -- --name <migration_name>
```

---

## Usage

Below is a step‑by‑step guide to getting BadNorth‑Planner up and running locally. The same steps apply to Docker deployments with minor adjustments.

### 1. Prerequisites

- **Node.js** v20.x or later
- **npm** v10.x or later
- **PostgreSQL** 15.x or later
- **Git**

### 2. Clone the Repository

```bash
git clone https://github.com/BadNorth/BadNorth-Planner.git
cd BadNorth-Planner
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Set Up the Database

Create a new database and user:

```sql
CREATE USER badnorth WITH ENCRYPTED PASSWORD 'your_password';
CREATE DATABASE badnorth OWNER badnorth;
```

Populate the schema:

```bash
npm run migration:run
```

### 5. Configure Environment Variables

Create a `.env` file:

```bash
cp .env.example .env
```

Edit `.env` with your actual values (e.g., database credentials, JWT secret).

### 6. Start the Server

```bash
npm run dev
```

The server will be available at `http://localhost:3000`. The frontend is served from the same host, so you can access the UI directly.

### 7. Seed Initial Data (Optional)

To create a default admin user and sample project:

```bash
npm run seed
```

The console will output the credentials for the admin account.

### 8. API Documentation

OpenAPI documentation is available at `http://localhost:3000/api-docs`. GraphQL playground can be accessed at `http://localhost:3000/graphql`.

### 9. Running Tests

```bash
npm test
```

Integration tests are located in `tests/integration` and require a separate test database.

### 10. Production Build

For a production build:

```bash
npm run build
npm run start
```

The `build` script compiles both the frontend and backend, and the `start` script runs the compiled Node.js server.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **Server crashes on startup** | Missing environment variable (e.g., `JWT_SECRET`) | Verify `.env` file contains all required variables. |
| **Database connection errors** | Incorrect `DATABASE_URL` or PostgreSQL not running | Ensure PostgreSQL is running and the URL is correct. |
| **Frontend fails to load** | CORS misconfiguration | Check that the backend allows origins from `http://localhost:3000`. |
| **WebSocket disconnects** | Network issue or server restart | Verify that the server is running and the client has the correct WebSocket endpoint. |
| **OAuth login fails** | Client ID/secret mismatch | Double‑check OAuth credentials and redirect URIs in provider dashboard. |
| **Time‑tracking data missing** | Incorrect time zone setting | Set `TZ` environment variable or adjust client time zone. |
| **Audit logs not appearing** | Logging level set to `error` | Change `LOG_LEVEL` to `debug` or `info`. |

If you encounter issues not covered here, consult the logs (`logs/` directory) and consider raising a detailed issue on GitHub.

---
