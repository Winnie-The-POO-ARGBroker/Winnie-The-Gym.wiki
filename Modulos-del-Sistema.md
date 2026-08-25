<h1 align="center">Módulos del Sistema</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Framework-Django%205.0.6-092E20?style=for-the-badge&logo=django" />
  <img src="https://img.shields.io/badge/API-Django%20REST%20Framework-FF1709?style=for-the-badge" />
</p>

> **Regla fundamental:** Cada app en `apps/` es autónoma. No se importan modelos directamente entre apps. La comunicación inter-app se hace via FK relations, signals de Django, o una capa de servicios explícita.

---

## Índice de Módulos

| App | Responsabilidad Principal | Estado | Dependencias |
|---|---|---|---|
| [`apps.users`](#appsusers) | Auth, JWT, Google OAuth, roles | Implementado | — |
| [`apps.members`](#appsmembers) | Perfiles de socios, lifecycle | Implementado | `users` |
| [`apps.memberships`](#appsmemberships) | Planes y membresías | Implementado | `members` |
| [`apps.access`](#appsaccess) | Motor QR: generación y validación | Implementado | `members`, `memberships` |
| [`apps.classes`](#appsclasses) | Clases grupales, horarios, reservas | Stub — sin implementar | `members` |
| [`apps.reports`](#appsreports) | Exportación PDF/CSV | Stub — sin implementar | todos |

---

## `apps.users`

<img src="https://img.shields.io/badge/Responsabilidad-Autenticación%20y%20Roles-blue?style=flat-square" />
<img src="https://img.shields.io/badge/Estado-Implementado-brightgreen?style=flat-square" />

**Responsabilidad:** Es la base del sistema. Gestiona la identidad de todos los usuarios y controla qué rol tiene cada uno.

### Qué incluye

- Modelo `User` extendido (extiende `AbstractUser` de Django), con `email` como `USERNAME_FIELD`
- Campo `rol` con tres valores: `administrador`, `recepcionista`, `socio`
- Campos adicionales: `google_id`, `foto`, `is_profile_complete`
- Autenticación JWT con **SimpleJWT** (access token 60 min + refresh token 7 días)
- Autenticación con **Google OAuth** via `django-allauth` + `dj-rest-auth`
- Endpoints de login, logout, refresh token, perfil propio y onboarding

### Endpoints

```
POST /api/auth/login/
POST /api/auth/google/
POST /api/auth/complete-profile/
GET|PATCH /api/auth/profile/
POST /api/auth/token/refresh/
POST /api/auth/logout/
```

### Estructura interna

```
apps/users/
├── models.py       ← CustomUser con campo rol
├── serializers.py  ← UserSerializer, LoginSerializer
├── views.py        ← Auth views
└── urls.py
```

---

## `apps.members`

<img src="https://img.shields.io/badge/Responsabilidad-Perfiles%20de%20Socios-green?style=flat-square" />
<img src="https://img.shields.io/badge/Estado-Implementado-brightgreen?style=flat-square" />

**Responsabilidad:** Gestiona el perfil y ciclo de vida de cada socio del gimnasio. Un socio es un usuario con rol `socio` que tiene un perfil `Socio` con datos específicos del gimnasio.

### Qué incluye

- Modelo `Socio` con datos personales del gimnasio y campos de lifecycle
- Numeración automática de socios: secuencia `S-00001`, `S-00002`, etc.
- Estados del socio: `activo`, `suspendido`, `baja`
- Endpoint de baja suave (`dar-baja`) — no elimina el registro
- CRUD de socios con permisos por rol

### Modelo `Socio`

| Campo | Tipo | Descripción |
|---|---|---|
| `user` | OneToOneField(User) | Usuario vinculado (rol socio) |
| `numero_socio` | CharField | Secuencia S-00001 |
| `nombre` | CharField | Nombre del socio |
| `apellido` | CharField | Apellido del socio |
| `dni` | CharField | Documento de identidad |
| `telefono` | CharField | Teléfono de contacto |
| `fecha_nacimiento` | DateField | Fecha de nacimiento |
| `genero` | CharField | Género |
| `estado` | CharField | activo / suspendido / baja |
| `fecha_baja` | DateField | Fecha de baja (nullable) |
| `updated_at` | DateTimeField | Última modificación |
| `observaciones` | TextField | Notas internas (nullable) |

### Endpoints

```
GET|POST   /api/members/socios/
GET|PATCH  /api/members/socios/<pk>/
POST       /api/members/socios/<pk>/dar-baja/
```

### Estructura interna

```
apps/members/
├── models.py       ← Socio
├── serializers.py
├── views.py
├── filters.py      ← Filtrado por estado
└── urls.py
```

> Los certificados médicos (`MedicalCertificate`) no están implementados.

---

## `apps.memberships`

<img src="https://img.shields.io/badge/Responsabilidad-Planes%20y%20Membresías-orange?style=flat-square" />
<img src="https://img.shields.io/badge/Estado-Implementado-brightgreen?style=flat-square" />

**Responsabilidad:** Gestiona los planes de membresía disponibles en el gimnasio y las membresías activas de cada socio. Incluye renovación self-service y expiración lazy.

### Qué incluye

- Modelo `PlanMembresia`: definición de planes (precio, duración, clases incluidas)
- Modelo `Membresia`: membresía de un socio a un plan, con fechas y estado
- Expiración lazy: el estado `vencida` se evalúa en cada lectura, no con un cron
- Renovación self-service: el socio puede renovar desde la app sin pasar por admin
- `has_active_membership()`: consulta real a la DB (corregido en v0.6.0-rc — antes devolvía `False` hardcodeado)

### Modelo `PlanMembresia`

| Campo | Tipo | Descripción |
|---|---|---|
| `nombre` | CharField | Nombre del plan |
| `duracion_dias` | IntegerField | Duración en días |
| `precio` | DecimalField | Precio del plan |
| `descripcion` | TextField | Descripción |
| `clases_asignadas` | IntegerField | Clases incluidas por mes |
| `activo` | BooleanField | Plan disponible para asignar |

### Modelo `Membresia`

| Campo | Tipo | Descripción |
|---|---|---|
| `socio` | ForeignKey(Socio) | Socio al que pertenece |
| `plan` | ForeignKey(PlanMembresia) | Plan asignado |
| `fecha_inicio` | DateField | Inicio de la membresía |
| `fecha_fin` | DateField | Vencimiento |
| `estado` | CharField | activa / vencida / suspendida / cancelada |

### Endpoints

```
GET|POST   /api/memberships/planes/
GET|PATCH  /api/memberships/planes/<pk>/
GET|POST   /api/memberships/membresias/
GET|PATCH  /api/memberships/membresias/<pk>/
GET        /api/memberships/me/
POST       /api/memberships/me/renew/
```

### Estructura interna

```
apps/memberships/
├── models.py       ← PlanMembresia, Membresia
├── serializers.py
├── views.py
├── services.py     ← has_active_membership(), lógica de expiración lazy
└── urls.py
```

> El modelo `Payment` (historial de pagos) no está implementado.

---

## `apps.access`

<img src="https://img.shields.io/badge/Responsabilidad-Motor%20QR-red?style=flat-square" />
<img src="https://img.shields.io/badge/Estado-Implementado-brightgreen?style=flat-square" />

**Responsabilidad:** Es el módulo más crítico del sistema. Gestiona todo el ciclo de vida del acceso físico al gimnasio mediante códigos QR dinámicos de corta duración.

### Qué incluye

- Generación de tokens QR con HMAC-SHA256, TTL de 30 segundos
- Protección anti-replay atómica con Redis via SET NX (`cache.add`)
- Validación de firma, expiración, estado del socio y membresía activa
- Modelo `AccessLog` en PostgreSQL para registro de cada intento
- Logging de auditoría detallado en MongoDB (escritura asíncrona, hilo daemon)
- Tres clases de permiso: `IsReceptionistOrAdmin`, `IsSocio`, `IsAdminOnly`

### Flujo de validación

```
1. Socio solicita QR → GET /api/access/qr/generate/
2. Backend genera token HMAC-SHA256 con JTI único (TTL 30s)
3. Recepcionista escanea → POST /api/access/qr/scan/
4. Backend verifica:
   a. Firma HMAC válida
   b. Token no expirado
   c. JTI no usado antes (Redis anti-replay, SET NX)
   d. Socio en estado activo
   e. Membresía activa y no vencida
5. Registra en AccessLog (PostgreSQL) + MongoDB
6. Respuesta: granted: true/false con denial_reason si corresponde
```

### Modelo `AccessLog`

| Campo | Tipo | Descripción |
|---|---|---|
| `user` | ForeignKey(User) | Usuario que intentó el acceso |
| `timestamp` | DateTimeField | Momento del intento |
| `granted` | BooleanField | Si se concedió el acceso |
| `denial_reason` | CharField | Motivo de denegación (nullable) |
| `qr_jti` | CharField | Identificador único del token QR |
| `validated_by` | ForeignKey(User) | Recepcionista/admin que escaneó (nullable) |

### Clases de permiso (`apps/access/permissions.py`)

```python
class IsReceptionistOrAdmin(BasePermission):
    # Verifica rol in ('administrador', 'recepcionista')

class IsSocio(BasePermission):
    # Verifica rol == 'socio' y hasattr(user, 'socio')

class IsAdminOnly(BasePermission):
    # Verifica rol == 'administrador' o is_superuser
```

### Endpoints

```
GET  /api/access/qr/generate/    → socio obtiene su QR (IsSocio)
POST /api/access/qr/scan/        → recepcionista/admin valida QR (IsReceptionistOrAdmin)
GET  /api/access/logs/           → logs de acceso (filtrado por rol)
```

### Estructura interna

```
apps/access/
├── models.py        ← AccessLog
├── serializers.py
├── views.py
├── permissions.py   ← IsReceptionistOrAdmin, IsSocio, IsAdminOnly
├── services.py      ← qr_generator, qr_validator, log_writer
├── mongo_logger.py  ← Escritura de logs detallados en MongoDB
└── urls.py
```

---

## `apps.classes`

<img src="https://img.shields.io/badge/Estado-En%20Construcción-orange?style=flat-square" />

**Stub — sin implementar.** La app existe en el directorio `apps/classes/` pero no tiene modelos, vistas ni URLs. No está montada en `core/urls.py`. Ningún endpoint de clases está disponible.

La implementación futura incluirá: tipos de clases, sesiones con cupo, reservas de socios, lista de espera.

---

## `apps.reports`

<img src="https://img.shields.io/badge/Estado-En%20Construcción-orange?style=flat-square" />

**Stub — sin implementar.** La app existe en el directorio `apps/reports/` pero no tiene modelos, vistas ni URLs. No está montada en `core/urls.py`. Ningún endpoint de reportes está disponible.

La implementación futura incluirá: reportes de socios, ingresos, asistencia y accesos, exportables en PDF y CSV.

---

## Comunicación entre Módulos

```
users ←── members ←── memberships
                            │
              ┌─────────────┘
              ▼
           access ──logs──→ AccessLog (PostgreSQL) + MongoDB
```

> Las flechas indican dependencia (quién conoce a quién), no flujo de datos. La comunicación directa entre apps siempre pasa por la capa de servicios o signals de Django.
