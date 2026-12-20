# NtoshiSoft Framework 2.0

An enterprise-grade PHP MVC application framework with a polished admin workspace, a built-in REST API, a Model Context Protocol (MCP) server, AI readiness, a WordPress-style theme system, fast cached server-side DataTables and two production-ready workspace modules: **Team Chat** and **Boardroom (Jitsi Meet)**.

The framework is domain-neutral. The bundled application is a working reference implementation - Clients, Content, Users, Activity Log, Team Chat, Boardroom, Settings, Appearance, Developer hub, AI Assistant and Profile - that you can bend toward any business application.

- **In-app docs:** `/docs` (at `http://localhost/ntoshisoft-refactor/public/docs`)
- **AI-friendly map:** `/llms.txt`
- **Machine-readable manifest:** `/api/v1/ai/manifest`
- **Deep-dive references:** [`docs/API.md`](docs/API.md) · [`docs/MCP.md`](docs/MCP.md) · [`docs/AI.md`](docs/AI.md) · [`docs/CHAT.md`](docs/CHAT.md) · [`docs/BOARDROOM.md`](docs/BOARDROOM.md) · [`docs/THEMES.md`](docs/THEMES.md) · [`docs/CACHING.md`](docs/CACHING.md)

---

## Highlights

| Area | What you get |
| --- | --- |
| **Core** | Method-aware router with params, groups and middleware; controller/trait base classes; PDO wrapper; file cache with tags and stats; theme manager; resource manager; tool registry; MCP server; AI service; migrator; API-key auth |
| **REST API v1** | `/api/v1/*` with API-key auth (`X-API-Key` or `Authorization: Bearer`), scopes (`read`, `write`, `admin`), per-key fixed-window rate limiting, consistent envelopes, search/sort/filter/pagination, CSV export |
| **MCP server** | `POST /mcp` - JSON-RPC 2.0 over Streamable HTTP, protocol `2025-03-26`; 25 tools, MCP resources and prompts; plus `mcp/bridge.php` for stdio-only clients |
| **AI readiness** | OpenAI-compatible chat gateway with tool calling; deterministic local intent engine when `AI_API_KEY` is blank; manifest, `/llms.txt` and shared `ToolRegistry` |
| **Team Chat** | WhatsApp-style group rooms and direct conversations with polling, read receipts, typing indicators, unread badges, emoji and private protected attachments. Only Managers and above can start threads; Staff and Users participate in threads they belong to. Deliberately session-only and **not** exposed through REST, MCP or AI tools |
| **Boardroom** | Schedule meetings in the `meetings` resource and join in-app through the Jitsi Meet External API with prejoin, muted mic, subject/user display, invite links and live/upcoming/ended states. Configurable via `JITSI_DOMAIN` |
| **Themes** | Three built-in themes — **Boutique**, **Aurora**, **Slate** — each a folder in `public/themes/<slug>/` with `theme.json`, `theme.css` tokens and view overrides; scaffold your own with `make:theme` |
| **DataTables** | SQL pagination/sorting/search/filtering with cached pages and counts, tag invalidation on writes, `fresh=1` bypass, keyset-paginated CSV export |
| **CLI (Jongi)** | Migrations, seeders, database helpers, theme management, API key management, cache tools, code generators and `serve` |
| **Installer** | Browser wizard at `install.php` — requirements, database, migrations, demo or clean install |

---

## Requirements

- PHP **8.1+** with `pdo_mysql`, `mbstring`, `json`, `curl`, `openssl`
- MySQL / MariaDB
- Apache (XAMPP is fine) or PHP's built-in server via `php jongi serve`
- Writable project root, `storage/`, `logs/`, `public/logs/` and `public/themes/`

Dependencies are vendored in `vendor/` (PHP Mailer and DomPDF are available for app-level mail/PDF work). `composer.json` is included if you prefer Composer.

---

## Quick start

### Option A — Web installer (recommended)

1. Serve the project with Apache (e.g. XAMPP) and open `http://localhost/ntoshisoft-refactor/install.php`.
2. Step through the wizard: **Welcome → Requirements → Database → Finish**.
3. Enter the database connection and application URLs; choose **Install demo data** if you want the sample clients, posts, users, API key, chat threads and Boardroom meetings.
4. The wizard writes `.env`, runs all migrations and seeds, then redirects to the sign-in page.

### Option B — Manual setup

```powershell
cd E:\xampp\htdocs\ntoshisoft-refactor
Copy-Item .env.example .env
# edit .env: set DB_NAME, ROOT, APP_NAME, etc.

php jongi db:create          # create the database named in .env
php jongi migrate:all        # run all pending migrations
php jongi db:seed            # seed the reference/demo data

# serve with Apache at ROOT, or:
php jongi serve 8000         # http://localhost:8000
```

`php jongi migrate:status` shows which migrations have run; `php jongi migrate:refresh` rolls everything back and re-migrates.

### Demo credentials

| Role | Email | Password |
| --- | --- | --- |
| Sys Admin | `admin@ntoshisoft.local` | `NtoshiSoft2026!` |
| Admin/Manager/Staff/User | `manager@ntoshisoft.local`, `staff@ntoshisoft.local`, `user@ntoshisoft.local` | `NtoshiSoft2026!` |

The demo seeder also creates one API key with `read,write,admin` scopes. Its token is shown once when seeded (and in **Admin → Developer**):

```
ntk_demo0001_0123456789abcdef0123456789abcdef
```

Change the demo password in **Admin → My Profile** before exposing the app.

---

## Project structure

```
app/
  config/        routes.php · resources.php (the resource registry)
  controllers/   Home, Auth, Admin, Clients, Post, User, DataTable,
                 Chat, Boardroom, Appearance, Developer, Ai, Api, Mcp
  core/          framework kernel (Router, Controller, Model, Cache, Theme,
                 ResourceManager, ToolRegistry, AiService, McpServer,
                 Migrator, ApiAuth, ChatService, Response, Request, …)
  middleware/    AuthMiddleware (session + CSRF) · ApiMiddleware (CORS, key auth, rate limit)
  migrations/    tracked migrations (Migrator + migrations table)
  models/        User, Client, Post, ActivityLog, ApiKey, Settings, ChatRoom,
                 ChatConversation, ChatMessage, BoardroomMeeting, Util
  views/         admin/, front/, inc/, errors/
  jongi/         CLI (php jongi …), generators and theme starter scaffold
  database/      seeds/DemoSeeder.php
public/
  index.php      front controller
  assets/        css/framework.css · css/modules.css · js/app.js · js/chat.js · js/nt-datatable.js · vendor/
  themes/        boutique/ · aurora/ · slate/  (installed themes)
  logs/          application log output
mcp/bridge.php   stdio ⇄ HTTP bridge for MCP clients
cron/cron.php    scheduled housekeeping (cache GC, expired keys, log trim)
storage/cache/   file cache
docs/            API.md · MCP.md · AI.md · CHAT.md · BOARDROOM.md · THEMES.md · CACHING.md
install.php      browser installer
jongi            CLI entry point
```

---

## How it fits together

1. **`app/config/resources.php`** defines each data resource (table, columns, searchable/filterable fields, writable fields, validation rules, hooks, permissions, URLs).
2. **`ResourceManager`** turns that definition into:
   - the admin DataTable feed and CSV export,
   - the REST API CRUD endpoints,
   - MCP tools (`list_/get_/create_/update_/delete_<resource>`),
   - AI assistant tools (same `ToolRegistry`),
   - validation, caching and tag invalidation.
3. **`app/config/routes.php`** maps URLs to controllers; `AuthMiddleware` protects `/admin/*` (session + CSRF) and `ApiMiddleware` protects `/api/v1/*` and `/mcp` (API key + rate limit).
4. **`Theme`** resolves the active theme's manifest, tokens and view overrides; `framework.css` and admin/public views consume the `--nt-*` design tokens.
5. **`Cache`** stores settings, DataTable pages/counts, dashboard counts and rate-limit windows in `storage/cache/`; model writes flush the matching `table:<name>` tag.

---

## CLI (Jongi)

Run from the project root:

```powershell
php jongi help
```

| Command | Purpose |
| --- | --- |
| `db:create [name]` | Create the database configured in `.env` |
| `db:drop <name> --force` | Drop a database |
| `db:seed [Seeder] [--fresh]` | Seed data (default `DemoSeeder`); `--fresh` truncates demo tables first |
| `db:tables` / `db:status` | List tables with row counts |
| `db:table <table>` | Show columns of a table |
| `migrate` / `migrate:all [file]` | Run pending migrations (or one) |
| `migrate:rollback [file]` | Roll back the last batch (or one migration) |
| `migrate:refresh` | Roll back everything then migrate again |
| `migrate:status` / `list:migrations` | Show migration status |
| `make:controller <Name>` | Create `app/controllers/<Name>.php` |
| `make:model <Name>` | Create `app/models/<Name>.php` |
| `make:migration <Name>` | Create a timestamped migration |
| `make:seeder <Name>` | Create `app/database/seeds/<Name>.php` |
| `make:theme <slug> [name]` | Scaffold a theme from `app/jongi/samples/theme-sample/` |
| `theme:list` / `list:themes` | List installed themes |
| `theme:activate <slug>` | Switch the active theme |
| `api:key "<name>" [scopes]` | Create an API key (`read`, `write`, `admin`); options `--expires=YYYY-MM-DD`, `--user=ID` |
| `api:list` | List API keys (no secrets) |
| `cache:clear` / `cache:stats` | Flush the file cache / show cache statistics |
| `serve [port]` | Start PHP's built-in server on `public/` (default port 8000) |
| `help` | Show command help |

Generators use samples in `app/jongi/samples/` and derive table names automatically (e.g. `make:migration CreateTestWidgetsTable` → `test_widgets`).

---

## Configuration (`.env`)

| Key | Default / notes |
| --- | --- |
| `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS`, `DB_DRIVER` | Database connection (`DB_DRIVER=mysql`) |
| `APP_NAME`, `APP_NAME_SHORT`, `APP_DOMAIN`, `APP_TAG_LINE` | Branding |
| `DEFAULT_TIMEZONE` | `Africa/Johannesburg` |
| `ROOT` | Public base URL, e.g. `http://localhost/ntoshisoft-refactor/public` |
| `APP_ENV`, `DEBUG` | `development`/`production`, debug error detail |
| `SESSION_LIFETIME`, `CSRF_TOKEN_LENGTH` | Session/CSRF tuning |
| `CACHE_ENABLED`, `CACHE_TTL` | File cache switch and default TTL (seconds, default 300) |
| `THEME` | Fallback theme slug if no active theme setting exists |
| `API_RATE_LIMIT`, `API_CORS_ORIGIN` | Per-key requests/minute (120) and CORS origin (`*`) |
| `AI_ENABLED`, `AI_PROVIDER`, `AI_BASE_URL`, `AI_MODEL`, `AI_API_KEY` | AI chat configuration; blank key = local intent engine |
| `JITSI_DOMAIN` | Boardroom Jitsi domain (default `meet.jit.si`); use a self-hosted Jitsi deployment in production |

Do not commit `.env`. The installer and `EnvWriter` rewrite it safely.

---

## Adding a resource in five minutes

1. **Migration** — `php jongi make:migration CreateProjectsTable`, implement `alpha()` / `omega()` extending `Migration`, then `php jongi migrate:all`.
2. **Registry** — add a `projects` entry in `app/config/resources.php` (see the header comment there for supported keys).
3. **Module** — `php jongi make:controller ProjectsController` (copy the Clients controller/views pattern: `render_datatable('projects')`, forms calling `ResourceManager`), and add routes under the admin group in `app/config/routes.php`.
4. **Permissions** — add `view_projects` / `manage_projects` to `permission_map()` in `app/core/functions.php` and link it in the admin sidebar.
5. **Done** — the API endpoints, MCP tools, AI tools, CSV export, validation and caching are available immediately.

Validation rules supported by `ResourceManager`: `required`, `email`, `max:N`, `min:N`, `numeric`, `integer`, `boolean`, `in:a,b,c`, `date` (`YYYY-MM-DD`), `datetime` (datetime-local or ISO, normalised to MySQL DATETIME), `between:min,max`, `url`, `unique:table,column`. Hooks: `before_create`, `before_update`, `before_delete`. Computed columns: `computed = ['full_name' => fn($row, $arr) => …]`.

---

## Themes

- Themes live in `public/themes/<slug>/` with `theme.json`, `theme.css` and optional view overrides (e.g. `views/front/landing.ntoshi.php`).
- Activate via **Admin → Appearance** or `php jongi theme:activate <slug>`.
- Appearance also lets admins override primary/accent colours, corner radius, font preset and custom CSS per theme.
- Create a new theme with `php jongi make:theme <slug> "Name"` or the form in **Admin → Appearance**.

Token reference, manifest schema and a walkthrough are in [`docs/THEMES.md`](docs/THEMES.md).

---

## Caching & DataTables

- Every DataTable request is served by `GET /admin/datatable/{resource}` (and `GET /api/v1/{resource}`), which runs SQL `COUNT` + `LIMIT/OFFSET`, caching both the count and each page under tags `table:<table>` and `resource:<name>`.
- Any model write flushes `table:<table>`, so listings refresh automatically.
- Append `fresh=1` to bypass caches; `meta.cached` and `meta.elapsed_ms` show what happened.
- CSV exports use keyset pagination in 500-row chunks (up to 50,000 matching rows) with a UTF-8 BOM.
- File-cache maintenance: random 1-in-200 garbage collection, `Cache::gc()`, `php jongi cache:clear`, and `cron/cron.php` for scheduled housekeeping.

Details in [`docs/CACHING.md`](docs/CACHING.md).

---

## Team Chat & Boardroom

### Team Chat (session-only by design)

- **Only Managers and above can start a chat.** `create_chat` and `manage_chat` belong to `Manager` (Sys Admin and Admin have full access). Staff and ordinary Users have `view_chat` only and never see the New chat button; direct POSTs to create rooms or DMs return `403`.
- **Participation is scoped to membership.** Staff and Users can read and send only in threads they belong to; non-members receive `404`. They cannot add or remove members or archive rooms. Managers can manage threads they belong to, and group owners/moderators can also manage membership and archive.
- **Archived rooms disappear.** Archiving sets `is_archived=1`, removes the room from every list, and makes its feed, thread and attachment endpoints return `404`.
- **Private by architecture.** Chat is not registered in `resources.php` and has no REST, MCP or AI tool surface, so API keys can never read conversations. It is authenticated by the normal admin session and every POST is CSRF-protected.
- **Features:** group rooms and one-to-one DMs (reusing an existing DM pair), polling, read receipts, typing indicators, unread badges, room/DM search, emoji, member management, mobile list/thread switching, and attachments up to 5 MB with MIME allow-listing. Attachment files are stored outside the public webroot under `storage/chat/YYYY/MM` and served only by the authenticated `GET /admin/chat/attachment/{id}` route. Message sends are limited to 40 per minute per user.
- **Demo data:** two group rooms (`Leadership Team`, `Launch Crew`), two DMs, seeded messages and a few unread items. Re-seeding is idempotent.

Full permission matrix, schema, endpoints and extension notes: [`docs/CHAT.md`](docs/CHAT.md).

### Boardroom (Jitsi Meet in-app)

- **Resource-driven meetings.** The `meetings` resource (`boardroom_meetings`) provides the lobby DataTable, forms, CSV export, REST endpoints, MCP tools (`list/get/create/update/delete_meeting`) and AI tools. It stores title, description, a unique random `meeting_code`, host/creator, `scheduled_start`, `duration_minutes` (15-480) and `status`. Live/upcoming/ended state is computed from the schedule; cancelled sessions remain visible as cancelled.
- **Professional in-app join.** Instead of an embedded bare link, the join page loads `https://{JITSI_DOMAIN}/external_api.js` and embeds `JitsiMeetExternalAPI` with prejoin enabled, the microphone muted by default, and the meeting subject and signed-in user's name displayed. Invite links and an "Open in Jitsi" fallback remain available.
- **Permissions.** `view_boardroom` is granted to Manager and Staff; `manage_boardroom` is granted to Manager and above. Users receive `403`. API/MCP access to the `meetings` resource follows API-key scopes (`read` for list/show, `write` for create/update/delete).
- **Configuration & production.** Set `JITSI_DOMAIN` in `.env` (default `meet.jit.si`). `meet.jit.si` is fine for demos, but production deployments should use a self-hosted Jitsi Meet with JWT authentication and HTTPS so camera/microphone permissions are available.
- **Demo data:** five sessions (live, upcoming, ended, cancelled and a future team sync).

Full lifecycle, endpoints, schema and production hardening: [`docs/BOARDROOM.md`](docs/BOARDROOM.md).

---

## Scheduled housekeeping

Run `php cron/cron.php` from cron / Task Scheduler (e.g. every 15 minutes). It:

1. removes expired cache entries and prunes tag maps,
2. purges API keys that expired more than 30 days ago,
3. trims `activity_logs` to the most recent 50,000 rows,
4. prints cache/health statistics.

---

## Security notes

- Generate API keys in **Admin → Developer** or with `php jongi api:key`. Keys are shown once; only a SHA-256 hash is stored (`key_prefix` is used for lookup).
- Scopes: `read` (list/show/export/read tools/AI chat), `write` (create/update/delete; implies read), `admin` (all scopes).
- API/MCP requests are rate limited per key per minute (fixed window) with `X-RateLimit-*` and `Retry-After` headers.
- Admin forms and AJAX calls use CSRF tokens (`csrf_field()` / `X-CSRF-Token`); mismatches return **403** (`csrf_mismatch`).
- Chat is deliberately session-authenticated only: it is excluded from REST, MCP and AI tool exposure, enforces membership and manager-only thread creation in `ChatService`, and streams attachments from private storage through an authenticated route with `X-Content-Type-Options: nosniff`.
- Boardroom meeting creation/editing/cancellation is restricted to `manage_boardroom` (Manager+); joining requires `view_boardroom` (Manager/Staff). Prefer a self-hosted JWT-secured Jitsi deployment and HTTPS in production.
- Keep `APP_ENV=production` and `DEBUG=false` on live deployments; set `API_CORS_ORIGIN` to your trusted origin.

---

## Documentation

| Document | Contents |
| --- | --- |
| [`docs/API.md`](docs/API.md) | REST API endpoints, auth, scopes, envelopes, errors, pagination, examples |
| [`docs/MCP.md`](docs/MCP.md) | MCP transport, methods, tools, resources, prompts, client config, stdio bridge |
| [`docs/AI.md`](docs/AI.md) | AI chat gateway, providers, local intents, manifest and `/llms.txt` |
| [`docs/CHAT.md`](docs/CHAT.md) | Team Chat permissions, manager-only creation rules, schema, endpoints, protected attachments and limits |
| [`docs/BOARDROOM.md`](docs/BOARDROOM.md) | Boardroom lifecycle, `meetings` resource, Jitsi embed, configuration and production hardening |
| [`docs/THEMES.md`](docs/THEMES.md) | Theme anatomy, tokens, built-ins, appearance overrides, scaffolding |
| [`docs/CACHING.md`](docs/CACHING.md) | Cache API, tags, DataTable flow, keys, exports, GC and cron |

Machine-readable discovery is built in: `GET /llms.txt` and `GET /api/v1/ai/manifest`.
