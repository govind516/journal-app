# Task Roadmap
> Phase 1 — Foundation, Phase 2 — Core MVP (mapped to PRD core features), Phase 3 — Polish & Monetization, Icebox.

## 00 How to Use
Complete one task at a time. Check it off only when verified (`[x]` means already built and tested in the repo).

## Phase 1 — Foundation
- [x] **PRD core scaffolding** — project repo structure, Postgres Docker compose, Spring Boot + React Vite setup, basic dev loops verified
- [x] **Auth endpoints** — `POST /api/auth/signup`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me` with cookie-based session (`journal_session` HttpOnly)
- [x] **User model** — JPA entity `users` table, email uniqueness, password PBKDF2 hashing, `UserRepository`
- [x] **Session model** — JPA entity `sessions` table, token PK, `expiresAt`, `lastActiveAt`, `SessionRepository` with `deleteByToken`/`deleteByUserId`
- [x] **SessionAuthFilter** — reads `journal_session` cookie, resolves session+user, stashes in `CurrentUserHolder`, 30d TTL + 12h idle
- [x] **Global exception handler** — `ApiException` → `{detail}` JSON, 401/404/409/422 mapped correctly
- [x] **CORS config** — `app.cors.origins` from `application.properties`, `APP_CORS_ORIGINS_PROD` in prod
- [x] **Frontend Auth pages** — `/login`, `/signup` with form validation, API calls via `/api/auth/*`, cookie reception
- [x] **ProtectedRoute** — gates `/app` routes on `GET /api/auth/me`; redirects to `/login` if unauthenticated
- [x] **Vite proxy** — `/api` → `127.0.0.1:8000` with `credentials: include` in dev

## Phase 2 — Core MVP (mapped to PRD core features)
- [x] **Today editor** — PUT `/api/entries/date/{date}` upsert, autosave debounce, save status indicator, mood validation, tag cleaning
- [x] **Today read** — GET `/api/entries/today`, GET `/api/entries/date/{date}` with user scoping
- [x] **Timeline** — GET `/api/entries/` with search/tag/mood filters, calendar grid, relative date labels, empty state
- [x] **Insights** — GET `/api/insights` — current streak, longest streak, total entries, writing days, mood distribution, tag counts, badges ("First Ink", "3-Day Rhythm", "7-Day Reflection", "Seasonal Writer")
- [x] **"On this day"** — GET `/api/entries/on-this-day/{date}` — same-month-day prior-year entries (max 20)
- [x] **Ask your journal** — POST `/api/ask` with question; answer retrieved from user's own entries via local TextSearch/ReflectionProvider (no external LLM)
- [x] **Memory** — GET `/api/memory` — top returning phrases (≥3 occurrences), returning tags (≥2 occurrences), prevailing mood (≥3 entries), anniversary signals for same month-day
- [x] **Reflection** — GET `/api/reflection/{year-month}` monthly narrative with entries count, writing days, top mood, top 3 tags, longest entry, narrative text; also `GET /api/reflection/current`
- [x] **Import** — POST `/api/import` from markdown/json/csv/dayone; Base64-encoded content; duplicates skipped by user_id+date; max 2000 entries, 5MB limit
- [x] **Export** — GET `/api/export/markdown` (text/plain, attachment filename) and `/api/export/json` (application/json, attachment filename)
- [x] **Settings** — PATCH `/api/settings` — update name, timezone, reminder enabled/time, streak alerts; returns updated `UserResponse`
- [x] **Account deletion** — DELETE `/api/account` — revokes server session, clears `journal_session` cookie, deletes all user entries and sessions
- [x] **Reminders (email nudge)** — opted-in users receive daily reminder email; `@Scheduled fixedDelay(10 min)` in `ReminderService`; Brevo SMTP API if `BREVO_API_KEY` set; unsubscribe via `GET /api/reminders/unsubscribe?token=...` without login required
- [x] **Reminder unsubscribe** — HMAC-SHA256 verified token; sets `reminderEnabled=false` on user; no login required

## Phase 3 — Polish & Monetization
- [ ] CSP `connect-src` tightening (prod; build-time origin templating)
- [ ] Signup enumeration neutralization (generic response when forgot-password flow built)
- [ ] Password reset / forgot-password flow
- [ ] Multi-tenant isolation (org/team features)
- [ ] Real-time collaboration / presence
- [ ] Mobile-responsive polish (beyond current `sm|md|lg|xl` breakpoints)
- [ ] Analytics dashboard (entry heatmaps, vocabulary trends)
- [ ] Subscription / payment tier (free vs pro reflection providers)
- [ ] Custom domains + HTTPS on Render/Vercel

## Icebox
- [ ] Google OAuth SSO
- [ ] E2EE (AES-256-GCM encrypted content in Postgres)
- [ ] Redis-backed session store for horizontal scaling
- [ ] Kafka async pipeline for reminders/insights
- [ ] MongoDB for document-scale data
- [ ] External LLM integration (replace local TextSearch)
- [ ] Voice-first entry recording
- [ ] Widget / iOS Shortcuts integration