# RoadTally Pro

**Chief Executive Officer: Mijamin Eli**

Classified traffic counting and highway design analytics for engineers and field teams — **volume-only by design**.

> **Scope note.** RoadTally Pro contains **no speed calculation, no radar or optical speed estimation, and no
> speed-based delay formula**. Every metric (PHF, ADT/AADT, DHV, D-factor, PCU, ESAL and design-period loading)
> is derived from classified volume counts, movement splits and the factors you configure.

---

## 1. Feature map

| Area | Endpoints / views |
| --- | --- |
| Auth | `/login`, `/signup`, `/forgot-password`, `/reset-password`, profile |
| Dashboard | `/` — active surveys, total tallies, sync status, activity, quick-start |
| Projects | `/projects`, `/projects/[id]` — list, search, create, design parameters |
| Survey setup | `/surveys/new` (3-step wizard), `/surveys/[id]/setup` |
| Live tally | `/surveys/[id]/tally` — 15-min bins, countdown, auto-advance, keyboard, undo, offline queue |
| Import & review | `/surveys/[id]/import-review` — CSV mapping, validation, commit, editable interval grid |
| Analytics | `/surveys/[id]/analytics` — charts, KPI cards, what-if drawer, saved scenarios |
| Reports | `/surveys/[id]/reports` — print/PDF, CSV/JSON exports |
| Video lab | `/video` — choose a survey, then upload from this computer, open the live camera or link a site feed |
| Video workspace | `/surveys/[id]/video` — upload a clip, record the in-browser live camera, play a feed beside the manual observation panel |
| Configuration | `/settings/factors` (PCU/ESAL presets), `/settings/team` (members, roles, audit log, organization) |

Roles: **admin** (users, roles, org settings, delete/lock), **engineer** (surveys, factors, calculations,
exports, locking), **enumerator** (assigned surveys, interval tallies only), **viewer** (read-only).

## 2. Architecture

```
Browser (React 18 + Vite + TypeScript)
 ├─ pages/            route screens
 ├─ components/       UI kit, app shell, charts, survey form
 ├─ lib/              API client, auth context, offline queue, formatting
 └─ shared/           pure domain + calculation engine (also used by the server)
        │  fetch /api  (HttpOnly session cookie)
        ▼
Bun HTTP server (Hono)
 ├─ auth.ts           sessions, RBAC middleware, rate limiting, argon2id
 ├─ routes/           auth, projects, surveys, tallies, analytics, data transfer,
 │                    factors, team, videos, dashboard
 ├─ loaders.ts        tenant-scoped survey access + factor resolution
 ├─ db.ts / seed.ts   SQLite schema (bun:sqlite) and deterministic demo seed
 └─ index.ts          security headers, CORS, SPA hosting, media streaming
```

```
server/            API, schema, seed, auth
src/
  shared/          calc.ts (pure engine), calc.test.ts, domain.ts
  lib/             api.ts, auth.tsx, offline.ts, format.ts, types.ts
  components/      ui.tsx, AppShell.tsx, Charts.tsx, SurveyForm.tsx
  pages/           15 route screens
  styles.css       design system + print styles
scripts/dev.ts     runs API (:8787) + Vite (:5173)
```

**Persistence:** SQLite (`bun:sqlite`, WAL) at `DATABASE_PATH`. The schema is normalized and includes
`organizations`, `users`, `organization_members`, `projects`, `surveys`, `survey_assignments`,
`tally_intervals`, `tally_entries`, `factor_sets`, `vehicle_class_factors`, `calculation_snapshots`,
`audit_logs`, `video_sources`, `video_observations`, `sessions`, `password_resets`.

## 3. Calculation engine (`src/shared/calc.ts`)

Pure functions with no I/O, shared by server endpoints and the browser what-if preview:

- **Interval grid** — continuous between the first and last recorded bin; missing intervals count as zero.
- **PHF** = peak-hour volume ÷ (bins per hour × busiest 15-min bin inside that hour).
- **Peak hour** = highest rolling window of `60 / binMinutes` contiguous bins.
- **D-factor** = major movement/direction volume ÷ total volume.
- **ADT** = recorded volume ÷ survey days; **AADT** = ADT × seasonal/day-type adjustment.
- **DHV** = K × AADT.
- **PCU** = Σ(count × PCU equivalent); **peak PCU/hr** from the same rolling window.
- **ESAL** = Σ(count × ESAL factor) / survey days → annual × days per year → design period ×
  cumulative growth factor `((1 + r)^n − 1) / r` (falls back to `n` when `r = 0`).
- **Projection** — `V_n = V_0 (1 + r)^n`, tabulated year by year.

All parameters are stored on the survey and can be overridden in the analytics what-if drawer; saved
scenarios recompute on the server and never overwrite the locked baseline.

Tests: `bun test` — 18 cases covering zero volumes, empty surveys, missing intervals, single vs. multi-day
counts, PHF edge cases, directional splits, PCU, ESAL, growth and projections.

## 4. API summary

All routes are under `/api`, JSON, session-cookie authenticated except `auth/login|register|forgot|reset`.

```
POST   /auth/register | /auth/login | /auth/logout | /auth/forgot-password | /auth/reset-password
GET    /auth/me | /auth/profile                    PATCH /auth/profile
GET    /dashboard
GET    /projects            POST /projects          GET|PATCH|DELETE /projects/:id
GET    /surveys             POST /surveys           GET|PATCH|DELETE /surveys/:id
POST   /surveys/:id/lock | /surveys/:id/unlock
GET    /surveys/:id/assignable-users               POST|DELETE /surveys/:id/assignments
GET    /surveys/:id/tallies                         PUT /surveys/:id/tallies/:binIndex
POST   /surveys/:id/tallies/sync                    ← idempotent batch sync (clientEventId)
GET    /surveys/:id/analytics                       POST /surveys/:id/scenarios
GET    /surveys/:id/export?dataset=raw|summary|metrics&format=csv|json
GET    /surveys/:id/import/template                 POST /surveys/:id/import/preview|commit
GET    /factor-sets       POST /factor-sets         PATCH|DELETE /factor-sets/:id
GET    /team              POST /team/members        PATCH|DELETE /team/members/:userId
GET    /audit-logs        GET|PATCH /organization
GET    /surveys/:id/videos POST /surveys/:id/videos DELETE /videos/:videoId
GET    /videos/:id/observations                     POST /videos/:id/observations
GET    /media/:key                                  ← authenticated range streaming
```

Mutations are validated with Zod (`server/schemas.ts`), return `422` with `issues`, use bound SQL parameters,
RRBAC middleware (`adminOnly`, `canManage`, `canTally`), tenant scoping by `organization_id`, and per-IP rate
limiting on auth + API. Locked surveys return `423` for writes.

**Idempotent sync example**

```http
POST /api/surveys/:id/tallies/sync
{
  "intervals": [{
    "binIndex": 12,
    "intervalStart": "2026-11-18T09:00:00",
    "intervalEnd": "2026-11-18T09:15:00",
    "clientEventId": "2f8c…",
    "entries": [{ "vehicleClass": "CAR", "movement": "NB", "count": 42 }]
  }]
}
```

Replaying the same `clientEventId` is a no-op (`{ applied, skipped }`), so retries after a dropped
connection are safe. The client stores queued bins in `localStorage` per survey and clears them only after
a successful response.

## 5. Offline tally behaviour

`src/lib/offline.ts` keeps one entry per edited bin with a fresh `clientEventId`. On reload the console merges
the local queue over server state. Auto-sync fires when the browser reconnects and every 20 seconds while a
queue exists; the banner shows `n queued` until acknowledged. A cached copy of the survey structure allows
the tally console to reopen without a network round trip (counts still require the server to persist).

## 6. Video workspace

`/surveys/[id]/video` is the place for site footage:

- **Upload** a recorded clip (MP4/WebM/MOV) — stored under `UPLOAD_DIR`, streamed back through
  `/api/media/:key` with HTTP range support so seeking works.
- **Live feed** — paste an http(s) direct video URL or embeddable player/camera page; it renders in the
  embedded player. RTSP must be gatewayed to HLS/WebRTC by the camera owner.
- **Manual observations** — capture the player timestamp, optionally link a 15-minute interval, choose class
  and movement, add a note. Observations are qualitative engineering records; they are **not** fed into any
  speed, delay or automatic-detection model.

## 7. Local setup

Requirements: [Bun](https://bun.sh) ≥ 1.1 (Bun ships SQLite and password hashing).

```bash
bun install
cp .env.example .env          # Windows: copy .env.example .env
bun run dev                   # API http://127.0.0.1:8787 + Vite http://127.0.0.1:5173
```

Open `http://127.0.0.1:5173`. The database is created on first boot without demo data. The first registered account creates a workspace and becomes its administrator; additional users are added by an administrator.

Production-style single-origin run:

```bash
bun run build
NODE_ENV=production APP_ORIGIN=https://your-host.example bun run start   # serves ./dist + /api on :3000
```

Seeded workspace: **Meridian Transport Authority**, 2 projects, a 24-hour segment count (96 intervals),
a 12-hour turning movement count, and a draft weekend repeater.

### Environment (`.env`)

| Variable | Purpose |
| --- | --- |
| `PORT` | Server port (default 3000) |
| `APP_ORIGIN` | Public origin; enables `Secure` cookies on https and mutation origin checks |
| `DATABASE_PATH` | SQLite file (default `./data/roadtally.db`) |
| `SESSION_SECRET` | Reserved application secret — set a long random value in production |
| `SESSION_TTL_DAYS` | Session lifetime (default 7) |
| `UPLOAD_DIR` | Video upload directory (default `./data/uploads`) |
| `MAX_UPLOAD_MB` | Upload cap (default 200) |
| `EXPOSE_RESET_TOKEN` | `false` in production: stop returning reset links in the API response |
| `CORS_ORIGINS` | Extra allowed origins, comma separated |

### Forgot password

There is no SMTP dependency. In development `POST /auth/forgot-password` returns a one-hour reset token and
path (when `EXPOSE_RESET_TOKEN` is not `false`), which the UI displays. For production, set
`EXPOSE_RESET_TOKEN=false` and wire your mailer to send the same link
(`/reset-password?token=…`); tokens are hashed at rest and invalidated after use.

## 8. Quality checks

```bash
bun test          # pure calculation engine (18 tests)
bun run typecheck # TypeScript across src/ + server/
bun run build     # production SPA bundle
```

## 9. Security notes

- Opaque random session tokens, SHA-256 hashed at rest; HttpOnly, SameSite=Lax, Secure on https.
- Argon2id password hashing; password reset invalidates all sessions.
- Every mutating request validated with Zod; parameterized SQLite everywhere.
- Tenant isolation on every query; enumerators blocked from unassigned surveys.
- Rate limits on auth (login/register/reset) and the API as a whole.
- Security headers incl. CSP, `X-Content-Type-Options`, frame restrictions; production cross-origin
  mutation guard; media served only to authenticated organization members.
- Audit log records actor, action, entity and diff for all mutations.

## 10. Domain disclaimer

Design outputs are only as good as the counts and factors entered. Verify PCU equivalents, axle-load
equivalency factors, K-factors and seasonal adjustments against the current national highway design manual
and a site-specific axle load survey before adopting DHV or ESAL results for pavement or geometric design.
RoadTally Pro performs no speed measurement or speed-based delay estimation.
