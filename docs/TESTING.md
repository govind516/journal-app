# Testing
> Verification commands, .env.example sync, 3 critical user journeys, edge cases, pre-deployment checklist.

## 01 Environment Variables
Sync table between `.env.example` files and the actual env vars read by the code.

| Name | Required | Example | Where used |
|------|----------|---------|------------|
| `DB_HOST` | yes (local) | `localhost` | Backend: `application.properties` `spring.datasource.url=jdbc:postgresql://${DB_HOST:localhost}:5432/${DB_NAME:journaldb}` |
| `DB_NAME` | yes (local) | `journaldb` | Backend: same as above |
| `DB_USER` | yes (local) | `journal` | Backend: same as above |
| `DB_PASSWORD` | yes (local) | `journal` | Backend: same as above |
| `APP_CORS_ORIGINS` | yes (dev) | `http://localhost:5173,http://localhost:8000` | Backend: `application.properties` `app.cors.origins=http://localhost:5173` |
| `APP_CORS_ORIGINS_PROD` | yes (prod) | `https://<frontend>.vercel.app` | Backend: `application.properties` / env var; boot fails fast if unset in `SPRING_PROFILES_ACTIVE=prod` |
| `REMINDER_SIGNING_SECRET` | yes (prod) | `random-base64-string` | Backend: `ReminderService` constructor — `new IllegalStateException` if prod and not set |
| `VITE_API_BASE_URL` | yes (prod) | `https://<backend>.onrender.com` | Frontend: `vite.config.ts` proxy dev only; build arg in prod — baked into static at deploy time |
| `SPRING_PROFILES_ACTIVE` | conditional | `prod` | Backend: activates `Secure` cookie, prod CORS; default `false`/local |
| `BACKUP_RETENTION_DAYS` | no | `7` | Root `compose.yml` db-backup service |
| `BACKUP_INTERVAL_SECONDS` | no | `86400` | Root `compose.yml` db-backup service |

> **Note**: `backend/.env` is gitignored (never commit). Root `.env` is also gitignored, used only by `docker compose` via `env_file`. The app reads process env, not the `.env` file directly except through compose interpolation.

## 02 Verification Commands
```bash
# 1. Install
cd backend  && mvn clean install -DskipTests       # compiles, runs enforcer (JDK 21 check), installs jar
cd frontend && npm ci                               # installs exact deps from package-lock.json

# 2. Lint / Typecheck
cd frontend && npm run build                         # tsc 5.5.3 + vite build; catches type errors

# 3. Start Postgres (root compose, pg16, no host port by default)
docker compose up -d postgres                       # starts journal-postgres-app

# 4. Backend dev
cd backend  && mvn spring-boot:run                  # -> http://127.0.0.1:8000
# (or: set -a && source backend/.env && set +a && mvn spring-boot:run for Supabase pooler)

# 5. Full-stack (Postgres + backend + frontend)
docker compose up --build                           # starts all 3 services

# 6. Verification — backend tests
cd backend  && mvn verify                            # runs all tests including Testcontainers;
# (may need ~/.docker-java.properties api.version=1.44 on macOS with newer Docker)

# 7. Frontend tests (Vitest + MSW)
cd frontend && npm test                              # runs vitest against MSW handlers;
# (may fail on first run if vitest config missing typescript transformer; see troubleshooting)

# 8. Seed demo data (optional, exercises auth + write flow)
cd frontend && node scripts/seed.mjs http://127.0.0.1:8000
# logs in demo@journal.local / journaldemo123, writes sample entries, prints streaks/insights

# 9. e2e tests (Playwright)
cd frontend && npm run e2e                           # runs playwright test suite against live stack
```

## 03 Critical User Journeys (manual test scripts)
### Journey 1: Write & Save a Daily Entry (full cycle)
1. Start stack: `docker compose up --build`
2. Open browser to `http://localhost:5173`
3. Click "Sign up" → register `user{id}@example.com` with password `password123` and name "Test User"
4. Verify `journal_session` cookie appears in devtools (HttpOnly, SameSite=Lax)
5. Navigate to `/app` (Today page) — blank editor for new user
6. Type content: "I made it to day 1 of journaling."
7. Select mood: "grateful"
8. Add tag: `morning`
9. Wait for autosave (~850ms) → save indicator shows "Saved just now"
10. Verify word count shows "4 words"
11. Navigate to `/app/insights` — streaks should show current=1, longest=1, badge "First Ink" unlocked
12. Check devtools → Postgres `entries` table has new row with user_id, date=YYYY-MM-DD, content, mood=grateful, backfilled=false
13. Log out via the logout button → `journal_session` cookie cleared
14. Verify unauthenticated `GET /api/insights` returns 401 `{detail: "Please sign in to continue"}`

### Journey 2: Import → Export roundtrip
1. Start stack, login as existing user
2. Prepare a markdown file with 3 entries (date, content, optional mood/tags).
3. Base64-encode the file content: `base64 journal.md`
4. POST to `/api/import` with `{ "filename": "journal.md", "format": "markdown", "contentBase64": "<encoded>" }`
5. Response: `{ "imported": 3, "skipped": 0, "errors": [] }`
6. Navigate to Timeline — 3 entries should appear grouped by month
7. GET `/api/export/json` → download JSON file
8. Verify the JSON contains 3 entries with `id`, `date`, `content`, `mood`, `tags`, `createdAt`
9. GET `/api/export/markdown` → download markdown file
10. Verify markdown has `# Test User's Journal` header, 3 `## YYYY-MM-DD` sections, mood tags

### Journey 3: Reminder opt-in → nudge → unsubscribe (no login)
1. Login as a user, navigate to Settings
2. Toggle "Reminder enabled" → ON
3. Wait for the scheduled job (or trigger manually by running `sendDueReminders` Spring bean or wait up to 10 minutes)
4. Check that the user receives an email via Brevo (if `BREVO_API_KEY` set) or the job logs "Email reminders enabled"
5. Navigate to `/api/reminders/unsubscribe?token=<token>` — the token should be in the email sent
6. Click the unsubscribe link → user is logged out (reminderEnabled set to false)
7. Verify Settings → Reminder enabled is now OFF
8. Wait for next scheduled run → no more emails sent for this user
9. Test with invalid token → `400 "This link is invalid or expired"`

## 04 Edge Cases
| Scenario | Expected behavior |
|----------|------------------|
| Login with wrong password | `401 {detail: "Email or password not recognised"}`; MSW handler returns 401; cookie NOT set |
| Signup with existing email | `409 {detail: "An account with that email already exists"}`; no account created, no cookie set |
| PUT entry with date mismatch (url date ≠ payload date) | `400 {detail: "Entry date does not match the URL"}` |
| Invalid YYYY-MM-DD date format | `422 {detail: "Use a valid YYYY-MM-DD date"}` |
| Unknown mood value in entry write | `400 {detail: "Unknown feeling — choose calm, pensive, inspired, restless or grateful, or leave it unnamed"}` |
| Empty entry content on save | Accepted; content stored as `""` (empty string) per `EntryWrite` default |
| Entry import with duplicate date | Duplicate date for same user → `skipped` count incremented in `ImportResponse`; entry not inserted |
| Import with invalid base64 | `400 {detail: "The file content is not valid base64"}` |
| Import with >5MB file | `413 {detail: "Files up to 5 MB can be imported"}` (Bucket4j MAX_BYTES check) |
| Unsubscribe with expired token (expiry > now but link old) | Token payload has expiry; `verifyUnsubscribeToken` checks `instant.now()` — if expired, returns `400 {detail: "This link is invalid or expired"}` |
| Unsubscribe with completely invalid token | Returns `400 {detail: "This link is invalid or expired"}` |
| No entries for current date | `GET /api/entries/today` returns `{date: "2026-09-09", entry: null}` |
| No entries ever | Timeline shows empty state; Insights: totalEntries=0, writingDays=0, no badges unlocked; Memory: no signals; Reflection: "stayed blank" narrative |
| Backend restarted without data | Sessions table cleared; users must re-login. Entries persisted in Postgres (volume‑backed). |
| Frontend offline, compose window write | Write queues in localStorage (`journal-write-queue`). On reconnect, syncQueue replays with conflict-safe flush (preserves newer server content). |
| Vite rebuild after code change | `npm run build` → `tsc -b && vite build`; type errors caught before commit. |
| `mvn verify` with Testcontainers | Starts postgres in Docker container; runs integration tests; may need `~/.docker-java.properties api.version=1.44` on macOS with Docker 29+. |

## 05 Pre-Deployment Checklist
- [ ] **Code compiles**: `cd backend && mvn clean compile` and `cd frontend && npm run build` both succeed with zero errors
- [ ] **Tests pass**: `cd backend && mvn verify` (backend unit + Testcontainers integration) and `cd frontend && npm test` (Vitest + MSW) — all green
- [ ] **Lint/typecheck**: `cd frontend && npm run build` — no TypeScript errors, no lint warnings
- [ ] **Auth cookie flow**: manual test — login sets `journal_session` HttpOnly cookie; authenticated requests succeed; logout clears cookie; unauthenticated requests return 401
- [ ] **CORS configured**: `APP_CORS_ORIGINS_PROD` set in Render dashboard; backend boots in prod profile without fail-fast error
- [ ] **Reminder signing secret**: `REMINDER_SIGNING_SECRET` set in Render dashboard; backend starts in `SPRING_PROFILES_ACTIVE=prod` without `IllegalStateException`
- [ ] **Flyway migrations**: `mvn flyway:info` shows baseline + V1 + V2 applied; `ddl-auto=validate` confirmed no unexpected schema changes
- [ ] **No broken env vars**: all `application.properties` placeholders have defaults or are overridden by env; no `null` at startup
- [ ] **Docker images**: `docker build -t journal-backend ./backend` and `docker build --build-arg VITE_API_BASE_URL=... -t journal-frontend ./frontend` produce valid images
- [ ] **Render blueprint**: `render.yaml` reviewed; plan/region appropriate; no database resource needed (Supabase external)
- [ ] **Vercel build**: root directory set to `frontend/`; `VITE_API_BASE_URL` set to deployed backend URL; initial deploy successful
- [ ] **Backup verified**: `docker exec journal-postgres-app pg_dump -U journal -d journaldb --no-owner > /tmp/test-backup.sql`; restore test successful on fresh DB
- [ ] **CSRF allowlist**: `CsrfProtectionFilter` allows mutations from `http://localhost:5173` (dev) and prod frontend origin; mutations from random origin blocked