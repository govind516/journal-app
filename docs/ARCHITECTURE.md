# Architecture
> Principal-engineered full-stack journal application — Postgres-only, cookie-auth, Spring Boot + React.

## 01 System Overview
```text
Browser (React 18 + Vite, :5173 dev / nginx :80 prod)
  │  fetch /api/*, credentials:include (journal_session HttpOnly cookie)
  ▼
Spring Boot 3.3.4 (Java 21, :8000)
  │  SessionAuthFilter -> CurrentUserHolder -> controllers -> services -> Postgres
  ▼
PostgreSQL 16 (:5432, journaldb)
  │  tables: users, entries, sessions, sent_reminders
  │  Flyway V1__initial_schema.sql + V2__add_session_last_active.sql
  │  ddl-auto=validate (Hibernate); no Redis, no Kafka, no MongoDB
```

## 02 Tech Stack
| Layer | Technology | Version | Why |
|-------|------------|---------|-----|
| Web framework | Spring Boot | 3.3.4 | Opinionated Spring config, embedded Tomcat, actuator |
| Language | Java | 21 | Modern Java features, required by deploy target |
| ORM / JPA | Spring Data JPA | bundled with Spring Boot 3.3.4 | Hibernate as ORM, `ddl-auto=validate` |
| Database | PostgreSQL | 16 | Relational model; Flyway migrations; Supabase session pooler in prod |
| Migration tool | Flyway | baseline + V1-V2 | Schema versioning; `baseline-on-migrate` for dev adoption |
| Web framework (frontend) | React | 18 | Component model, SSR not needed |
| Build tool (frontend) | Vite 5 | — | HMR, fast builds, ES modules |
| CSS | Tailwind 4 | — | Utility-first, dark-mode, tree-shaking |
| State management | TanStack React Query | 5 | Server-state caching, offlineFirst, sync queue |
| Routing | React Router 6 | — | Nested routes, ProtectedRoute, code-splitting |
| API client | fetch in `src/lib/api.ts` | — | `credentials: include` for cookie-based auth |
| Testing | Vitest + MSW | 2.19.0 + 2.15.0 | Unit + contract tests against mock HTTP |
| CI | GitHub Actions | — | `mvn verify` + `npm test` + `npm run build` |
| Deployment | Render (backend) + Vercel (frontend) | — | Render: Java image; Vercel: Vite static + rewrite |
| Password hashing | PBKDF2-HMAC-SHA256 | 210k iterations, 16-byte salt | Deterministic, no external service |
| Rate limiting | Bucket4j (in-memory) | — | Login 10/min by IP/email, signup 10/hour by IP |
| CSRF | `CsrfProtectionFilter` | — | Origin/Referer allowlist (Lax dev, None+Secure prod) |

## 03 Project Structure
```
journal-app/
├─ backend/
│  └─ src/main/java/com/journal/
│     ├─ ai/                 → ReflectionProvider, LocalReflectionProvider, TextSearch
│     ├─ controller/         → 11 controllers under /api (Auth, Entry, Insights, Ask,
│     │                         Memory, Reflection, Import, Export, Settings, Account, Reminder)
│     ├─ service/            → AuthService, EntryService, InsightsService, AskService,
│     │                         MemoryService, ReflectionService, ImportService,
│     │                         EntryImportParser, BackupService, ReminderService,
│     │                         ReminderSchema, PasswordService, BrevoClient, SentryScrubber
│     ├─ filter/             → SessionAuthFilter, CsrfProtectionFilter,
│     │                         AuthRateLimitFilter, SecurityHeadersFilter
│     ├─ repository/         → UserRepository, EntryRepository, SessionRepository,
│     │                         SentReminderRepository (JpaRepository + custom queries)
│     ├─ model/              → User, Entry, Session, SentReminder, SentReminderId (JPA entities)
│     ├─ dto/                → ~30 request/response types (SignupRequest, LoginRequest,
│     │                         UserResponse, EntryWrite, EntryResponse, InsightsResponse,
│     │                         AskRequest/AskResponse, MemoryResponse, Badge, CalendarResponse,
│     │                         CalendarDay, TodayResponse, ReflectionResponse, ImportRequest/Response,
│     │                         TagCount, MoodPoint, SettingsPatch, ApiError, AskEntry, MonthReflection)
│     ├─ util/               → CurrentUserHolder (ThreadLocal<User>, requireUser() raises 401)
│     ├─ config/             → CorsConfig, WebMvcConfig (not standalone filter)
│     ├─ exception/          → ApiException, GlobalExceptionHandler
│     └─ JournalApplication.java
│     └─ resources/
│        ├─ application.properties  → port 8000, JDBC url, CORS, cookie settings,
│        │                                 ddl-auto=validate, Flyway locations, rate limit
│        └─ db/migration/           → V1__initial_schema.sql, V2__add_session_last_active.sql
├─ frontend/
│  └─ src/
│     ├─ pages/              → Today, Timeline, EntryDetail, Calendar, Insights, Ask,
│     │                         Settings, Auth, Landing, Unsubscribe
│     ├─ components/         → AppShell, ProtectedRoute, LockScreen, Onboarding,
│     │                         PageFade, PrivacyCard, ImportCard, EmberMark, UI components
│     ├─ lib/                → api.ts, queryClient.ts, session.ts, drafts.ts,
│     │                         syncQueue.ts, offlineCache.ts, lock.ts, dates.ts,
│     │                         normalize.ts, types.ts, theme.tsx
│     ├─ test/               → Vitest + MSW suites (auth, today, timeline, offline,
│     │                         settings/import, ask/insights, unsubscribe)
│     └─ App.tsx             → Routes with lazy-loaded pages, ProtectedRoute, shell
├─ compose.yml             → root Docker compose (postgres:16 + backend + frontend)
├─ render.yaml             → Render blueprint (backend web service only)
├─ backend/docker-compose.yml → local backend compose (Postgres only, deprecated)
├─ backend/pom.xml         → Maven 3.3.4, Spring Boot, JPA, Testcontainers
├─ frontend/package.json     → Vite 5, React 18, Tailwind 4, Vitest, MSW
└─ .husky/                 → commit-msg hook (commitlint @commitlint/config-conventional)
```

## 04 Request / Data Lifecycle (1 main flow)
1. **Client**: Browser renders React SPA (Vite dev proxy or prod build). User types in Today editor or navigates to a protected route.
2. **API call**: Frontend calls `fetch(`${BASE_URL}/api${path}`, {credentials: "include"})` — every request carries the `journal_session` HttpOnly cookie.
3. **Filter chain** (order matters):
   - `SecurityHeadersFilter` — adds `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`.
   - `AuthRateLimitFilter` — runs only on `POST /api/auth/login` and `POST /api/auth/signup`; Bucket4j in-memory buckets (10/min by IP, 10/hour by normalized email).
   - `CsrfProtectionFilter` — checks `Origin`/`Referer` against allowlist (Lax in dev, `SameSite=None; Secure` in prod). Rejects mutations from untrusted origins.
   - `SessionAuthFilter` — reads `journal_session` cookie → resolves `Session` by token PK → validates absolute expiry (`expiresAt > now`) and idle window (`lastActiveAt + 12h > now`) → stashes `User` in `CurrentUserHolder.ThreadLocal`. **Never rejects** the request; controllers call `CurrentUserHolder.requireUser()` for 401.
4. **Controller** — dispatches to service layer with validated DTO. Controllers that require auth call `CurrentUserHolder.requireUser()` which throws `ApiException(401 "Please sign in to continue")` if no user resolved.
5. **Service layer** — business logic: validation, JPA repository calls, PBKDF2 password verify, HMAC unsubscribe token, in-memory rate limits, `@Scheduled` reminder tick.
6. **Postgres** — JDBC → Hibernate (read-only `ddl-auto=validate`) → Flyway-verified schema (`users`, `entries`, `entry_tags`, `sessions`, `sent_reminders`). All entities use native SQL types (VARCHAR, TEXT, TIMESTAMP, BOOLEAN).
7. **Response** → JSON back through filter chain → `ApiError` shape on failure → frontend TanStack Query cache update → UI update (save indicator, insights refresh, etc.).
8. **Cleanup**: `CurrentUserHolder.clear()` in `SessionAuthFilter.doFilterInternal()` finally block after each request.

## 05 Storage Strategy
- **PostgreSQL 16** is the only data store. Tables: `users`, `entries`, `entry_tags` (junction), `sessions`, `sent_reminders`.
- **Hibernate** `ddl-auto=validate` — never auto-DDL; schema owned by Flyway.
- **Flyway** migrations: `V1__initial_schema.sql` (creates users, entries, entry_tags, sessions, sent_reminders, sequences), `V2__add_session_last_active.sql` (adds `last_active_at` to sessions).
- **No Redis, no Kafka, no MongoDB** in MVP. Sessions live in the `sessions` table; rate limiting buckets are in-memory JVM only (reset on restart).
- **Build artifacts**: frontend `dist/` (nginx serving in prod), backend fat JAR (multi-stage Maven/Temurin 21 JRE Alpine).
- **Session TTL**: 30 days absolute (`SESSION_DAYS = 30`), 12h idle timeout. Expired sessions cleaned by daily purge in `AuthService.evictOldestBeyondCap` and `SessionAuthFilter` (delete if `expiresAt <= now`).
- **Backup**: `pg_dump` via `db-backup` compose service; daily interval (`BACKUP_INTERVAL_SECONDS` default 86400), 7-day retention (`BACKUP_RETENTION_DAYS` default 7). Artifacts on persistent `journal_backups` volume.

## 06 External Integrations
| Service | Purpose | Configured via |
|---------|---------|--------------|
| Supabase (session pooler) | Production Postgres connection pool; `jdbc:postgresql://<host>:5432/journaldb?sslmode=require` | `SPRING_DATASOURCE_URL` env var (manual in Render dashboard) |
| Brevo (SMTP API) | Reminder email nudges | `REMINDER_SIGNING_SECRET` + `BREVO_API_KEY` env vars (prod fail-fast if signing secret missing) |
| Sentry | Error reporting (content/scrubbed) | `sentry-spring-boot-starter-jakarta` dependency; auto-configured |
| Render | Backend hosting | `render.yaml` — service plan/region, env vars |
| Vercel | Frontend hosting | `frontend/` as root dir; `VITE_API_BASE_URL` baked at build time |

## 07 Deployment Target
- **Backend**: Render (`render.yaml`). Multi-stage Docker image (`maven → temurin:21-jre-alpine`), `ENTRYPOINT java -jar app.jar`, listens port 8000 (or `$PORT` from Render). Env vars in Render dashboard: `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `APP_CORS_ORIGINS_PROD`, `REMINDER_SIGNING_SECRET`, `SPRING_PROFILES_ACTIVE=prod`. No database resource in Render — Postgres lives on Supabase, managed outside Render.
- **Frontend**: Vercel (`compose.yml` → `frontend` Docker image → Vercel Git integration). Multi-stage: `node:22-alpine → nginx:alpine`. `VITE_API_BASE_URL` baked at build time (empty string for same-origin proxy strategy, or deployed backend URL for direct-backend strategy). `nginx.conf` SPA fallback (`try_files $uri $uri/ /index.html`).
- **Two-pass deploy order**:
  1. Pass 1: Create Render backend service from `render.yaml`. Set `SPRING_DATASOURCE_URL/PASSWORD` from local `.env`, `REMINDER_SIGNING_SECRET` (openssl rand -base64 32), leave `APP_CORS_ORIGINS_PROD` empty initially. Frontend URL not yet known.
  2. Pass 2: Import repo on Vercel, set root directory to `frontend/`. Set `VITE_API_BASE_URL=https://<backend>.onrender.com`. Deploy.
  3. Pass 3: Back in Render, set `APP_CORS_ORIGINS_PROD=https://<frontend>.vercel.app` and redeploy backend. Until this matches the real frontend origin, backend boots fail-fast and browsers block API calls.
- **Local dev**: `docker compose up -d` (root compose, postgres + backend + frontend). Backend on `:8000`, frontend on `:5173`. Vite proxies `/api → 127.0.0.1:8000` with `credentials: include`. To expose Postgres on host: uncomment `ports: 5432:5432` in `compose.yml`.

## 08 Scalability & Future Notes
- **Horizontal scaling**: session buckets are in-memory JVM — not shared across replicas. To scale, replace with Redis-backed session store or external shared store (new ADR). Same concern for `REMINDER_SIGNING_SECRET` — currently generated locally; for replicated instances, persist to a shared store (Parameter Store, Vault, etc.).
- **Session store**: currently DB-backed (`sessions` table with `expiresAt`). At higher scale, consider a dedicated session store (Redis with TTL) while keeping DB cleanup as fallback.
- **Ask/Local reflection**: today only reads user's own entries via `TextSearch` (full-rank match on content). A future cloud provider could plug in behind `app.ai.provider` without changing controller/service contracts.
- **Reminders**: scheduler is single-JVM (`@Scheduled fixedDelay`. Multiple instances would need coordinated scheduling or a external trigger (e.g., Cloud Scheduler, Sidekiq). Idempotency already built into `sent_reminders` PK `(user_id, send_date)` — concurrent runs race on constraint, loser skips.
- **CSP**: currently no `connect-src` restriction in dev; prod CSP would need build-time origin templating (nginx entrypoint with envsubst). Revisit when prod headers are configured.
- **Future**: OAuth 2.0 SSO, read-replica for analytics, document-shaped data for MongoDB if unstructured content scale becomes an issue, E2EE as a deliberate feature (not claimed today).