# API Reference
> All endpoints under `/api`. Auth is cookie-based: `journal_session` HttpOnly cookie, no `Authorization: Bearer` header.

## 01 Conventions
| Item | Value |
|------|-------|
| Base URL | `http://localhost:8000` (dev) / `https://<backend>.onrender.com` (prod) |
| Versioning | none (single version; `/api` prefix stable) |
| Content-Type | `application/json` for request/response bodies |
| Auth mechanism | `journal_session` HttpOnly cookie — set via `Set-Cookie` on login/signup; sent automatically by browser with `credentials: include` |
| Date format | `YYYY-MM-DD` for `entry_date`, `entry_date` path/query params |
| Status codes | 200 (OK), 204 (No Content), 400 (Bad Request), 401 (Unauthenticated), 404 (Not Found), 409 (Conflict), 422 (Unprocessable Entity), 429 (Too Many Requests) |
| Error shape | `{ detail: "human readable message" }` wrapped in `ApiError` DTO |
| Pagination | optional `limit` query param (default 100, clipped to 1–200) on `/api/entries` list |
| Search | optional `search`, `tag`, `mood` query params on `/api/entries` list |

## 02 Authentication
| Aspect | Detail |
|--------|-------|
| Login sets cookie | `POST /api/auth/login` → `Set-Cookie: journal_session=<token>; Path=/; HttpOnly; SameSite=Lax` (dev) or `SameSite=None; Secure` (prod) |
| Logout clears cookie | `POST /api/auth/logout` → clears `journal_session` cookie on client |
| Me endpoint | `GET /api/auth/me` → returns current `UserResponse`; 401 if no session |
| Cookie attributes | `HttpOnly`, `Path=/`, `SameSite=Lax` (dev, `SPRING_PROFILES_ACTIVE=!prod`) or `SameSite=None; Secure` (prod, `SPRING_PROFILES_ACTIVE=prod`). `Secure` driven by `app.cookie.secure` property. |
| Auth flow | Cookie set on signup/login → browser autosends on same-origin/subsequent requests → `SessionAuthFilter` resolves session → `CurrentUserHolder` → controller calls `requireUser()` for 401 gate. |

## 03 Endpoints
### Auth
| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| POST | `/api/auth/signup` | none | Create account + start session; returns `UserResponse`; 409 if email exists; 429 if rate-limited |
| POST | `/api/auth/login` | none | Credential verify + start session; returns `UserResponse`; 401 if bad creds; 429 if rate-limited |
| POST | `/api/auth/logout` | session | Clear server session + client cookie; 204 No Content |
| GET | `/api/auth/me` | session | Return authenticated user `UserResponse`; 401 if not authenticated |

### Entries
| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/api/entries/today` | session | Return today's entry (`TodayResponse` with `EntryResponse` or null) |
| GET | `/api/entries/date/{entryDate}` | session | Return entry by date (`EntryResponse` or null) |
| PUT | `/api/entries/date/{entryDate}` | session | Write/save entry for date; validates mood if supplied, cleans tags, upserts by user_id+date; returns `EntryResponse` |
| GET | `/api/entries/` | session | List entries with optional search/tag/mood filters and `limit`; returns `List<EntryResponse>` |
| GET | `/api/entries/{entryId}` | session | Get entry by ID (`EntryResponse`); 404 if not found or not user's entry |
| DELETE | `/api/entries/{entryId}` | session | Delete entry by ID; 204 No Content; 404 if not found |
| GET | `/api/entries/calendar/{year}` | session | Return calendar grid for year; `CalendarResponse` with `List<CalendarDay>` |
| GET | `/api/entries/on-this-day/{entryDate}` | session | Return prior-year entries same month-day; `List<EntryResponse>` (max 20) |

### Insights
| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/api/insights` | session | Compute streaks, moods, tags, badges; returns `InsightsResponse` |

### Ask
| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| POST | `/api/ask` | session | Pose a question; answer retrieved from user's own entries locally; returns `AskResponse` (`answer`, `entries` list, `source`) |

### Memory
| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/api/memory` | session | Mine local signals from user's entries (top phrases, returning tags, prevailing mood, anniversary); returns `MemoryResponse` (`signals` list) |

### Reflection
| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/api/reflection/{yearMonth}` | session | Monthly reflection narrative; `ReflectionResponse` (month, title, entries, writingDays, topMood, topTags, longestEntryId, longestEntryDate, longestWords, narrative) |
| GET | `/api/reflection/current` | session | Return current month reflection; `ReflectionResponse` |

### Import
| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| POST | `/api/import` | session | Import journal from markdown/json/csv/dayone; request body `ImportRequest` (`filename`, `format`, `contentBase64`); returns `ImportResponse` (`imported`, `skipped`, `errors`) |

### Export
| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/api/export/markdown` | session | Export all entries as markdown; `text/plain` with `Content-Disposition: attachment; filename="my-journal.md"` |
| GET | `/api/export/json` | session | Export all entries as JSON; `application/json` with `Content-Disposition: attachment; filename="my-journal.json"` |

### Settings
| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/api/settings` | session | Return current user `UserResponse` |
| PATCH | `/api/settings` | session | Update user settings; request `SettingsPatch` (`name`, `timezone`, `reminderEnabled`, `reminderTime`, `streakAlerts`); returns `UserResponse` |

### Account
| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| DELETE | `/api/account` | session | Delete account + all entries + sessions; clear cookie; 204 No Content |

### Reminders
| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/api/reminders/unsubscribe` | none | Verify HMAC token; if valid, set `reminderEnabled=false` on user; returns `Unsubscribed` (`ok: boolean`) |

## 04 Per-Resource JSON Shapes (real field names from code)

### SignupRequest
```json
{
  "email": "user@example.com",
  "password": "minimum 8 chars",
  "name": "Full Name",
  "timezone": "UTC"
}
```

### LoginRequest
```json
{
  "email": "user@example.com",
  "password": "correct password"
}
```

### UserResponse
```json
{
  "id": "string",
  "email": "user@example.com",
  "name": "Full Name",
  "timezone": "UTC",
  "reminderEnabled": false,
  "reminderTime": "20:00",
  "streakAlerts": true,
  "createdAt": "2026-09-01T00:00:00Z"
}
```

### EntryWrite
```json
{
  "date": "2026-09-09",
  "content": "Today I wrote...",
  "mood": "grateful",
  "tags": ["morning", "tea"],
  "backfilled": false
}
```

### EntryResponse
```json
{
  "id": "string",
  "date": "2026-09-09",
  "content": "Today I wrote...",
  "mood": "grateful",
  "tags": ["morning", "tea"],
  "backfilled": false,
  "createdAt": "2026-09-09T07:00:00Z",
  "updatedAt": "2026-09-09T09:30:00Z"
}
```

### TodayResponse
```json
{
  "date": "2026-09-09",
  "entry": { ...EntryResponse } | null
}
```

### InsightsResponse
```json
{
  "currentStreak": 3,
  "longestStreak": 7,
  "totalEntries": 23,
  "writingDays": 23,
  "moodCounts": {"calm": 8, "grateful": 12, "pensive": 3},
  "moodPoints": [{"date": "2026-09-09", "mood": "grateful"}, ...],
  "tagCounts": [{"tag": "work", "count": 5}, {"tag": "travel", "count": 3}],
  "badges": [
    {"name": "First Ink", "description": "Write your first reflection", "unlocked": true},
    {"name": "7-Day Reflection", "description": "Keep a seven-day writing rhythm", "unlocked": false}
  ]
}
```

### AskRequest
```json
{
  "question": "What am I struggling with lately?"
}
```

### AskResponse
```json
{
  "answer": "Based on your entries...",
  "entries": [
    {"id": "entry-1", "date": "2026-09-09", "excerpt": "...", "mood": "grateful"}
  ],
  "source": "local"
}
```

### MemoryResponse
```json
{
  "signals": [
    {
      "kind": "phrase",
      "title": "\"light\" keeps returning",
      "detail": "You have written about it 3 times.",
      "entryIds": ["entry-1"]
    },
    {
      "kind": "tag",
      "title": "#work is a thread",
      "detail": "2 pages carry this thread.",
      "entryIds": ["entry-2", "entry-3"]
    }
  ]
}
```

### Badge
```json
{
  "name": "First Ink",
  "description": "Write your first reflection",
  "unlocked": true
}
```

### CalendarResponse
```json
{
  "year": 2026,
  "days": [
    {"date": "2026-09-01", "words": 42, "entryId": "entry-1"},
    {"date": "2026-09-15", "words": 17, "entryId": "entry-3"}
  ]
}
```

### CalendarDay
```json
{
  "date": "2026-09-09",
  "words": 128,
  "entryId": "entry-1"
}
```

### TodayResponse (simplified for single entry)
```json
{
  "date": "2026-09-09",
  "entry": { ...EntryResponse }
}
```

### ReflectionResponse
```json
{
  "month": "2026-09",
  "title": "Your September",
  "entries": 15,
  "writingDays": 12,
  "topMood": "grateful",
  "topTags": [{"tag": "morning", "count": 8}, {"tag": "work", "count": 5}],
  "longestEntryId": "entry-1",
  "longestEntryDate": "2026-09-15",
  "longestWords": 87,
  "narrative": "September held 15 pages across 12 days..."
}
```

### ImportRequest
```json
{
  "filename": "journal.md",
  "format": "markdown",
  "contentBase64": "JVBERi0xLjQK..."
}
```

### ImportResponse
```json
{
  "imported": 5,
  "skipped": 1,
  "errors": ["Entry 3: invalid creationDate, skipped"]
}
```

### SettingsPatch
```json
{
  "name": "New Name",
  "timezone": "America/New_York",
  "reminderEnabled": true,
  "reminderTime": "09:00",
  "streakAlerts": false
}
```

### Unsubscribed
```json
{
  "ok": true
}
```

## 05 Error Format
All error responses body is `{ detail: "..." }` with HTTP status code matching the semantics:
- 400: Bad Request — validation, bad date format, unknown mood, duplicate date in import
- 401: Unauthenticated — missing/invalid session cookie, `CurrentUserHolder.requireUser()` throw
- 404: Not Found — entry not found, account not found, unsubscribe link invalid/expired
- 409: Conflict — email already registered (signup)
- 422: Unprocessable Entity — invalid date format, unknown mood, entry date mismatch
- 429: Too Many Requests — login/signup rate limit exceeded
- 500: Internal Server Error — unexpected (logged, surface generic message)

Example 400 response:
```json
{ "detail": "Use a valid YYYY-MM-DD date" }
```

Example 401 response:
```json
{ "detail": "Please sign in to continue" }
```

Example 409 response:
```json
{ "detail": "An account with that email already exists" }
```

## 06 Rate Limiting
| Endpoint | Key | Budget |
|----------|-----|--------|
| `POST /api/auth/login` | client IP | 10/min |
| `POST /api/auth/login` | email (`strip().toLowerCase()`) | 10/min |
| `POST /api/auth/signup` | client IP | 10/hour |

Over budget → 429 with `ApiError` body and `Retry-After` header. Buckets live in JVM memory — reset on restart, not shared across replicas.

## 07 Webhooks / Outbound
- `ReminderService` → Brevo SMTP API: sends daily nudge email to opted-in users who have a written entry for today. Fires every 10 minutes via `@Scheduled`. Requires `BREVO_API_KEY` and `REMINDER_SIGNING_SECRET` in env. No other outbound integrations in MVP.

## 08 Error Format Summary
| Status | Body | Meaning |
|--------|------|---------|
| 200 | any JSON payload | OK |
| 204 | none (empty body) | No Content (logout, delete) |
| 400 | `{ detail: "..." }` | Bad request — validation/invalid input |
| 401 | `{ detail: "Please sign in to continue" }` | Unauthenticated |
| 404 | `{ detail: "Entry not found" }` | Not found |
| 409 | `{ detail: "An account with that email already exists" }` | Conflict |
| 422 | `{ detail: "Use a valid YYYY-MM-DD date" }` | Unprocessable |
| 429 | `{ detail: "Too many attempts", Retry-After: <seconds> }` | Rate limited |

---
*All request/response shapes copied from actual DTO classes in `backend/src/main/java/com/journal/dto/`. Auth is cookie-based; no `Authorization: Bearer` header is used at any endpoint.*