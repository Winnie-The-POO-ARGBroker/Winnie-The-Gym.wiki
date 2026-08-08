<h1 align="center">✅ Definition of Done</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Metodología-Scrum-6DB33F?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Sprints-3%20semanas-purple?style=for-the-badge" />
</p>

> ⚠️ Una tarea o user story **NO está terminada** hasta cumplir con **todos** los criterios de esta lista. Sin excepción.

---

## 📋 Criterios de Finalización

### 1. 💻 Código

- [ ] El código fue desarrollado y pusheado en la **rama correcta** (ver [Estrategia de Branching](Estrategia-de-Branching))
- [ ] El código sigue las convenciones del proyecto (naming, estructura de archivos, separación de responsabilidades)
- [ ] No hay código comentado innecesario ni `console.log` / `print` de debug en producción
- [ ] Las reglas arquitecturales se respetan:
  - Frontend: `components/` no importa de `stores/` ni `services/`
  - Backend: no hay imports directos de modelos entre apps

### 2. ✅ Criterios de Aceptación

- [ ] El **100%** de los criterios de aceptación definidos por el Product Manager están satisfechos
- [ ] Los casos borde documentados en la historia también fueron considerados

### 3. 🔍 Code Review

- [ ] Se abrió un **Pull Request** hacia la rama correcta
- [ ] El PR fue **revisado y aprobado** por al menos **un desarrollador** del equipo
- [ ] Los comentarios del reviewer fueron respondidos o resueltos

### 4. 🎨 UI / UX

- [ ] La interfaz está **alineada con los prototipos de Figma** y la guía de estilos
- [ ] Los componentes usan el sistema de diseño del proyecto (componentes `ui/` de TailwindCSS)
- [ ] La UI es responsive (mobile y desktop)
- [ ] Los estados de carga, error y vacío están implementados

### 5. 🧪 QA / Testing

- [ ] La funcionalidad fue **validada manualmente** por un QA Tester del equipo
- [ ] No hay defectos **críticos ni bloqueantes** abiertos relacionados con la historia
- [ ] Los flujos principales y alternativos fueron probados

### 6. 🐳 Ejecutabilidad

- [ ] El sistema es completamente ejecutable localmente con:
  ```bash
  docker compose up
  ```
- [ ] No hay variables de entorno hardcodeadas — todas están en el `.env` (ver [Variables de Entorno](Variables-de-Entorno))
- [ ] El feature no rompe ninguna funcionalidad existente

---

## 🏃 Criterios Adicionales para el Sprint

Al finalizar un sprint, además de los criterios individuales por historia, se verifica:

- [ ] Todas las historias del sprint cumplen su DoD individual
- [ ] El branch `develop` integra todos los features del sprint sin conflictos
- [ ] Se realizó la Sprint Review con demo funcionando
- [ ] Se realizó la Retrospectiva y se documentaron los aprendizajes

---

## ⚡ Referencia Rápida

```
¿Está el código en la rama correcta?          → si no → no está done
¿Pasan todos los criterios de aceptación?     → si no → no está done
¿Hay un PR aprobado por alguien más?          → si no → no está done
¿Lo revisó QA sin bugs críticos?              → si no → no está done
¿Funciona con docker compose up?              → si no → no está done
¿La UI matchea con Figma?                     → si no → no está done
```

> ✅ Solo cuando las 6 respuestas son **sí**, la historia pasa a **Done** en el tablero Scrum.
