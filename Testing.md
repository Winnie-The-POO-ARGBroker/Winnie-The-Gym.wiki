<h1 align="center">🧪 Testing — Verificación y Validación</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Sprint-3-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Actividad-V%26V-orange?style=for-the-badge" />
</p>

Esta página centraliza toda la documentación de calidad del proyecto, generada durante la actividad de Verificación y Validación (Sprint 3).

---

## Plan de Pruebas

Documento formal con alcance, estrategia, criterios de aceptación/suspensión, roles (RACI), cronograma y riesgos:

- [`docs/qa/plan-de-pruebas.md`](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/blob/develop/docs/qa/plan-de-pruebas.md)

## Casos de Prueba

Planilla con los casos de prueba (mínimo 5 por módulo), cubriendo acceso no autenticado, login, gestión de datos, persistencia en BD y funcionalidad propia del proyecto:

- [`docs/qa/casos-de-prueba.csv`](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/blob/develop/docs/qa/casos-de-prueba.csv)

## Bug Reports

Bugs documentados con el [template oficial](Templates-y-Convenciones#-bug-report) durante el desarrollo y la actividad de V&V:

- [Issues con label `bug`](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues?q=is%3Aissue+label%3Abug)

## Evidencia de Ejecución

**Backend (233 tests automatizados):**
- [`docs/qa/evidence/backend-pytest-output.txt`](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/blob/develop/docs/qa/evidence/backend-pytest-output.txt) — log real de la corrida (`233 passed`)

**Frontend (5 casos manuales):**
- [`docs/qa/evidence/frontend/`](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/tree/develop/docs/qa/evidence/frontend) — 18 capturas de pantalla + [manifiesto](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/blob/develop/docs/qa/evidence/frontend/README.md) que relaciona cada captura con su caso de prueba

**Performance / No Funcional:**
- [`docs/reports/rnf01-rnf06.md`](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/blob/develop/docs/reports/rnf01-rnf06.md) — mediciones de latencia y disponibilidad
- [`backend/loadtests/`](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/tree/develop/backend/loadtests) — tests de carga con Locust

## Seguimiento (Kanban)

El [Sprint Board](https://github.com/orgs/Winnie-The-POO-ARGBroker/projects/7) incluye la columna **Testing (QA)** para ítems en validación.

## Product Backlog

Las user stories que definen el alcance de las pruebas están en el [Product Backlog](Product-Backlog).

---

## Ver también

- [Templates y Convenciones](Templates-y-Convenciones) — template de bug report
- [Definition of Done](Definition-of-Done)
- [Plan de Gestión de la Configuración](Plan-de-Gestion-de-la-Configuracion)
