# DevMetrics Project Walkthrough

## 1. What DevMetrics Is

DevMetrics is an engineering workflow intelligence platform. It connects with GitHub, imports repository activity, and turns commits, pull requests, reviews, issues, and engineering team behavior into dashboards, DORA metrics, alerts, analytics, and AI-assisted recommendations.

The main goal is to help engineering teams understand:

- Delivery speed
- Deployment risk
- Pull-request bottlenecks
- Review workload
- Team activity
- Developer contribution patterns
- Bus-factor risk
- Repository health
- Sprint and historical trends

The workspace contains two implementations:

- A legacy Express/SQLite application in `frontend/` and `backend/`
- The current Turborepo/Next.js/NestJS implementation in `devmetrics-monorepo/`

This walkthrough primarily describes the monorepo implementation, because it contains the more complete authentication, database, GitHub integration, AI, analytics, CI/CD, and deployment setup.

---

## 2. Repository Layout

```text
developer metrics/
├── README.md                         # Legacy project overview
├── PROJECT_WALKTHROUGH.md            # This walkthrough
├── package.json                      # Legacy root scripts
├── frontend/                         # Legacy React/Vite application
├── backend/                          # Legacy Express/SQLite application
├── devmetrics-monorepo/              # Current full-stack implementation
    ├── apps/
    │   ├── web/                      # Next.js frontend
    │   ├── api/                      # NestJS backend
    │   └── docs/                     # Next.js documentation app
    ├── packages/
    │   ├── ui/                       # Shared UI package
    │   ├── eslint-config/            # Shared ESLint configuration
    │   └── typescript-config/        # Shared TypeScript configuration
    ├── env.template                  # Production environment template
    ├── package.json                  # Turborepo scripts and workspaces
    └── turbo.json                    # Turborepo task configuration
├── .github/workflows/deploy.yml     # Build and Vercel deployment pipeline
└── render.yaml                      # Render API service configuration
```

### Current Monorepo Applications

#### `apps/web`

The web application is built with Next.js and contains:

- Landing and marketing pages
- Login and signup flows
- Supabase authentication callbacks
- Executive dashboard
- Engineering team view
- Review analytics
- Repository integration status
- Activity and platform status pages
- Integration management pages

The default local URL is:

```text
http://localhost:3000
```

#### `apps/api`

The API is built with NestJS and is mounted under:

```text
/api/v1
```

It contains the metrics, synchronization, integration, AI, analytics, team, pull-request, insight, webhook, and activity services.

The default local URL is:

```text
http://localhost:4000
```

Swagger documentation is available at:

```text
http://localhost:4000/api/docs
```

#### `apps/docs`

A separate Next.js application intended for project documentation.

#### `packages/ui`

A shared React component package that can be consumed by applications in the monorepo.

---

## 3. Technology Stack

### Frontend

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS
- Supabase SSR
- TanStack Query
- Zustand
- Axios
- Framer Motion
- Recharts
- Three.js
- Radix UI
- Lucide React

### Backend

- NestJS 11
- TypeScript
- Prisma
- PostgreSQL
- Supabase
- Passport JWT
- Swagger/OpenAPI
- Google Gemini API
- Octokit and GitHub REST API
- Nest Schedule
- Nest Throttler

### Infrastructure and Tooling

- Turborepo
- npm workspaces
- GitHub Actions
- Render for API deployment
- Vercel for web deployment
- Supabase for authentication and PostgreSQL hosting
- Docker-compatible API setup

---

## 4. Main Product Workflow

## Step 1: User Registration or Login

Users authenticate through Supabase.

The web application supports:

- Email/password signup
- Email/password login
- GitHub OAuth login
- Email confirmation callbacks
- Session persistence
- Sign-out behavior

Authentication callbacks are handled by Next.js routes under:

```text
app/api/auth/
```

The backend also supports JWT validation using Supabase JWT settings.

## Step 2: Connect GitHub

After signing in, the user initiates the GitHub integration.

The frontend sends a request similar to:

```text
/api/v1/integrations/github/auth?userId=<user-id>
```

The backend:

1. Generates a signed state value.
2. Redirects the user to GitHub OAuth.
3. Requests the GitHub access token.
4. Retrieves the GitHub profile.
5. Creates or updates the local user.
6. Stores the GitHub integration and access token.
7. Redirects the user back to the frontend.

The OAuth callback is available at:

```text
/api/v1/integrations/github/callback
```

A GitHub integration is required before repository synchronization can provide complete metrics.

## Step 3: Import Repositories

When GitHub is connected, the API can retrieve and store repositories associated with the user.

Each repository contains:

- Name
- URL
- GitHub integration type
- GitHub repository ID
- Team assignment
- Sync status
- Last synchronization time

The repository synchronization process imports:

- Repositories
- Pull requests
- Commits
- Reviews
- Review comments
- Requested reviewers
- Issues
- Team members

## Step 4: Synchronize Engineering Activity

Synchronization can be initiated manually or by GitHub webhooks.

GitHub webhook events are accepted by:

```text
POST /api/v1/webhooks/github
```

When a supported event arrives, the API locates the connected GitHub integration and starts an asynchronous synchronization job.

The system stores activity in PostgreSQL through Prisma. Existing records are updated rather than blindly duplicated.

## Step 5: Generate Metrics

The API transforms imported GitHub records into engineering metrics.

### Executive Metrics

The executive metrics endpoint calculates:

- Deployment frequency
- Lead time
- Cycle time
- Pull-request throughput
- Development health
- Repository-level status
- Engineering performance classifications

### Pull-Request Metrics

Pull requests are classified by age and status.

Examples of freshness categories include:

- Fresh
- Aging
- Stale
- Merged
- Closed

### Review Metrics

Review analytics can include:

- Review counts
- Comment counts
- First-review time
- Pull requests waiting for review
- Most active reviewers
- Aging pull requests

### Team Metrics

Team calculations include:

- Commits per developer
- Pull requests per developer
- Reviews given
- Review comments
- Team contribution patterns
- Developer leaderboard rankings

### Repository Metrics

Repository analytics can include:

- Commit count
- Pull-request count
- Open pull requests
- Review activity
- Repository health
- Recent synchronization status

## Step 6: Generate AI Insights

Google Gemini is used to produce insights from repository and team data.

The insight engine evaluates:

- Aging pull requests
- Bus-factor risks
- Commit concentration
- Review bottlenecks
- Repository architecture signals
- Testing and documentation risks
- Security and dependency concerns
- Maintainer workload

AI-backed capabilities include:

- Repository coaching
- Generated insight summaries
- Refactor suggestions
- Pull-request summaries
- Repository health analysis
- Actionable recommendations

The `GEMINI_API_KEY` is required for these features.

## Step 7: Present the Data

The frontend visualizes the metrics using dashboard cards, charts, tables, rankings, activity feeds, status panels, and editorial-style insight displays.

The design uses:

- White and dark surface themes
- Neon accent colors
- Responsive layouts
- Animated components
- Recharts visualizations
- Three.js-based effects where enabled
- Supabase-backed user identity

---

## 5. Main API Areas

| API area | Purpose |
|---|---|
| `/api/v1/metrics` | DORA and executive engineering metrics |
| `/api/v1/team` | Team members and leaderboard data |
| `/api/v1/prs` | Pull-request lists and command-center grouping |
| `/api/v1/analytics` | Sprint, review, lead-time, repository, and commit analytics |
| `/api/v1/insights` | Generated engineering insights |
| `/api/v1/activity` | Live activity feed |
| `/api/v1/integrations` | GitHub OAuth and integration status |
| `/api/v1/sync` | Manual and scheduled synchronization |
| `/api/v1/webhooks` | GitHub webhook ingestion |
| `/api/v1/actions` | GitHub issue and AI action operations |
| `/api/v1/intelligence` | Repository intelligence analysis |
| `/api/v1/coach` | Repository-specific AI coaching |
| `/api/v1/status` | GitHub and AI status |
| `/api/v1/health` | API health checks |

Use Swagger at `/api/docs` for the full executable API reference.

---

## 6. Database Model

The PostgreSQL database is accessed through Prisma.

### Core Models

- `User`
- `Team`
- `UserTeam`
- `Repository`
- `PullRequest`
- `Commit`
- `Integration`
- `Review`
- `ReviewComment`
- `RequestedReviewer`
- `Insight`
- `RepositoryScore`
- `Issue`

### Important Relationships

- Users can belong to teams.
- Teams can own repositories.
- Repositories contain pull requests, commits, and issues.
- Pull requests have authors, reviews, comments, commits, and requested reviewers.
- Repositories have generated insights and health scores.
- Users can connect GitHub and other integration providers.

### Database Hosting

The database is intended to run on Supabase PostgreSQL.

The connection is configured using:

```text
DATABASE_URL
```

The Prisma schema uses PostgreSQL and generates a Prisma Client during deployment or setup.

---

## 7. Authentication and Security

### Supabase Authentication

The Next.js application uses Supabase browser and server clients for:

- Login
- Signup
- Session lookup
- OAuth redirects
- Callback handling
- Sign-out

Environment variables generally include:

```text
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
NEXT_PUBLIC_SITE_URL
SUPABASE_JWT_SECRET
```

### Backend JWT Authentication

The NestJS API includes a Passport JWT strategy. It reads bearer tokens from the authorization header and validates them against the configured Supabase JWT secret.

### GitHub OAuth Security

GitHub OAuth uses a short-lived signed state parameter containing:

- User ID
- Expiration time
- HMAC signature

This helps prevent state tampering and cross-site request forgery.

### API Protection

The API enables:

- Global validation pipes
- Whitelist-based request validation
- CORS restrictions
- Request throttling
- Global exception filtering
- Graceful shutdown hooks

---

## 8. Local Setup

## Requirements

- Node.js 20 or newer for the monorepo
- npm
- Supabase project
- PostgreSQL/Supabase database URL
- GitHub OAuth application
- Google Gemini API key
- Optional GitHub webhook secret

## Install the Monorepo

From `devmetrics-monorepo/`:

```powershell
npm install
```

## Configure the API

Create or update:

```text
devmetrics-monorepo/apps/api/.env
```

Use this conceptual configuration:

```text
DATABASE_URL=postgresql://...
SUPABASE_JWT_SECRET=...
JWT_SECRET=...
GITHUB_CLIENT_ID=...
GITHUB_CLIENT_SECRET=...
GITHUB_CALLBACK_URL=http://localhost:4000/api/v1/integrations/github/callback
GITHUB_WEBHOOK_SECRET=...
GEMINI_API_KEY=...
FRONTEND_URL=http://localhost:3000
API_URL=http://localhost:4000
PORT=4000
```

## Configure the Web Application

Create or update:

```text
devmetrics-monorepo/apps/web/.env.local
```

Use:

```text
NEXT_PUBLIC_API_URL=http://localhost:4000
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

## Generate Prisma

```powershell
cd apps/api
npx prisma generate
npx prisma db push
```

## Run the API

```powershell
cd apps/api
npm run start:dev
```

## Run the Web Application

```powershell
cd apps/web
npm run dev
```

Alternatively, run workspace-level scripts from the monorepo root:

```powershell
npm run dev
npm run build
npm run lint
npm run check-types
```

## Access the Application

- Web: `http://localhost:3000`
- API: `http://localhost:4000`
- API docs: `http://localhost:4000/api/docs`
- Supabase Auth: configured through your Supabase project

---

## 9. Deployment Architecture

The intended production architecture is:

```mermaid
flowchart LR
    User[User Browser] --> Vercel[Next.js Web App on Vercel]
    Vercel --> SupabaseAuth[Supabase Authentication]
    Vercel --> Render[NestJS API on Render]
    Render --> SupabaseDB[Supabase PostgreSQL]
    Render --> Gemini[Google Gemini API]
    Render --> GitHub[GitHub OAuth, REST API, and Webhooks]
    GitHub --> Render
```

### Frontend on Vercel

The Next.js application in `apps/web` is deployed with Vercel.

Important frontend environment variables:

```text
NEXT_PUBLIC_API_URL
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
NEXT_PUBLIC_SITE_URL
```

### API on Render

The NestJS API is deployed as a Node.js web service to Render. The service configuration is in `render.yaml`, with its root directory set to `devmetrics-monorepo`.

Set `API_URL` in Render to the service's assigned public URL:

```text
https://<your-render-service>.onrender.com
```

The API health and Swagger paths under that host should be tested before finalizing public domain routing.

### Database on Supabase

Supabase provides:

- PostgreSQL
- Authentication
- User sessions
- Auth callback support

### Production Domains

Two domain naming patterns appear in the code:

- Intended custom frontend: `https://devmetrics.io`
- Intended custom API: `https://api.devmetrics.io`
- Current API URL: the public URL assigned to the Render service

As of the most recent workspace verification:

- `https://devmetrics.io` returned HTTP 200.
- `https://api.devmetrics.io` did not resolve during the check.

No exact currently active Vercel deployment URL could be determined from the workspace files.

---

## 10. CI/CD Pipeline

The pipeline is located at:

```text
.github/workflows/deploy.yml
```

It runs on pushes and pull requests targeting `main`.

### Build Stage

1. Check out source code
2. Set up Node.js
3. Install npm dependencies
4. Generate the Prisma client
5. Build the NestJS API
6. Build the Next.js web application

### API Deployment

Render automatically deploys the API from `main` using `render.yaml`. Ensure auto-deploy is enabled and configure the required Render environment variables, including `API_URL` and `FRONTEND_URL`.

### Web Deployment

After a successful build, pushes to `main` deploy `apps/web` to Vercel using:

- `VERCEL_TOKEN`
- `ORG_ID`
- `PROJECT_ID`

The deployment jobs require repository secrets to be configured in GitHub Actions.

---

## 11. Legacy Application

The legacy implementation remains in:

- `frontend/`
- `backend/`

### Legacy Frontend

- React 19
- Vite
- React Router
- Tailwind CSS
- Recharts
- Framer Motion
- Axios

Local URL:

```text
http://localhost:5173
```

### Legacy Backend

- Node.js
- Express
- Better-SQLite3
- Prisma packages
- Seed script

Start it using:

```powershell
cd backend
npm install
node seed.js
node server.js
```

Start the legacy frontend:

```powershell
cd frontend
npm install
npm run dev
```

The legacy and monorepo implementations should not be assumed to share database data or API contracts.

---

## 12. Operational Walkthrough

## Monitor a Repository

1. Sign in to DevMetrics.
2. Open the GitHub integration page.
3. Connect GitHub.
4. Select or synchronize the repository.
5. Wait for repository synchronization.
6. Open the dashboard.
7. Review DORA metrics, repository health, and pull-request status.

## Investigate a Bottleneck

1. Open the insights page or executive dashboard.
2. Locate stale or aging pull requests.
3. Inspect the review activity.
4. Identify which team member or repository is affected.
5. Assign a reviewer or create a follow-up issue.
6. Re-run or wait for synchronization.

## Investigate Bus-Factor Risk

1. Open repository analytics.
2. Review commit concentration.
3. Identify a developer responsible for most commits.
4. Inspect repository ownership and review coverage.
5. Use recommendations to improve knowledge sharing.

## Generate AI Recommendations

1. Synchronize repository data.
2. Open repository intelligence or coaching.
3. Enter a repository-specific question if supported.
4. Review AI-generated findings.
5. Use suggested actions as engineering follow-ups, not as automatic production decisions.

## Test the API

Open:

```text
http://localhost:4000/api/docs
```

For health checks, use:

```text
GET /api/v1/health
GET /api/v1/status
GET /api/v1/health/ai
```

---

## 13. Environment Variables

### API Variables

- `DATABASE_URL`
- `JWT_SECRET`
- `SUPABASE_JWT_SECRET`
- `GITHUB_CLIENT_ID`
- `GITHUB_CLIENT_SECRET`
- `GITHUB_CALLBACK_URL`
- `GITHUB_WEBHOOK_SECRET`
- `GEMINI_API_KEY`
- `FRONTEND_URL`
- `API_URL`
- `PORT`
- `NODE_ENV`

### Web Variables

- `NEXT_PUBLIC_API_URL`
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`
- `NEXT_PUBLIC_SITE_URL`
- `NEXT_PUBLIC_VERCEL_URL`

---

## 14. Current Implementation Notes

- The monorepo README is currently a Turborepo starter and does not document DevMetrics-specific setup.
- The `.env.template` uses custom `devmetrics.io` domains as examples.
- The API uses `API_URL` for GitHub OAuth callbacks and `FRONTEND_URL` for frontend redirects and CORS.
- The API uses a global `/api/v1` prefix.
- The frontend primarily communicates with the API using `/api/v1` routes.
- The API also exposes Swagger at `/api/docs`.
- GitHub integration is the most complete external provider implementation.
- GitLab, Jira, and Linear are represented in the database model but are not fully implemented as complete integrations throughout the application.
- Build artifacts and `.next` output exist in the workspace and should normally be excluded from source control.

---

## 15. Security Recommendations

The repository contains local environment configuration with credentials. Before continuing development or deployment:

1. Rotate exposed GitHub OAuth secrets.
2. Rotate database passwords.
3. Rotate Gemini API keys.
4. Rotate JWT secrets.
5. Remove credentials from tracked files.
6. Add every real `.env` file to `.gitignore`.
7. Add a `.env.example` containing placeholders only.
8. Use GitHub Actions secrets and hosting-provider secrets in production.
9. Review GitHub history for previously committed credentials.
10. Enable least-privilege GitHub OAuth scopes.

---

## 16. Recommended Future Improvements

- Replace the starter monorepo README with this walkthrough.
- Establish a single canonical production domain for frontend and API.
- Add verified Vercel and Render URLs to the environment template.
- Add architecture and sequence diagrams.
- Add database migration instructions.
- Add GitHub webhook signature verification using `GITHUB_WEBHOOK_SECRET` consistently.
- Add comprehensive integration tests.
- Separate AI-provider credentials from application configuration.
- Add proper tenant and team authorization boundaries.
- Complete GitLab, Jira, and Linear integrations.
- Add production monitoring and alerting.
- Add test coverage for metrics, synchronization, and webhook handling.
- Add backup and restore procedures for Supabase PostgreSQL.
