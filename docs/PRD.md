# Product Requirements Document
> A private, personal journal web application — quiet daily writing, timeline/calendar, insights, "on this day" memories, ask-your-journal, import/export, and reminders.

## 01 Product Overview
| Product Name | JournalApp |
|-------------|-----------|
| Tagline | Quiet daily writing, memories that matter |
| Description | A full-stack journal application where users write daily entries, reflect on their writing history, gain insights (streaks, moods, badges), ask questions of their own entries, remember "on this day" moments, import/export journal data, and manage reminder notifications — all backed by a single Postgres database. |

## 02 Problem
People want a simple, private place to capture daily thoughts and reflect on patterns over time. Existing solutions are either too complex (note-taking apps with too many features), not private enough (cloud-synced with default public sharing), or lack reflection tools (no built-in insights, streaks, or "on this day" memories). There is no lightweight journal that combines daily writing with built-in reflection, memory retrieval, and gentle reminder nudges — all backed by a user's own data in their control.

## 03 Goals
- Provide a quiet, focused writing experience for daily entries.
- Automatically surface insights: streaks, mood trends, tag frequencies, badges.
- Enable "on this day" memory retrieval for the same calendar date in prior years.
- Allow users to ask questions of their own journal entries (local text search over their own writing).
- Provide import (markdown, json, csv, dayone) and export (markdown, json) of journal data.
- Send gentle reminder emails to write, with unsubscribe links that work without login.
- Keep user data under the user's control — Postgres-only, no third-party databases.

## 04 Target Users
- **Primary**: Individuals seeking a private, focused place for daily reflection.
- **Secondary**: People who want to recover memories from past entries ("on this day").
- **Quote**: "> I need a place that feels like a quiet corner — no noise, just my own words. — Demo Writer"

## 05 Core MVP Features
| Feature | What it does | Status |
|---------|-------------|--------|
| Auth (signup/login/logout) | Create account, start DB-backed session, persist `journal_session` HttpOnly cookie, login required for protected routes. | Built |
| Today editor | Write/edit one entry per date; autosave via PUT `/api/entries/date/{date}`; save status indicator. | Built |
| Timeline | Browse all entries by month, filter by search/tag/mood, relative date labels, entry count. | Built |
| Insights | Streaks, longest streak, total entries, writing days, mood distribution, tag counts, badges ("First Ink", "3-Day Rhythm", "7-Day Reflection", "Seasonal Writer"). | Built |
| "On this day" | Show entries from prior years on the same calendar date, excluding the current entry. | Built |
| Ask your journal | Pose a question; answer retrieved from user's own entries via local TextSearch/ReflectionProvider (no external LLM). | Built |
| Import | Import from markdown, json, csv, dayone formats via POST `/api/import`. Base64-encoded content. | Built |
| Export | Export all entries as markdown or JSON via GET `/api/export/markdown` and `/api/export/json`. | Built |
| Settings | Update name, timezone, reminder enabled/time, streak alerts. | Built |
| Account deletion | Delete account + all entries + sessions; clear cookie. | Built |
| Reminders | Daily nudge email (scheduled every 10 min) to users who opted in; unsubscribe without login via HMAC token. | Built |

## 06 User Flows
### Flow 1: Write & Save a Daily Entry
1. User navigates to `/app` (Today page) — if no entry for today, blank editor shown.
2. User types content, optional mood tag, saves.
3. Frontend calls PUT `/api/entries/date/{date}` with `{content, mood, tags}`.
4. Backend validates mood (if supplied), cleans tags, upserts entry (idempotent by user_id + date).
5. Entry autosaves after ~850ms debounce; save indicator shows "Saved just now".
6. TanStack Query invalidates `/api/entries/today` and `/api/insights`.

### Flow 2: Sign up → Write first entry → View insights
1. POST `/api/auth/signup` with `{email, password, name}` → returns `UserResponse`, sets `journal_session` cookie.
2. User navigates to `/app` → Today page loads (blank for new user).
3. User writes first entry, saves → entry created.
4. User navigates to `/app/insights` → Insights page loads, computes streaks, moods, badges from entries.
5. User sees "First Ink" badge if this is the first entry.

### Flow 3: Reminder nudge → unsubscribe
1. User opts into reminders via Settings → toggle "reminder enabled".
2. Every 10 minutes, `ReminderService.sendDueReminders()` runs.
3. For each user with `reminderEnabled=true` and a written entry for today, Brevo SMTP email sent with unsubscribe link.
4. Unsubscribe link (`GET /api/reminders/unsubscribe?token=...`) verifies HMAC token → sets `reminderEnabled=false` — no login required.

### Flow 4: "On this day" memory
1. User navigates to a date in the timeline/calendar.
2. System shows entries from prior years on the same month-day (e.g., Sept 9, 2023 entry shown when viewing Sept 9, 2024).
3. User can click an old entry to view it in the Today editor (read-only).

### Flow 5: Import journal entries
1. User selects file (markdown, json, csv, or dayone).
2. Frontend reads file, encodes content to base64, POST `/api/import` with `{filename, format, contentBase64}`.
3. Backend parses format, validates, inserts entries (skips duplicates by user_id + date).
4. Response: `{imported, skipped, errors}`.

## 07 Functional Requirements
| ID | Requirement | Priority |
|---|------------|----------|
| FR-01 | Users can signup with email+password; session cookie `journal_session` set HttpOnly. | High |
| FR-02 | Users can login with email+password; existing session extended or new one created. | High |
| FR-03 | Users can logout; session cookie cleared, server session revoked. | High |
| FR-04 | Authenticated users can PUT `/api/entries/date/{date}` to write/save one entry per date. | High |
| FR-05 | Authenticated users can GET `/api/entries/today` to view today's entry. | High |
| FR-06 | Authenticated users can GET `/api/entries/date/{date}` to view entry by date. | Medium |
| FR-07 | Authenticated users can GET `/api/insights` for streaks, moods, tags, badges. | High |
| FR-08 | Authenticated users can GET `/api/memory` for "local" signals (top phrases, returning tags, prevailing mood, anniversary). | Medium |
| FR-09 | Authenticated users can GET `/api/reflection/{year-month}` for monthly reflection narrative. | Medium |
| FR-10 | Authenticated users can POST `/api/ask` with a question; answer retrieved from own entries locally. | Medium |
| FR-11 | Authenticated users can GET `/api/entries/on-this-day/{date}` for same-date prior entries. | Low |
| FR-12 | Authenticated users can import from markdown, json, csv, dayone via POST `/api/import`. | Medium |
| FR-13 | Authenticated users can export as markdown or JSON via GET `/api/export/*`. | Medium |
| FR-14 | Authenticated users can update settings (name, timezone, reminder, streak alerts) via PATCH `/api/settings`. | Low |
| FR-15 | Authenticated users can DELETE their account via DELETE `/api/account`; all data revoked, cookie cleared. | Low |
| FR-16 | Opted-in users receive daily reminder email; unsubscribe via HMAC token without login. | Low |
| FR-17 | Rate limiting: login 10/min by IP/email, signup 10/hour by IP. | High |
| FR-18 | CSRF protection: mutations Origin/Referer must match allowed origins (Lax dev, None+Secure prod). | High |

## 08 Non-Functional Requirements
| ID | Requirement | Target |
|---|------------|--------|
| NFR-01 | Postgres 16 as the only database; Flyway owns schema; Hibernate `ddl-auto=validate`. | Must |
| NFR-02 | Session-backed auth (no JWT); session token 32-byte SecureRandom, 30-day absolute + 12h idle TTL, max 5 per user. | Must |
| NFR-03 | API responses JSON; error shape: `{detail: string}` in `ApiError` DTO. | Must |
| NFR-04 | Dev: JDK 21, Maven 3.9+, Node 22, Docker. CI: JDK 21, `mvn verify` + Sonar, Node 22, `npm test` + `npm run build`. | Must |
| NFR-05 | OpenAPI 3.1 docs via SpringDoc at `/api-docs`; Swagger UI at `/swagger-ui.html` (dev only, disabled in prod). | Nice |
| NFR-06 | Tailwind 4 for styling; light/dark support via CSS variables (`:root`, `.dark`). | Must |
| NFR-07 | Page load < 2s for /api/insights with 100 entries. | Should |
| NFR-08 | Email reminders sent every 10 minutes; each user processed once per day. | Must |
| NFR-09 | Backend startup < 30 seconds with Flyway baseline on fresh DB. | Must |
| NFR-10 | No Redis, no Kafka, no MongoDB in MVP. | Must |

## 09 Success Metrics
- 100 daily active users can signup, write, and save an entry within 60 seconds.
- Insights page loads and displays streaks/badges correctly for users with ≥ 3 entries.
- "On this day" correctly shows prior-year entries for the same month-day.
- Ask feature returns relevant entries from the user's own writing (no external LLM calls).
- Import succeeds for markdown/json/csv formats; duplicates are skipped.
- Reminder emails sent to opted-in users; unsubscribe works without login.
- Zero JWT, zero Redis, zero Kafka — Postgres-only MVP confirmed.

## 10 Out of Scope
- External LLM calls or AI text generation ( Ask uses local text search over own entries only).
- Google OAuth or any third-party SSO.
- E2EE (end-to-end encryption) — journal content is server-readable plaintext in Postgres.
- Redis caching, RabbitMQ/Kafka queues, or any external async pipeline.
- Mobile native apps — web-only (React SPA).
- Multi-tenant isolation (single instance, one user per account; no org/team features).
- Real-time collaboration or presence.
- Password reset/forgot-password flow.
- CSP or Report-Only policies (out of MVP scope; revisit when prod headers are configured).