*This project has been created as part of the 42 curriculum by mosmond, aandreo, fbenech, lbardet-, abensaid.*

# Pongo

> Our take on the 42 **ft_transcendence** subject.

## Description

**Pongo** is a full-stack web application where players compete in **Pong**: local 1v1, against a 3-level AI opponent, online in real time via Socket.IO, or in single-elimination tournaments. It includes Better Auth user accounts (email/password, 42 OAuth 2.0, TOTP 2FA), customizable profiles with avatars, friends with live online status, match history, XP/levels, a leaderboard, Prometheus + Grafana monitoring, and full **EN / FR / AR (RTL)** localization.

> **Status:** full stack running in Docker: accounts (email/password, 42 OAuth, 2FA), profiles and friends, local / AI / online Pong, tournaments, spectator mode, monitoring with Prometheus and Grafana. See [`docs/`](docs/) for details (in French).

A front-end preview is deployed on **Vercel**: <https://pongo.mosmond.dev> *(static/SSR preview only — real-time online play and monitoring run through the Docker Compose stack below)*.

## Instructions

### Requirements

- **For the full stack (evaluation):** [Docker](https://docs.docker.com/get-docker/) Engine with the Compose plugin (`docker compose`). Tested with Compose 2.40. No other tool is needed: the images install Bun, PostgreSQL, nginx and the monitoring tools themselves.
- **For development only:** [Bun](https://bun.sh) ≥ 1.2 (the CI uses 1.4.4).

### Full stack with Docker (evaluation setup)

1. **Create the `.env` file** from the template, at the root of the repository. It is ignored by Git and holds every credential.

   ```bash
   cp .env.example .env
   ```

   Then fill it in:

   | Variable | Required | What to put |
   | --- | --- | --- |
   | `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | yes | Any values: the database is created with them |
   | `BETTER_AUTH_SECRET` | yes | A random secret: `openssl rand -base64 32` |
   | `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD` | yes | Login of the Grafana dashboards |
   | `HTTPS_PORT`, `HTTP_PORT` | no | Defaults `8443` and `8080` (the rootless Docker of the 42 computers cannot open ports below 1024) |
   | `DOCKER_SOCK` | rootless Docker only | `/run/user/<uid>/docker.sock` (`<uid>` = output of `id -u`), so cAdvisor finds the containers. Not needed with a classic Docker |
   | `FT_CLIENT_ID`, `FT_CLIENT_SECRET` | no | Keys of the 42 intra application, for "Continue with 42". Redirect URI: `https://localhost:8443/api/auth/callback/42` |
   | `SEED_PASSWORD` | no | Password of the test accounts created by the seed (8+ characters, a letter and a digit) |

   If a required variable is missing, `docker compose` refuses to start and names it.

2. **Start everything with one command:**

   ```bash
   docker compose up --build
   ```

   The first build takes a few minutes. At start-up the app applies the database migrations by itself.

3. **Open the site:** <https://localhost:8443>. The certificate is self-signed (generated when the nginx image is built), so the browser shows a warning: choose "Advanced" then "Proceed to localhost". `http://localhost:8080` redirects to HTTPS.

4. **Optional: test accounts.** With `SEED_PASSWORD` set, this creates 3 players (`alice@42.fr`, `bob@42.fr`, `charlie@42.fr`), friendships and a match history:

   ```bash
   docker compose exec -e ALLOW_SEED=1 app bun prisma/seed.ts
   ```

5. **Monitoring:** <https://localhost:8443/grafana/>, with `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD`. Dashboards → Pongo → "Pongo - vue d'ensemble".

Stop with `docker compose down`. `docker compose down -v` also deletes the data (database, Prometheus history, Grafana). The Grafana password is only applied when its volume is first created: after changing it in `.env`, remove the volume with `docker compose down -v`.

#### What runs

Only nginx is reachable from the host. Every other service is on the internal Docker network and is reached by its service name (`db`, `app`, `prometheus`...).

```text
Browser ──HTTPS :8443──► nginx ──► app:3000 (Next.js pages + API, Socket.IO game server)
                           │          └──► db:5432 (PostgreSQL, volume db_data)
                           └──► /grafana/ ──► grafana:3000 ──► prometheus:9090
                                                                  ├── app:3000/metrics
                                                                  ├── postgres-exporter:9187
                                                                  ├── node-exporter:9100
                                                                  └── cadvisor:8080
```

| Service | Image | Role |
| --- | --- | --- |
| `nginx` | built from `nginx/` | HTTPS (TLS 1.2/1.3), reverse proxy, WebSocket upgrade, HTTP → HTTPS redirect, security headers, hides `/metrics` |
| `app` | built from `Dockerfile` | Multi-stage production build (`next build`, then `bun server.ts`), runs as a non-root user, applies migrations at start-up |
| `db` | `postgres:15` | Database, with a `pg_isready` health check |
| `prometheus` | `prom/prometheus:v3.16.0` | Collects metrics every 15 s and evaluates the alert rules |
| `postgres-exporter` | `prometheuscommunity/postgres-exporter:v0.21.1` | Database metrics |
| `node-exporter` | `prom/node-exporter:v1.13.1` | Machine metrics (CPU, RAM, disk, network) |
| `cadvisor` | `ghcr.io/google/cadvisor:v0.61.1` | CPU / RAM per container |
| `grafana` | `grafana/grafana:13.3.2` | Dashboards, served under `/grafana/` |

Start order is driven by health checks: the app waits for a healthy database, nginx waits for a healthy app (no 502 errors at start-up).

### Run locally (development)

```bash
bun install
bun run db:up          # PostgreSQL in Docker
bun run db:migrate     # Apply Prisma migrations
bun run db:seed        # Optional: seed alice / bob / charlie@42.fr (password from SEED_PASSWORD in .env)
bun run dev            # http://localhost:3000 (Next.js + Socket.IO)
```

### Production build (without Docker)

```bash
bun run build
bun run start
```

### Continuous integration

Every push to `main` or `devops/infra-base`, and every pull request to `main`, runs [`.github/workflows/ci.yml`](.github/workflows/ci.yml): install with the frozen lockfile, ESLint, `next typegen` + TypeScript type check, and production build.

## Team information

| Login | Role(s) | Responsibilities |
| --- | --- | --- |
| mosmond | Product Owner, Project Manager, Developer | Front-end: Swiss design system, light/dark theme, 3D manga intro, i18n (EN/FR/AR) + RTL, SSR, mobile responsiveness |
| aandreo | Developer | Auth & users: Better Auth, OAuth 42, 2FA TOTP, password change, security validation |
| fbenech | Tech Lead, Developer | Online engine & accounts: Socket.IO game server, matchmaking, reconnection, spectator mode, tournaments, profiles, avatars, friends |
| lbardet- | Developer | Around the game: AI opponent (`lib/pong/ai.ts`, `/play/ai`), game rules |
| abensaid | Developer | DevOps: Docker / Docker Compose, nginx HTTPS, Prisma (schema, migrations, seed), CI, monitoring (Prometheus, exporters, Grafana, alerts) |

## Project management

- **Roles:** mosmond is the **Product Owner** (vision, priorities, design decisions) and the **Project Manager** (task split, merges of everyone's branches, schedule). fbenech is the **Tech Lead** (architecture of the real-time game server and of the auth / database integration that the other modules build on). Every member is also a developer of their own domain.
- **Communication & meetings:** Discord was used for all day-to-day team discussions, coordination, task handoffs, and debugging, supplemented by informal weekly in-person check-ins at 42 Le Havre.
- **Workflow & version control:** All development ran through **GitHub** (`main` plus domain feature branches such as `feat/style-templates`, `Auth-branch`, `feature/online-auth-profiles`, and `devops/infra-base`), merged through pull requests and integration branches.
- **Task split:** Responsibilities were divided by technical domain (front-end, auth & users, online game engine, AI opponent, DevOps & monitoring) to let everyone work in parallel with minimal conflicts.
- **CI checks:** Every push and pull request targeting `main` runs the GitHub Actions pipeline ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)): `bun install --frozen-lockfile`, ESLint, `next typegen`, `tsc --noEmit`, and a production `next build`.

## Technical stack

| Layer | Technology | Why |
| --- | --- | --- |
| Framework | **Next.js 16** (App Router) + React 19 | Front and back in one project (Route Handlers / Server Actions), server-side rendering |
| Styling | **Tailwind CSS v4** + **shadcn/ui** (base-ui) | CSS framework required by the subject; accessible, editable components |
| i18n | **next-intl** | Localized routes (`/en`, `/fr`, `/ar` with RTL), server and client translations |
| Validation | **zod** | One schema shared by the front-end and the back-end |
| 3D | **three.js** | Cel-shaded animated intro of the home page only, loaded on demand |
| Real time | **Socket.IO** on a custom server (`server.ts`) | Server-authoritative Pong at ~60 ticks/s, matchmaking, spectators, tournaments |
| Database | **PostgreSQL 15** + **Prisma 7** | Relational data (users, auth, avatars, friendships, matches) with a typed ORM |
| Auth | **Better Auth** | Email/password (scrypt) with unique usernames, OAuth 2.0 with 42, TOTP 2FA |
| Infra | **Docker Compose**, **nginx** (HTTPS) | Single-command launch, one HTTPS entry point for the site, the game WebSocket and Grafana |
| Monitoring | **Prometheus**, **postgres-exporter**, **node-exporter**, **cAdvisor**, **Grafana**, **prom-client** | Metrics of the app, the database, the machine and each container; dashboards and alerts |
| CI | **GitHub Actions** | Lint, type check and build on every push and pull request |
| Package manager | **Bun** | Fast installs and scripts |
| Preview hosting | **Vercel** | Front-end preview at `pongo.mosmond.dev` (no custom server / WebSockets) |

## Database schema

PostgreSQL 15, accessed through **Prisma 7** ([`prisma/schema.prisma`](prisma/schema.prisma), migrations in `prisma/migrations/`). The first five tables are the ones Better Auth needs; the others are ours. Table names are lowercase (`@@map`).

```mermaid
erDiagram
    user ||--o{ session : "logs in with"
    user ||--o{ account : "authenticates with"
    user ||--o{ twoFactor : "has"
    user ||--o| avatar : "has"
    user ||--o{ friendship : "sends (requester)"
    user ||--o{ friendship : "receives (addressee)"
    user ||--o{ match : "plays as player1"
    user |o--o{ match : "plays as player2"
    user |o--o{ match : "wins"

    user {
        String id PK
        String email UK
        String username UK
        String name
        Boolean emailVerified
        Boolean twoFactorEnabled
        Int xp
        Int level
        DateTime createdAt
    }
    session {
        String id PK
        String token UK
        String userId FK
        DateTime expiresAt
    }
    account {
        String id PK
        String userId FK
        String providerId "credential or 42"
        String password "scrypt hash"
    }
    verification {
        String id PK
        String identifier
        DateTime expiresAt
    }
    twoFactor {
        String id PK
        String userId FK
        String secret "encrypted"
        String backupCodes "encrypted"
    }
    avatar {
        String userId PK
        Bytes data
        String mimeType
    }
    friendship {
        Int id PK
        String requesterId FK
        String addresseeId FK
        String status "pending or accepted"
    }
    match {
        Int id PK
        String player1Id FK
        String player2Id FK "null against the AI"
        String winnerId FK
        Int score1
        Int score2
        Boolean vsAI
        Boolean forfeit
        Boolean tournament
        DateTime startedAt
        DateTime endedAt
    }
```

| Table | Content | Relations |
| --- | --- | --- |
| `user` | Account, unique email and username, XP and level | Parent of every other table |
| `session` | One row per logged-in browser (cookie token) | `user` 1-n, deleted with the user |
| `account` | A way to log in: `credential` (email + hashed password) or `42` (OAuth tokens) | `user` 1-n |
| `verification` | Short-lived tokens (email verification, password reset) | none |
| `twoFactor` | TOTP secret and backup codes, encrypted by Better Auth | `user` 1-n |
| `avatar` | Uploaded picture (256×256, max 512 KB, stored in DB and served via `/api/avatar/[id]`) | `user` 1-1 |
| `friendship` | Friend request, `pending` then `accepted`; one row per pair (`@@unique`) | 2 links to `user` |
| `match` | Finished online match: players, score, winner, forfeit, tournament flag, dates | 3 links to `user` (player 1, player 2, winner) |

Deleting a user deletes their sessions, accounts, friendships and matches (`onDelete: Cascade`); a deleted winner only clears `winnerId` (`SetNull`). Foreign keys used for lookups are indexed. Tournaments in progress live in the game server's memory; only their matches are saved.

## Features list

| Feature | Status | Who |
| --- | --- | --- |
| Localized pages (EN / FR / AR RTL) with language switcher | Done | mosmond |
| Home, Swiss visual identity, light/dark dimmed theme, "Stack" logo, mobile navigation | Done | mosmond |
| Animated manga-style 3D intro on home page (three.js, full once per session, short version on reload) | Done | mosmond |
| Privacy Policy and Terms of Service (footer links, translated in all 3 locales) | Done | mosmond |
| Local 1v1 Pong (canvas) | Done | mosmond |
| Sign up / log in (Better Auth, validated client- and server-side) | Done | mosmond, aandreo, fbenech |
| Profiles (own + public), avatar upload, friends with online status, leaderboard | Done | fbenech, aandreo, mosmond |
| 2FA (TOTP + backup codes), OAuth 2.0 (42), change password on settings | Done | aandreo, fbenech |
| Online games (60 ticks/s server-authoritative, reconnection, spectators), tournaments, saved results + XP | Done | fbenech |
| AI opponent (3 difficulty levels, 1 look/s, bounce prediction, human-like errors) | Done | lbardet- |
| One-command Docker stack, HTTPS through nginx, `.env` / `.env.example` | Done | abensaid |
| Database: schema, migrations workflow, test seed (Prisma) | Done | abensaid, fbenech |
| Continuous integration (lint, type check, build) | Done | abensaid |
| Monitoring: `/metrics`, Prometheus, exporters, Grafana dashboard, alert rules | Done | abensaid |

## Modules

Target: **19 points** for 125% (14 mandatory + 5 bonus cap). **21 points implemented** (**6 Major × 2 pts + 9 Minor × 1 pt** — all complete and verified, leaving a 2-point safety margin).

| Category | Module | Type | Points | Owner(s) | Status |
| --- | --- | --- | --- | --- | --- |
| Web | Framework for both frontend and backend (Next.js) | Major | 2 | All | Done |
| Web | ORM for the database (Prisma) | Minor | 1 | abensaid, fbenech | Done |
| DevOps | Monitoring system (Prometheus + Grafana) | Major | 2 | abensaid | Done |
| User Management | Standard user management & authentication | Major | 2 | aandreo, fbenech | Done |
| User Management | Remote authentication (OAuth 2.0, 42) | Minor | 1 | aandreo, fbenech | Done |
| User Management | Two-Factor Authentication (TOTP) | Minor | 1 | aandreo, fbenech | Done |
| Gaming & UX | Web-based game (Pong 2D) | Major | 2 | mosmond, fbenech | Done |
| Gaming & UX | Remote players (+ reconnection) | Major | 2 | fbenech | Done |
| Gaming & UX | Spectator mode | Minor | 1 | fbenech | Done |
| AI | AI opponent | Major | 2 | lbardet- | Done |
| Gaming & UX | Game statistics, match history & leaderboard | Minor | 1 | fbenech, mosmond | Done |
| Gaming & UX | Tournament system | Minor | 1 | fbenech | Done |
| Accessibility & i18n | Multiple languages (EN, FR, AR) | Minor | 1 | mosmond | Done |
| Accessibility & i18n | Right-to-Left (RTL) language support | Minor | 1 | mosmond | Done |
| Accessibility & i18n | Server-Side Rendering (SSR) | Minor | 1 | mosmond | Done |
| **Total** | **6 Major + 9 Minor** | | **21** | | |

### Module justifications & implementation notes

- **Framework (Next.js 16 + React 19, Major — 2 pts):** Full-stack App Router handles UI pages, Server Actions (`lib/actions/`), and Route Handlers (`app/api/`), paired with Tailwind CSS v4 + shadcn/ui and shared `zod` validation (`lib/validation/`).
- **ORM — Prisma 7 (Minor — 1 pt):** *Why:* typed queries checked by TypeScript, a schema file that documents the database, and versioned migrations that every teammate and the Docker container apply the same way. *How:* `prisma/schema.prisma` describes the tables and relations; `prisma migrate dev` creates a migration in development, and the container runs `prisma migrate deploy` before starting the server. The client is generated in `lib/generated/prisma` and uses the `pg` driver through `@prisma/adapter-pg` (Prisma 7 has no Rust query engine). `prisma/seed.ts` creates test data, refuses to run in production unless `ALLOW_SEED=1`, and reads `SEED_PASSWORD` from `.env`.
- **Monitoring — Prometheus + Grafana (Major — 2 pts):** *Why:* a real-time game must be watched while it runs (app/DB uptime, CPU/RAM per container and host, live connected players). *How:* `server.ts` exposes `/metrics` with `prom-client` (process CPU/RAM + custom gauge `pongo_connected_players`), scraped every 15 s on the internal network and blocked externally (`404`) by nginx; exporters cover PostgreSQL (`postgres-exporter`), host (`node-exporter`), and containers (`cAdvisor`); `grafana/dashboards/pongo-overview.json` is auto-provisioned and served over HTTPS under `/grafana/` (admin login from `.env`, sign-up & anonymous disabled); `prometheus/alerts.yml` defines `AppDown` (`up == 0` for 30 s), `PostgresDown` (`pg_up == 0` for 30 s), and `HighMemoryUsage` (RAM > 85% for 1 min — demo: `docker compose stop app` fires after ~40 s).
- **Standard user management (Major — 2 pts):** Better Auth (`lib/auth.ts`) with scrypt password hashing, unique usernames, editable profiles, DB-backed avatar uploads (`/api/avatar/[id]`), friend requests, and live online/in-game presence (`lib/presence.ts`).
- **OAuth 2.0 — 42 (Minor — 1 pt):** Generic OAuth 42 provider configured in `lib/oauth42.ts` / `lib/auth.ts` (enabled via `FT_CLIENT_ID` and `FT_CLIENT_SECRET`), with implicit account linking disabled.
- **Two-Factor Authentication (Minor — 1 pt):** TOTP setup with QR code, manual secret, 10 backup codes, and login verification step (`components/settings/two-factor-settings.tsx`, `components/auth/two-factor-step.tsx`).
- **Web-based game — Pong 2D (Major — 2 pts):** Shared fixed-substep 2D Pong physics and canvas renderer (`lib/pong/engine.ts`) powering local 1v1 (`/play/local`), AI (`/play/ai`), and online matches.
- **Remote players (Major — 2 pts):** Custom server (`server.ts`, `server/game-server.ts`, `server/match.ts`) running authoritative 60 ticks/s physics over Socket.IO with matchmaking, client interpolation, 15 s disconnect pause/reconnection, and forfeit handling.
- **Spectator mode (Minor — 1 pt):** Live match list on `/play/online` (`components/online/live-matches.tsx`) lets any signed-in player join active matches as a read-only spectator.
- **AI opponent (Major — 2 pts):** Human-like AI (`lib/pong/ai.ts`, `/play/ai`) with 3 difficulty levels, 1 Hz game-state perception, wall-bounce trajectory prediction, reaction delay, and deliberate aiming errors.
- **Game statistics, match history & leaderboard (Minor — 1 pt):** Persisted match records (`server/results.ts`), XP/level progression (`lib/xp.ts`), per-player win/loss/win-rate stats and match history (`components/profile/profile-view.tsx`), and live DB leaderboard (`/leaderboard`).
- **Tournament system (Minor — 1 pt):** Single-elimination brackets for 3–8 players (`server/tournament.ts`, `/play/tournament`) with lobby creation, live bracket updates, automatic match creation, and spectator links.
- **Multiple languages (Minor — 1 pt):** `next-intl` routing (`i18n/routing.ts`, `proxy.ts`) with a persistent language switcher (`components/locale-switcher.tsx`) and full parity across 465 keys in English (`messages/en.json`), French (`messages/fr.json`), and Arabic (`messages/ar.json`), including validation errors, Privacy Policy, and Terms of Service.
- **Right-to-Left (RTL) language support (Minor — 1 pt):** Automatic `<html lang="ar" dir="rtl">` via `localeDirection()` (`app/[locale]/layout.tsx`), logical CSS utilities (`ms-`, `me-`, `ps-`, `pe-`, `text-start`, `text-end`, `end-`), flipped directional icons (`rtl:rotate-180`), Cairo Arabic webfont with zeroed letter-spacing in `app/globals.css`, and explicit `dir="ltr"` isolation for the Pong court, scoreboards, brand logo, 3D intro, TOTP secrets, backup codes, and credential/OTP inputs.
- **Server-Side Rendering (Minor — 1 pt):** Next.js App Router pre-renders static localized routes per locale (`generateStaticParams`) and server-renders dynamic authenticated pages (`/profile`, `/profile/[username]`, `/settings`, `/leaderboard`) directly from PostgreSQL on each request.

## Individual contributions

- **mosmond** — Front-end architecture and design: Next.js 16 App Router structure, next-intl (EN/FR/AR with full RTL support and localized routing via `proxy.ts`), shadcn/ui components, all pages, shared zod validation schemas, local canvas Pong, Privacy/ToS pages; Swiss visual identity with dimmed light/dark theme, mobile navigation, and the "Stack" logo; the animated 3D manga intro of the home page (three.js) and the `/templates` style lab; full front-end integration and mobile/RTL pass across auth, profile, settings, online match, tournament, and AI pages. **Difficulties:** Designing a dimmed dark mode without inverting colors (keeping black-on-cream contrast and dimming the 3D intro canvas consistently without a white flash on load), and merging all teammates' branches (`Auth-branch`, `feature/online-auth-profiles`, `devops/infra-base`) onto the Swiss front-end without visual, responsive, RTL, or lockfile regressions.
- **aandreo** — Auth & users. Added the change-password form on the settings page, with a zod schema shared by the form and the server (`lib/validation/auth.ts`, re-validated in `lib/auth.ts`). Registered the 42 intra application and set up OAuth login. Made the development database port configurable (`DB_PORT`). Tested the whole module: sign up, log in, sessions, 2FA, login with 42, profile edit, avatar upload, friends and online status, in development, in production and in the Docker + nginx HTTPS setup, including error cases (email already used, wrong 2FA code, invalid inputs, expired session). Difficulties: Better Auth accepts requests sent directly to its API, so the browser checks alone were not enough; every route that takes user input is now re-validated on the server with the same schema as the form. The default database port was already used on my machine, which is why the port became configurable.
- **abensaid** — DevOps. Set up the first Docker Compose stack (PostgreSQL, app, nginx), the nginx HTTPS reverse proxy with a self-signed certificate generated at build time, and the first Prisma schema and migration. When the auth and online-game work changed the infrastructure, audited it, rebuilt the shared base on it and fixed the review items: real client IP for the login rate limit, HTTP → HTTPS redirect, security headers, required `.env` variables, health checks, multi-stage non-root production image, `exec` so the server stops cleanly. Wrote the test seed, the GitHub Actions CI and the whole monitoring stack (`/metrics`, Prometheus, exporters, Grafana dashboard, alert rules). Difficulties: Prisma 5 against Prisma 7 with Better Auth (we kept Prisma 7, required by the auth schema); the CI type check failing on a clean runner because Next.js generates its route types (fixed with `next typegen`); the rootless Docker of the 42 computers, which cannot open ports below 1024 (ports 8443 / 8080) and broke cAdvisor's `/var/run` mount under Podman (fixed by mounting only `/` and `/sys` read-only); a test password committed in the seed, moved to `.env`.
- **fbenech** — Tech Lead, online engine and accounts. Wrote the custom server (`server.ts`) that runs Next.js and Socket.IO on one port, and the server-authoritative game server (`server/game-server.ts`, `server/match.ts`): 60 ticks/s simulation, matchmaking queue, reconnection with forfeit, spectators, single-elimination tournaments (`server/tournament.ts`), typed Socket.IO protocol (`lib/pong/protocol.ts`) with every payload re-validated by zod. Integrated Better Auth with Prisma 7 (email/password, unique usernames, TOTP 2FA with backup codes, "Continue with 42"), saved finished matches with XP / levels (`server/results.ts`), and built real profiles, friends with online status, the leaderboard, avatar upload (resized in the browser, checked again on the server by type, size and file signature, stored in the database) and username / email editing. Difficulties: keeping one source of truth for the game (clients only send up / down, the server simulates everything) while still handling lag and reconnections; and the security review of the code: only our own origin may open a game WebSocket (cross-site WebSocket hijacking) and sessions are checked again every minute, 42 login no longer links silently to an existing account with the same email, Better Auth routes that bypassed our validation were disabled, server actions got their own limit on wrong passwords because they skip Better Auth's rate limit, and tournaments / socket events got limits so one player cannot flood the server.
- **lbardet-** — AI opponent. Wrote the AI as pure logic (`lib/pong/ai.ts`) plugged into the shared Pong engine as a normal player, and the `/play/ai` mode with 3 difficulty levels (easy, normal, hard). The AI only "looks" at the ball once per second, predicts where it will land including wall bounces, then moves after a reaction delay with an aiming error that grows with the ball speed; it uses the same up / down input and paddle speed as a human, so it gets no physics advantage. Difficulties: an AI that reads the ball every frame is unbeatable, so the challenge was to make it look human and beatable while still able to win: the once-per-second view, the reaction delay, the aiming error and occasional complete misreads ("blunders"), tuned per difficulty level.

## Resources

- [Next.js documentation](https://nextjs.org/docs) (the version-matched docs ship in `node_modules/next/dist/docs/`)
- [next-intl documentation](https://next-intl.dev/docs)
- [shadcn/ui](https://ui.shadcn.com) · [Base UI](https://base-ui.com) · [Tailwind CSS](https://tailwindcss.com/docs)
- [zod](https://zod.dev) · [Three.js](https://threejs.org/docs/)
- [Better Auth](https://www.better-auth.com/docs) · [Prisma](https://www.prisma.io/docs) · [Socket.IO](https://socket.io/docs/v4/)
- [Docker Compose](https://docs.docker.com/compose/) · [nginx reverse proxy](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) · [nginx WebSocket proxying](https://nginx.org/en/docs/http/websocket.html) · [GitHub Actions](https://docs.github.com/actions)
- [Prometheus](https://prometheus.io/docs/) · [Grafana provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/) · [prom-client](https://github.com/siimon/prom-client) · [cAdvisor](https://github.com/google/cadvisor)

### Use of AI

- **mosmond**:
  - **Claude Code** was used under mosmond's direction to rebuild the front-end foundation (Next.js App Router pages, `next-intl` EN/FR/AR setup including drafting `messages/ar.json` and initial RTL rules, shadcn/ui components, shared `zod` validation schemas, local canvas Pong), build and iterate on the Swiss design system, dimmed dark mode, "Stack" logo, `/templates` style lab, mobile navigation, and cel-shaded Three.js manga intro (from mosmond's art direction on shading, smash angle, camera, facial expressions, and dark mode), write project documentation (`docs/frontend.md`, `docs/git-workflow.md`, `AGENTS.md`, `CLAUDE.md`), review teammates' branches, and merge `Auth-branch` while restoring the Swiss UI across profile, settings, online, tournament, and match pages.
  - **Antigravity (Gemini)** was used to merge `devops/infra-base` (`bun.lock` reconciliation), finish the 390 px mobile and Swiss theme polish across online match, tournament, AI, and 2FA views, run end-to-end verification (headless Chromium CDP screenshots across desktop/mobile/light/dark/AR, Firefox rendering, 2-player online match, tournament, TOTP 2FA, Docker Compose + HTTPS + Prometheus/Grafana checks), audit and patch remaining RTL issues (`Alert`, `NativeSelect`, 2FA secret/backup codes/OTP inputs), and update `README.md` and project docs.
  - **Review & verification:** mosmond directed all architecture, design, palette, and integration decisions; all AI-assisted changes were reviewed, type-checked (`tsc`), linted (`eslint`), built (`next build`), verified in Chrome/Chromium and Firefox, and checked with numeric geometry scripts for the 3D intro.
- **aandreo**: Claude Code was used to explain the existing authentication code, to write the change-password feature and to run the tests of the Auth & users module (API calls and an automated Chromium session); I reviewed the changes and checked the login flows by hand, including login with 42.
- **abensaid**: Claude Code was used to audit the infrastructure files changed by teammates, write the review fixes, the CI workflow and the monitoring stack, and to test them (Docker builds, trial merges in a throwaway clone, Prometheus and Grafana queries, a rootless Podman run). Gemini was used to explain the concepts step by step (WebSocket, Socket.IO, reverse proxy, Prisma 7, Prometheus). I reviewed every change, ran the stack myself and checked the dashboards in the browser.
- **fbenech**: Claude Code was used to write and iterate on the online game server, the Socket.IO protocol, the Better Auth / Prisma integration, profiles, avatars and friends, and to apply the fixes of the code review (these commits are marked `Co-Authored-By: Claude`). The changes were reviewed, type-checked, linted, built and tested in the browser, including 2-player online matches.
- **lbardet-**: Claude was used while building the AI opponent (`lib/pong/ai.ts`) and the `/play/ai` mode. The behaviour (once-per-second view, reaction delay, errors, difficulty tuning) was reviewed and tested by playing against it at each level.
