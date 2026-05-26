# Rivo Access Portal

Angular 12+ SPA demonstrating role-based access, async API handling, and admin user management — backed by a dummy Node.js/Express API with file-based storage that mirrors a DynamoDB/MongoDB document shape.

## Features

1. **Login** with User ID, Password and **Role** (`General User` / `Admin`)
   - Dummy API persists credentials to `backend/db.json` (drop-in replaceable with Mongo or DynamoDB)
   - Configurable artificial API delay (slider) to demonstrate async UX
2. **Dashboard** (logged-in landing page)
   - Shows the authenticated user's profile cards
   - Calls an API to fetch **role-scoped** access records; displays them in a sortable, filterable, paginated Material table
   - Admin sees all records; General Users see only `GENERAL_USER`-owned records
   - "Reload" + adjustable delay slider proves async processing on demand
3. **Admin → Manage Users** (gated by `AdminGuard`)
   - Full CRUD over the user collection: create, edit, toggle status, change role, delete
   - Form-driven dialog with reactive validation
4. **Async demonstration**
   - `?delay=` query param on every read endpoint; the UI exposes a slider to manipulate it
   - `MatProgressBar` + spinners while requests are in flight
   - `APP_INITIALIZER` simulates async bootstrap work before the router activates

## Architecture

```
src/app/
├── core/               # Singletons: services, guards, interceptors, models
│   ├── services/       # AuthService, UserService, NotificationService, AppLoadService
│   ├── guards/         # AuthGuard, AdminGuard
│   ├── interceptors/   # AuthInterceptor (token + 401/403 handling)
│   └── models/         # Typed interfaces
├── shared/             # Re-exports CommonModule, Forms, Material modules
├── layout/             # ShellComponent (sidenav + topbar)
└── features/           # Lazy-loaded feature modules
    ├── auth/           # Login
    ├── dashboard/      # Authenticated landing
    └── admin/          # User management (admin-only)
```

Every feature module is **lazy-loaded** via `loadChildren`, so the initial bundle stays small.

## Running the project

```bash
# 1. Install
npm install

# 2. Run backend + frontend together
npm run dev
# OR run separately:
#   npm run backend   # http://localhost:3000
#   npm start         # http://localhost:4200
```

## Demo credentials

| Role          | User ID | Password   |
|---------------|---------|------------|
| Admin         | admin   | admin123   |
| General User  | jdoe    | user123    |
| General User  | mthomas | pass123    |
| General User  | lwang   | pass123    |

The **Quick demo accounts** buttons on the login screen pre-fill these for you.

## API contracts

All responses follow this envelope:

```json
{ "success": true, "data": <payload>, "message": "...", "timestamp": "ISO" }
```

| Method | Path                          | Auth   | Notes                                  |
|--------|-------------------------------|--------|----------------------------------------|
| POST   | `/api/auth/login?delay=`      | none   | Returns `{ token, user, expiresIn }`   |
| GET    | `/api/users/:id/records?delay=` | bearer | Role-scoped records list             |
| GET    | `/api/users?delay=`           | admin  | List users                             |
| POST   | `/api/users`                  | admin  | Create user                            |
| PUT    | `/api/users/:id`              | admin  | Update user fields                     |
| DELETE | `/api/users/:id`              | admin  | Delete user                            |

## Cloud / storage notes

The backend uses a JSON file for storage to keep setup zero-config, but its data shape is intentionally aligned with DynamoDB / MongoDB documents — to migrate:

- **DynamoDB**: replace `loadDb`/`saveDb` in `backend/server.js` with `DynamoDBDocumentClient` calls. The `id` field maps to the partition key; no schema changes needed.
- **MongoDB**: swap the file ops for `mongoose` models matching the same field names.
- **AWS hosting**: build with `npm run build`, push `dist/rivo-access-portal/` to an S3 bucket fronted by CloudFront. The Express layer can live behind API Gateway + Lambda.

## Design notes

- Custom Material theme (blue → teal gradient) instead of stock Indigo/Pink
- Sidebar shell with collapsible navigation, gradient nav highlight
- Reactive forms with full validation on every input
- Strict TypeScript (`strict`, `strictTemplates`) — no implicit `any`
- All long-lived subscriptions cleaned up via a `destroy$` `Subject` pattern
