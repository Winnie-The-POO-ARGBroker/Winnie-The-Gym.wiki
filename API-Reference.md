<h1 align="center">API Reference</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Base%20URL-/api/-gray?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Auth-JWT%20Bearer-black?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Formato-JSON-lightgray?style=for-the-badge" />
</p>

Todos los endpoints usan el prefijo `/api/`. La autenticación se realiza enviando el access token en el header `Authorization: Bearer <token>`. Los errores siguen el formato estándar de DRF con campo `detail` o `errors`.

---

## Indice

- [Sistema](#sistema)
- [Autenticación (`apps/users`)](#autenticación-appsusers)
- [Acceso QR (`apps/access`)](#acceso-qr-appsaccess)
- [Socios (`apps/members`)](#socios-appsmembers)
- [Membresías (`apps/memberships`)](#membresías-appsmemberships)
- [Clases y Reportes](#clases-y-reportes)

---

## Sistema

### Health check

```
GET /api/health/
```

No requiere autenticación.

**Response 200:**
```json
{
  "status": "ok",
  "service": "winnie-the-gym-api",
  "version": "0.1.0"
}
```

### Panel de administración Django

```
GET /admin/
```

Acceso solo para superusuarios via sesión de Django.

---

## Autenticación (`apps/users`)

<img src="https://img.shields.io/badge/App-apps%2Fusers-blue?style=flat-square" />

### Login con email y contraseña

```
POST /api/auth/login/
```

**Body:**
```json
{
  "email": "usuario@ejemplo.com",
  "password": "contraseña"
}
```

**Response 200:**
```json
{
  "access": "<jwt_access_token>",
  "refresh": "<jwt_refresh_token>",
  "user": { "id": 1, "email": "...", "rol": "socio" }
}
```

---

### Login con Google OAuth

```
POST /api/auth/google/
```

**Body:**
```json
{
  "code": "<google_oauth_code>"
}
```

**Response 200:** mismo formato que login por email.

---

### Completar perfil (onboarding post-OAuth)

```
POST /api/auth/complete-profile/
```

Requiere autenticación. Solo disponible cuando `is_profile_complete = false`. Crea el registro `Socio` y marca el perfil como completo.

**Body:** datos personales del socio (nombre, apellido, DNI, teléfono, fecha_nacimiento, genero).

---

### Perfil propio

```
GET  /api/auth/profile/
PATCH /api/auth/profile/
```

Requiere autenticación. Devuelve y permite editar los datos del usuario autenticado.

---

### Renovar access token

```
POST /api/auth/token/refresh/
```

**Body:**
```json
{
  "refresh": "<jwt_refresh_token>"
}
```

**Response 200:**
```json
{
  "access": "<nuevo_jwt_access_token>"
}
```

---

### Logout

```
POST /api/auth/logout/
```

Requiere autenticación. Invalida el refresh token.

---

## Acceso QR (`apps/access`)

<img src="https://img.shields.io/badge/App-apps%2Faccess-red?style=flat-square" />

### Generar QR propio

```
GET /api/access/qr/generate/
```

<img src="https://img.shields.io/badge/Permiso-IsSocio-green?style=flat-square" />

Solo disponible para el rol `socio`. Devuelve un token HMAC-SHA256 con TTL de 30 segundos. Cada llamada genera un nuevo token (invalida el anterior via Redis anti-replay).

**Response 200:**
```json
{
  "token": "<hmac_qr_token>",
  "expires_in": 30
}
```

---

### Validar QR (escaneo)

```
POST /api/access/qr/scan/
```

<img src="https://img.shields.io/badge/Permiso-IsReceptionistOrAdmin-orange?style=flat-square" />

Solo disponible para `recepcionista` y `administrador`. Valida el token QR, verifica membresía activa y estado del socio, y registra el intento en `AccessLog` + MongoDB.

**Body:**
```json
{
  "token": "<hmac_qr_token>"
}
```

**Response 200 — acceso concedido:**
```json
{
  "granted": true,
  "socio": { "nombre": "...", "numero_socio": "S-00001" }
}
```

**Response 200 — acceso denegado:**
```json
{
  "granted": false,
  "denial_reason": "membership_expired"
}
```

Posibles valores de `denial_reason`: `token_expired`, `token_invalid`, `token_replayed`, `socio_inactive`, `membership_expired`, `membership_not_found`.

---

### Logs de acceso

```
GET /api/access/logs/
```

<img src="https://img.shields.io/badge/Permiso-Por%20rol-lightgray?style=flat-square" />

- `socio`: devuelve solo sus propios logs.
- `recepcionista` / `administrador`: devuelve todos los logs.

**Response 200:**
```json
[
  {
    "id": 1,
    "user": 5,
    "timestamp": "2026-08-25T10:30:00Z",
    "granted": true,
    "denial_reason": null,
    "qr_jti": "abc123",
    "validated_by": 2
  }
]
```

---

## Socios (`apps/members`)

<img src="https://img.shields.io/badge/App-apps%2Fmembers-green?style=flat-square" />

### Listar y crear socios

```
GET  /api/members/socios/
POST /api/members/socios/
```

<img src="https://img.shields.io/badge/Permiso-IsReceptionistOrAdmin-orange?style=flat-square" />

`GET` devuelve la lista de socios con filtros por `estado`. `POST` crea un nuevo registro de socio (requiere `administrador`).

**Campos del socio:** `id`, `user`, `numero_socio` (S-00001), `nombre`, `apellido`, `dni`, `telefono`, `fecha_nacimiento`, `genero`, `estado` (activo/suspendido/baja), `fecha_baja`, `updated_at`, `observaciones`.

---

### Detalle y edición de socio

```
GET   /api/members/socios/<pk>/
PATCH /api/members/socios/<pk>/
```

<img src="https://img.shields.io/badge/Permiso-IsReceptionistOrAdmin-orange?style=flat-square" />

---

### Dar de baja a socio

```
POST /api/members/socios/<pk>/dar-baja/
```

<img src="https://img.shields.io/badge/Permiso-IsAdminOnly-red?style=flat-square" />

Cambia el `estado` del socio a `baja` y registra `fecha_baja`. No elimina el registro.

---

## Membresías (`apps/memberships`)

<img src="https://img.shields.io/badge/App-apps%2Fmemberships-orange?style=flat-square" />

### Planes de membresía

```
GET  /api/memberships/planes/
POST /api/memberships/planes/
```

`GET` es público para usuarios autenticados. `POST` requiere `administrador`.

**Campos de `PlanMembresia`:** `id`, `nombre`, `duracion_dias`, `precio`, `descripcion`, `clases_asignadas`, `activo`.

---

### Detalle y edición de plan

```
GET   /api/memberships/planes/<pk>/
PATCH /api/memberships/planes/<pk>/
```

<img src="https://img.shields.io/badge/Permiso-IsAdminOnly%20para%20PATCH-red?style=flat-square" />

---

### Membresías

```
GET  /api/memberships/membresias/
POST /api/memberships/membresias/
```

<img src="https://img.shields.io/badge/Permiso-IsReceptionistOrAdmin-orange?style=flat-square" />

**Campos de `Membresia`:** `id`, `socio`, `plan`, `fecha_inicio`, `fecha_fin`, `estado` (activa/vencida/suspendida/cancelada). El estado se evalúa de forma lazy en cada lectura.

---

### Detalle y edición de membresía

```
GET   /api/memberships/membresias/<pk>/
PATCH /api/memberships/membresias/<pk>/
```

<img src="https://img.shields.io/badge/Permiso-IsReceptionistOrAdmin-orange?style=flat-square" />

---

### Membresía activa propia (socio)

```
GET /api/memberships/me/
```

<img src="https://img.shields.io/badge/Permiso-IsSocio-green?style=flat-square" />

Devuelve el resumen de la membresía activa del socio autenticado.

**Response 200:**
```json
{
  "plan": "Plan Mensual",
  "fecha_inicio": "2026-08-01",
  "fecha_fin": "2026-08-31",
  "estado": "activa",
  "dias_restantes": 6
}
```

---

### Renovación self-service (socio)

```
POST /api/memberships/me/renew/
```

<img src="https://img.shields.io/badge/Permiso-IsSocio-green?style=flat-square" />

Permite al socio renovar su propia membresía. Extiende `fecha_fin` según la duración del plan activo.

---

## Clases y Reportes

### `apps/classes`

<img src="https://img.shields.io/badge/Estado-En%20Construcción-orange?style=flat-square" />

La app `apps/classes` existe como stub pero **no tiene modelos, vistas ni URLs implementadas**. No está montada en `core/urls.py`. Pendiente de implementación.

---

### `apps/reports`

<img src="https://img.shields.io/badge/Estado-En%20Construcción-orange?style=flat-square" />

La app `apps/reports` existe como stub pero **no tiene modelos, vistas ni URLs implementadas**. No está montada en `core/urls.py`. Pendiente de implementación.
