<h1 align="center">🌿 Estrategia de Branching</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Estrategia-GitHub%20Flow%20adaptado-181717?style=for-the-badge&logo=github" />
  <img src="https://img.shields.io/badge/PR-Obligatorio%20a%20main-green?style=for-the-badge" />
</p>

---

## 📋 Ramas Principales

| Rama | Propósito | Protegida | Merge via |
|---|---|---|---|
| `main` | Código estable listo para producción | ✅ Sí | PR con review |
| `develop` | Integración continua de features | ⚠️ Recomendado | PR desde feature/fix |

> ⚠️ Nadie hace push directo a `main`. Todo cambio pasa por Pull Request con al menos una revisión aprobada.

---

## 🌱 Tipos de Ramas de Trabajo

### `feature/nombre`
Para funcionalidades nuevas. Se crea desde `develop`.

```bash
# Crear rama de feature
git checkout develop
git pull origin develop
git checkout -b feature/qr-validation

# Trabajar... commits... push...
git push origin feature/qr-validation

# Abrir PR: feature/qr-validation → develop
```

### `fix/nombre`
Para corrección de bugs encontrados durante el desarrollo. Se crea desde `develop`.

```bash
git checkout develop
git pull origin develop
git checkout -b fix/member-search-filter

# Corregir el bug... commit... push...
git push origin fix/member-search-filter

# Abrir PR: fix/member-search-filter → develop
```

### `hotfix/nombre`
Para correcciones urgentes en producción que no pueden esperar al ciclo normal. Se crea desde `main`.

```bash
git checkout main
git pull origin main
git checkout -b hotfix/qr-token-expiry-bug

# Corregir el bug crítico... commit... push...
git push origin hotfix/qr-token-expiry-bug

# Abrir PR: hotfix/nombre → main
# Después del merge, también se lleva el fix a develop:
# Abrir PR: hotfix/nombre → develop (o cherry-pick)
```

---

## 🔄 Flujo Completo

```
main ────────────────────────────────────────────────────● (release)
  │                                                       ▲
  │                                                       │ PR
  │                                                    develop
  │                                                    ▲      ▲
  │                                             PR    │      │ PR
  │                                      feature/X   fix/Y
  │                                            
hotfix/Z ─────────────────────────────────────────────────● → PR a main
```

### Paso a paso para un feature nuevo

```
1. develop ← git pull (siempre partir desde la última versión)
2. Crear: feature/nombre-descriptivo
3. Desarrollar: commits pequeños y descriptivos
4. Push: git push origin feature/nombre-descriptivo
5. Abrir PR hacia develop
6. Code review por al menos un compañero
7. Merge a develop
8. Al final del sprint: PR develop → main (si el equipo lo decide)
```

---

## 📝 Convenciones de Commits

Usamos **Conventional Commits**:

```
tipo(scope): descripción corta en presente

[cuerpo opcional]

[footer opcional]
```

### Tipos válidos

| Tipo | Cuándo usarlo |
|---|---|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de bug |
| `docs` | Solo documentación |
| `style` | Formato, espacios (sin cambio de lógica) |
| `refactor` | Refactor sin nuevo feature ni fix |
| `test` | Agregar o corregir tests |
| `chore` | Tareas de build, dependencias, configs |

### Ejemplos

```bash
git commit -m "feat(access): add QR token generation endpoint"
git commit -m "fix(members): correct phone number validation regex"
git commit -m "feat(classes): implement reservation quota control"
git commit -m "docs(wiki): add system architecture page"
git commit -m "chore(docker): configure healthcheck for postgres service"
git commit -m "refactor(memberships): extract subscription validation to service layer"
```

---

## 🔍 Naming de Ramas

```bash
# Features
feature/member-crud
feature/qr-access-system
feature/class-reservation
feature/websocket-occupancy
feature/google-oauth
feature/pdf-reports

# Fixes
fix/login-redirect-loop
fix/qr-expiry-validation
fix/class-quota-decrement

# Hotfixes
hotfix/jwt-secret-rotation
hotfix/critical-access-bug
```

**Reglas:**
- Solo minúsculas
- Separar palabras con guiones (`-`)
- Nombre descriptivo y corto (máx. 4-5 palabras)
- Que se entienda qué hace con solo leerlo

---

## ✅ Checklist Antes de Abrir un PR

Antes de abrir un Pull Request, verificar:

- [ ] El código compila sin errores
- [ ] `docker compose up` levanta sin problemas
- [ ] Se probó manualmente el flujo afectado
- [ ] Los tests pasan (cuando existan)
- [ ] El código sigue las convenciones del proyecto
- [ ] La UI está alineada con los prototipos de Figma (si aplica)
- [ ] El PR apunta a la rama correcta (`develop` en casi todos los casos)
- [ ] El título del PR describe claramente qué hace el cambio

---

## 🚫 Qué No Hacer

- ❌ Push directo a `main`
- ❌ Ramas de trabajo muy largas sin mergear (más de 1 sprint)
- ❌ Commits gigantes con muchos cambios mezclados
- ❌ Merge sin al menos una revisión aprobada
- ❌ Ramas con nombres genéricos como `fix`, `changes`, `wip`
- ❌ Dejar PRs abiertos sin reviewer asignado
