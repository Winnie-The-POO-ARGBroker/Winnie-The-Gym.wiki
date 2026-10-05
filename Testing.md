<h1 align="center">🧪 Testing — Verificación y Validación</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Sprint-3-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Actividad-V%26V-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Backend-233%20tests-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Frontend-82%25%20coverage-brightgreen?style=for-the-badge" />
</p>

Esta página centraliza toda la documentación de calidad del proyecto, generada durante la actividad de Verificación y Validación (Sprint 3).

---

## Resumen de Cobertura (post-Sprint 3)

| Capa | Tests / Métrica | Estado |
|---|---|---|
| Backend (pytest) | 233 tests, 0 fallas | ✅ |
| Backend cobertura | ~95% | ✅ |
| Frontend (Vitest) | 693 tests nuevos en Sprint 3 | ✅ |
| Frontend cobertura | 82% (subió desde 35%) | ✅ |

---

## Gates de Cobertura Frontend (Vitest)

Los umbrales de cobertura están configurados en `frontend/vite.config.js` y se aplican automáticamente en el CI. El PR **falla** si la cobertura cae por debajo de estos valores:

```js
// vite.config.js — coverage thresholds
coverage: {
  thresholds: {
    lines:      68,
    functions:  70,
    branches:   65,
    statements: 68,
  }
}
```

| Métrica | Umbral mínimo |
|---|---|
| Lines | 68% |
| Functions | 70% |
| Branches | 65% |
| Statements | 68% |

> Estos gates se establecieron en el cierre del Sprint 3 (PR #104). La cobertura real al momento del cierre fue **82%** en líneas.

---

## Patrón Factory de Tests (test-utils)

El frontend usa un factory compartido que provee contexto completo a cada test, evitando boilerplate repetido:

```js
// frontend/src/test-utils/index.jsx

import { render } from '@testing-library/react'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { MemoryRouter } from 'react-router-dom'
import { useAuthStore } from '../stores/authStore'

/**
 * Renderiza un componente con todos los providers necesarios:
 * QueryClient limpio, MemoryRouter con initialEntries, y authStore seedeado.
 */
export function renderWithProviders(ui, { route = '/', authUser = null } = {}) {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  })

  if (authUser) {
    seedAuthStore(authUser)
  }

  return render(
    <QueryClientProvider client={queryClient}>
      <MemoryRouter initialEntries={[route]}>
        {ui}
      </MemoryRouter>
    </QueryClientProvider>
  )
}

/**
 * Siembra el authStore con un usuario de prueba.
 * @param {object} user - { rol, is_profile_complete, ... }
 */
export function seedAuthStore(user) {
  useAuthStore.setState({
    user,
    accessToken: 'test-token',
  })
}
```

**Uso en un test:**

```js
import { renderWithProviders } from '../../test-utils'
import { screen } from '@testing-library/react'
import AdminDashboard from '../AdminDashboard'

test('muestra el dashboard para admin', () => {
  renderWithProviders(<AdminDashboard />, {
    route: '/dashboard',
    authUser: { rol: 'administrador', is_profile_complete: true },
  })
  expect(screen.getByText(/dashboard/i)).toBeInTheDocument()
})
```

---

## Comandos de Testing

### Backend

```bash
# Correr todos los tests (dentro del contenedor)
docker compose exec backend pytest

# Con cobertura
docker compose exec backend pytest --cov=apps --cov-report=term-missing

# Solo una app
docker compose exec backend pytest apps/users/

# Modo verbose
docker compose exec backend pytest -v
```

### Frontend

```bash
# Correr tests en modo watch (desarrollo)
cd frontend
npm test

# Cobertura completa (aplica gates)
npm run coverage

# Modo CI (sin watch, falla si gates no se cumplen)
npm run test:ci
```

> `npm run coverage` ejecuta Vitest con `--coverage` y verifica los umbrales definidos en `vite.config.js`. Si algún umbral no se cumple, el proceso termina con exit code 1.

---

## Workflow CI — Testing Automatizado

El CI corre en GitHub Actions en cada push/PR a `develop` y `main`. Ver [Arquitectura del Sistema](Arquitectura-del-Sistema#-ci-workflow) para la referencia completa.

**Jobs relevantes:**
- `backend-test`: corre pytest con servicio MongoDB adjunto (`mongo:7`)
- `frontend-test`: corre Vitest con gates de cobertura
- Ambos jobs deben pasar para que el PR sea mergeable

---

## Plan de Pruebas

Documento formal con alcance, estrategia, criterios de aceptación/suspensión, roles (RACI), cronograma y riesgos:

- [`Documento Plan de Pruebas`](https://docs.google.com/document/d/1At3ucLy3p5pw6atbq4_2ImLqgcxJRfqk7DO8pQEpD9I/edit?tab=t.0)

## Casos de Prueba

Planilla con los casos de prueba (mínimo 5 por módulo), cubriendo acceso no autenticado, login, gestión de datos, persistencia en BD y funcionalidad propia del proyecto:

- [`Casos de Prueba`](https://docs.google.com/spreadsheets/d/1Oa1nqPkpquF49ghepLkKtoCiYtFY96BJ/edit?gid=371571479#gid=371571479)

## Bug Reports

Bugs documentados con el [template oficial](Templates-y-Convenciones#-bug-report) durante el desarrollo y la actividad de V&V:

- [Issues con label `bug`](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues?q=is%3Aissue+label%3Abug)

## Evidencia de Ejecución

**Backend (233 tests automatizados):**
- [`docs/qa/evidence/backend-pytest-output.txt`](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/blob/develop/docs/qa/evidence/backend-pytest-output.txt) — log real de la corrida (`233 passed`)

**Frontend (cobertura 82%):**
- [`docs/qa/evidence/frontend/`](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/tree/develop/docs/qa/evidence/frontend) — 18 capturas de pantalla + [manifiesto](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/blob/develop/docs/qa/evidence/frontend/README.md) que relaciona cada captura con su caso de prueba

**Performance / No Funcional:**
- [`docs/reports/rnf01-rnf06.md`](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/blob/develop/docs/reports/rnf01-rnf06.md) — mediciones de latencia y disponibilidad
- [`backend/loadtests/`](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/tree/develop/backend/loadtests) — tests de carga con Locust

## Walkthrough SDD

El walkthrough del ciclo SDD completo (24 screenshots) fue documentado en el addendum del plan de pruebas durante el Sprint 3. Cubre el flujo integral de usuario desde login hasta validación QR, incluyendo estados de perfil incompleto y redirección por rol.

- Addendum disponible en el mismo documento del Plan de Pruebas (pestaña "Addendum SDD")

## Seguimiento (Kanban)

El [Sprint Board](https://github.com/orgs/Winnie-The-POO-ARGBroker/projects/7) incluye la columna **Testing (QA)** para ítems en validación.

## Product Backlog

Las user stories que definen el alcance de las pruebas están en el [Product Backlog](Product-Backlog).

---

## Ver también

- [Arquitectura del Sistema](Arquitectura-del-Sistema) — CI workflow con gates
- [Templates y Convenciones](Templates-y-Convenciones) — template de bug report
- [Definition of Done](Definition-of-Done)
- [Plan de Gestión de la Configuración](Plan-de-Gestion-de-la-Configuracion)
