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
- [Clases (`apps/classes`)](#clases-appsclasses)
- [Reportes (no implementado)](#reportes-no-implementado)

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

**Body:** datos personales del socio (`nombre`, `apellido`, `dni`, `telefono`).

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

<img src="https://img.shields.io/badge/Permiso-IsAuthenticated-green?style=flat-square" />

Disponible para cualquier usuario autenticado (no exclusivo de `socio` en el código actual). Devuelve un token HMAC-SHA256 con TTL de 30 segundos.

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

Solo disponible para `recepcionista`, `administrador`, o `is_staff`/`is_superuser`. Valida el token QR (consumo atómico anti-replay), verifica usuario activo y membresía activa, y registra el intento en `AccessLog` (síncrono) + MongoDB (asíncrono).

**Body:**
```json
{
  "qr_token": "<hmac_qr_token>",
  "access_type": "ENTRY"
}
```

`access_type` acepta `ENTRY` o `EXIT`.

**Response 200 — acceso concedido:**
```json
{
  "status": "GRANTED",
  "message": "Acceso permitido",
  "denial_reason": null,
  "access_log": {
    "id": 42,
    "user": 5,
    "timestamp": "2026-08-25T10:30:00Z",
    "access_type": "ENTRY",
    "status": "GRANTED",
    "denial_reason": null,
    "qr_jti": "abc123",
    "scanned_by": 2
  }
}
```

**Response 403 — acceso denegado:**
```json
{
  "status": "DENIED",
  "message": "Acceso denegado: MEMBERSHIP_INACTIVE",
  "denial_reason": "MEMBERSHIP_INACTIVE",
  "access_log": { "...": "..." }
}
```

Valores reales de `denial_reason` (mayúsculas, `apps/access/models.py`): `TOKEN_EXPIRED`, `INVALID_SIGNATURE`, `INVALID_TOKEN`, `REPLAY_ATTACK`, `MEMBERSHIP_INACTIVE`, `NO_MEMBERSHIP`, `USER_SUSPENDED`, `UNKNOWN_USER`.

---

### Logs de acceso

```
GET /api/access/logs/
```

<img src="https://img.shields.io/badge/Permiso-Por%20rol-lightgray?style=flat-square" />

- `socio`: devuelve solo sus propios logs.
- `recepcionista` / `administrador` / staff: devuelve todos los logs. Soporta query params `user_id` (solo para privilegiados), `status`, `access_type`.

**Response 200:**
```json
[
  {
    "id": 1,
    "user": 5,
    "timestamp": "2026-08-25T10:30:00Z",
    "access_type": "ENTRY",
    "status": "GRANTED",
    "denial_reason": null,
    "qr_jti": "abc123",
    "scanned_by": 2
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

**Campos del socio:** `id`, `usuario`, `numero_socio` (S-00001), `nombre`, `apellido`, `dni`, `telefono`, `estado` (activo/suspendido/baja), `fecha_baja`, `observaciones`, `created_at`. No existen `fecha_nacimiento` ni `genero`.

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

**Campos de `PlanMembresia`:** `id`, `nombre`, `duracion_dias`, `precio`, `clases_asignadas`, `activo`, `created_at`, `updated_at`. No existe el campo `descripcion`.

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

<img src="https://img.shields.io/badge/Permiso-GET%3A%20IsReceptionistOrAdmin%20·%20POST%3A%20IsAdminOnly-orange?style=flat-square" />

**Campos de `Membresia`:** `id`, `socio`, `plan`, `fecha_inicio`, `fecha_fin`, `estado` (activa/vencida/suspendida/cancelada/`pendiente_pago` — reservado, no escribible vía API). El estado se evalúa de forma lazy en cada lectura.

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

## Clases (`apps/classes`)

<img src="https://img.shields.io/badge/App-apps%2Fclasses-purple?style=flat-square" />
<img src="https://img.shields.io/badge/Estado-Implementado-brightgreen?style=flat-square" />

> Modelo de clase **recurrente semanal** (no sesiones puntuales) — ver [Módulos del Sistema](Modulos-del-Sistema#appsclasses) para el detalle y la decisión pendiente en [#42](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues/42).

### Listar y crear clases

```
GET  /api/classes/clases/
POST /api/classes/clases/
```

<img src="https://img.shields.io/badge/Permiso-GET%3A%20IsAuthenticated%20·%20POST%3A%20IsAdminOnly-orange?style=flat-square" />

**Campos de `Clase`:** `id`, `nombre`, `categoria`, `descripcion`, `dia`, `hora`, `duracion_min`, `sala`, `instructor`, `cupo_maximo`, `cupos_reservados` (read-only), `lista_espera_max`, `cancelacion_horas`, `planes_habilitados`, `recurrencia`, `dias_recurrencia`, `estado`, `created_at`, `updated_at`.

---

### Detalle, edición y baja de clase

```
GET    /api/classes/clases/<pk>/
PATCH  /api/classes/clases/<pk>/
DELETE /api/classes/clases/<pk>/
```

<img src="https://img.shields.io/badge/Permiso-IsAdminOnly%20para%20PATCH%2FDELETE-red?style=flat-square" />

El detalle (`GET`) incluye además el array `inscripciones` con cada `InscripcionClase` de esa clase.

---

### Inscribirse a una clase (socio)

```
POST /api/classes/clases/<pk>/inscribir/
```

<img src="https://img.shields.io/badge/Permiso-IsSocio-green?style=flat-square" />

Inscribe al socio autenticado. Si `cupo_maximo` está lleno, pasa a lista de espera (`en_espera: true`) hasta `lista_espera_max`; si también está llena, responde `400` con `{"detail": "La clase y su lista de espera están completas."}`. Rechaza inscripción duplicada.

**Response 201:**
```json
{
  "id": 10,
  "clase": 3,
  "socio": 7,
  "socio_nombre": "Ana",
  "socio_apellido": "Gómez",
  "socio_numero": "S-00007",
  "asistio": false,
  "en_espera": false,
  "created_at": "2026-08-28T10:00:00Z"
}
```

> ⚠️ **No existe** un endpoint para cancelar la inscripción — solo `inscribir`. Ver [issue #42](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues/42).

---

### Gestión de inscripciones (recepción/admin)

```
GET|POST  /api/classes/inscripciones/
```

<img src="https://img.shields.io/badge/Permiso-IsReceptionistOrAdmin-orange?style=flat-square" />

Usado para marcar asistencia (`asistio`) y administrar inscripciones desde la terminal de recepción o el panel de administrador.

---

## Reportes (no implementado)

`apps/reports` **no existe** como app en el repositorio — no hay endpoints disponibles. Es trabajo de backlog puro, ver [issue #33](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues/33).
