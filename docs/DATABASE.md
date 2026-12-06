# Database
> PostgreSQL 16 — the only data store. Flyway owns the schema. Hibernate validates only.

## 01 Engine & ORM
| Item | Detail |
|------|--------|
| Engine | PostgreSQL 16 |
| ORM | Spring Data JPA + Hibernate |
| ORM version | bundled with Spring Boot 3.3.4 |
| Migration tool | Flyway |
| Flyway locations | `classpath:db/migration` (V1__initial_schema.sql, V2__add_session_last_active.sql) |
| Hibernate ddl-auto | `validate` (never auto-DDL) |
| JPA property | `spring.jpa.open-in-view=false` |
| Database URL pattern | `jdbc:postgresql://${DB_HOST:localhost}:5432/${DB_NAME:journaldb}` |
| Connection pool | HikariCP (maximum-pool-size=5, minimum-idle=1) |
| Timezone | `hibernate.jdbc.time_zone=UTC` |

## 02 Entity Relationship Map
```
users (1) --- (*) entries
  user_id FK on entries.user_id → users.id
  
users (1) --- (*) sessions
  user_id FK on sessions.user_id → users.id
  sessions.token PK → sessions.table.primary key

users (1) --- (*) sent_reminders
  user_id FK on sent_reminders.user_id → users.id
  sent_reminders.id.send_date → LocalDate (composite with user_id)

entries (1) --- (*) entry_tags (junction)
  entry_id FK on entry_tags.entry_id → entries.id
  entry_tags.tag + entry_tags.tag_order (element collection)
```

## 03 Table Schemas
### `users`
| column | type | default | constraints | FK |
|--------|------|---------|-------------|----|
| id | VARCHAR(255) (PK) | — | not null, unique (email) | — |
| email | VARCHAR(255) | — | not null, unique | — |
| name | VARCHAR(255) | — | not null | — |
| timezone | VARCHAR(255) | "UTC" | not null | — |
| password_hash | VARCHAR(255) | — | not null | — |
| reminder_enabled | BOOLEAN | false | not null | — |
| reminder_time | VARCHAR(255) | "20:00" | not null | — |
| streak_alerts | BOOLEAN | true | not null | — |
| created_at | TIMESTAMP (or TIMESTAMPTZ) | now() | not null | — |

### `entries`
| column | type | default | constraints | FK |
|--------|------|---------|-------------|----|
| id | VARCHAR(255) (PK) | — | not null | — |
| user_id | VARCHAR(255) | — | not null | → users.id |
| entry_date | VARCHAR(10) (YYYY-MM-DD) | — | not null | — |
| content | TEXT | "" | — | — |
| mood | VARCHAR(50) | null | — | — |
| backfilled | BOOLEAN | false | not null | — |
| created_at | TIMESTAMP | now() | not null | — |
| updated_at | TIMESTAMP | now() | not null | — |
| **index** | `idx entries.user_id + entry_date` | — | — | — |
| **unique constraint** | `user_date_unique` on (user_id, entry_date) | — | — | — |

### `entry_tags` (element collection junction)
| column | type | default | constraints | FK |
|--------|------|---------|-------------|----|
| entry_id | VARCHAR(255) | — | not null, FK → entries.id | — |
| tag | VARCHAR(255) | — | — | — |
| tag_order | INT | — | — | — |

### `sessions`
| column | type | default | constraints | FK |
|--------|------|---------|-------------|----|
| token | VARCHAR(255) (PK) | — | not null | — |
| user_id | VARCHAR(255) | — | not null | → users.id |
| expires_at | TIMESTAMPTZ | — | not null | — |
| last_active_at | TIMESTAMPTZ | — | not null | — |

### `sent_reminders`
| column | type | default | constraints | FK |
|--------|------|---------|-------------|----|
| id.user_id | VARCHAR(255) | — | not null, PK (composite with send_date) | → users.id |
| id.send_date | DATE | — | not null, PK | — |
| status | VARCHAR(16) | "claimed" | not null | — |
| attempts | INT | 0 | not null | — |
| last_error | TEXT | null | — | — |
| channel | VARCHAR(16) | "email" | not null, default "email" | — |
| created_at | TIMESTAMP | now() | not null | — |
| updated_at | TIMESTAMP | now() | not null | — |

## 04 Authorization Policies
- **Session auth**: every authenticated request carries `journal_session` HttpOnly cookie. `SessionAuthFilter` resolves the session by token PK, validates `expiresAt > now` and `lastActiveAt + 12h > now`, stashes `User` in `CurrentUserHolder.ThreadLink`. Controllers call `CurrentUserHolder.requireUser()` which returns 401 if no user resolved.
- **Ownership scoping**: every entry/service call is scoped by `user_id`. Repository queries always filter by `user_id` (e.g. `findByUserIdAndDate`, `findByIdAndUserId`, `findByUserIdOrderByDateDesc`). The `userId` is derived from the session's `user_id` column, which is set from the token lookup in the filter.
- **No JWT, no Bearer tokens**: auth is purely cookie-based session.
- **CSRF**: `CsrfProtectionFilter` checks `Origin`/`Referer` against allowlist (Lax in dev, `SameSite=None; Secure` in prod). Mutations (PUT/POST/DELETE) rejected if origin not in allowlist.
- **Rate limiting**: in-memory Bucket4j — login 10/min by IP and normalized email, signup 10/hour by IP. Not shared across replicas.
- **Admin/unsafe endpoints**: `DELETE /api/account` deletes user + all entries + sessions. Requires auth (session cookie). `POST /api/import` processes arbitrary file content — validated but still restricted by input size limits (5MB max).

## 05 Migration Rules
- **Flyway baseline**: `spring.flyway.baseline-on-migrate=true` + `spring.flyway.fail-on-missing-locations=true`. On first run against a fresh DB, V1__initial_schema.sql is applied as the baseline. On subsequent runs against an already-migrated DB, Flyway baseline-silently adopts the current schema version.
- **Migration naming**: `V1__initial_schema.sql`, `V2__add_session_last_active.sql`. Prefix `V` + double underscore + descriptive name. `V` version order matters — Flyway runs in alphanumeric order.
- **Never hand-edit applied migrations**. If a schema change is needed, create a new `V3__*.sql` migration file and run `mvn flyway:migrate`. Do not modify `ddl-auto=validate` to `update` in production.
- **Rollback**: Flyway supports `mvn flyway:rollback` to target a specific version, but the project policy is: *if a change is needed after deploy, create a new migration that reverts the old change*. No destructive rollbacks in production without explicit approval.
- **Development workflow**: `mvn spring-boot:run` with a fresh Postgres (root compose `postgres:16-alpine`). Flyway auto-migrates on startup. If `ddl-auto=validate` rejects, check the migration version — ensure the schema matches the Flyway history table (`flyway_schema_history`).
- **Production**: `ddl-auto=validate` ensures the running schema is exactly what Flyway has recorded. Any manual `ALTER TABLE` is prohibited; create a new migration instead.
- **Unused/migrated-away columns**: if a column is removed from the entity, do NOT drop it from the DB immediately — mark it `@Deprecated` in the entity, keep the column with a note, and add a migration script later. The reverse is safer.