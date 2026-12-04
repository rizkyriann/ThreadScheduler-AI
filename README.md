# Threads AI Dashboard

A private dashboard for creating, editing, scheduling, and publishing content to Threads. Built with Next.js, Prisma, MySQL, and the Gemini API.

## Features

- Dashboard login with an application password and signed session cookie.
- Content profile with niche, topics, audience, tone, language, rules, and example posts.
- Draft generation using the Gemini API.
- Draft editing, deletion, and regeneration.
- Threads account connection and verification.
- Manual post scheduling and publishing.
- Background scheduler for scheduled posts, limited retries, catch-up processing, and metrics.
- Post performance metrics dashboard.

## Technology

- Next.js 15 and React 19
- TypeScript
- Prisma ORM
- MySQL 8.x
- Gemini Developer API
- Tailwind CSS and Radix UI

## Requirements

- Node.js 22 LTS
- npm
- MySQL 8.x
- Gemini API key for draft generation
- Threads account and API credentials for Threads features

## Local Setup

1. Install dependencies:

   ```bash
   npm ci
   ```

2. Create a local environment file:

   ```bash
   cp .env.example .env
   ```

   On Windows PowerShell, use:

   ```powershell
   Copy-Item .env.example .env
   ```

3. Set the values in `.env`:

   ```dotenv
   DATABASE_URL="mysql://threads_user:PASSWORD@127.0.0.1:3306/threads_ai"
   GEMINI_API_KEY=""
   GEMINI_MODEL="gemini-flash-lite-latest"
   THREADS_TOKEN_ENCRYPTION_KEY=""
   SCHEDULER_SECRET=""
   APP_PASSWORD=""
   SESSION_SECRET=""
   ```

   Never commit `.env`. It contains secrets and is excluded by `.gitignore`.

4. Create the MySQL database and application user:

   ```sql
   CREATE DATABASE threads_ai CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE USER 'threads_user'@'localhost' IDENTIFIED BY 'USE_A_STRONG_DATABASE_PASSWORD';
   GRANT ALL PRIVILEGES ON threads_ai.* TO 'threads_user'@'localhost';
   ```

5. Generate the Prisma Client, apply migrations, and start the application:

   ```bash
   npm run db:generate
   npm run db:deploy
   npm run dev
   ```

   Open <http://localhost:3000> and log in with the value configured in `APP_PASSWORD`.

## Main Commands

```bash
npm run dev            # Start the development server
npm run build          # Create a production build
npm start              # Start the production build
npm run lint           # Run ESLint
npm run typecheck      # Check TypeScript types
npm run format:check   # Check formatting
npm run db:generate    # Generate the Prisma Client
npm run db:deploy      # Apply database migrations
```

## Scheduler

The scheduler is called every minute through an internal endpoint protected by `SCHEDULER_SECRET`.

On Linux, use the provided script:

```bash
chmod +x scripts/run-scheduler.sh
bash scripts/run-scheduler.sh
```

For production deployment with PM2, cron, Cloudflare Tunnel, or Windows, see [`DEPLOYMENT.md`](./DEPLOYMENT.md) and [`SETUP_DARI_NOL.md`](./SETUP_DARI_NOL.md).

## Directory Structure

```text
app/          Next.js pages and API routes
components/   Feature-based UI components
design/       Design tokens and guidelines
lib/          Auth, Prisma, Threads API, Gemini, scheduler, and utilities
prisma/       Database schema and migrations
scripts/      Operational scheduler scripts
```

## Documentation

- [`DASHBOARD_SPEC.md`](./DASHBOARD_SPEC.md): dashboard specification
- [`USER_FLOWS.md`](./USER_FLOWS.md): user flows
- [`UI_GUIDELINES.md`](./UI_GUIDELINES.md): visual and accessibility guidelines
- [`COMPONENTS_AND_STATES.md`](./COMPONENTS_AND_STATES.md): UI components and states
- [`ACCEPTANCE_CRITERIA.md`](./ACCEPTANCE_CRITERIA.md): acceptance criteria
- [`TASK.md`](./TASK.md): implementation task list
- [`DEPLOYMENT.md`](./DEPLOYMENT.md): Linux server deployment and scheduler setup
- [`SETUP_DARI_NOL.md`](./SETUP_DARI_NOL.md): Windows setup with Cloudflare Tunnel

## Security

- Never commit `.env`, API keys, passwords, session secrets, or Threads tokens.
- Use a random `THREADS_TOKEN_ENCRYPTION_KEY` and do not replace it after storing Threads tokens without a re-encryption process.
- Use strong database credentials and a strong `APP_PASSWORD`.
- Do not expose MySQL to the public internet.
- For public deployments, use HTTPS or Cloudflare Tunnel and restrict access as needed.
