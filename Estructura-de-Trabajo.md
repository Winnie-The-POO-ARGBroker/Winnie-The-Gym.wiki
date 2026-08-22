<h1 align="center">🏗️ Estructura de Trabajo del Equipo</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Metodología-Scrum-6DB33F?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Estrategia-Feature%20Branching-181717?style=for-the-badge&logo=github" />
  <img src="https://img.shields.io/badge/Equipo-6%20integrantes-blue?style=for-the-badge" />
</p>

Esta página documenta cómo organiza el equipo el trabajo colaborativo en el repositorio: la estrategia de ramas adoptada, las convenciones acordadas y los roles de cada integrante respecto a la gestión del código.

---

## 🌿 Estrategia de Ramas

### Estrategia adoptada: GitHub Flow adaptado con rama `develop`

El equipo utiliza una variante de **GitHub Flow** que incorpora una rama de integración (`develop`) entre las ramas de trabajo y `main`. Esta decisión se tomó en base a las características del proyecto y del equipo:

| Factor | Consideración |
|---|---|
| Tamaño del equipo | 6 integrantes trabajando en paralelo sobre distintas features |
| Ciclo de trabajo | Sprints de 3 semanas con entregas incrementales |
| Naturaleza del proyecto | Académico con fases de integración y revisión entre módulos |
| Estabilidad de `main` | `main` representa código revisado y estable — no se toca hasta que el sprint lo valida |

La rama `develop` actúa como punto de integración continua donde se acumulan los features del sprint. Al final del sprint, si el equipo lo decide, se realiza un PR `develop → main`.

---

### Ramas principales

| Rama | Propósito | Protegida | Merge via |
|---|---|---|---|
| `main` | Código estable listo para producción | ✅ Sí | PR con review obligatorio |
| `develop` | Integración continua de features del sprint | ⚠️ Recomendado | PR desde feature/fix |

> ⚠️ Nadie hace push directo a `main`. Todo cambio pasa por Pull Request con al menos una revisión aprobada.

---

### Tipos de ramas de trabajo

#### `feature/nombre`
Para funcionalidades nuevas. Se crea desde `develop`.

```bash
git checkout develop
git pull origin develop
git checkout -b feature/nombre-descriptivo

# Desarrollar... commits... push...
git push origin feature/nombre-descriptivo

# Abrir PR: feature/nombre → develop
```

#### `fix/nombre`
Para corrección de bugs encontrados durante el desarrollo. Se crea desde `develop`.

```bash
git checkout develop
git pull origin develop
git checkout -b fix/nombre-descriptivo

# Corregir el bug... commit... push...
git push origin fix/nombre-descriptivo

# Abrir PR: fix/nombre → develop
```

#### `hotfix/nombre`
Para correcciones urgentes en producción. Se crea desde `main`.

```bash
git checkout main
git pull origin main
git checkout -b hotfix/nombre-descriptivo

# Corregir... commit... push...
git push origin hotfix/nombre-descriptivo

# PR: hotfix/nombre → main
# Después también se lleva a develop (cherry-pick o segundo PR)
```

---

### Flujo completo

```
main ────────────────────────────────────────────────● (release)
                                                      ▲
                                                      │ PR
                                                   develop
                                                   ▲      ▲
                                            PR    │      │ PR
                                     feature/X   fix/Y

hotfix/Z ─────────────────────────────────────────● → PR a main
```

**Paso a paso para un feature nuevo:**

```
1. develop ← git pull (siempre partir desde la última versión)
2. Crear: feature/nombre-descriptivo
3. Desarrollar: commits pequeños y descriptivos
4. Push: git push origin feature/nombre-descriptivo
5. Abrir PR hacia develop
6. Code review por al menos un compañero
7. Merge a develop (una vez aprobado)
8. Al final del sprint: PR develop → main (si el equipo lo decide)
```

---

## 👥 Roles y Responsabilidades en el Repositorio

### Equipo completo

| Integrante | GitHub | Roles en el proyecto | Rol en el repositorio |
|---|---|---|---|
| Rodrigo Valdez | [@MrForii](https://github.com/MrForii) | Dev Backend · Dev Frontend · UX/UI | **Co-responsable técnico** — administra settings, permisos y colaboradores de GitHub; revisor obligatorio de PRs |
| Franco Arce | [@Franco-Arce](https://github.com/Franco-Arce) | Dev Backend · Datos | **Co-responsable técnico** — co-administrador del repositorio; revisor de PRs |
| Magali Bechis | [@MagaBechis](https://github.com/MagaBechis) | Scrum Master · Dev Frontend · QA Tester | Colaboradora — abre PRs, realiza code review desde perspectiva de QA |
| Gianna Giavarini | [@giannagiava](https://github.com/giannagiava) | Dev Backend · Dev Frontend · Datos | Colaboradora — abre PRs hacia `develop` |
| Gisele Lavisse | [@gigilvsarg](https://github.com/gigilvsarg) | Dev Frontend · QA Tester | Colaboradora — abre PRs hacia `develop` |
| Jimena Gallegillo | [@Jimenna](https://github.com/Jimenna) | Dev Frontend · QA Tester | Colaboradora — abre PRs hacia `develop` |

---

### Responsabilidades por rol

#### Co-responsables técnicos (@MrForii y @Franco-Arce)
- Administran la configuración del repositorio en GitHub (branch protection, labels, colaboradores)
- Son los revisores designados para aprobar Pull Requests
- Al menos uno de los dos debe aprobar un PR antes de que pueda mergearse
- Mantienen el archivo `CODEOWNERS` actualizado
- Coordinan la integración de features al final de cada sprint (`develop → main`)
- Resuelven conflictos de merge complejos

#### Scrum Master (@MagaBechis)
- Facilita que los PRs no queden bloqueados sin revisión
- Controla el avance del sprint en el Project Board de GitHub
- Gestiona las issues y su asignación al tablero kanban

#### Colaboradoras (@giannagiava, @gigilvsarg, @Jimenna)
- Trabajan en ramas propias (`feature/` o `fix/`)
- Abren PRs hacia `develop` siguiendo el checklist
- Participan en code review entre pares

---

## 📝 Convenciones Acordadas

### Mensajes de commit — Conventional Commits

Formato estándar:

```
tipo(scope): descripción corta en presente
```

| Tipo | Cuándo usarlo | Ejemplo |
|---|---|---|
| `feat` | Nueva funcionalidad | `feat(access): add QR token generation endpoint` |
| `fix` | Corrección de bug | `fix(members): correct phone number validation` |
| `docs` | Solo documentación | `docs(wiki): add structure page` |
| `style` | Formato sin cambio de lógica | `style(frontend): fix indentation in DashboardPage` |
| `refactor` | Refactor sin nuevo feature ni fix | `refactor(memberships): extract validation to service` |
| `test` | Agregar o corregir tests | `test(access): add replay attack prevention tests` |
| `chore` | Build, dependencias, configs | `chore(docker): configure healthcheck for postgres` |

**Reglas:**
- Descripción en inglés, en tiempo presente
- Sin punto al final
- Máximo 72 caracteres en la primera línea
- Cuerpo opcional para explicar el *por qué* (no el *qué*)

---

### Nomenclatura de ramas

| Prefijo | Propósito | Ejemplo |
|---|---|---|
| `feature/` | Nueva funcionalidad | `feature/socios-membresias` |
| `fix/` | Corrección de bug | `fix/login-redirect-loop` |
| `hotfix/` | Fix urgente en producción | `hotfix/qr-token-expiry` |
| `docs/` | Solo documentación | `docs/update-wiki-changelog` |

**Reglas:**
- Solo minúsculas
- Palabras separadas por guiones (`-`)
- Nombre descriptivo y corto (máx. 4–5 palabras)
- Que se entienda qué hace con solo leerlo

---

### Proceso de revisión antes de integrar cambios

Todo cambio al repositorio sigue este proceso:

```
1. Desarrollar en rama propia (feature/ o fix/)
2. Completar el checklist del PR antes de abrir
3. Abrir PR hacia develop con título descriptivo
4. Asignar al menos un reviewer (@MrForii o @Franco-Arce)
5. Esperar aprobación — no mergear sin review
6. Resolver los comentarios del reviewer si los hay
7. Una vez aprobado: merge squash a develop
```

**Checklist obligatorio antes de abrir un PR:**

- [ ] El código compila sin errores
- [ ] `docker compose up` levanta sin problemas
- [ ] Se probó manualmente el flujo afectado
- [ ] Los tests pasan (`docker compose exec backend python -m pytest`)
- [ ] El código sigue las convenciones del proyecto
- [ ] La UI respeta los tokens del design system (sin colores hardcodeados)
- [ ] El PR apunta a `develop` (no a `main`)
- [ ] El título del PR describe claramente qué hace el cambio
- [ ] Se asignó al menos un reviewer

---

### Qué no hacer

- ❌ Push directo a `main`
- ❌ Ramas de trabajo sin mergear por más de 1 sprint
- ❌ Commits gigantes con muchos cambios mezclados
- ❌ Merge sin al menos una revisión aprobada
- ❌ Ramas con nombres genéricos como `fix`, `changes`, `wip`
- ❌ Dejar PRs abiertos sin reviewer asignado

---

## 🔗 Ver también

- [Estrategia de Branching](Estrategia-de-Branching) — referencia completa de ramas y flujo Git
- [Templates y Convenciones](Templates-y-Convenciones) — templates de PR e Issues listos para usar
- [Definition of Done](Definition-of-Done) — criterios de aceptación de tareas
- [CHANGELOG](CHANGELOG) — historial de versiones del proyecto
