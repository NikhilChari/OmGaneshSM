# Om Ganesh Sanskrutik Mandal
## System Architecture

---

# 1. Architecture Overview

The application uses a decoupled full-stack web architecture:

- **Frontend:** React + TypeScript + Vite + Tailwind CSS v4 + shadcn/ui
- **Backend:** Node.js + Express.js + TypeScript
- **Database:** MySQL (`mysql2/promise` connection pool)

```text
React Frontend (Vite SPA)
    ↓  HTTPS / JSON / Multipart FormData (JWT Bearer Auth for admin)
Express REST API (/api/*) + Static Media (/uploads/*)
    ↓  Parameterized SQL queries
MySQL Database
```

---

# 2. Frontend Architecture

The frontend is a React Single Page Application using `BrowserRouter` (with `basename="/OmGaneshSM"` for GitHub Pages hosting) and centralized API clients.

Main areas in `frontend/src/`:
- `pages/` — Public pages and protected Admin pages
- `components/` — Reusable section components grouped by domain (`home/`, `about/`, `events/`, `gallery/`, `membership/`, `contact/`, `admin/`, `ui/`) plus `Navbar.tsx` and `Footer.tsx`
- `layouts/` — `MainLayout.tsx` (shared public header/footer wrapper)
- `routes/` — `AppRoutes.tsx` (public and `ProtectedRoute`-wrapped admin routes)
- `context/` — `AuthContext.tsx` (admin auth state & token persistence)
- `lib/` — `api.ts`, `eventImageApi.ts`, and `utils.ts`
- `assets/` — Static images and hero assets

---

# 3. Frontend Structure

```text
frontend/src/
├── assets/
├── components/
│   ├── about/
│   ├── admin/          # ProtectedRoute.tsx
│   ├── contact/
│   ├── events/
│   ├── gallery/
│   ├── home/
│   ├── membership/
│   ├── ui/             # shadcn/ui components
│   ├── Footer.tsx
│   └── Navbar.tsx
├── context/            # AuthContext.tsx
├── layouts/            # MainLayout.tsx
├── lib/                # api.ts, eventImageApi.ts, utils.ts
├── pages/              # Public & Admin pages
├── routes/             # AppRoutes.tsx
├── App.tsx
├── index.css
└── main.tsx
```

---

# 4. Backend Architecture

The backend follows a layered Express architecture:

```text
Routes → Middleware → Controllers → Services → MySQL Pool
```

- **Routes (`routes/`):** Define public and admin REST endpoints.
- **Middleware (`middleware/`):** Enforce JWT authentication (`authMiddleware.ts`) and file upload handling (`uploadMiddleware.ts`, `eventUploadMiddleware.ts`).
- **Controllers (`controllers/`):** Validate HTTP requests, handle file cleanup on errors, and format JSON responses.
- **Services (`services/`):** Encapsulate business logic and parameterized `mysql2` queries.
- **Config (`config/`):** Database pool (`database.ts`) and JWT sign/verify helpers (`auth.ts`).

---

# 5. Backend Structure

```text
backend/
├── src/
│   ├── config/
│   │   ├── auth.ts
│   │   └── database.ts
│   ├── controllers/
│   │   ├── adminController.ts
│   │   ├── authController.ts
│   │   ├── contactController.ts
│   │   ├── eventController.ts
│   │   ├── eventImageController.ts
│   │   ├── galleryController.ts
│   │   ├── membershipController.ts
│   │   ├── newsController.ts
│   │   └── teamController.ts
│   ├── middleware/
│   │   ├── authMiddleware.ts
│   │   ├── eventUploadMiddleware.ts
│   │   └── uploadMiddleware.ts
│   ├── routes/
│   │   ├── index.ts
│   │   ├── adminRoutes.ts
│   │   ├── authRoutes.ts
│   │   ├── contactRoutes.ts
│   │   ├── eventRoutes.ts
│   │   ├── galleryRoutes.ts
│   │   ├── membershipRoutes.ts
│   │   ├── newsRoutes.ts
│   │   └── teamRoutes.ts
│   ├── services/
│   │   ├── adminService.ts
│   │   ├── authService.ts
│   │   ├── contactService.ts
│   │   ├── eventService.ts
│   │   ├── galleryService.ts
│   │   ├── membershipService.ts
│   │   ├── newsService.ts
│   │   └── teamService.ts
│   ├── app.ts
│   └── server.ts
└── uploads/
    ├── events/
    ├── gallery/
    └── team/
```

---

# 6. Database

The application uses MySQL via a `mysql2/promise` pool.

Implemented tables:
- `admins` — Admin credentials and profile details
- `events` — Event metadata, schedule, status, and `image_url`
- `gallery_albums` — Gallery album metadata and status
- `gallery_images` — Images linked to albums with captions and sort order
- `news` — News and announcements with slug and status
- `team_members` — Organization team profiles, photos, display order, and status
- `memberships` — Membership application submissions
- `contact_messages` — Contact form enquiries

*(Optional future tables such as `registrations` and `volunteers` are deferred.)*

---

# 7. API & Static Structure

Base prefix: `/api` (plus static file serving at `/uploads` for `gallery/`, `team/`, and `events/`)

### System & Health
- `GET /api` — API root status
- `GET /api/health` — Server and MySQL connectivity check

### Authentication & Admin Profile
- `POST /api/auth/login` — Admin login (returns JWT)
- `GET /api/admin/me` — Get current admin profile *(auth required)*
- `PUT /api/admin/me` — Update current admin profile *(auth required)*
- `PUT /api/admin/me/password` — Change admin password *(auth required)*

### Content & Community Endpoints
- `/api/events` — Public listing/detail (`GET /`, `GET /:slug`), admin list (`GET /admin`), CRUD (`POST /`, `PUT /:id`, `DELETE /:id`), and direct image upload (`POST/PUT /:id/image`)
- `/api/gallery` — Public albums (`GET /`, `GET /:slug`), admin albums (`GET /admin/albums`, `POST /`, `PUT /:id`, `DELETE /:id`), and album image upload/edit/delete (`POST /:albumId/images`, `PUT/DELETE /:albumId/images/:imageId`)
- `/api/news` — Public articles (`GET /`, `GET /:slug`), admin listing (`GET /admin`), and CRUD (`POST /`, `PUT /:id`, `DELETE /:id`)
- `/api/team` — Public active team (`GET /`), admin listing (`GET /admin`), and CRUD with optional photo upload (`POST /`, `PUT /:id`, `DELETE /:id`)
- `/api/memberships` — Public membership application (`POST /`)
- `/api/contact` — Public contact enquiry submission (`POST /`)

---

# 8. Public Frontend Routes

- `/` — Home
- `/about` — About & Team
- `/events` — Events
- `/gallery` — Gallery Albums
- `/gallery/:slug` — Gallery Album Detail
- `/news` — News & Announcements
- `/news/:slug` — News Article Detail
- `/membership` — Membership Information & Application
- `/contact` — Contact Information & Form

---

# 9. Admin Frontend Routes

- `/admin/login` — Admin Login

Protected by `ProtectedRoute`:
- `/admin/gallery` — Gallery Album & Image Management
- `/admin/team` — Team Member Management
- `/admin/news` — News Article Management
- `/admin/events` — Event & Event Image Management

---

# 10. Data Flow

Example (Events page):

1. User navigates to `/events`.
2. React (`frontend/src/lib/api.ts`) sends `GET /api/events` to `VITE_API_URL`.
3. Express applies rate limiting (`express-rate-limit`), CORS, and routing (`eventRoutes.ts`).
4. `eventController.ts` invokes `eventService.ts` to query published rows from `events` in MySQL.
5. Express returns JSON `{ success: true, events }`.
6. React renders upcoming and past event cards.

---

# 11. Authentication & Security

- **Auth:** `jsonwebtoken` (JWT signed with `JWT_SECRET`, configurable `JWT_EXPIRES_IN`) + `bcryptjs` password hashing.
- **Route Protection:** Protected backend routes use `authMiddleware`; protected frontend routes use `ProtectedRoute` with `omganesh_admin_token` stored in `localStorage`.
- **Middleware (`app.ts`):** `helmet()`, `app.disable('x-powered-by')`, `cors({ origin: process.env.FRONTEND_URL || 'http://localhost:5173' })`, JSON/URL-encoded body limit of `1mb`, and `/api` rate limiting (100 requests per 15-minute window).
- **File Uploads:** Multer restricts uploads to JPEG, PNG, WebP, and GIF up to 10 MB, sanitizes filenames, validates `/uploads/` paths against directory traversal, and removes replaced or orphaned files on update/delete/failure.

---

# 12. Deployment

- **Frontend:** Deployed to **GitHub Pages** via `.github/workflows/deploy.yml` on pushes to `main`. Vite builds with `base: "/OmGaneshSM/"`, `frontend/dist/index.html` is copied to `404.html` for client-side SPA routing, and `frontend/.env.production` sets `VITE_API_URL=https://om-ganesh-backend.onrender.com/api`.
- **Backend:** Express TypeScript application compiled with `tsc` (`npm run build` → `npm start`) for Node.js hosting (e.g., Render).
- **Database:** Managed MySQL database configured via environment variables (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`).

---

# 13. Design Principle

The frontend never communicates directly with MySQL:

```text
React → REST API (/api) → Express Backend → MySQL
```
