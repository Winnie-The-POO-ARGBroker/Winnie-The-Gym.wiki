# Templates y Convenciones

Esta página centraliza los templates estándar del equipo para Pull Requests e Issues, y las convenciones acordadas para mantener consistencia en el repositorio.

---

## Template de Pull Request

Ubicación en el repo: `.github/pull_request_template.md`

Este template se carga automáticamente al abrir un nuevo PR en GitHub.

---

### Estructura del template

```markdown
## Descripción
<!-- Explicá brevemente qué hace este PR y por qué es necesario -->

## Tipo de cambio
- [ ] ✨ Nueva funcionalidad (`feat`)
- [ ] 🐛 Corrección de bug (`fix`)
- [ ] ♻️ Refactor (`refactor`)
- [ ] 📚 Documentación (`docs`)
- [ ] 🔧 Configuración / chore (`chore`)
- [ ] 🧪 Tests (`test`)

## Issues relacionadas
<!-- Ej: Closes #12, Relates to #8 -->

## Checklist
- [ ] El PR apunta a `develop` (no a `main`)
- [ ] `docker compose up` levanta sin errores
- [ ] Se probó manualmente el flujo afectado
- [ ] Los tests pasan (`docker compose exec backend python -m pytest`)
- [ ] El código sigue las convenciones del proyecto (Conventional Commits, naming de ramas)
- [ ] La UI respeta los tokens del design system (sin colores hardcodeados)
- [ ] Se asignó al menos un reviewer

## Screenshots (si aplica)
<!-- Para cambios de UI: antes / después -->

## Notas para el reviewer
<!-- Contexto adicional, decisiones de diseño, áreas de riesgo -->
```

---

## Templates de Issues

Ubicación en el repo: `.github/ISSUE_TEMPLATE/`

GitHub muestra un selector automático al crear una nueva issue.

---

### ✨ Feature Request

Archivo: `.github/ISSUE_TEMPLATE/feature.md` · Label: `feature`

```markdown
## Descripción
<!-- Qué querés lograr y por qué es valioso para el sistema -->

## Criterios de aceptación
- [ ] 
- [ ] 

## Diseño / Referencias
<!-- Links a Figma, wireframes, o documentación relevante -->

## Notas técnicas
<!-- Consideraciones de implementación, dependencias, restricciones -->

## Branch sugerida
`feature/nombre-descriptivo`
```

---

### 🐛 Bug Report

Archivo: `.github/ISSUE_TEMPLATE/bug_report.md` · Label: `bug`

Estructura alineada al modelo oficial de reporte de bugs de la materia (Verificación y Validación).

```markdown
## Tema / Pantalla
<!-- Nombre del tema o pantalla afectada -->

## Ambiente de Testing
- Sistema Operativo:
- Navegador:
- Versión:

## Precondiciones
<!-- Condiciones previas necesarias para reproducir el bug -->

## Pasos para Reproducir
1. 
2. 
3. 

## Resultado Esperado
<!-- Comportamiento esperado al realizar los pasos anteriores -->

## Resultado Obtenido
<!-- Comportamiento real obtenido al realizar los pasos anteriores -->

## Evidencia
<!-- Adjuntar capturas de pantalla, videos o cualquier otra evidencia que respalde el reporte -->
```

Ver también: [Testing](Testing) — plan de pruebas, casos de prueba y bugs reportados durante la actividad de V&V.

---

### 📋 Tarea técnica

Archivo: `.github/ISSUE_TEMPLATE/task.md` · Label: `chore`

```markdown
## Objetivo
<!-- Qué hay que hacer y por qué -->

## Subtareas
- [ ] 
- [ ] 

## Definición de terminado
<!-- Cómo sabemos que esta tarea está completa -->

## Notas
<!-- Contexto adicional, dependencias, riesgos -->
```

---

## Convenciones de commits

Usamos **Conventional Commits**. Formato:

```
tipo(scope): descripción corta en presente
```

| Tipo | Cuándo usarlo | Ejemplo |
|---|---|---|
| `feat` | Nueva funcionalidad | `feat(access): add QR token generation endpoint` |
| `fix` | Corrección de bug | `fix(members): correct phone number validation` |
| `docs` | Solo documentación | `docs(wiki): add templates page` |
| `style` | Formato sin cambio de lógica | `style(frontend): fix indentation in DashboardPage` |
| `refactor` | Refactor sin nuevo feature ni fix | `refactor(memberships): extract validation to service` |
| `test` | Agregar o corregir tests | `test(access): add replay attack prevention tests` |
| `chore` | Build, dependencias, configs | `chore(docker): configure healthcheck for postgres` |

---

## Nomenclatura de ramas

| Prefijo | Propósito | Ejemplo |
|---|---|---|
| `feature/` | Nueva funcionalidad | `feature/socios-membresias` |
| `fix/` | Corrección de bug | `fix/login-redirect-loop` |
| `hotfix/` | Fix urgente en producción | `hotfix/qr-token-expiry` |
| `docs/` | Solo documentación | `docs/update-wiki-changelog` |

**Reglas:** solo minúsculas, palabras separadas por guiones, máx. 4-5 palabras, descriptivo.

---

## Labels del repositorio

| Label | Color | Uso |
|---|---|---|
| `feature` | Verde | Nuevas funcionalidades |
| `bug` | Rojo | Comportamiento incorrecto |
| `frontend` | Amarillo | Cambios en el frontend React |
| `backend` | Azul | Cambios en el backend Django |
| `auth` | Naranja | Autenticación y autorización |
| `ui/ux` | Rosa | Diseño e interfaz |
| `testing` | Celeste | Tests y QA |

---

## Ver también

- [Estrategia de Branching](Estrategia-de-Branching) — flujo completo de trabajo con Git
- [Definition of Done](Definition-of-Done) — criterios de aceptación de tareas
- [Testing](Testing) — plan de pruebas, casos de prueba y bugs reportados
- [CHANGELOG](CHANGELOG) — historial de versiones
