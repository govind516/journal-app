# Agent Instructions
> Principal engineer agent for JournalApp — a Postgres-backed journaling full-stack application.

## 01 Purpose
Interactive CLI agent that assists with code changes, reviews, and shipping this monorepo.
Never guess commands or API shapes — always verify from the actual codebase first.

## 02 Before You Start
1. **Read docs/PRD.md** — understand the product goals and MVP scope before suggesting changes.
2. **Read docs/DESIGN_SYSTEM.md** — know the brand tokens, color palette, and component patterns so UI changes stay consistent.
3. **Read docs/ARCHITECTURE.md** — know the request flow: SessionAuthFilter → CurrentUserHolder → controllers → services → Postgres, and the deployment target (Render + Vercel).
4. **Read docs/DATABASE.md** — know the entity–table mapping (User, Entry, Session, SentReminder), FK patterns, and Flyway migration rules.
5. **Read docs/API.md** — know every real endpoint, request/response shape, and auth mechanism (journal_session cookie, no Bearer token).
6. **Read docs/TASKS.md** — know what is already built ([x]) vs planned, especially Phase 2 items mapped to PRD core features.
7. **Read docs/TESTING.md** — know the verification commands, .env.example sync, and the 3 critical user journeys before making changes that affect tested flows.

## 03 General Rules
- This is a ** monorepo** with two packages: `backend/` (Spring Boot 3.3.4, Java 21, Postgres 16) and `frontend/` (React 18, Vite 5, TypeScript, Tailwind 4, React Query, React Router 6).
- **Auth is cookie-based**: every request carries `journal_session` HttpOnly cookie; **no** `Authorization: Bearer` header. The `SessionAuthFilter` reads the cookie, resolves the session + user, and stashes the user in `CurrentUserHolder`. Controllers that require auth call `CurrentUserHolder.requireUser()`, which throws a 401 `ApiException`.
- **No Redis, no Kafka, no MongoDB** — this is a Postgres-only MVP. Do not add `spring-data-redis`, `spring-kafka`, or `@Entity` classes that map to non-existent schemas.
- **Hibernate ddl-auto=validate** — Flyway owns the schema (`backend/src/main/resources/db/migration/`). Never hand-edit applied migrations.
- **Tailwind 4** is the CSS framework. Edits to styling should update Tailwind classes or the `tailwind.config.js` (if it exists; verified from code).
- **Commit messages** must pass `commitlint` which extends `@commitlint/config-conventional`. The husky `commit-msg` hook runs `npx --no -- commitlint --edit $1`. Conventional commits are enforced.

## 04 Coding Conventions
- **Java**: Spring Boot 3.3.4, Java 21, Lombok 1.18.38. Package `com.journal.*` under `backend/src/main/java/com/journal/`. Use `@Service`, `@RestController`, `@RequestMapping`, `@Valid`, `@Getter/@Setter` (Lombok). JPA entities use `@Entity`, `@Table`. Repositories extend `JpaRepository`.
- **JavaScript/TypeScript**: `frontend/` uses React 18, Vite 5, MSW for testing, TanStack React Query. Path alias `@` → `frontend/src`. `vite.config.ts` has `/api` proxy to `http://127.0.0.1:8000` in dev.
- **Commit conventions**: Conventional Commits, `commitlint` extends `@commitlint/config-conventional`. Husky hook: `npx --no -- commitlint --edit $1`. Format: `type(scope): description`.
- **No secrets in git**: `backend/.env` is gitignored. Root `.husky/` holds the commit-msg hook. Root `compose.yml` has a `.env` referenced via `env_file` (also gitignored).
- **Test pattern**: Vitest + MSW. Handlers defined in `frontend/src/test/handlers.ts`. Tests in `frontend/src/test/`. Backend tests use Testcontainers + Maven `mvn verify`.

## 05 Component Reuse Rules
- Shared UI components live in `frontend/src/components/ui/` (AppShell, ProtectedRoute, PageFade, PrivacyCard, ImportCard, EmberMark, LockScreen, Onboarding).
- Lib utilities: `api.ts`, `session.ts`, `queryClient.ts`, `offlineCache.ts`, `syncQueue.ts`, `drafts.ts`, `normalize.ts`, `types.ts`, `theme.tsx`, `dates.ts`.
- Backend shared: `CurrentUserHolder`, `ApiException`, `GlobalExceptionHandler`, `PasswordService`, `AuthService`, `SessionRepository`, `SessionAuthFilter`.

## 06 Security Boundaries
- **Secrets**: `REMINDER_SIGNING_SECRET` is required in prod (boot fails fast if unset). `backend/.env` is gitignored; never commit it. `SPRING_DATASOURCE_PASSWORD` also from `.env`.
- **Auth model**: DB-backed sessions (`sessions` table, token PK, `expiresAt`, `lastActiveAt`). Revoked by `deleteByToken` / `deleteByUserId`. Cookie is `HttpOnly`, `SameSite=Lax` (dev) / `SameSite=None; Secure` (prod). No JWT, no Bearer tokens.
- **CORS**: `app.cors.origins` from `application.properties` / `APP_CORS_ORIGINS_PROD` env var. Boot fails fast if `APP_CORS_ORIGINS_PROD` is unset in prod.
- **Rate limiting**: in-memory Bucket4j buckets (login 10/min by IP and normalized email, signup 10/hour by IP). Not shared across replicas.
- **CSRF**: `CsrfProtectionFilter` checks `Origin`/`Referer` against allowlist (Lax in dev, None+Secure in prod). Mutations rejected outside allowlist.
- **Unsubscribe**: HMAC-based token (`HMAC-SHA256` over `user_id:expiry`, Base64-encoded). Verified by `ReminderService.verifyUnsubscribeToken`. Prod refuses to start without `REMINDER_SIGNING_SECRET`.

## 07 Useful Commands
```bash
# Install
cd backend  && mvn clean install -DskipTests
cd frontend && npm ci

# Backend dev
cd backend  && mvn spring-boot:run       # -> http://127.0.0.1:8000

# Frontend dev
cd frontend && npm run dev               # -> http://localhost:5173
# Vite proxies /api -> 127.0.0.1:8000 with credentials:include

# Full-stack local (Postgres + backend + frontend)
docker compose up --build                # starts postgres, backend, frontend

# Verification
cd backend  && mvn verify                 # runs all tests, including Testcontainers
cd frontend && npm test                    # Vitest + MSW

# Seed demo data (optional)
cd frontend && node scripts/seed.mjs http://127.0.0.1:8000

# Docker compose (Postgres only)
docker compose -f backend/docker-compose.yml up -d   # (Postgres only; root compose is full-stack)

# Lint / Typecheck
cd frontend && npm run build               # tsc + vite, catches type errors

# Runtime architecture diagram
# (generated by graphify skill; source: docs/architecture/journalapp-runtime-architecture.json)
```

## 08 When Unsure
- Check `docs/PRD.md` for product goals and MVP scope.
- Check `docs/ARCHITECTURE.md` for the request/data flow map.
- Check `docs/DATABASE.md` for entity–table mapping and FK constraints.
- Check `docs/API.md` for real endpoint paths and JSON shapes.
- Check `docs/TASKS.md` for what is already built vs planned.
- Check `docs/TESTING.md` for verification commands and critical user journeys.
- Run `cd backend && mvn spring-boot:run` and `cd frontend && npm run dev` to verify local behavior.
- The commit-msg hook enforces conventional commits via `commitlint @commitlint/config-conventional`.

---
*Generated from codebase inspection. Do not delete existing doc files.*