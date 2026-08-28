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
| [`apps.classes`](#appsclasses) | Clases grupales recurrentes, cupo, inscripción y asistencia | Implementado (PR #40) | `members` |
| `apps.reports` | Exportación PDF/CSV | No existe — backlog ([#33](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues/33)) | — |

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
├── serializers.py  ← UserDetailsSerializer, CustomJWTSerializer, ProfileSerializer, ProfileCompleteSerializer
├── views.py        ← GoogleLoginView, ProfileView, CompleteProfileView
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
| `usuario` | OneToOneField(User) | Usuario vinculado (rol socio) |
| `numero_socio` | CharField (unique) | Secuencia S-00001, generada por `nextval('socio_numero_seq')` |
| `nombre` | CharField | Nombre del socio |
| `apellido` | CharField | Apellido del socio |
| `dni` | CharField (unique) | Documento de identidad |
| `telefono` | CharField | Teléfono de contacto |
| `certificado_medico_url` | URLField | Link al certificado médico (blank permitido) |
| `estado` | CharField | activo / suspendido / baja |
| `fecha_baja` | DateField | Fecha de baja (nullable) |
| `observaciones` | TextField | Notas internas (blank permitido) |
| `created_at` / `updated_at` | DateTimeField | Timestamps |

> No existen los campos `fecha_nacimiento` ni `genero` en el modelo real.

### Endpoints

```
GET|POST   /api/members/socios/
GET|PATCH  /api/members/socios/<pk>/
POST       /api/members/socios/<pk>/dar-baja/
```

Permisos: lectura vía `IsReceptionistOrAdmin`; `create`/`update`/`partial_update`/`destroy`/`dar-baja` requieren `IsAdminOnly` (`apps/members/views.py`).

### Estructura interna

```
apps/members/
├── models.py       ← Socio
├── serializers.py  ← SocioSerializer
├── services.py     ← dar_baja(socio) — transición de estado idempotente
├── views.py        ← SocioViewSet (ModelViewSet)
└── urls.py
```

> Los certificados médicos se referencian por URL (`certificado_medico_url`); no hay un modelo `MedicalCertificate` ni upload de archivos implementado.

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
| `nombre` | CharField (unique) | Nombre del plan |
| `duracion_dias` | PositiveIntegerField | Duración en días |
| `precio` | DecimalField | Precio del plan (≥ 0, validado) |
| `clases_asignadas` | PositiveIntegerField | Clases incluidas por mes |
| `activo` | BooleanField | Plan disponible para asignar |
| `created_at` / `updated_at` | DateTimeField | Timestamps |

> No existe el campo `descripcion` en el modelo real.

### Modelo `Membresia`

| Campo | Tipo | Descripción |
|---|---|---|
| `socio` | ForeignKey(Socio) | Socio al que pertenece |
| `plan` | ForeignKey(PlanMembresia) | Plan asignado |
| `fecha_inicio` | DateField | Inicio de la membresía |
| `fecha_fin` | DateField | Vencimiento |
| `estado` | CharField | activa / vencida / suspendida / cancelada / `pendiente_pago` (reservado, nunca escribible vía API) |

### Endpoints

```
GET|POST   /api/memberships/planes/
GET|PATCH  /api/memberships/planes/<pk>/
GET|POST   /api/memberships/membresias/
GET|PATCH  /api/memberships/membresias/<pk>/
GET        /api/memberships/me/
POST       /api/memberships/me/renew/
```

> **Nota de estado (2026-08-28):** estos endpoints existen y funcionan en el backend, pero el frontend de gestión de planes (`AdminPlanesPage`) todavía no los consume — opera 100% contra `adminMockData.js`. Ver [issue #41](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues/41).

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
1. Socio solicita QR → GET /api/access/qr/generate/ (IsAuthenticated)
2. Backend genera token HMAC-SHA256 con JTI único (TTL 30s)
3. Recepcionista/admin escanea → POST /api/access/qr/scan/ (IsReceptionistOrAdmin)
4. Backend verifica (verify_dynamic_qr_token con consume=True):
   a. Firma HMAC válida
   b. Token no expirado
   c. JTI no usado antes (anti-replay, consumido atómicamente)
   d. Usuario activo (is_active)
   e. Membresía activa (has_active_membership())
5. Registra en AccessLog (PostgreSQL, síncrono) + MongoDB (asíncrono, hilo daemon)
6. Respuesta: { "status": "GRANTED"|"DENIED", "message": "...", "denial_reason": "...", "access_log": {...} }
```

### Modelo `AccessLog`

| Campo | Tipo | Descripción |
|---|---|---|
| `user` | ForeignKey(User, null) | Usuario cuyo QR fue escaneado |
| `timestamp` | DateTimeField (auto_now_add) | Momento del intento |
| `access_type` | CharField | `ENTRY` / `EXIT` |
| `status` | CharField | `GRANTED` / `DENIED` |
| `denial_reason` | CharField (nullable) | `TOKEN_EXPIRED`, `INVALID_SIGNATURE`, `INVALID_TOKEN`, `REPLAY_ATTACK`, `MEMBERSHIP_INACTIVE`, `NO_MEMBERSHIP`, `USER_SUSPENDED`, `UNKNOWN_USER` |
| `qr_jti` | CharField (nullable) | Identificador único del token QR |
| `scanned_by` | ForeignKey(User, null) | Recepcionista/admin que escaneó |

> Los nombres reales son `access_type`/`status`/`scanned_by` — el modelo **no** tiene campos `granted` ni `validated_by`.

### Clases de permiso (`apps/access/permissions.py`)

```python
class IsReceptionistOrAdmin(BasePermission):
    # True si is_staff/is_superuser, o rol in ('administrador', 'recepcionista')

class IsSocio(BasePermission):
    # True si rol == 'socio' y hasattr(user, 'socio')

class IsAdminOnly(BasePermission):
    # True si rol == 'administrador' o is_superuser
```

### Endpoints

```
GET  /api/access/qr/generate/    → obtiene QR propio (IsAuthenticated)
POST /api/access/qr/scan/        → recepcionista/admin valida QR (IsReceptionistOrAdmin)
GET  /api/access/logs/           → logs de acceso — socios ven solo los propios, staff/admin ven todos
```

### Estructura interna

```
apps/access/
├── models.py        ← AccessLog
├── serializers.py    ← GenerateQRResponseSerializer, ScanQRSerializer, AccessLogSerializer
├── views.py          ← GenerateQRView, ScanQRView, AccessLogListView
├── permissions.py    ← IsReceptionistOrAdmin, IsSocio, IsAdminOnly (reutilizadas por members/memberships/classes)
├── services.py       ← has_active_membership()
├── utils.py          ← generate_dynamic_qr_token(), verify_dynamic_qr_token()
├── emails.py         ← notificaciones por email
└── urls.py
```

> La escritura en MongoDB vive inline en `views.py` (`_async_mongo_log`, disparado en un `Thread` daemon) + `core/mongodb.py` (`log_qr_event`) — no existe un archivo `mongo_logger.py` separado.

---

## `apps.classes`

<img src="https://img.shields.io/badge/Estado-Implementado-brightgreen?style=flat-square" />

**Responsabilidad:** Gestiona las clases grupales recurrentes del gimnasio (no sesiones puntuales) y la inscripción/asistencia de socios, con control de cupo y lista de espera.

> ⚠️ El modelo real (`Clase` recurrente semanal + `InscripcionClase`) es distinto al originalmente especificado en el issue de backlog (`TipoClase`/`SesionClase`/`Reserva` con sesiones puntuales). Ver [issue #42](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues/42) para la decisión pendiente de alineación, y falta el endpoint de **cancelar inscripción**.

### Modelo `Clase`

| Campo | Tipo | Descripción |
|---|---|---|
| `nombre` | CharField | Nombre de la clase |
| `categoria` | CharField (choices) | funcional / spinning / crossfit / pilates / yoga / boxeo / hiit |
| `descripcion` | TextField | Descripción (blank permitido) |
| `dia` | CharField (choices) | lunes … domingo |
| `hora` | TimeField | Horario de inicio |
| `duracion_min` | PositiveIntegerField | Duración en minutos |
| `sala` | CharField | Sala asignada |
| `instructor` | CharField | Nombre del instructor |
| `cupo_maximo` | PositiveIntegerField | Cupo de la clase |
| `lista_espera_max` | PositiveIntegerField | Tope de lista de espera |
| `cancelacion_horas` | PositiveIntegerField | Horas mínimas de anticipación para cancelar |
| `planes_habilitados` | JSONField | Planes que pueden inscribirse |
| `recurrencia` / `dias_recurrencia` | CharField / JSONField | Metadata de recurrencia semanal |
| `estado` | CharField (choices) | activa / cancelada / finalizada |
| `cupos_reservados` | property (read-only) | Cuenta inscripciones con `en_espera=False` |

### Modelo `InscripcionClase`

| Campo | Tipo | Descripción |
|---|---|---|
| `clase` | ForeignKey(Clase) | Clase a la que pertenece |
| `socio` | ForeignKey(Socio) | Socio inscripto |
| `asistio` | BooleanField | Marca de asistencia |
| `en_espera` | BooleanField | Si quedó en lista de espera al inscribirse |

`unique_together = ('clase', 'socio')` — un socio no puede duplicar inscripción.

### Lógica de negocio (`services.py`)

`inscribir_socio(clase, socio)`: rechaza inscripción duplicada; si `cupo_maximo` está lleno, pasa a lista de espera hasta `lista_espera_max`; si ambos están completos, lanza `ValidationError`.

### Endpoints

```
GET|POST   /api/classes/clases/                 → IsAuthenticated (lectura); IsAdminOnly (create/update/destroy)
GET|PATCH  /api/classes/clases/<pk>/
POST       /api/classes/clases/<pk>/inscribir/  → IsSocio
GET|POST   /api/classes/inscripciones/           → IsReceptionistOrAdmin
```

> No existe todavía un endpoint para **cancelar** una inscripción — solo `inscribir`. Ver [issue #42](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues/42).

### Estructura interna

```
apps/classes/
├── models.py       ← Clase, InscripcionClase
├── serializers.py  ← ClaseSerializer, ClaseDetailSerializer, InscripcionClaseSerializer
├── services.py     ← inscribir_socio()
├── views.py        ← ClaseViewSet, InscripcionClaseViewSet
├── tests/          ← test_classes_crud.py, test_inscribir_flow.py, test_inscripciones_views.py
└── urls.py
```

---

## Módulo pendiente: reportes (backlog)

`apps/reports` **no existe** como carpeta en el repositorio — no hay stub, ni modelos, ni URLs montadas. Es trabajo de backlog puro. Ver [issue #33](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues/33) para el alcance planeado (reportes de socios, ingresos, asistencia y accesos, exportables en PDF y CSV).

---

## Comunicación entre Módulos

```
users ←── members ←── memberships
              │             │
              └──────┬──────┘
                     ▼
                  access ──logs──→ AccessLog (PostgreSQL) + MongoDB
                     │
              members ←── classes (InscripcionClase referencia members.Socio)
```

> Las flechas indican dependencia (quién conoce a quién), no flujo de datos. La comunicación directa entre apps siempre pasa por la capa de servicios o signals de Django.
