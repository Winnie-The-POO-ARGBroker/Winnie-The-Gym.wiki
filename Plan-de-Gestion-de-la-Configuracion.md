# Plan de Gestión de la Configuración

> **Proyecto:** Winnie The Gym  
> **Asignatura:** FullStack II — Tecnicatura Superior en Desarrollo de Software · ISPC · 2026  
> **Versión del documento:** 1.0  
> **Fecha:** Agosto 2026

---

## 1. Versionado del producto

El proyecto adopta **Versionado Semántico (SemVer)** con el esquema `MAJOR.MINOR.PATCH`.

| Segmento | Cuándo incrementa |
|---|---|
| `MAJOR` | Cambios incompatibles en la API o en el esquema de base de datos que requieren un despliegue coordinado |
| `MINOR` | Nueva funcionalidad incorporada a `develop` (cada rama de feature mergeada incrementa MINOR) |
| `PATCH` | Corrección de bugs mergeada a `develop` |

> **Nota académica:** Mientras el proyecto se encuentre en desarrollo formativo, la versión `MAJOR` permanece en `0` (ej.: `v0.x.y`), indicando que la API aún no es estable.

**Versión actual: v0.10.0**

### 1.1 Historial de versiones

| Versión | Descripción | PR / Rama |
|---|---|---|
| v0.1.0 | Scaffold inicial: Docker, Django, React, PostgreSQL, Redis, MongoDB | — |
| v0.2.0 | Motor QR dinámico con anti-replay Redis | `feature/access-qr-engine` · PR #1 |
| v0.3.0 | Autenticación Google OAuth + SPA + Design System | `feature/auth-google-oauth` · PR #2 |
| v0.4.0 | Dashboard con vistas diferenciadas por rol | `feature/dashboard` · PR #10 |
| v0.5.0 | Módulo Recepcionista y módulo Socio | `feature/recepcion` · PR #16, `feature/socio-credencial-qr` · PR #17, `feature/compat-recepcion-socio` · PR #25 |
| v0.6.0 | Gestión de socios y membresías backend (15 endpoints, 78 tests) | `feature/socios-membresias` · PR #26 |
| v0.7.0 | Hub de clases, creación y toma de asistencias | `feature/asistencia` · PR #36 |
| v0.8.0 | Gestión de planes y clases (admin) — parcial, ver [#41](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues/41) [#42](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues/42) | `feature/membresias` · PR #40 |
| v0.9.0 | Auditoría de calidad backend+frontend: permisos, TextChoices, capa de servicios, guards, React Hook Form | `feature/code-quality-audit` · PR #43 |
| v0.10.0 | **Cierre Sprint 3:** cobertura frontend 35%→82%, 693 tests nuevos, factory `renderWithProviders`, gates Vitest 68/70/65/68, fix staff-redirect, CI backend+frontend con servicio Mongo | `feature/sprint-close-full-operability` · PR #104 |

> Ver el historial completo en [CHANGELOG](CHANGELOG).

---

## 2. Componentes del producto

### 2.1 Estructura del repositorio

```
Winnie-The-Gym/
├── backend/                    # Django 5 + DRF API
│   ├── apps/
│   │   ├── users/              # Auth: User model, Google OAuth, JWT
│   │   ├── access/             # Motor QR, anti-replay, logs de acceso
│   │   ├── members/            # Socios: ciclo de vida, CRUD
│   │   ├── memberships/        # Planes y membresías
│   │   └── classes/            # Clases grupales, inscripción y asistencia
│   ├── core/                   # Settings, URLs, cliente MongoDB
│   └── requirements/           # Dependencias Python (base/dev/test)
├── frontend/                   # React + Vite + TailwindCSS SPA
│   ├── src/
│   │   ├── components/         # ui/, layout/, routing/ (guards) + compuestos por dominio
│   │   ├── pages/               # Componentes a nivel de ruta (sufijo `Page`)
│   │   ├── hooks/                # Custom hooks + hooks/queries/ (TanStack Query)
│   │   ├── stores/              # Estado Zustand (auth, theme)
│   │   ├── services/            # Cliente Axios (api.js) + datos por dominio
│   │   └── constants/            # Config compartida (disciplinas, nav icons)
│   └── public/
├── .github/                    # CODEOWNERS, templates, workflows
├── openspec/                   # Artefactos SDD legacy (algunos cambios ahora usan Engram como artifact store)
├── docker-compose.yml          # Orquestación de servicios
└── wiki/                       # Documentación (GitHub Wiki)
```

> `apps/reports/` **no existe** todavía como app — es backlog puro (ver [issue #33](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues/33)), no incluirlo en el árbol hasta que exista.

### 2.2 Componentes de infraestructura

| Componente | Tecnología | Rol |
|---|---|---|
| Base de datos principal | PostgreSQL 16 | Datos transaccionales: usuarios, socios, membresías, logs de acceso |
| Caché y anti-replay | Redis 7 | Invalidación de tokens QR (SET NX), caché de sesiones |
| Logs de auditoría | MongoDB 7 | Registro asíncrono de eventos de acceso (esquema flexible) |
| API | Django 5 + DRF | Lógica de negocio, endpoints REST |
| Frontend | React 18 + Vite | SPA con diseño basado en tokens |
| Contenedores | Docker Compose | Orquestación local de todos los servicios |
| Integración continua | GitHub Actions | CI con jobs backend (pytest + mongo service) y frontend (vitest + gates) |

---

## 3. Línea base (Baseline)

Una **línea base** representa un estado del producto verificado y aprobado, que sirve como punto de referencia para el desarrollo futuro.

### 3.1 Cuándo se establece una línea base

| Evento | Tipo de baseline | Acción |
|---|---|---|
| PR mergeado a `develop` | Micro-baseline (incremento de sprint) | Registro interno; el CI valida la build |
| `develop` → `main` (fin de sprint) | Baseline formal | Git tag firmado y pushed al repositorio |

### 3.2 Procedimiento de tagging

```bash
# Crear tag anotado al cerrar un sprint
git tag -a v0.4.0 -m "Sprint 2 baseline: Dashboard con vistas por rol"
git push origin v0.4.0
```

Los tags se crean **siempre sobre `main`**, luego del merge del PR de fin de sprint.

### 3.3 Reglas de protección de ramas

- **`main`**: No se permiten pushes directos. Solo se modifica mediante PR con revisión aprobada.  
- **`develop`**: Rama de integración continua. Recibe merges de ramas `feature/*` y `fix/*`.  
- **CODEOWNERS**: `@MrForii` es revisor obligatorio en todos los archivos del repositorio.  
- **Convención de ramas**: `feature/nombre-descriptivo`, `fix/nombre-descriptivo`, `chore/nombre-descriptivo`.

### 3.4 Flujo de control de cambios

```
feature/* o fix/*
      │
      ▼
   develop  ←── integración continua / micro-baseline
      │
      ▼
    main    ←── baseline formal con git tag (fin de sprint)
```

Ningún cambio llega a `main` sin pasar por `develop` y sin revisión aprobada.

El CI de GitHub Actions valida automáticamente cada push a `develop`: corre pytest (backend) y Vitest con gates de cobertura (frontend). Ver [Arquitectura del Sistema](Arquitectura-del-Sistema#-ci-workflow) para el detalle del workflow.

---

## 4. Documentos relacionados

| Documento | Descripción |
|---|---|
| [Estrategia de Branching](Estrategia-de-Branching) | Flujo de trabajo con Git, convenciones de nombrado y reglas de merge |
| [Definition of Done](Definition-of-Done) | Criterios que debe cumplir una tarea para considerarse terminada |
| [CHANGELOG](CHANGELOG) | Historial de versiones y cambios significativos por release |
| [Product Backlog](Product-Backlog) | User stories, prioridades y estado del backlog del proyecto |
