*This project has been created as part of the 42 curriculum by mosmond, aandreo, fbenech, lbardet-, abensaid.*

# Pongo

> Our take on the 42 **ft_transcendence** subject.

## Description

**Pongo** is a full-stack web application where players compete in **Pong**: local 1v1, against a 3-level AI opponent, online in real time via Socket.IO, or in single-elimination tournaments. It includes Better Auth user accounts (email/password, 42 OAuth 2.0, TOTP 2FA), customizable profiles with avatars, friends with live online status, match history, XP/levels, a leaderboard, Prometheus + Grafana monitoring, and full **EN / FR / AR (RTL)** localization.

A front-end preview is deployed on **Vercel**: <https://pongo.mosmond.dev> *(static/SSR preview only — real-time online play and monitoring run through the Docker Compose stack below)*.

## Instructions

### Requirements

- [Docker](https://docs.docker.com/get-docker/) + Docker Compose (recommended — full stack with HTTPS and monitoring)
- [Bun](https://bun.sh) ≥ 1.2 (for local development)

### Full stack with Docker (one command)

```bash
cp .env.example .env
# Fill in POSTGRES_PASSWORD, BETTER_AUTH_SECRET (openssl rand -base64 32),
# GRAFANA_ADMIN_USER / GRAFANA_ADMIN_PASSWORD, and optionally FT_CLIENT_ID / FT_CLIENT_SECRET.
docker compose up --build
```

- App (HTTPS via nginx, self-signed certificate): <https://localhost:8443> (`http://localhost:8080` redirects to HTTPS)
- Grafana monitoring dashboard: <https://localhost:8443/grafana/>
- Prometheus `/metrics` is blocked externally by nginx and scraped only on the internal Docker network.

### Run locally (development)

```bash
bun install
bun run db:up          # PostgreSQL in Docker
bun run db:migrate     # Apply Prisma migrations
bun run db:seed        # Optional: seed alice / bob / charlie@42.fr (Password123)
bun run dev            # http://localhost:3000 (Next.js + Socket.IO)
```

### Production build (without Docker)

```bash
bun run build
bun run start
```

## Team information

| Login | Role(s) | Responsibilities |
| --- | --- | --- |
| mosmond | TODO (PO / PM / Tech Lead / Dev) | Front-end: Swiss design system, light/dark theme, 3D manga intro, i18n (EN/FR/AR) + RTL, SSR, mobile responsiveness |
| aandreo | Developer *(TODO: add PO / PM / Tech Lead if applicable)* | Auth & users: Better Auth, OAuth 42, 2FA TOTP, password change, security validation |
| fbenech | Developer *(TODO: add PO / PM / Tech Lead if applicable)* | Online engine & accounts: Socket.IO game server, matchmaking, reconnection, spectator mode, tournaments, profiles, avatars, friends |
| lbardet- | Developer *(TODO: add PO / PM / Tech Lead if applicable)* | Around the game: AI opponent (`lib/pong/ai.ts`, `/play/ai`), game rules |
| abensaid | Developer *(TODO: add PO / PM / Tech Lead if applicable)* | DevOps: Docker Compose, nginx HTTPS, Prisma setup, CI, Prometheus + Grafana + cAdvisor monitoring |

## Project management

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
| Infra & Monitoring | **Docker Compose**, **nginx** (HTTPS), **Prometheus**, **Grafana**, **cAdvisor**, exporters | Single-command HTTPS launch, live dashboards and alerting |
| Package manager | **Bun** | Fast installs and scripts |
| Preview hosting | **Vercel** | Front-end preview at `pongo.mosmond.dev` (no custom server / WebSockets) |

## Database schema

Defined in [`prisma/schema.prisma`](prisma/schema.prisma) (PostgreSQL 15, Prisma 7):

```mermaid
erDiagram
    User ||--o{ Session : has
    User ||--o{ Account : has
    User ||--o{ TwoFactor : has
    User ||--o| Avatar : has
    User ||--o{ Friendship : requests
    User ||--o{ Friendship : receives
    User ||--o{ Match : plays_as_player1
    User ||--o{ Match : plays_as_player2
    User ||--o{ Match : wins

    User {
        string id PK
        string name
        string email UK
        string username UK
        string displayUsername
        string image
        boolean twoFactorEnabled
        int xp
        int level
    }
    Session {
        string id PK
        string token UK
        string userId FK
        datetime expiresAt
    }
    Account {
        string id PK
        string providerId
        string accountId
        string userId FK
        string password
    }
    TwoFactor {
        string id PK
        string userId FK
        string secret
        string backupCodes
        boolean verified
    }
    Avatar {
        string userId PK,FK
        bytes data
        string mimeType
    }
    Friendship {
        int id PK
        string requesterId FK
        string addresseeId FK
        string status
    }
    Match {
        int id PK
        string player1Id FK
        string player2Id FK
        boolean vsAI
        int score1
        int score2
        string winnerId FK
        boolean forfeit
        boolean tournament
    }
```

- **`user`, `session`, `account`, `verification`, `twoFactor`**: managed by Better Auth (scrypt password hashes in `account`, encrypted TOTP secrets & backup codes in `twoFactor`, plus `xp` and `level` on `user`).
- **`avatar`**: user-uploaded profile images (256×256, max 512 KB, stored in DB and served via `/api/avatar/[id]` with `nosniff` + CSP).
- **`friendship`**: directional friend requests (`pending` / `accepted`) with unique `(requesterId, addresseeId)` constraint and `addresseeId` index.
- **`match`**: completed games with scores, winner, `vsAI`, `forfeit`, and `tournament` flags.

## Features list

| Feature | Status | Who |
| --- | --- | --- |
| Localized pages (EN / FR / AR RTL) with language switcher | Done | mosmond |
| Home, Swiss visual identity, light/dark dimmed theme, "Stack" logo, mobile navigation | Done | mosmond |
| Animated manga-style 3D intro on home page (three.js, once per session) | Done | mosmond |
| Privacy Policy and Terms of Service (footer links, translated in all 3 locales) | Done | mosmond |
| Local 1v1 Pong (canvas) | Done | mosmond |
| Sign up / log in (Better Auth, validated client- and server-side) | Done | mosmond, aandreo, fbenech |
| Profiles (own + public), avatar upload, friends with online status, leaderboard | Done | fbenech, aandreo, mosmond |
| 2FA (TOTP + backup codes), OAuth 2.0 (42), change password on settings | Done | aandreo, fbenech |
| Online games (60 ticks/s server-authoritative, reconnection, spectators), tournaments, saved results + XP | Done | fbenech |
| AI opponent (3 difficulty levels, 1 look/s, bounce prediction, human-like errors) | Done | lbardet- |
| Docker Compose + nginx HTTPS + CI + Prometheus / Grafana / cAdvisor monitoring | Done | abensaid |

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
- **ORM (Prisma 7, Minor — 1 pt):** Typed schema and migrations in `prisma/schema.prisma` over PostgreSQL 15 via `@prisma/adapter-pg` (`lib/prisma.ts`).
- **Monitoring (Prometheus + Grafana, Major — 2 pts):** `prometheus/prometheus.yml` scrapes the app (`/metrics` via `prom-client`, blocked externally by nginx), Postgres exporter, Node exporter, and cAdvisor; alert rules live in `prometheus/alerts.yml` and provisioned dashboards in `grafana/` (served at `/grafana/`).
- **Standard user management (Major — 2 pts):** Better Auth (`lib/auth.ts`) with scrypt password hashing, unique usernames, editable profiles, DB-backed avatar uploads (`/api/avatar/[id]`), friend requests, and live online/in-game presence (`lib/presence.ts`).
- **OAuth 2.0 — 42 (Minor — 1 pt):** Generic OAuth 42 provider configured in `lib/oauth42.ts` / `lib/auth.ts` (enabled via `FT_CLIENT_ID` and `FT_CLIENT_SECRET`), with implicit account linking disabled.
- **Two-Factor Authentication (Minor — 1 pt):** TOTP setup with QR code, manual secret, 10 backup codes, and login verification step (`components/settings/two-factor-settings.tsx`, `components/auth/two-factor-step.tsx`).
- **Web-based game — Pong 2D (Major — 2 pts):** Shared fixed-substep 2D Pong physics and canvas renderer (`lib/pong/engine.ts`) powering local 1v1 (`/play/local`), AI (`/play/ai`), and online matches.
- **Remote players (Major — 2 pts):** Custom Node/Bun server (`server.ts`, `server/game-server.ts`, `server/match.ts`) running authoritative 60 ticks/s physics over Socket.IO with matchmaking, client interpolation, 15 s disconnect pause/reconnection, and forfeit handling.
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
- **fbenech** — TODO (online game server, Socket.IO protocol, matchmaking, tournaments, spectator mode, Better Auth / Prisma integration, profiles, avatars, friends + difficulties faced).
- **lbardet-** — TODO (AI opponent with 1 Hz perception, bounce prediction, reaction delay, human-like errors, and 3 difficulty levels + difficulties faced).
- **abensaid** — TODO (Docker Compose, multi-stage Dockerfile, nginx HTTPS reverse proxy, CI workflow, Prometheus + Grafana + cAdvisor + exporters monitoring stack + difficulties faced).

## Resources

- [Next.js documentation](https://nextjs.org/docs) (the version-matched docs ship in `node_modules/next/dist/docs/`)
- [next-intl documentation](https://next-intl.dev/docs)
- [shadcn/ui](https://ui.shadcn.com) · [Base UI](https://base-ui.com) · [Tailwind CSS](https://tailwindcss.com/docs)
- [zod](https://zod.dev) · [Three.js](https://threejs.org/docs/)
- [Better Auth](https://www.better-auth.com/docs) · [Prisma](https://www.prisma.io/docs) · [Socket.IO](https://socket.io/docs/v4/)
- [Docker Compose](https://docs.docker.com/compose/) · [Prometheus](https://prometheus.io/docs/) · [Grafana](https://grafana.com/docs/)

### Use of AI

- **mosmond**:
  - **Claude Code** was used under mosmond's direction to rebuild the front-end foundation (Next.js App Router pages, `next-intl` EN/FR/AR setup including drafting `messages/ar.json` and initial RTL rules, shadcn/ui components, shared `zod` validation schemas, local canvas Pong), build and iterate on the Swiss design system, dimmed dark mode, "Stack" logo, `/templates` style lab, mobile navigation, and cel-shaded Three.js manga intro (from mosmond's art direction on shading, smash angle, camera, facial expressions, and dark mode), write project documentation (`docs/frontend.md`, `docs/git-workflow.md`, `AGENTS.md`, `CLAUDE.md`), review teammates' branches, and merge `Auth-branch` while restoring the Swiss UI across profile, settings, online, tournament, and match pages.
  - **Antigravity (Gemini)** was used to merge `devops/infra-base` (`bun.lock` reconciliation), finish the 390 px mobile and Swiss theme polish across online match, tournament, AI, and 2FA views, run end-to-end verification (headless Chromium CDP screenshots across desktop/mobile/light/dark/AR, Firefox rendering, 2-player online match, tournament, TOTP 2FA, Docker Compose + HTTPS + Prometheus/Grafana checks), audit and patch remaining RTL issues (`Alert`, `NativeSelect`, 2FA secret/backup codes/OTP inputs), and update `README.md` and project docs.
  - **Review & verification:** mosmond directed all architecture, design, palette, and integration decisions; all AI-assisted changes were reviewed, type-checked (`tsc`), linted (`eslint`), built (`next build`), verified in Chrome/Chromium and Firefox, and checked with numeric geometry scripts for the 3D intro.
- **aandreo**: Claude Code was used to explain the existing authentication code, to write the change-password feature and to run the tests of the Auth & users module (API calls and an automated Chromium session); I reviewed the changes and checked the login flows by hand, including login with 42.
- **TODO (`fbenech`, `lbardet-`, `abensaid`):** add how AI was used (or note if none was used).
