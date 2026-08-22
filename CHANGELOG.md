# Changelog

All notable changes to Winnie The Gym are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### In Progress
- `feature/socios-membresias` — Socios lifecycle, membresías CRUD, QR access fix

---

## [0.4.0] — 2026-08-22
### Added
- Role-based dashboard UI: different views for administrador, recepcionista, socio
- App layout system: AppLayout, Sidebar with navigation, TopBar with live indicator
- UI component library: Button (4 variants), Badge (5 variants), Avatar, Skeleton, CircularProgress, WinnieLogo
- Dashboard widgets: AforoCard, MovementList, AlertList, ClassCapacityList — all with loading/skeleton states
- Dev-only role switcher in dashboard (hidden via `import.meta.env.DEV`)
- ProtectedRoute with accessToken + is_profile_complete guards
- PublicRoute redirecting authenticated users away from /login
- Design tokens system (tokens.js + Tailwind semantic aliases)
- Theme store (Zustand): dark/light toggle, persisted in localStorage

### Fixed
- VITE_API_URL hardcoded to localhost — now uses relative /api (Docker-compatible)
- GoogleOAuthProvider placement in component tree
- .env.example: added SMTP, QR_SECRET_KEY, QR_TOKEN_EXPIRATION_SECONDS variables

### Changed
- api.js: baseURL uses VITE_API_URL env var or falls back to /api (relative)
- docker-compose.yml: VITE_API_URL corrected to /api

---

## [0.3.0] — 2026-08-13
### Added
- Custom User model: email as USERNAME_FIELD, rol field (administrador/recepcionista/socio), google_id, foto, is_profile_complete
- Google OAuth login via django-allauth + dj-rest-auth (endpoint: POST /api/auth/social/google/)
- JWT authentication: access token 60min, refresh token 7 days (SimpleJWT)
- CompleteProfileView: POST /api/auth/complete-profile/ — creates Socio record and marks profile complete
- ProfileView: GET/PATCH /api/auth/profile/
- Auth store (Zustand): user, accessToken, refreshToken with localStorage persistence
- LoginPage: Google Sign-In button with @react-oauth/google
- CompleteProfilePage: onboarding form with Zod validation
- ProfilePage: view and edit user profile
- ComingSoonPage: placeholder for unbuilt sections
- Sonner toast library for user-facing notifications
- Tests: CompleteProfileView, ProfileView (9 test cases)

### Fixed
- allauth MultipleObjectsReturned: resolved by using single source of Google config (APP in settings only)
- 404 on ProfileView when no Socio linked to user

---

## [0.2.0] — 2026-08-10
### Added
- Dynamic QR token engine: custom HMAC-SHA256 implementation with 30-second expiry
- Redis atomic anti-replay protection via SET NX (cache.add)
- AccessLog model in PostgreSQL: timestamp, user, status, denial_reason, qr_jti
- MongoDB audit logging: async daemon thread for non-blocking log writes
- Endpoints: GET /api/access/qr/generate/, POST /api/access/qr/scan/, GET /api/access/logs/
- IsReceptionistOrAdmin permission class
- has_active_membership() service (fail-closed stub — pending real membership integration)
- Email notifications: welcome, access notification, expiry warning (apps/access/emails.py)
- Tests: QR generation, tamper detection, replay attack prevention, endpoint auth (7 test cases)
- CODEOWNERS: @MrForii as mandatory reviewer on all files

---

## [0.1.0] — 2026-08-06
### Added
- Initial project scaffold
- Docker Compose orchestration: PostgreSQL, Redis, MongoDB, Django backend, React frontend
- Django 5 + DRF base configuration (settings split: base/development/test)
- React + Vite + TailwindCSS frontend base
- Health check endpoint: GET /api/health/
- Base app structure: users, access, members, memberships
