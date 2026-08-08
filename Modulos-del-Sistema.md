<h1 align="center">📦 Módulos del Sistema</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Framework-Django%205.0.6-092E20?style=for-the-badge&logo=django" />
  <img src="https://img.shields.io/badge/API-Django%20REST%20Framework-FF1709?style=for-the-badge" />
</p>

> ⚠️ **Regla fundamental:** Cada app en `apps/` es autónoma. No se importan modelos directamente entre apps. La comunicación inter-app se hace via FK relations, signals de Django, o una capa de servicios explícita.

---

## 📋 Índice de Módulos

| App | Responsabilidad Principal | Dependencias |
|---|---|---|
| [`apps.users`](#-appsusers) | Auth, JWT, Google OAuth, roles | — |
| [`apps.members`](#-appsmembers) | Perfiles de socios, certificados | `users` |
| [`apps.memberships`](#-appsmemberships) | Planes, suscripciones, pagos | `members` |
| [`apps.classes`](#-appsclasses) | Clases grupales, horarios, reservas | `members` |
| [`apps.access`](#-appsaccess) | Motor QR: generación y validación | `members`, `memberships` |
| [`apps.reports`](#-appsreports) | Exportación PDF/CSV | todos |

---

## 🔑 `apps.users`

<img src="https://img.shields.io/badge/Responsabilidad-Autenticación%20y%20Roles-blue?style=flat-square" />

**Responsabilidad:** Es la base del sistema. Gestiona la identidad de todos los usuarios y controla qué rol tiene cada uno.

### Qué incluye

- Modelo de usuario extendido (extiende `AbstractUser` de Django)
- Sistema de **tres roles**: `admin`, `receptionist`, `member`
- Autenticación JWT con **SimpleJWT** (access token + refresh token)
- Autenticación con **Google OAuth** via `django-allauth` + `dj-rest-auth`
- Endpoints de login, logout, refresh token, y perfil propio

### Endpoints principales

```
POST /api/auth/login/           → Login con email + password
POST /api/auth/google/          → Inicio de sesión con Google
POST /api/auth/token/refresh/   → Renovar access token
POST /api/auth/logout/          → Invalidar refresh token
GET  /api/auth/user/            → Datos del usuario autenticado
```

### Estructura interna

```
apps/users/
├── models.py       ← CustomUser con campo role
├── serializers.py  ← UserSerializer, LoginSerializer
├── views.py        ← Auth views
├── permissions.py  ← IsAdmin, IsReceptionist, IsMember
└── urls.py
```

---

## 👤 `apps.members`

<img src="https://img.shields.io/badge/Responsabilidad-Perfiles%20de%20Socios-green?style=flat-square" />

**Responsabilidad:** Gestiona el perfil de cada socio del gimnasio. Un socio es un usuario con rol `member` que además tiene un perfil de miembro con datos específicos del gimnasio.

### Qué incluye

- Modelo `Member` con datos personales: DNI, teléfono, fecha de nacimiento, dirección
- Carga y gestión de **certificados médicos** (con fecha de vencimiento)
- CRUD de socios (acceso Admin)
- Foto de perfil del socio
- Estado del socio: activo / inactivo / suspendido

### Endpoints principales

```
GET    /api/members/           → Listar socios (Admin)
POST   /api/members/           → Crear socio (Admin)
GET    /api/members/{id}/      → Detalle de socio
PUT    /api/members/{id}/      → Editar socio (Admin)
DELETE /api/members/{id}/      → Dar de baja socio (Admin)
POST   /api/members/{id}/certificate/  → Subir certificado médico
```

### Estructura interna

```
apps/members/
├── models.py       ← Member, MedicalCertificate
├── serializers.py
├── views.py
├── filters.py      ← Filtrado por estado, vencimiento certificado
└── urls.py
```

---

## 💳 `apps.memberships`

<img src="https://img.shields.io/badge/Responsabilidad-Planes%20y%20Pagos-orange?style=flat-square" />

**Responsabilidad:** Gestiona los planes de membresía del gimnasio y las suscripciones activas de cada socio, incluyendo el historial de pagos.

### Qué incluye

- Modelo `Plan`: nombre, precio, duración en días, descripción, beneficios
- Modelo `Subscription`: relación entre `Member` y `Plan`, con fechas de inicio/fin y estado
- Modelo `Payment`: historial de pagos con método, monto y fecha
- Lógica de vencimiento: una suscripción expirada impide el acceso QR
- Alertas de próximo vencimiento

### Endpoints principales

```
GET  /api/memberships/plans/              → Listar planes disponibles
POST /api/memberships/plans/              → Crear plan (Admin)
GET  /api/memberships/subscriptions/      → Suscripciones activas
POST /api/memberships/subscriptions/      → Asignar plan a socio (Admin)
GET  /api/memberships/subscriptions/{id}/ → Detalle + historial de pagos
POST /api/memberships/payments/           → Registrar pago (Admin)
```

### Estructura interna

```
apps/memberships/
├── models.py       ← Plan, Subscription, Payment
├── serializers.py
├── views.py
├── services.py     ← Lógica de validación de membresía activa
└── urls.py
```

---

## 📅 `apps.classes`

<img src="https://img.shields.io/badge/Responsabilidad-Clases%20Grupales-purple?style=flat-square" />

**Responsabilidad:** Gestiona la oferta de clases grupales del gimnasio: qué clases existen, cuándo se dictan, cuántos lugares hay, y quiénes reservaron.

### Qué incluye

- Modelo `ClassType`: tipo de clase (Yoga, CrossFit, Pilates, etc.) con descripción e instructor
- Modelo `ClassSession`: instancia de una clase en una fecha/hora específica con cupo máximo
- Modelo `Reservation`: relación entre `Member` y `ClassSession`
- Control de cupo: no se puede reservar si la sesión está llena
- Lista de espera (alcance futuro)
- Cancelación de reservas con devolución de cupo

### Endpoints principales

```
GET  /api/classes/                     → Listar tipos de clases
POST /api/classes/                     → Crear tipo de clase (Admin)
GET  /api/classes/sessions/            → Listar sesiones próximas
POST /api/classes/sessions/            → Crear sesión (Admin)
POST /api/classes/sessions/{id}/reserve/    → Reservar lugar (Member)
DELETE /api/classes/sessions/{id}/reserve/  → Cancelar reserva (Member)
GET  /api/classes/sessions/{id}/attendees/  → Ver asistentes (Admin)
```

### Estructura interna

```
apps/classes/
├── models.py       ← ClassType, ClassSession, Reservation
├── serializers.py
├── views.py
├── services.py     ← Lógica de cupo y validación de reservas
└── urls.py
```

---

## 🔐 `apps.access`

<img src="https://img.shields.io/badge/Responsabilidad-Motor%20QR-red?style=flat-square" />

**Responsabilidad:** Es el módulo más crítico del sistema. Gestiona todo el ciclo de vida del acceso físico al gimnasio mediante códigos QR dinámicos.

### Qué incluye

- **Generación de QR dinámico:** cada socio tiene un QR que contiene un token JWT de corta duración
- **Validación de QR:** endpoint de alta performance que verifica token + membresía activa + estado del socio en menos de 2 segundos
- **Entry log:** cada validación (exitosa o fallida) se registra en MongoDB para auditoría
- **Publicación de evento:** tras una validación exitosa, publica en Redis para actualizar el aforo en tiempo real
- El QR expira periódicamente y se renueva automáticamente para prevenir reutilización

### Flujo de validación

```
1. Socio muestra QR en la app
2. Recepcionista escanea con el terminal
3. Frontend envía el token al endpoint POST /api/access/validate/
4. Backend verifica:
   a. Firma del JWT del token QR
   b. Token no expirado
   c. Socio activo (no suspendido)
   d. Membresía activa y no vencida
5. Si todo OK: registra entrada en MongoDB + publica evento en Redis
6. Respuesta en < 2 segundos: GRANTED o DENIED con motivo
```

### Endpoints principales

```
GET  /api/access/qr/              → Obtener QR propio (Member)
POST /api/access/validate/        → Validar QR (Receptionist, Admin)
GET  /api/access/logs/            → Historial de accesos (Admin)
GET  /api/access/logs/member/{id}/ → Historial de un socio (Admin)
```

### Estructura interna

```
apps/access/
├── models.py       ← AccessLog (datos básicos para FK en PostgreSQL)
├── serializers.py
├── views.py
├── services.py     ← qr_generator, qr_validator, log_writer
├── mongo_logger.py ← Escritura de logs detallados en MongoDB
└── urls.py
```

---

## 📄 `apps.reports`

<img src="https://img.shields.io/badge/Responsabilidad-Reportes%20y%20Exportación-gray?style=flat-square" />

**Responsabilidad:** Motor de generación de reportes exportables en PDF y CSV. Lee datos de todos los módulos y los presenta en formatos descargables.

### Qué incluye

- Reporte de socios activos/inactivos
- Reporte de ingresos por membresías (período configurable)
- Reporte de asistencia a clases
- Reporte de accesos (entradas por día/semana/mes)
- Exportación en **PDF** (con ReportLab o WeasyPrint) y **CSV**

### Endpoints principales

```
GET /api/reports/members/     → Reporte de socios (Admin)
GET /api/reports/revenue/     → Reporte de ingresos (Admin)
GET /api/reports/attendance/  → Reporte de asistencia (Admin)
GET /api/reports/access/      → Reporte de accesos (Admin)

# Query params: ?format=pdf|csv&from=YYYY-MM-DD&to=YYYY-MM-DD
```

### Estructura interna

```
apps/reports/
├── views.py        ← ReportView con content-type dinámico
├── generators/
│   ├── pdf.py      ← Generación de PDF
│   └── csv.py      ← Generación de CSV
└── urls.py
```

---

## 🔌 Comunicación entre Módulos

```
users ←── members ←── memberships
              │              │
              └──── classes  │
                             │
              ┌──────────────┘
              ▼
           access  ──publishes──→ Redis ──→ WebSocket consumers
              │
              └──── logs ──→ MongoDB
                             
reports ←── (todos los módulos via ORM)
```

> ⚠️ Las flechas indican dependencia (quién conoce a quién), no flujo de datos. La comunicación directa entre apps siempre pasa por la capa de servicios o signals de Django.
