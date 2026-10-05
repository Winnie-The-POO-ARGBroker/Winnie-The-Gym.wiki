<h1 align="center">🏗️ Arquitectura del Sistema</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Backend-Django%205.0.6-092E20?style=for-the-badge&logo=django" />
  <img src="https://img.shields.io/badge/Frontend-React%20+%20Vite-61DAFB?style=for-the-badge&logo=react" />
  <img src="https://img.shields.io/badge/Infra-Docker%20Compose-2496ED?style=for-the-badge&logo=docker" />
  <img src="https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?style=for-the-badge&logo=github-actions" />
  <img src="https://img.shields.io/badge/Versión-v0.10.0-purple?style=for-the-badge" />
</p>

---

## 📐 Visión General

Winnie The Gym sigue una arquitectura **cliente-servidor desacoplada** donde el frontend y el backend son aplicaciones independientes que se comunican exclusivamente a través de una API REST y canales WebSocket. Esta separación permite escalar y evolucionar cada capa de forma autónoma.

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENTE (Browser)                       │
│                                                                 │
│  React + Vite (puerto 5173)                                     │
│  ├── TanStack Query  → gestión de cache y fetching              │
│  ├── Zustand         → estado global (auth, UI)                 │
│  ├── React Router v6 → rutas por rol                            │
│  └── WebSocket client → aforo en tiempo real (mock en DEV;      │
│                          sin cliente real conectado aún)        │
└────────────────────────┬────────────────────────────────────────┘
                         │ HTTP/REST (+ WebSocket, diseñado — no implementado)
┌────────────────────────▼────────────────────────────────────────┐
│                      BACKEND (Django 5.0.6)                     │
│                                                                 │
│  Django REST Framework (puerto 8000)                            │
│  ├── apps.users        → auth, JWT, Google OAuth, roles         │
│  ├── apps.members      → perfiles, certificados médicos         │
│  ├── apps.memberships  → planes, suscripciones, pagos           │
│  ├── apps.classes      → clases grupales, cupo, inscripción     │
│  └── apps.access       → motor QR: generación y validación      │
│                                                                 │
│  Django Channels (ASGI) — scaffolding presente, sin consumers    │
│  └── (planeado) OccupancyConsumer → WebSocket para aforo        │
└──────┬────────────────┬──────────────────────┬──────────────────┘
       │                │                      │
┌──────▼──────┐  ┌──────▼──────┐  ┌──────────▼──────────┐
│ PostgreSQL  │  │    Redis    │  │      MongoDB        │
│    16       │  │     7       │  │         7           │
│             │  │             │  │                     │
│ Datos       │  │ Channel     │  │ Logs de auditoría   │
│ transacc.   │  │ layer WS    │  │ Historial QR        │
└─────────────┘  └─────────────┘  └─────────────────────┘
```

> ⚠️ **Nota de estado:** `apps.reports` (exportación PDF/CSV) todavía **no existe** en el código — es trabajo de backlog (ver [issue #33](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues/33)). El WebSocket de aforo está diseñado pero el ruteo ASGI real está vacío (`core/asgi.py`: `URLRouter([])`) — ver [WebSockets y Aforo](WebSockets-y-Aforo) para el detalle del gap.

---

## 🗂️ Capas de la Arquitectura

### Frontend — Estructura por responsabilidad

La arquitectura del frontend sigue una separación estricta de responsabilidades:

```
src/
├── components/
│   ├── ui/          ← Átomos: Button, Badge, Skeleton, EmptyState, WinnieLogo
│   ├── layout/       ← AppLayout, TopBar (soporta backAction), Sidebar, MemberLayout, AppBottomNav
│   ├── routing/      ← Guards: ProtectedRoute, PublicRoute, CompleteProfileRoute
│   └── <dominio>/    ← Compuestos por dominio: admin/, classes/, dashboard/, recepcion/, socio/
├── pages/
│   ├── admin/        ← Gestión de socios, planes de membresía
│   ├── recepcion/    ← Terminal de acceso QR, gestión de socios en mostrador
│   ├── socio/         ← Portal del socio: credencial digital, clases
│   └── *.jsx          ← Páginas raíz (Login, Dashboard, Profile, clases/asistencia — sufijo `Page` obligatorio)
├── constants/        ← Config compartida: disciplinas.js, navIcons.js
├── hooks/            ← Custom hooks: useAuth, useClassAttendees
│   └── queries/       ← Hooks de TanStack Query: useProfile, useUpdateProfile
├── stores/           ← Zustand: authStore (sesión y rol), themeStore (tema)
└── services/         ← API calls por dominio + api.js (Axios + interceptores)
```

> ⚠️ **Regla arquitectural crítica:** `components/` **nunca** importa de `stores/` ni de `services/`. La lógica va en `hooks/`, el estado global en `stores/`, y las `pages/` orquestan todo. Ver también las convenciones de frontend documentadas en el [README del repo](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym#-lineamientos-frontend) (patrón de layout, `TopBar.backAction`, tokens semánticos, guards de DEV).

### Backend — Apps de Django

Cada app en `apps/` es **autónoma**. Las apps no importan modelos entre sí directamente — la comunicación inter-app se hace via FK relations, signals, o una capa de servicios.

```
apps/
├── users/       ← Auth base, JWT, Google OAuth, sistema de roles
├── members/     ← Perfiles de socios, certificados médicos
├── memberships/ ← Planes, suscripciones activas, historial de pagos
├── classes/     ← Clases grupales recurrentes, cupo, inscripción y asistencia
└── access/      ← Motor QR: generación de tokens, validación, entry logs
```

> `apps/reports/` (exportación PDF/CSV) todavía no existe como carpeta — es trabajo de backlog, ver [issue #33](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues/33).

---

## 🗄️ Estrategia de Bases de Datos

El sistema usa **tres motores de base de datos**, cada uno elegido para su caso de uso específico:

| Motor | Versión | Puerto | Uso |
|---|---|---|---|
| PostgreSQL | 16 | 5432 | Datos transaccionales: usuarios, socios, membresías, clases, accesos |
| MongoDB | 7 | 27017 | Datos no estructurados: logs de auditoría, historial de eventos QR |
| Redis | 7 | 6379 | Channel layer para Django Channels (mensajería WebSocket) |

**¿Por qué tres bases de datos?**

- **PostgreSQL** para todo lo que requiere consistencia ACID: membresías, pagos, reservas.
- **MongoDB** para los logs de auditoría que tienen esquema variable y alto volumen de escritura. No necesitan transacciones relacionales.
- **Redis** es el backend de mensajería de Django Channels. No almacena datos de negocio — solo el estado de los canales WebSocket en tiempo real.

---

## 🔐 Autenticación y Autorización

```
Cliente
  │
  ├── POST /api/auth/login/          → JWT (access + refresh tokens)
  ├── POST /api/auth/google/         → Google OAuth via django-allauth
  └── POST /api/auth/token/refresh/  → Renovar access token

Backend
  ├── SimpleJWT  → emisión y validación de tokens
  ├── dj-rest-auth → endpoints de auth estandarizados
  └── django-allauth → integración Google OAuth
```

Los tokens JWT incluyen el **rol del usuario** (`administrador`, `recepcionista`, `socio` — valores reales en español, ver `apps/users/models.py`) en el payload. El frontend lee ese rol para renderizar las rutas y vistas correspondientes.

---

## ⚡ Comunicación en Tiempo Real

> ✅ **Implementado en v0.11.0** (PR #54). El backend tiene `apps.access.consumers.AforoConsumer` con auth JWT por query string. El frontend conecta al WebSocket real. Ver [WebSockets y Aforo](WebSockets-y-Aforo) para el detalle.

Django Channels extiende Django para soportar conexiones WebSocket usando ASGI:

```
Browser ←──WebSocket──→ Django Channels (ASGI)
                              │
                              ▼
                         AforoConsumer  ← implementado en apps/access/consumers.py
                         Auth JWT por ?token=<jwt>
                              │
                              ▼
                    Redis Channel Layer
                    (pub/sub de mensajes)
```

Cuando alguien ingresa o sale del gimnasio (validación QR exitosa), la signal `post_save` sobre `AccessLog` publica un evento al channel layer `aforo_updates`. El servicio `get_aforo_actual()` cachea el resultado 5 segundos en Redis.

---

## 🐳 Infraestructura — Docker Compose

El proyecto corre con 5 servicios orquestados por Docker Compose:

```yaml
services:
  db:       # postgres:16-alpine  — puerto 5432
  redis:    # redis:7-alpine      — puerto 6379
  mongo:    # mongo:7             — puerto 27017
  backend:  # python:3.12-slim    — puerto 8000
  frontend: # node:20-alpine      — puerto 5173
```

El `backend` espera que `db`, `redis` y `mongo` estén **healthy** antes de arrancar (healthchecks configurados). Esto evita errores de conexión al iniciar por primera vez.

---

## ⚙️ CI Workflow (GitHub Actions) {#-ci-workflow}

El CI corre en cada push y PR a `develop` y `main`. Está definido en `.github/workflows/`.

### Jobs

```
┌─────────────────────────────────────────────────┐
│              GitHub Actions CI                  │
│                                                 │
│  ┌──────────────────┐   ┌──────────────────┐   │
│  │  backend-test    │   │  frontend-test   │   │
│  │                  │   │                  │   │
│  │ python:3.12      │   │ node:20          │   │
│  │ pytest (233)     │   │ vitest --coverage │   │
│  │ cobertura 95%    │   │ gates 68/70/65/68 │   │
│  │                  │   │                  │   │
│  │ services:        │   │                  │   │
│  │  - postgres:16   │   │                  │   │
│  │  - redis:7       │   │                  │   │
│  │  - mongo:7 ←────────── requerido para   │   │
│  │                  │     tests de audit   │   │
│  └──────────────────┘   └──────────────────┘   │
└─────────────────────────────────────────────────┘
```

### Configuración del job backend

El job de backend hereda settings de `development`, mantiene `DEBUG=True` y levanta un servicio MongoDB para que los tests de auditoría puedan conectarse:

```yaml
# .github/workflows/ci.yml (extracto)
jobs:
  backend-test:
    runs-on: ubuntu-latest
    services:
      mongo:
        image: mongo:7
        ports: ['27017:27017']
    env:
      DJANGO_SETTINGS_MODULE: core.settings.ci  # hereda de development
      DEBUG: 'True'
      MONGO_URI: mongodb://localhost:27017/
    steps:
      - run: pytest --cov=apps

  frontend-test:
    runs-on: ubuntu-latest
    steps:
      - run: npm ci
      - run: npm run coverage  # falla si gates 68/70/65/68 no se cumplen
```

> El servicio `mongo:7` en CI es necesario porque los tests de `apps/access` y `apps/common/audit` escriben en MongoDB. Sin él, los tests de logs de auditoría fallaban (corregido en Sprint 3 tras 3 rondas de fix de CI).

Ver [Testing](Testing) para los comandos de cobertura y la descripción completa de los gates.

---

## 🔄 Flujo de una Request Típica

<details>
<summary>Ver flujo completo de una request autenticada</summary>

```
1. Usuario hace acción en el browser (ej: inscribirse a una clase)

2. React component llama al hook useClassAttendees() / useMutation()

3. TanStack Query dispara:
   POST /api/classes/clases/<pk>/inscribir/
   Authorization: Bearer <jwt_token>

4. Django recibe la request:
   a. Middleware valida el JWT → extrae user + rol
   b. DRF ViewSet (@action inscribir) procesa la request
   c. Permission class (IsSocio) verifica que el rol tenga acceso
   d. Serializer valida los datos de entrada
   e. Service layer / lógica del ViewSet controla cupo y lista de espera
   f. ORM escribe en PostgreSQL

5. Django responde 201 Created con los datos de la inscripción

6. TanStack Query invalida el cache de clases

7. React re-renderiza con los datos actualizados
```

</details>

---

## 📏 Decisiones de Diseño

| Decisión | Alternativa considerada | Justificación |
|---|---|---|
| DRF + SimpleJWT | Django sesiones | API stateless, ideal para SPA y apps móviles futuras |
| Django Channels (ASGI) | Polling cada N segundos | Tiempo real genuino sin sobrecarga de requests |
| MongoDB para logs | PostgreSQL JSONB | Esquema flexible, alto volumen de escritura, sin joins |
| TanStack Query | SWR / fetch manual | Cache, invalidación, optimistic updates out of the box |
| Zustand | Redux / Context API | Mínimo boilerplate, API simple, TypeScript-friendly |
| Docker Compose | Setup manual | Reproducibilidad: mismo entorno para todo el equipo |
