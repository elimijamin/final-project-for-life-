# RoadTally Pro — developer guide

A one-file orientation for anyone picking this code up. Read sections 1–4 and you can find
your way around; sections 5–9 cover the parts that are easy to get wrong.

---

## 1. What this is

A classified **traffic counting** web app: field teams record 15-minute interval counts,
engineers review, import, analyse and print reports. It also ingests survey **video** and lets a
reviewer log vehicle movements against footage, then promote those counts into the official tally.

**Hard constraint — volume only.** There is no speed calculation, no radar/optical speed
estimation, no automatic tracking and no speed-based delay formula anywhere. If a change would
introduce one, it is out of scope. Grep for `speed` and you will find the caveats, not maths.

## 2. Stack and how to run it

| Layer | Choice |
| --- | --- |
| Runtime | Bun (server + tests + package manager) |
| API | Hono, mounted at `/api` |
| Database | SQLite via `bun:sqlite`, WAL mode, file at `DATABASE_PATH` (default `./data/roadtally.db`) |
| Frontend | React 18 + Vite + TypeScript, React Router v6, Recharts; plain CSS in `src/styles.css` |
| Auth | HttpOnly session cookie (`rt_session`), SHA-256 token hashes, argon2id passwords |

```bash
bun install

bun run dev        # API :8787 (watch) + Vite :5173 (scripts/dev.ts wires the proxy)
bun run start      # production-style: serves ./dist and the API on :3000
bun run typecheck  # tsc --noEmit
bun test           # 31 tests across 3 files
bun run build      # vite build -> dist/
```

Normal server startup does not seed demo data. The first registered account creates and administers a workspace. Tests that need fixture data explicitly seed their temporary database.

Environment variables actually read by the code:

| Variable | Used by | Default |
| --- | --- | --- |
| `DATABASE_PATH` | `server/db.ts` | `./data/roadtally.db` |
| `UPLOAD_DIR` | `server/routes/videos.ts` | `./data/uploads` |
| `PORT`, `HOST` | `server/index.ts` | `3000`, `127.0.0.1` |
| `APP_ORIGIN`, `CORS_ORIGINS` | CORS + cookie `Secure` flag | `http://localhost:$PORT` |
| `MAX_UPLOAD_MB` | uploads + body limit | `200` |
| `SESSION_TTL_DAYS` | `server/auth.ts` | `7` |

## 3. File map

```
server/
  index.ts        Hono app, security headers, CORS/CSRF guard, auth mount, SPA + static hosting
  auth.ts         session issue/resolve, sha256 tokens, requireRole, rate limiting helpers
  db.ts           bun:sqlite connection + full schema (CREATE TABLE IF NOT EXISTS) + WAL
  seed.ts         deterministic demo org: 4 users, factor sets, 3 surveys with counts
  schemas.ts      all zod request schemas (shared validation vocabulary)
  http.ts         parseWith / validationError, audit(), CSV helpers
  loaders.ts      tenant-scoped survey access, factor-set resolution, tally row -> CountEntry
  serialize.ts    row -> API shape mappers
  routes/
    auth.ts       register, login, logout, me, profile, forgot/reset password
    projects.ts   project CRUD + survey duplication
    surveys.ts    survey CRUD, assignments, lock/unlock, bins metadata
    tallies.ts    interval reads, upsert count per bin, offline sync batch
    analytics.ts  calculated metrics, saved what-if scenarios
    dataTransfer.ts CSV template, import preview/commit, CSV/JSON export
    factors.ts    PCU/ESAL factor sets and their per-class rows
    team.ts       members, roles, organization settings, audit log
    videos.ts     upload/stream, media streaming (Range), observations, analysis, export, apply
    dashboard.ts  cross-survey dashboard payload
src/
  shared/calc.ts             pure calculation engine (645 lines) + calc.test.ts
  shared/domain.ts           vehicle classes, movement sets per survey type, labels
  shared/videoAnalysis.ts    pure footage aggregation + reconciliation + findings (577 lines)
  shared/videoAnalysis.test.ts
  lib/api.ts                 fetch wrapper, ApiError, download helper
  lib/auth.tsx               AuthProvider / useAuth
  lib/offline.ts             localStorage queue for tallies recorded offline
  lib/format.ts              number/date/action-label formatting
  lib/types.ts               API payload types
  components/                ui.tsx (kit), AppShell.tsx (nav), Charts.tsx, SurveyForm.tsx
  pages/                     15 screens, one per route (see src/App.tsx)
  styles.css                 design tokens, layout, print rules (.report-*)
scripts/dev.ts               runs API and Vite together
```

## 4. How a request flows

```
React page
  -> lib/api.ts fetch("/api/...")          -> Hono app (server/index.ts)
      |  /api/auth/* public (rate limited)
      |  everything else: requireAuth -> resolveUser(cookie) -> c.set("user", AuthUser)
      -> route handler (server/routes/*)
           parseWith(zodSchema)           invalid -> 422 { error, issues[] }
           surveyAccess(user, id)         not in org -> 404; enumerator unassigned -> 403
           role check                     wrong role -> 403
           db.query(...).run(...)         bound parameters only
           audit({ action, diff })        append-only audit_logs row
      -> JSON  / CSV body  / media stream
```

Rules the codebase follows:

- **Tenant scoping is explicit.** Every survey query goes through `surveyAccess()` or filters on
  `organization_id`. Never trust an id from the client without that check.
- **Mutations are audited**   with a stable action string (`tally.corrected`, `survey.locked`,
  `tally.applied_from_video`, …); `src/lib/format.ts` maps them to human labels.
- **Validation lives in `server/schemas.ts`.** Add the schema there, then `parseWith` in the route.
- **Errors are JSON** `{ error, issues? }`; the client surfaces them through `ApiError`.

## 5. Data model in one paragraph

`organizations` → `organization_members` (role) → `users`; `projects` belong to an organization and
own `surveys`; a survey has a `survey_type` (`segment` | `intersection`), `axis`, `bin_minutes`,
`bin_count`, `start_time`, `status` (`draft` → `active` → `completed` → `locked`) and nullable
`pcu_factor_set_id` / `esal_factor_set_id`. Counts are stored as `tally_intervals` (one per
`bin_index`, unique per survey) each with `tally_entries` (vehicle class × movement × count,
unique together). Factor sets are `factor_sets` + `vehicle_class_factors`. Everything that
changed is appended to `audit_logs`. Video adds `video_sources` (upload file or http stream) and
`video_observations` (timestamp, optional `bin_index`, movement, class, count, note).

Schema creation is idempotent (`CREATE TABLE IF NOT EXISTS` at module load in `db.ts`), so a fresh
`DATABASE_PATH` bootstraps itself without creating demo records.

## 6. The two pure engines (review these first)

**`src/shared/calc.ts`** — no I/O, no `Date.now()`, shared by the API and the browser's what-if
preview. Takes `CountEntry[]` plus parameters and returns PHF, ADT/AADT, DHV, D-factor, PCU, ESAL
and design-period loading, always with `warnings[]` for gaps or unknown classes. Missing bins are
modelled as *no data*, not zero, and a rolling hour is only formed from four consecutive bins.

**`src/shared/videoAnalysis.ts`** — same style. `analyseVideoObservations({videos, observations,
classes, movements, bins, binMinutes})` returns totals, by-class, by-movement, interval profile,
peak interval (with class mix), peak complete hour (+PHF), per-source rows, `checks`, `findings`,
`warnings`, `assumptions`.

Two behaviours to preserve:

1. **Unreviewed ≠ zero.** Only reviewed intervals appear in `intervals`; `coverage` is
   `binsCovered / binsExpected`. Consequence: a partial review can never be presented as a full day.
2. **`checks.reconciled`** re-adds the class breakdown, interval + unlinked volume and per-source
   sums against the headline total. A mismatch becomes a blocking warning. Any new breakdown must
   keep that identity true.

## 7. Video: from footage to official tally

```
POST /api/surveys/:id/videos          upload (raw body or multipart) or JSON stream link
POST /api/videos/:videoId/observations reviewer logs class/movement/count (+ optional bin)
GET  /api/surveys/:id/videos/analysis  aggregation payload used by both report pages
GET  .../analysis/export?format=csv|json
POST .../analysis/apply                { mode: "replace" | "merge", videoIds?: string[] }
```

`apply` semantics (all in `server/routes/videos.ts`):

- Only observations with a valid `bin_index` inside the survey are applied; unlinked ones are
  **skipped and reported** in `skippedObservations`, never guessed into a bin.
- Classes/movements not in the survey's schema are skipped and listed back.
- `replace` (default) wipes the target intervals' entries first — **idempotent**, rerunning is safe.
- `merge` adds to existing counts — deliberately **not** idempotent; the UI warns about this.
- Admin/engineer only; a `locked` survey returns `423`.
- The whole write runs inside `BEGIN IMMEDIATE` … `COMMIT`, and one audit row is written.

## 8. Tests

```bash
bun test                       # everything
bun test src/shared/calc.test.ts
bun test server/routes/videos.test.ts
```

- `src/shared/calc.test.ts` — pure engine: peaks, gaps, multi-day, PCU, ESAL/growth.
- `src/shared/videoAnalysis.test.ts` — zero state, partial coverage, incomplete-hour refusal,
  peak class mix, unlinked observations, reconciliation identity.
- `server/routes/videos.test.ts` — endpoint tests through the real Hono app against a **throwaway
  SQLite file in the temp folder** (created in `beforeAll`, deleted in `afterAll`), so
  `data/roadtally.db` is never touched. It logs in through `/api/auth/login` to get a real cookie,
  then covers zero state → 422, partial coverage apply, unlinked skipping, replace idempotency and
  merge arithmetic.

Two details that will bite you if you copy the pattern:

- `DATABASE_PATH`/`UPLOAD_DIR` must be set **before** importing `../index` (hence the dynamic
  `await import()` inside `beforeAll`).
- Seeding hashes four passwords with argon2 (~6 s), so the file calls `setDefaultTimeout(60_000)`.
- `server/index.ts` only calls `Bun.serve` under `import.meta.main`, which is why importing the
  exported `app` in tests does not bind a port.

## 9. Conventions, gotchas, and where to change things

| Task | Touch |
| --- | --- |
| New API endpoint | `server/routes/<area>.ts` + schema in `server/schemas.ts` + type in `src/lib/types.ts` |
| New metric | `src/shared/calc.ts` (+ test), then expose it in `analytics.ts` / report pages |
| New screen | `src/pages/…`, route in `src/App.tsx`, nav entry in `src/components/AppShell.tsx` |
| Styling / print layout | `src/styles.css` (`@media print` at the bottom; `.report-kpi`, `.report-point*`) |
| Roles / permissions | `server/auth.ts` (`requireRole`), per-route checks, `Protected roles` in `App.tsx` |
| Field validation | `server/schemas.ts` (server) and the form components (client) |

Gotchas:

- `bun:sqlite` is server-only — never import `server/db.ts` from `src/`.
- Video routes are mounted at the API root (`api.route("/", videoRoutes)`), so their paths are
  `/api/videos/...` and `/api/surveys/:id/videos/...`, not `/api/videos/surveys/...`.
- The SPA fallback is registered after the API; unknown `/api/*` paths return JSON 404, everything
  else falls through to `dist/index.html`.
- Uploaded clips are files on disk (`UPLOAD_DIR`) referenced by `video_sources.file_path`; the media
  endpoint is authenticated and supports `Range` for seeking. Back up that folder with the DB.
- SQLite WAL leaves `-wal`/`-shm` sidecars; checkpoint (`PRAGMA wal_checkpoint(TRUNCATE)`) before
  copying or archiving the database.
- Offline tally entries live in `localStorage` (`src/lib/offline.ts`) and are replayed through
  `POST /surveys/:id/tallies/sync`; duplicates are deduped by `client_event_id`.
- Never log secrets or session tokens; cookies are HttpOnly and `Secure` when `APP_ORIGIN` is https.

## 10. Review checklist

1. Read `src/shared/calc.ts` and its test — that is the product's contract.
2. Read `src/shared/videoAnalysis.ts` (reconciliation + zero-state rules) and
   `server/routes/videos.ts` (`analysis`, `apply`).
3. Skim `server/auth.ts` + `server/loaders.ts` for the security boundary.
4. Open `src/App.tsx` for the route/role map, then one page end-to-end (`ReportsPage.tsx` is the
   densest, `TallyPage.tsx` the most interactive).
5. Run `bun run typecheck && bun test && bun run build` — all three should pass cleanly.

Known limits worth saying out loud in review: a single organisation per user account, counts are
whole numbers per class/movement, video analysis depends on manual observation (by design), and the
build produces one ~870 kB JS chunk (Vite warns; code-splitting is a future improvement).
