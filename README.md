*This project has been created as part of the 42 curriculum by mosmond, aandreo, fbenech, lbardet-, TODO (Anis login).*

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
| mosmond | TODO (PO / PM / Tech Lead / Dev) | Front-end: Swiss design system, light/dark theme, 3D manga intro, i18n (EN/FR/AR RTL), SSR, mobile responsiveness, browser compatibility |
| aandreo | Developer | Auth & users: Better Auth, OAuth 42, 2FA TOTP, password change, security validation |
| fbenech | Developer | Online engine & accounts: Socket.IO game server, matchmaking, reconnection, spectator mode, tournaments, profiles, avatars, friends |
| lbardet- | Developer | Around the game: AI opponent (`lib/pong/ai.ts`, `/play/ai`), game rules |
| TODO (Anis) | Developer | DevOps: Docker Compose, nginx HTTPS, Prisma setup, CI, Prometheus + Grafana + cAdvisor monitoring |

## Project management

TODO: how tasks were split and tracked, communication tools, meeting rhythm.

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
| Docker Compose + nginx HTTPS + CI + Prometheus / Grafana / cAdvisor monitoring | Done | Anis |

## Modules

Target: **19 points** needed for 125% (14 mandatory + 5 bonus cap). **20 points implemented** (21 with Edge tested).

| Module | Type | Points | Owner | Status |
| --- | --- | --- | --- | --- |
| Framework front + back (Next.js) | Major | 2 | All | Done |
| ORM (Prisma) | Minor | 1 | DevOps | Done |
| Monitoring (Prometheus + Grafana) | Major | 2 | DevOps | Done |
| Standard user management | Major | 2 | Auth & users | Done (profile edit, avatar upload, friends, online status) |
| Remote authentication (OAuth 2.0, 42) | Minor | 1 | Auth & users | Done (enabled via `FT_CLIENT_ID` / `FT_CLIENT_SECRET`) |
| Two-factor authentication (TOTP) | Minor | 1 | Auth & users | Done |
| Web-based game (Pong 2D) | Major | 2 | Game engine | Done |
| Remote players (+ reconnection) | Major | 2 | Game engine | Done |
| Spectator mode | Minor | 1 | Game engine | Done |
| AI opponent | Major | 2 | Around the game | Done (3 difficulty levels) |
| Game statistics and match history | Minor | 1 | Around the game | Done |
| Tournament system | Minor | 1 | Around the game | Done |
| Multiple languages (3: EN, FR, AR RTL) | Minor | 1 | Front | Done |
| Server-Side Rendering | Minor | 1 | Front | Done (App Router SSR + SSG per locale) |
| Additional browsers (Firefox + Edge) | Minor | 1 | Front | Firefox verified; Edge to confirm |
| Game customization | Minor | 1 | Around the game | Optional buffer (above 19-pt cap) |
| Gamification (XP/levels + achievements) | Minor | 1 | Around the game | XP/levels done; achievements optional buffer |
| **Total implemented** | | **20** (+1 Edge) | | |

## Individual contributions

- **mosmond** — Front-end architecture and design: Next.js 16 App Router structure, next-intl (EN/FR/AR with full RTL support and localized routing via `proxy.ts`), shadcn/ui components, all pages, shared zod validation schemas, local canvas Pong, Privacy/ToS pages; Swiss visual identity with dimmed light/dark theme, mobile navigation, and the "Stack" logo; the animated 3D manga intro of the home page (three.js) and the `/templates` style lab; full front-end integration and mobile/RTL pass across auth, profile, settings, online match, tournament, and AI pages.
- **aandreo** — Auth & users. Added the change-password form on the settings page, with a zod schema shared by the form and the server (`lib/validation/auth.ts`, re-validated in `lib/auth.ts`). Registered the 42 intra application and set up OAuth login. Made the development database port configurable (`DB_PORT`). Tested the whole module: sign up, log in, sessions, 2FA, login with 42, profile edit, avatar upload, friends and online status, in development, in production and in the Docker + nginx HTTPS setup, including error cases (email already used, wrong 2FA code, invalid inputs, expired session). Difficulties: Better Auth accepts requests sent directly to its API, so the browser checks alone were not enough; every route that takes user input is now re-validated on the server with the same schema as the form. The default database port was already used on my machine, which is why the port became configurable.
- **fbenech** — TODO (online game server, Socket.IO protocol, matchmaking, tournaments, spectator mode, Better Auth / Prisma integration, profiles, avatars, friends).
- **lbardet-** — TODO (AI opponent with 1 Hz perception, bounce prediction, reaction delay, human-like errors, and 3 difficulty levels).
- **Anis (TODO login)** — TODO (Docker Compose, multi-stage Dockerfile, nginx HTTPS reverse proxy, CI workflow, Prometheus + Grafana + cAdvisor + exporters monitoring stack).

## Resources

- [Next.js documentation](https://nextjs.org/docs) (the version-matched docs ship in `node_modules/next/dist/docs/`)
- [next-intl documentation](https://next-intl.dev/docs)
- [shadcn/ui](https://ui.shadcn.com) · [Base UI](https://base-ui.com)
- [zod](https://zod.dev)

### Use of AI

Claude (Claude Code) was used to scaffold the front-end preview: page structure, i18n setup, form validation and the local Pong. It also built the animated 3D intro of the home page from mosmond's art direction (iterated on feedback: shading, smash angle, camera, facial expressions, dark mode), and wrote the project documentation (`docs/frontend.md`, `AGENTS.md`, `CLAUDE.md`). All generated code was type-checked, linted and built; the preview pages were tested in Chrome, and the intro geometry was checked with scripts. Team members review it before building on it. **aandreo**: Claude Code was used to explain the existing authentication code, to write the change-password feature and to run the tests of the Auth & users module (API calls and an automated Chromium session); I reviewed the changes and checked the login flows by hand, including login with 42. TODO: the other members add how they used AI.
