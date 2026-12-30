# BlogCraft — Full-Stack Implementation Plan

> **Scope note:** This document is a planning deliverable only. No application code has been created or modified yet.
> **Sources analyzed:** `project-brief.md`, `.agent/rules.md`, `.env.example`, `.gitignore`, `docs/week2-pages.md`, `docs/api-plan.md`, `docs/erd/blogcraft-erd.png.png`, `docs/wireframes/home.png`, `docs/wireframes/post-detail.png`, `docs/wireframes/editor.png`, `client/`, `server/`, `src/`, `client-backup/`.

---

## 1. Documentation & Project Structure Analysis

### 1.1 Current Repository State

| Path | Status | Notes |
|---|---|---|
| `client/` | React 19 (`^19.3.1`) + Vite 8 (`^8.4.5`) + ESLint 10 (`^10.17.0`) | Only placeholder `App.jsx` and `Navbar.jsx` (health-check badge). `vite.config.js` already proxies `/api` → `http://localhost:5000`. Starter CSS (`index.css`, `App.css`) still active; `index.html` title is still `"client"`. `client/node_modules/` not installed yet. |
| `server/` | Express 5 (`^5.3.0`), `cors` (`^2.8.6`), `dotenv` (`^18.0.10`), CommonJS | Entry point is `server/src/index.js` (only `GET /api/health`). **`package.json` issues:** `"main": "index.js"` mismatches `src/index.js`; no `start`/`dev`/real `test` scripts; contains **accidental typo dependencies** `"dotenvnpm": "^0.1.0"` and `"install": "^0.13.0"`. `server/node_modules/` not installed yet. |
| `src/index.js` | Untracked duplicate | Exact copy of `server/src/index.js` at repo root. Candidate for removal once confirmed. |
| `client-backup/` | Untracked backup | Earlier Vite starter copy containing `node_modules/`. Candidate for removal once confirmed. |
| `.env.example` | Minimal | Contains only `PORT=5000`. Needs DB, JWT, CORS, and upload keys documented. |
| `.gitignore` | Minimal | Ignores `node_modules/`, `.env`, `*.db`, `dist`. Needs `server/uploads/` (if storing uploaded images locally) and coverage/log artifacts. |
| `.agent/rules.md` | Active workspace rules | Mandates: small focused steps, REST conventions, **Zod** validation for body/params/query, no committed secrets, `.env` in `.gitignore`, frontend/backend separation, reusable components, proper API error handling. |
| `docs/` | Week 2 planning docs | Contains `week2-pages.md`, `api-plan.md`, `erd/blogcraft-erd.png.png`, and 3 wireframes (`home.png`, `post-detail.png`, `editor.png`). |

> **Environment note:** Local Node.js is `v26.15.1`. PowerShell execution policy currently blocks `npm.ps1` — use `npm.cmd` in PowerShell (or run in a shell without `ps1` restriction). Because Node 26 is very new, confirm native addon availability before choosing `better-sqlite3` (see Section 4.1).

---

### 1.2 Gaps & Inconsistencies Found in Planning Docs

| # | Area | Finding | Planned Resolution |
|---|---|---|---|
| 1 | **Broken ERD image link** | `docs/week2-pages.md` embeds `erd/blogcraft-erd.png`, but the actual file on disk is `docs/erd/blogcraft-erd.png.png`. | Rename file to `docs/erd/blogcraft-erd.png` during setup (not changed in this planning step). |
| 2 | **Missing join table** | ERD shows `POST }o--o{ TAG` directly, with no junction table. | Implement `post_tags (post_id, tag_id)` composite-PK table with cascading foreign keys. |
| 3 | **Missing `POST` columns** | Home/Detail wireframes and `week2-pages.md` require **cover image**, **brief summary**, and **date of publication**, plus editing needs `updated_at`, none of which are in the ERD. | Add `summary`, `cover_image_url`, `published_at`, and `updated_at` to `posts` (and `created_at` to `users`). |
| 4 | **Missing API endpoints/params** | `api-plan.md` does not specify query parameters (`q`, `tag`, `page`, `limit`), image upload endpoint, or password-reset endpoint. | Document exact query params on `GET /api/posts`, add `POST /api/uploads` (or cover image URL in MVP + file upload as MVP+/Stretch), and place Forgot Password in Stretch. |
| 5 | **Express route ordering trap** | `api-plan.md` lists `GET /api/posts/:id` before `GET /api/posts/mine`. | Register `GET /api/posts/mine` **before** `GET /api/posts/:id` so `"mine"` is not captured as an `:id` parameter. |
| 6 | **Missing Tag UI in docs** | `api-plan.md` and `project-brief.md` require tags and category/topic filtering, but `week2-pages.md` and the 3 wireframes omit tag UI. | Add tag filter bar on Home, tag picker/creator on Editor, and tag chips on Post Detail & My Posts. |
| 7 | **Missing wireframes** | `docs/wireframes/` only covers Home, Post Detail, and Editor. `My Posts` and `Login / Register` have no wireframes. | Define layout specs for both pages in this plan (optional: draw wireframes before building them). |
| 8 | **Footer links** | All 3 wireframes include `© 2026 BlogCraft \| About \| Contact`, but neither page is in `week2-pages.md`. | Make static About/Contact pages a low-effort Stretch item (or keep simple info modals/routes). |
| 9 | **Forgot Password link** | `week2-pages.md` includes a "Forgot Password Link" on Login, with no email/token design or API route. | Keep Forgot Password out of MVP auth core; either show a clear "Coming soon" notice in MVP or implement token-based reset in Stretch. |
| 10 | **Content format unspecified** | Editor wireframe shows `B \| I \| U \| List \| Link \| Image` + Live Preview. Unsanitized HTML creates XSS risks. | Use **Markdown** for MVP with a formatting toolbar that inserts syntax and safe live preview via `react-markdown` + `rehype-sanitize`. |
| 11 | **Auth transport unspecified** | `api-plan.md` includes `POST /api/auth/logout`, which implies server-clearable session state or cookies rather than `localStorage`-only JWTs. | Use **JWT stored in an `httpOnly`, `SameSite=Lax` cookie** so `/api/auth/logout` genuinely clears auth and tokens are inaccessible to XSS scripts. |
| 12 | **Tag deletion/update** | `api-plan.md` only defines `GET /api/tags`, `GET /api/tags/:id/posts`, `POST /api/tags`. | Keep tags read + create only in MVP; defer edit/delete tag (and admin role) to Stretch. |

---

## 2. Target Architecture & Folder Layout

### 2.1 High-Level Architecture

```mermaid
flowchart LR
    Browser["React 19 SPA (Vite :5173)"] -->|"/api/* (Vite proxy, credentials)"| API["Express 5 API (:5000)"]
    API --> MW["CORS · Cookie Parser · Helmet · Rate Limit"]
    MW --> VAL["Zod Validation Middleware"]
    VAL --> AUTH["JWT Cookie Auth Middleware"]
    AUTH --> CTRL["Route Handlers / Controllers"]
    CTRL --> SVC["Services (Auth, Posts, Tags, Uploads)"]
    SVC --> DB[("SQLite DB (blogcraft.db)")]
    API --> FS["Static /uploads (cover images)"]
```

### 2.2 Express 5 Technical Notes

Because `server/package.json` uses `"express": "^5.3.0"`:
- Rejected promises in `async` route handlers are automatically forwarded to error middleware (no wrapper package needed).
- Catch-all routes must use named wildcards (`/{*splat}`), not `*`.
- `req.query` is a read-only getter in Express 5. Validation middleware **must not** reassign `req.query = parsed`; instead store validated values on `req.validated = { body, params, query }`.
- Error handler signature remains `(err, req, res, next)` and must return consistent JSON.

### 2.3 Proposed Directory Structure

```text
blogcraft-fullstack/
├── .env.example
├── .gitignore
├── docs/
│   ├── api-plan.md
│   ├── week2-pages.md
│   ├── plan.md
│   ├── erd/
│   │   └── blogcraft-erd.png          # renamed from .png.png
│   └── wireframes/
│       ├── home.png
│       ├── post-detail.png
│       └── editor.png
├── server/
│   ├── package.json                   # cleaned deps + scripts
│   ├── uploads/                       # gitignored local image storage
│   ├── src/
│   │   ├── index.js                   # server bootstrap (listen)
│   │   ├── app.js                     # Express app factory (testable via Supertest)
│   │   ├── config/
│   │   │   └── env.js                 # Zod-validated environment variables
│   │   ├── db/
│   │   │   ├── index.js               # DB connection + pragmas (foreign_keys=ON, WAL)
│   │   │   ├── schema.sql             # DDL for users, posts, tags, post_tags
│   │   │   ├── migrate.js             # idempotent schema initializer
│   │   │   └── seed.js                # sample users, posts, drafts, tags
│   │   ├── middleware/
│   │   │   ├── auth.js                # requireAuth, optionalAuth
│   │   │   ├── validate.js            # Zod validate({ body, params, query })
│   │   │   ├── upload.js              # Multer config (image MIME/size limits)
│   │   │   └── errorHandler.js        # AppError, Zod/SQLite error mapping, 404
│   │   ├── validators/
│   │   │   ├── auth.schemas.js
│   │   │   ├── post.schemas.js
│   │   │   └── tag.schemas.js
│   │   ├── services/
│   │   │   ├── auth.service.js
│   │   │   ├── post.service.js
│   │   │   └── tag.service.js
│   │   ├── routes/
│   │   │   ├── index.js               # mounts /health, /auth, /posts, /tags, /uploads
│   │   │   ├── auth.routes.js
│   │   │   ├── post.routes.js
│   │   │   ├── tag.routes.js
│   │   │   └── upload.routes.js
│   │   └── utils/
│   │       ├── AppError.js
│   │       ├── jwt.js
│   │       ├── password.js
│   │       └── slug.js
│   └── tests/
│       ├── setup.js                   # isolated temp/in-memory DB per test suite
│       ├── auth.test.js
│       ├── posts.test.js
│       └── tags.test.js
└── client/
    ├── index.html
    ├── vite.config.js                 # proxy /api and /uploads -> :5000
    └── src/
        ├── main.jsx
        ├── App.jsx                    # Router + AuthProvider + Layout
        ├── styles/
        │   ├── tokens.css             # CSS custom properties, typography, colors
        │   └── global.css             # reset, layout, responsive utilities
        ├── api/
        │   ├── client.js              # fetch wrapper (credentials, JSON, ApiError)
        │   ├── auth.api.js
        │   ├── posts.api.js
        │   ├── tags.api.js
        │   └── uploads.api.js
        ├── context/
        │   └── AuthContext.jsx        # user state, boot /auth/me, login/register/logout
        ├── hooks/
        │   └── useDebounce.js
        ├── components/
        │   ├── Layout.jsx             # Navbar + main + Footer
        │   ├── Navbar.jsx             # Brand, Home, Write, My Posts, Auth controls
        │   ├── Footer.jsx             # © 2026 BlogCraft | About | Contact
        │   ├── ProtectedRoute.jsx     # redirects guests to /login?next=...
        │   ├── SearchBar.jsx
        │   ├── TagFilterBar.jsx
        │   ├── PostCard.jsx
        │   ├── TagSelector.jsx        # multi-select + inline create tag
        │   ├── MarkdownToolbar.jsx    # B, I, U, List, Link, Image helpers
        │   ├── MarkdownPreview.jsx    # safe rendered preview
        │   ├── ConfirmModal.jsx       # delete confirmation dialog
        │   └── StatusBadge.jsx        # Draft / Published pill
        └── pages/
            ├── HomePage.jsx           # /
            ├── PostDetailPage.jsx     # /posts/:id
            ├── EditorPage.jsx         # /write and /posts/:id/edit
            ├── MyPostsPage.jsx        # /my-posts
            ├── AuthPage.jsx           # /login and /register (tabbed or separate)
            └── NotFoundPage.jsx       # *
```

---

## 3. MVP vs. Stretch Feature Matrix

### 3.1 Required MVP Features

| Feature Area | MVP Capabilities |
|---|---|
| **Foundation & Hygiene** | Clean `server/package.json` (remove `dotenvnpm`, `install`), add dev/start/test scripts, rename ERD file, remove confirmed duplicate folders (`src/`, `client-backup/`), Zod env validation, Express `app.js` split, updated `.env.example` & `.gitignore`. |
| **Database** | SQLite schema (`users`, `posts`, `tags`, `post_tags`), foreign keys + WAL enabled, idempotent init script, seed script with realistic tech/programming posts. |
| **Auth** | Register (`name`, `email`, `password`, `confirmPassword`), Login, Logout (clears cookie), `GET /api/auth/me`, bcrypt/scrypt password hashing, JWT in `httpOnly` cookie, route guards (`requireAuth`, `optionalAuth`), frontend `AuthContext` + `ProtectedRoute`. |
| **Post CRUD** | Public list (`GET /api/posts`), single view with draft owner gate (`GET /api/posts/:id`), own posts (`GET /api/posts/mine`), create (`POST /api/posts`), edit (`PUT /api/posts/:id`), delete with confirmation modal (`DELETE /api/posts/:id`). |
| **Draft & Publish** | Two statuses (`draft`, `published`), Editor **Save Draft** and **Publish** buttons, `published_at` set on first publish, My Posts grouped into Published and Drafts tabs/sections, unpublish/re-publish support. |
| **Tags** | List all tags (`GET /api/tags`), filter published posts by tag (`GET /api/tags/:id/posts`), create tag (`POST /api/tags`), attach/detach tags when saving a post, Home tag filter chips, Editor multi-select + inline create tag, Post Detail tag badges. |
| **Search & Filtering** | Keyword search on Home (`GET /api/posts?q=...` matching title, summary, content) with debounced input, combined with tag filtering (`?tag=...`). |
| **Editor & Images** | Title, Summary (optional, auto-derived if empty), Markdown writing area, toolbar (`B`, `I`, `List`, `Link`, `Image` + optional underline note), live safe preview, cover image URL input **plus** local file upload (`POST /api/uploads` with MIME/size validation). |
| **UX & Errors** | Consistent Navbar/Footer matching wireframes, responsive card grid (3-col desktop, 2-col tablet, 1-col mobile), loading/empty/error states on every view, field-level Zod validation messages. |
| **Testing** | Automated backend integration tests (`node:test` or Vitest + Supertest) covering auth, permissions matrix, post CRUD, draft/publish visibility, tags, and validation errors; frontend build/lint check + smoke/manual QA checklist. |

### 3.2 Stretch Features (Post-MVP)

| Feature Area | Stretch Capabilities |
|---|---|
| **Password Recovery** | Full Forgot Password / Reset Password flow with expiring hashed reset tokens and email delivery (or dev console link). |
| **Pagination / Sorting** | Cursor or page/limit pagination (`?page=&limit=&sort=newest\|oldest\|title`) with UI controls and total count. |
| **Static Info Pages** | `About` and `Contact` pages wired to the footer links seen in all 3 wireframes (plus optional contact form). |
| **Rich Editor Upgrades** | Autosave drafts to `localStorage`/API, unsaved-changes route guard, WYSIWYG editor (e.g., TipTap) with HTML sanitization, drag-and-drop inline image upload. |
| **Tag Management Pro** | Rename/delete tags, tag post counts, trending/popular tags sidebar, unique case-insensitive slug URLs. |
| **Author Profiles & SEO** | Public author page (`/authors/:id`), reading time estimate, SEO-friendly post slugs (`/posts/:slug`), OpenGraph meta tags. |
| **Engagement** | Comments, likes/bookmarks, view counter. |
| **Security & Ops** | Refresh tokens / server-side token revocation table, email verification, cloud image storage (Cloudinary/S3), CI pipeline (GitHub Actions), Playwright E2E suite, PostgreSQL migration path. |

---

## 4. Database Design

### 4.1 Engine Choice & Node 26 Compatibility Check

`.gitignore` already excludes `*.db`, pointing to **SQLite** as the intended Week 2 database.
- **Recommended primary choice:** **SQLite** for zero-config local full-stack development and easy in-memory test isolation.
- **Important Node `v26.15.1` note:** Before installing `better-sqlite3`, verify whether a prebuilt binary exists for Node 26 on Windows x64. If native compilation fails:
  - **Option A:** Switch to Node 22/24 LTS (best compatibility with `better-sqlite3`).
  - **Option B:** Use Node's built-in `node:sqlite` (`DatabaseSync`) — zero native build dependencies!
  - **Option C:** Use PostgreSQL (`pg`) if production parity is preferred over zero-setup simplicity.

### 4.2 Entity-Relationship Diagram (Updated from `blogcraft-erd.png.png`)

```mermaid
erDiagram
    USERS ||--o{ POSTS : writes
    POSTS ||--o{ POST_TAGS : has
    TAGS ||--o{ POST_TAGS : categorizes

    USERS {
        int id PK
        string name "NOT NULL"
        string email UK "NOT NULL, lowercase"
        string password_hash "NOT NULL"
        datetime created_at "NOT NULL, default now"
    }

    POSTS {
        int id PK
        int author_id FK "NOT NULL -> users.id"
        string title "NOT NULL"
        string summary "NULLABLE (auto-excerpt fallback)"
        text content "NOT NULL"
        string cover_image_url "NULLABLE"
        string status "NOT NULL ('draft' | 'published')"
        datetime published_at "NULLABLE (set on publish)"
        datetime created_at "NOT NULL, default now"
        datetime updated_at "NOT NULL, default now"
    }

    TAGS {
        int id PK
        string name UK "NOT NULL, UNIQUE COLLATE NOCASE"
        string slug UK "NOT NULL, URL-safe"
    }

    POST_TAGS {
        int post_id PK, FK "-> posts.id ON DELETE CASCADE"
        int tag_id PK, FK "-> tags.id ON DELETE CASCADE"
    }
```

### 4.3 SQLite Schema DDL (`server/src/db/schema.sql`)

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL CHECK (length(trim(name)) >= 2),
  email TEXT NOT NULL UNIQUE COLLATE NOCASE,
  password_hash TEXT NOT NULL,
  created_at TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE IF NOT EXISTS posts (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  author_id INTEGER NOT NULL,
  title TEXT NOT NULL CHECK (length(trim(title)) >= 1),
  summary TEXT,
  content TEXT NOT NULL,
  cover_image_url TEXT,
  status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'published')),
  published_at TEXT,
  created_at TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at TEXT NOT NULL DEFAULT (datetime('now')),
  FOREIGN KEY (author_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS tags (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL UNIQUE COLLATE NOCASE,
  slug TEXT NOT NULL UNIQUE COLLATE NOCASE
);

CREATE TABLE IF NOT EXISTS post_tags (
  post_id INTEGER NOT NULL,
  tag_id INTEGER NOT NULL,
  PRIMARY KEY (post_id, tag_id),
  FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
  FOREIGN KEY (tag_id) REFERENCES tags(id) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_posts_status_published ON posts(status, published_at DESC, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_posts_author_status ON posts(author_id, status);
CREATE INDEX IF NOT EXISTS idx_post_tags_tag ON post_tags(tag_id);
```

### 4.4 Seed Data (`server/src/db/seed.js`)
- 2 demo authors (e.g., `alice@blogcraft.dev`, `bob@blogcraft.dev`) with known dev-only passwords hashed at seed time.
- 6–8 tags (`JavaScript`, `React`, `Node.js`, `Express`, `SQL`, `CSS`, `Web Security`, `Testing`).
- 6 published posts + 2 drafts across both authors, assigned multiple tags, with valid placeholder cover images.
- Script must be **idempotent** (`INSERT OR IGNORE`) and only run manually via `npm run seed`.

---

## 5. Backend Design (Node.js & Express 5)

### 5.1 Environment Configuration (`.env.example` & `server/src/config/env.js`)

```env
PORT=5000
NODE_ENV=development
DATABASE_PATH=./blogcraft.db
JWT_SECRET=replace-with-a-long-random-secret-at-least-32-chars
JWT_EXPIRES_IN=7d
COOKIE_NAME=blogcraft_token
CLIENT_ORIGIN=http://localhost:5173
MAX_UPLOAD_MB=5
```

Validate all env vars at startup with Zod so misconfiguration fails fast with a clear error message.

### 5.2 Middleware Pipeline & Security

1. `helmet()` — security headers (`crossOriginResourcePolicy: { policy: 'cross-origin' }` for serving `/uploads`).
2. `cors({ origin: env.CLIENT_ORIGIN, credentials: true })` — explicit origin required when sending cookies.
3. `express.json({ limit: '1mb' })` — prevent oversized JSON bodies.
4. `cookieParser()` — parse `httpOnly` JWT cookie.
5. `express-rate-limit` — stricter limit on `/api/auth/login` and `/api/auth/register` (e.g., 20 req / 15 min in production; disabled or relaxed in tests).
6. Static uploads: `app.use('/uploads', express.static(uploadsDir))` with `X-Content-Type-Options: nosniff`.
7. Route-level Zod validation: `validate({ body, params, query })` writes parsed values to `req.validated`.
8. Centralized `errorHandler`:
   - `ZodError` → `400` `{ error: "Validation failed", details: [{ field, message }] }`
   - `AppError` → `err.statusCode` `{ error: err.message, code: err.code }`
   - SQLite `SQLITE_CONSTRAINT_UNIQUE` → `409` `{ error: "Resource already exists" }`
   - Unknown error → `500` `{ error: "Internal server error" }` (log stack server-side only; never leak internals).
9. 404 handler via `app.use((req, res) => res.status(404).json({ error: "Route not found" }))`.

### 5.3 Complete API Contract

All endpoints match `docs/api-plan.md`, extended only where needed for search, images, and pagination.

#### Authentication (`/api/auth`)
| Method | Endpoint | Access | Request Body | Success Response | Error Codes |
|---|---|---|---|---|---|
| `POST` | `/api/auth/register` | Guest/Any | `{ name, email, password, confirmPassword }` | `201` `{ user }` + sets `httpOnly` cookie | `400` validation, `409` duplicate email |
| `POST` | `/api/auth/login` | Guest/Any | `{ email, password }` | `200` `{ user }` + sets `httpOnly` cookie | `400` validation, `401` invalid credentials |
| `POST` | `/api/auth/logout` | Logged-in | — | `200` `{ ok: true }` + clears cookie | `401` if unauthenticated (or idempotent `200`) |
| `GET` | `/api/auth/me` | Logged-in | — | `200` `{ user }` | `401` unauthenticated |

*Safe `user` shape:* `{ id, name, email, createdAt }` — **never** return `password_hash`.

#### Posts (`/api/posts`) — Note route registration order!
1. `GET /api/posts/mine` *(MUST be before `/:id`)*
2. `GET /api/posts`
3. `GET /api/posts/:id`
4. `POST /api/posts`
5. `PUT /api/posts/:id`
6. `DELETE /api/posts/:id`

| Method | Endpoint | Access | Query / Body | Success Response | Error Codes |
|---|---|---|---|---|---|
| `GET` | `/api/posts` | Everyone | `?q=&tag=&page=1&limit=12` (published only) | `200` `{ posts, pagination }` | `400` bad query |
| `GET` | `/api/posts/mine` | Logged-in | `?status=all\|draft\|published` | `200` `{ posts }` (includes drafts & published) | `401` |
| `GET` | `/api/posts/:id` | Everyone if published; Owner if draft | `:id` positive int | `200` `{ post }` | `400` bad id, `403` draft not owner (or `404` to avoid leaking existence — decide consistently!), `404` not found |
| `POST` | `/api/posts` | Logged-in | `{ title, content, summary?, coverImageUrl?, status?, tagIds? }` | `201` `{ post }` | `400` validation / invalid tagIds, `401` |
| `PUT` | `/api/posts/:id` | Owner | `{ title?, content?, summary?, coverImageUrl?, status?, tagIds? }` | `200` `{ post }` | `400`, `401`, `403` not owner, `404` |
| `DELETE` | `/api/posts/:id` | Owner | `:id` positive int | `200` `{ ok: true, id }` (or `204`) | `400`, `401`, `403` not owner, `404` |

*Post DTO shape:*
```json
{
  "id": 1,
  "title": "Getting Started with Express 5",
  "summary": "A concise guide to async error handling and routing changes in Express 5.",
  "content": "# Getting Started\n...",
  "coverImageUrl": "/uploads/1735550000-cover.png",
  "status": "published",
  "publishedAt": "2026-12-30T04:00:00.000Z",
  "createdAt": "2026-12-29T18:00:00.000Z",
  "updatedAt": "2026-12-30T04:00:00.000Z",
  "author": { "id": 1, "name": "Alice" },
  "tags": [{ "id": 3, "name": "Express", "slug": "express" }]
}
```
*(Omit full `content` from list responses if desired, or keep it small; returning `summary` in list responses is cleaner and faster.)*

#### Tags (`/api/tags`)
| Method | Endpoint | Access | Query / Body | Success Response | Error Codes |
|---|---|---|---|---|---|
| `GET` | `/api/tags` | Everyone | — | `200` `{ tags }` (`id, name, slug, postCount`) | — |
| `GET` | `/api/tags/:id/posts` | Everyone | `?page=1&limit=12` | `200` `{ tag, posts, pagination }` | `400` bad id, `404` tag not found |
| `POST` | `/api/tags` | Logged-in | `{ name }` | `201` `{ tag }` | `400` validation, `401`, `409` duplicate name |

#### Uploads (`/api/uploads`) & Health (`/api/health`)
| Method | Endpoint | Access | Payload | Success Response | Error Codes |
|---|---|---|---|---|---|
| `GET` | `/api/health` | Everyone | — | `200` `{ ok: true, db: "connected" }` | `503` if DB unreachable |
| `POST` | `/api/uploads` | Logged-in | `multipart/form-data` field `image` (`png`, `jpg`, `jpeg`, `webp`, max 5 MB) | `201` `{ url: "/uploads/<uuid>.<ext>" }` | `400` invalid file/type, `401`, `413` too large |

### 5.4 Permissions Matrix Check

| Action | Guest | Logged-in (Non-Owner) | Post Owner |
|---|---|---|---|
| `GET /api/posts`, `GET /api/tags`, `GET /api/tags/:id/posts` | Yes | Yes | Yes |
| `GET /api/posts/:id` (published) | Yes | Yes | Yes |
| `GET /api/posts/:id` (draft) | No (`401`) | No (`403`) | Yes |
| `GET /api/posts/mine` | No (`401`) | Yes (own only) | Yes |
| `POST /api/posts`, `POST /api/tags`, `POST /api/uploads` | No (`401`) | Yes | Yes |
| `PUT /api/posts/:id`, `DELETE /api/posts/:id` | No (`401`) | No (`403`) | Yes |

> **Security check:** On `POST /api/posts` and `PUT /api/posts/:id`, `author_id` is **always** taken from `req.user.id`, never from `req.body`.

---

## 6. Feature-Specific Design

### 6.1 Registration & Login Flow

```mermaid
sequenceDiagram
    participant U as User / Browser
    participant FE as React AuthContext
    participant BE as Express /api/auth
    participant DB as SQLite users

    FE->>BE: App boot: GET /api/auth/me (cookie)
    BE-->>FE: 200 { user } or 401

    U->>FE: Submit Register / Login form
    FE->>BE: POST /api/auth/register or /login
    BE->>BE: Zod validate + normalize email lowercase
    alt Register
        BE->>BE: bcrypt.hash(password, 12)
        BE->>DB: INSERT user (handle UNIQUE -> 409)
    else Login
        BE->>DB: SELECT user by email
        BE->>BE: bcrypt.compare(password, hash)
    end
    BE->>BE: jwt.sign({ sub: user.id })
    BE-->>FE: Set-Cookie (httpOnly, SameSite=Lax, Secure in prod) + { user }
    FE->>FE: Store user in AuthContext & redirect
```

- **Zod rules (`auth.schemas.js`):**
  - `name`: trimmed string, 2–80 chars.
  - `email`: valid email, trimmed & lowercased.
  - `password`: 8–128 chars (for register: require letters + number or clear strength rule; for login: non-empty string).
  - `confirmPassword` (register): must match `password` via `.refine()`.
- **Anti-enumeration:** Return identical `"Invalid email or password"` on login whether email is missing or password mismatches.
- **Password hashing:** Use `bcryptjs` (pure JS — zero native build risk on Node 26!) or Node's built-in `crypto.scrypt` with per-user random salt and `timingSafeEqual`. `bcryptjs` with cost factor 10–12 is simplest and well-understood.
- **Frontend Auth UX:**
  - `Login / Register` page with clean tab switch (`/login` and `/register` routes pointing to the same `AuthPage` with initial mode from route).
  - Redirect logged-in users away from `/login` and `/register` to `/`.
  - When a guest clicks `Write` or `My Posts`, `ProtectedRoute` redirects to `/login?next=/write` and returns them after sign-in.
  - Forgot Password link renders a clean notice modal (`"Password reset is coming soon"`) in MVP, replaced with full reset flow in Stretch.

### 6.2 Post CRUD
- **Create:** Validate body with Zod. If `summary` is blank, server generates a ~160-char plain-text excerpt by stripping basic Markdown markers from `content`. Validate all supplied `tagIds` exist in `tags` (reject with `400` if any invalid). Run post insert + `post_tags` inserts inside a **single DB transaction**.
- **Read:** `GET /api/posts` uses parameterized `LIKE` search on `title`, `summary`, `content`, plus optional `tag` filter via `EXISTS (SELECT 1 FROM post_tags pt WHERE pt.post_id = p.id AND pt.tag_id = ?)`. Always joins `users` (name only) and aggregates tags without N+1 queries.
- **Update:** Verify post exists (`404`) and `post.author_id === req.user.id` (`403`). Update only allowed fields, bump `updated_at = datetime('now')`, and replace `post_tags` inside a transaction if `tagIds` is provided.
- **Delete:** Verify ownership (`403`), delete post (`post_tags` cascades automatically via FK). On frontend, require `ConfirmModal` confirmation before firing `DELETE /api/posts/:id`. Remove orphaned local upload file as an optional cleanup (only if path starts with `/uploads/` and is local).

### 6.3 Draft & Publish Workflow

```mermaid
stateDiagram-v2
    [*] --> Draft: Save Draft (POST /api/posts, status='draft')
    [*] --> Published: Publish (POST /api/posts, status='published')
    Draft --> Draft: Save Draft (PUT, status='draft')
    Draft --> Published: Publish (PUT, status='published', sets published_at)
    Published --> Published: Update (PUT, keeps original published_at)
    Published --> Draft: Unpublish (PUT, status='draft')
    Draft --> [*]: Delete
    Published --> [*]: Delete
```

- `published_at` rule:
  - Set `published_at = datetime('now')` when creating as `published` or transitioning `draft → published` (if `published_at` is `NULL`).
  - Keep original `published_at` when editing an already-published post (only `updated_at` changes).
- **Visibility rules:**
  - Drafts never appear on `GET /api/posts`, `GET /api/tags/:id/posts`, or `GET /api/posts/:id` for non-owners.
  - Owners see both Published and Drafts in **My Posts** (`/my-posts`), with clear `StatusBadge` pills and actions: **View**, **Edit**, **Publish / Unpublish**, **Delete**.
  - On `PostDetailPage`, if the owner views a draft, display a subtle banner: *"Draft preview — only visible to you"* with quick **Edit** / **Publish** buttons.

### 6.4 Tag Management
- **Normalization:** Trim whitespace, collapse internal spaces, reject empty/overly long names (`2–30` chars). Generate URL-safe `slug` (`"Node.js"` → `"node-js"`, `"Web Security"` → `"web-security"`).
- **Duplicate prevention:** Enforce `UNIQUE COLLATE NOCASE` on both `name` and `slug`; return `409 Conflict` with `{ error: "Tag already exists", tag }` so the UI can select the existing tag seamlessly!
- **Editor UX (`TagSelector`):**
  - Fetch `GET /api/tags` on mount.
  - Allow toggling multiple existing tags as selectable chips.
  - Provide inline input + `+ Add Tag` button calling `POST /api/tags`, immediately appending and selecting the created tag.
- **Discovery UX:**
  - `HomePage` shows `All` + tag filter chips below the search bar. Clicking a tag calls `GET /api/tags/:id/posts` (or `GET /api/posts?tag=:id` when combined with search query `?q=...` — **supporting `?tag=` directly on `GET /api/posts` makes search + tag work together seamlessly while still exposing `GET /api/tags/:id/posts` per `api-plan.md`**).
  - `PostDetailPage` shows tag chips that link to `/?tag=<id>`.

### 6.5 Image Upload Strategy
- Validate MIME type allowlist (`image/png`, `image/jpeg`, `image/webp`) **and** safe generated filename (`crypto.randomUUID() + ext`), ignoring the user's original filename to prevent path traversal.
- Enforce `MAX_UPLOAD_MB` (default 5 MB) in Multer.
- Also allow pasting a validated `https://` or `http://` cover image URL (reject `javascript:` and `data:` schemes in Zod).
- Update `client/vite.config.js` to proxy `/uploads` → `http://localhost:5000` alongside `/api`.

---

## 7. Frontend Design (React 19 + Vite 8)

### 7.1 Routing & Pages

| Route | Component | Auth | Alignment with `week2-pages.md` & Wireframes |
|---|---|---|---|
| `/` | `HomePage` | Public | Header + Search bar + Tag filter bar + responsive 3-col grid of `PostCard`s (Cover image, Title, Author name, Summary, Tags, Read More button) + Footer. |
| `/posts/:id` | `PostDetailPage` | Public (draft: owner only) | `← Back to Home`, Title, Author \| Published Date, Tags, Featured Image, sanitized full article content, owner actions (Edit/Delete/Draft banner). |
| `/write` | `EditorPage` | Protected | Title input, Cover image (upload or URL), optional Summary, TagSelector, MarkdownToolbar (`B`, `I`, `List`, `Link`, `Image`), Writing Area + Live Preview (side-by-side desktop, tabbed mobile), `Save Draft` + `Publish` buttons. |
| `/posts/:id/edit` | `EditorPage` | Protected (owner check) | Loads existing post via `GET /api/posts/:id`; blocks non-owners with clear message and link back to Home. |
| `/my-posts` | `MyPostsPage` | Protected | Tabs or grouped sections: **Published** & **Drafts** with counts, `+ New Post` CTA, row/card actions: **View**, **Edit**, **Publish/Unpublish**, **Delete** (`ConfirmModal`). |
| `/login` | `AuthPage` (`mode="login"`) | Guest (redirects if signed in) | Email, Password, Login button, Forgot Password link (Stretch notice), switch to Register. |
| `/register` | `AuthPage` (`mode="register"`) | Guest (redirects if signed in) | Full Name, Email, Password, Confirm Password, Register button, switch to Login. |
| `*` | `NotFoundPage` | Public | Simple 404 with link back to Home. |

### 7.2 API Integration Layer (`client/src/api/client.js`)
- Single `apiFetch(path, options)` helper:
  - Always sends `credentials: "include"` so `httpOnly` auth cookies flow through Vite's proxy.
  - Sets `Content-Type: application/json` automatically (skips when body is `FormData`).
  - Parses JSON safely; throws a typed `ApiError(message, status, details)` on non-2xx responses.
  - Handles network failures cleanly (`"Unable to reach server"`).
- **Recommended frontend packages:**
  - `react-router-dom` — client-side routing & `ProtectedRoute`.
  - `react-markdown` + `rehype-sanitize` (+ `remark-gfm` optional) — safe live preview & post rendering with zero XSS risk.
  - `lucide-react` — crisp lightweight icons for toolbar, nav, edit/delete buttons (optional).

### 7.3 Design & Styling Strategy
- Replace Vite starter styles in `client/src/index.css` / `App.css` with clean semantic CSS (`tokens.css` + `global.css`) — zero heavy UI framework needed.
- Warm, readable editorial aesthetic inspired by the wireframes (subtle warm header/footer accent, crisp white article cards, generous typography line-height for reading comfort, accessible contrast ratios).
- Full mobile responsiveness (hamburger nav below 768px, 1-col post grid, stacked Editor & Preview).
- Keep the existing `/api/health` indicator subtle (e.g., dev-only footer dot) instead of replacing auth links in the Navbar.

### 7.4 Form Validation & UX States
- Every async view implements **4 states**: loading (skeleton/spinner), success, empty (helpful CTA like `"No posts yet — write your first post"`), and error (clear message + Retry button).
- Client-side validation mirrors Zod rules for instant feedback, while backend Zod validation remains the source of truth (display field-level `details` returned by the API).
- Prevent double-submission by disabling submit buttons while requests are in flight.
- Debounce Home search input by `300ms` via `useDebounce` to avoid excessive API calls.

---

## 8. Testing & Validation Plan

### 8.1 Zod Validation Rules Summary

| Schema | Key Rules |
|---|---|
| `registerSchema` | `name` (2–80 chars), `email` (valid, lowercased), `password` (8–128 chars), `confirmPassword === password` |
| `loginSchema` | `email` (valid, lowercased), `password` (min 1 char) |
| `idParamSchema` | `id`: coerced positive integer (`>= 1`) |
| `postListQuerySchema` | `q` (optional, trimmed, max 100), `tag` (optional positive int), `page` (default 1, min 1), `limit` (default 12, 1–50) |
| `myPostsQuerySchema` | `status` (`all` \| `draft` \| `published`, default `all`) |
| `createPostSchema` | `title` (1–160 chars), `content` (1–50,000 chars), `summary` (optional, max 300), `coverImageUrl` (optional relative `/uploads/...` or `http(s)` URL), `status` (`draft` \| `published`, default `draft`), `tagIds` (optional int array, max 10, unique) |
| `updatePostSchema` | Partial of `createPostSchema`, requiring at least 1 field |
| `createTagSchema` | `name` (trimmed, 2–30 chars, letters/numbers/spaces/hyphens/dots/plus/`#`) |

### 8.2 Automated Tests

**Backend integration tests** (Node's built-in `node --test` + `supertest`, using an isolated temp/in-memory DB so tests never touch `blogcraft.db`):
1. **Health:** `GET /api/health` → `200 { ok: true, db: "connected" }`.
2. **Auth:**
   - Register succeeds (`201`), sets `HttpOnly` cookie, omits `password_hash`.
   - Register rejects mismatched passwords (`400`), short password (`400`), duplicate email case-insensitively (`409`).
   - Login succeeds (`200`), wrong password/unknown email both return `401` with identical message.
   - `GET /api/auth/me` returns `401` without cookie, `200` with cookie.
   - `POST /api/auth/logout` clears cookie; subsequent `/api/auth/me` returns `401`.
3. **Posts & Permissions Matrix:**
   - Guest sees only published posts in `GET /api/posts`.
   - Guest cannot access `GET /api/posts/mine`, `POST /api/posts`, `PUT`, `DELETE`, or draft `GET /api/posts/:id` (`401`).
   - Non-owner cannot view another user's draft, edit, or delete another user's post (`403`).
   - `GET /api/posts/mine` returns **only** the authenticated user's drafts & published posts (verifies route ordering ahead of `/:id`).
   - Draft → Published sets `publishedAt`; editing published post preserves `publishedAt` and updates `updatedAt`.
   - Invalid `:id` (e.g., `/api/posts/abc`) returns `400`; nonexistent numeric id returns `404`.
   - Search `?q=` and tag filter `?tag=` return accurate matching published posts only.
   - Deleting a post cascades `post_tags` removal without deleting tags.
4. **Tags:**
   - `POST /api/tags` requires auth (`401` guest, `201` logged-in), rejects duplicate case-insensitively (`409`).
   - `GET /api/tags` returns tags with accurate published-only `postCount`.
   - `GET /api/tags/:id/posts` excludes drafts.
5. **Uploads:**
   - Rejects unauthenticated uploads (`401`), non-image files (`400`), oversized files (`413`).
   - Accepts valid PNG/JPEG/WEBP and returns `/uploads/<uuid>.<ext>`.

**Frontend verification:**
- `npm run lint` (ESLint 10 passes with zero errors).
- `npm run build` (Vite production build succeeds cleanly).
- Optional (MVP+ / Stretch): Vitest + React Testing Library tests for `PostCard`, `AuthPage`, `ProtectedRoute`, `TagSelector`, and `EditorPage`.

### 8.3 End-to-End Manual QA Checklist
- [ ] Register new user → automatically logged in → refresh page → session persists via `/api/auth/me`.
- [ ] Log out → cookie cleared → `My Posts` and `Write` redirect to `/login`.
- [ ] Create draft with tags & cover image → appears in `My Posts → Drafts`, **NOT** on Home page.
- [ ] Open draft in incognito window → blocked (403/not visible).
- [ ] Publish draft → moves to `My Posts → Published`, appears on Home with cover image, summary, author, tags.
- [ ] Edit published post → changes persist, original publication date unchanged.
- [ ] Search by keyword and combine with tag chip → filtered results update accurately; empty state works.
- [ ] Create new tag inline in Editor → immediately selectable and saved on the post.
- [ ] Delete post via confirmation modal → removed from My Posts and Home.
- [ ] Verify responsive layout at ~375px (mobile), ~768px (tablet), and ~1280px (desktop).
- [ ] Verify Markdown XSS safety (e.g., `<script>alert(1)</script>` and `[x](javascript:alert(1))` render inert).

---

## 9. Development Tasks, Order & Dependencies

```mermaid
flowchart TD
    T1["Phase 1: Repo Cleanup & Docs Alignment"] --> T2["Phase 2: Backend Core & DB Schema"]
    T2 --> T3["Phase 3: Auth API & Middleware"]
    T3 --> T4["Phase 4: Tags & Posts CRUD + Draft/Publish API"]
    T4 --> T5["Phase 5: Image Upload & Search/Filter"]
    T1 --> T6["Phase 6: Frontend Shell, Routing & API Client"]
    T3 --> T7["Phase 7: Frontend Auth Pages & AuthContext"]
    T4 --> T8["Phase 8: Home, Post Detail & Tag Filtering UI"]
    T5 --> T9["Phase 9: Editor (Markdown + Preview + Upload) & My Posts"]
    T7 --> T9
    T8 --> T9
    T9 --> T10["Phase 10: Automated Tests, Lint, Build & Manual QA"]
```

### Detailed Task Table

| # | Phase / Task | Dependencies | Tier | Done Criteria |
|---|---|---|---|---|
| 1.1 | Clean `server/package.json` (remove `dotenvnpm`, `install`; fix `main`; add `start`, `dev`, `seed`, `test` scripts) | — | MVP | Valid `package.json`; deps install cleanly |
| 1.2 | Rename `docs/erd/blogcraft-erd.png.png` → `blogcraft-erd.png`; confirm removal of duplicate root `src/` & `client-backup/` | User confirmation | MVP | Clean repo, working markdown image link |
| 1.3 | Update `.env.example` & `.gitignore` (add `server/uploads/`, JWT/DB/CORS vars); create local `.env` | 1.1 | MVP | No secrets tracked; env documented |
| 2.1 | Install backend deps (`zod`, `bcryptjs`, `jsonwebtoken`, `cookie-parser`, `helmet`, `express-rate-limit`, `multer`, DB driver) & dev deps (`supertest`) | 1.1 | MVP | Verified working on local Node version |
| 2.2 | Add `config/env.js` (Zod), `utils/AppError.js`, `middleware/errorHandler.js`, `middleware/validate.js` | 2.1 | MVP | Invalid env/body returns structured JSON |
| 2.3 | Split `server/src/app.js` from `server/src/index.js`; wire security middleware & DB-aware `/api/health` | 2.2 | MVP | App importable without binding port |
| 2.4 | Create `db/index.js`, `db/schema.sql`, `db/migrate.js`, `db/seed.js` | 2.1 | MVP | Tables, FKs, indexes created; idempotent seed runs |
| 3.1 | Add `utils/password.js`, `utils/jwt.js`, `validators/auth.schemas.js` | 2.2 | MVP | Hash/verify & sign/verify helpers work |
| 3.2 | Add `services/auth.service.js`, `middleware/auth.js` (`requireAuth`, `optionalAuth`), `routes/auth.routes.js` | 2.4, 3.1 | MVP | Register, login, logout, `/me` work via cookies |
| 4.1 | Add `utils/slug.js`, `validators/tag.schemas.js`, `services/tag.service.js`, `routes/tag.routes.js` | 2.4, 3.2 | MVP | List, create (409 dup), list published posts by tag |
| 4.2 | Add `validators/post.schemas.js`, `services/post.service.js`, `routes/post.routes.js` (`mine` before `:id`) | 3.2, 4.1 | MVP | Full CRUD, ownership checks, transactional tag sync, draft/publish `published_at` rules |
| 5.1 | Add `middleware/upload.js`, `routes/upload.routes.js`, static `/uploads` mount | 2.3, 3.2 | MVP | Auth-gated image upload with MIME/size limits |
| 5.2 | Add combined `?q=&tag=&page=&limit=` search & filter support on `GET /api/posts` | 4.2 | MVP | Published-only keyword + tag filtering works |
| 6.1 | Install client deps (`react-router-dom`, `react-markdown`, `rehype-sanitize`, `lucide-react`); update `index.html` & `vite.config.js` (`/uploads` proxy) | — | MVP | Client installs & starts cleanly |
| 6.2 | Create `styles/tokens.css`, `styles/global.css`, `api/client.js`, `Layout`, `Navbar`, `Footer`, `NotFoundPage` | 6.1 | MVP | App shell renders responsively |
| 7.1 | Create `api/auth.api.js`, `context/AuthContext.jsx`, `ProtectedRoute.jsx`, `AuthPage.jsx` (Login/Register) | 3.2, 6.2 | MVP | Register, login, logout, session restore & redirects work |
| 8.1 | Create `api/posts.api.js`, `api/tags.api.js`, `hooks/useDebounce.js`, `SearchBar`, `TagFilterBar`, `PostCard`, `StatusBadge` | 4.2, 5.2, 6.2 | MVP | Reusable data + card components ready |
| 8.2 | Build `HomePage.jsx` (search + tag filter + card grid + empty/loading/error states) | 8.1 | MVP | Matches wireframe + tag filtering |
| 8.3 | Build `PostDetailPage.jsx` (sanitized Markdown, meta, tags, draft banner, owner actions) | 8.1, 7.1 | MVP | Published viewable by all; drafts owner-only |
| 9.1 | Build `api/uploads.api.js`, `TagSelector`, `MarkdownToolbar`, `MarkdownPreview`, `ConfirmModal` | 4.1, 5.1, 6.2 | MVP | Components handle validation & previews safely |
| 9.2 | Build `EditorPage.jsx` (`/write` & `/posts/:id/edit`) with Save Draft & Publish | 7.1, 9.1 | MVP | Create & edit posts with cover upload & tags |
| 9.3 | Build `MyPostsPage.jsx` (Published & Drafts tabs, View/Edit/Publish/Unpublish/Delete) | 7.1, 8.1, 9.1 | MVP | Owner manages full post lifecycle |
| 10.1 | Write backend integration tests (`auth`, `posts`, `tags`, `uploads`) | 5.2 | MVP | All automated tests pass on isolated DB |
| 10.2 | Run ESLint + Vite production build + complete Manual QA Checklist | 9.3, 10.1 | MVP | Zero lint/build errors; all QA items pass |
| 11.x | Stretch backlog: Forgot Password reset, pagination controls, About/Contact pages, autosave, tag edit/delete, comments/likes | 10.2 | Stretch | Pick incrementally post-MVP |

---

## 10. Open Questions to Confirm Before Coding

1. **Duplicate folders:** Should root `src/index.js` and `client-backup/` be deleted during Phase 1?
2. **SQLite driver on Node 26:** Do you prefer using Node's built-in `node:sqlite` (zero native build), downgrading to Node 22/24 LTS for `better-sqlite3`, or switching to PostgreSQL?
3. **Cover images in MVP:** Should MVP support **both** local file upload (`POST /api/uploads`) and cover image URL, or URL-only first and file upload later?
4. **Content format:** Confirmed **Markdown** + toolbar + safe live preview (`react-markdown` + `rehype-sanitize`), or do you specifically need a rich-text WYSIWYG editor (HTML)?
5. **Draft unauthorized status:** When a logged-in non-owner calls `GET /api/posts/:id` on someone else's draft, do you prefer returning `403 Forbidden` (explicit per permission table) or `404 Not Found` (hides draft existence)?
6. **Forgot Password link:** Confirm showing a "Coming soon" notice in MVP and deferring email token reset to Stretch?
7. **Auth cookie vs Bearer token:** Confirm `httpOnly` cookie-based JWT (so `POST /api/auth/logout` clears auth securely)?
8. **Optional missing wireframes:** Would you like wireframes created for `My Posts` and `Login / Register` before frontend implementation, or build directly from the specs in Section 7?
