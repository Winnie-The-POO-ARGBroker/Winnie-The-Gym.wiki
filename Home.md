<h1 align="center">Winnie The Gym</h1>

<p align="center">
  <strong>Sistema web de gestión integral para gimnasios</strong><br/>
  Proyecto académico — ISPC · Tecnicatura Superior en Desarrollo de Software · FullStack II · 2026
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Estado-En%20Desarrollo-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Versión-v0.10.0-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Metodología-Scrum-6DB33F?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Sprint-3%20cerrado-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Coverage%20Frontend-82%25-brightgreen?style=for-the-badge" />
</p>

---

## ¿Qué es Winnie The Gym?

Winnie The Gym es una aplicación web centralizada que resuelve el problema de los gimnasios que operan con sistemas desconectados y registros manuales. Centraliza la gestión de socios, membresías, clases grupales y control de acceso mediante códigos QR dinámicos, con monitoreo de aforo en tiempo real.

---

## Stack Tecnológico

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/TailwindCSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
</p>

---

## Equipo

| Integrante | GitHub | Roles |
|---|---|---|
| Rodrigo Valdez | [@MrForii](https://github.com/MrForii) | Dev Backend · Dev Frontend · UX/UI |
| Magali Bechis | [@MagaBechis](https://github.com/MagaBechis) | Scrum Master · Dev Frontend · QA Tester |
| Gianna Giavarini | [@giannagiava](https://github.com/giannagiava) | Dev Backend · Dev Frontend · Datos |
| Franco Arce | [@Franco-Arce](https://github.com/Franco-Arce) | Dev Backend · Datos |
| Gisele Lavisse | [@gigilvsarg](https://github.com/gigilvsarg) | Dev Frontend · QA Tester |
| Jimena Gallegillo | [@Jimenna](https://github.com/Jimenna) | Dev Frontend · QA Tester |

---

## Funcionalidades MVP

| Feature | Descripción | Estado |
|---|---|---|
| Auth multi-rol JWT + Google OAuth | Login con email/password y Google, roles administrador/recepcionista/socio | ✅ Completado |
| Registro público de socios | Página `/register` para alta de socios, email de activación | ✅ Completado |
| Gestión de socios (CRUD) | Alta, edición, baja suave, numeración S-00001, detalle de socio | ✅ Completado |
| Membresías y pagos | Planes, membresías, expiración lazy, renovación self-service, historial de pagos, MercadoPago Checkout Pro | ✅ Completado |
| Acceso QR dinámico | Motor QR HMAC-SHA256, TTL 30s, anti-replay Redis, validación en < 2s | ✅ Completado |
| Logs de auditoría (MongoDB) | Registro asíncrono de cada intento de acceso, trail completo | ✅ Completado |
| Aforo en tiempo real (WebSocket) | `AforoConsumer` con auth JWT, broadcast automático por signal, caché Redis 5s | ✅ Completado (v0.11.0) |
| Clases grupales | Agenda, cupo, inscripción, asistencia, cancelación con promoción de lista de espera | ✅ Backend completado · ✅ Frontend admin completado |
| Certificado médico | Upload self-service (PDF/JPG/PNG, máx 5 MB), validación y persistencia | ✅ Completado |
| Reportes PDF/CSV/XLSX | Exportación de morosidad, facturación y asistencia | ✅ Completado (`apps/reports`) |
| CI automatizado | GitHub Actions: pytest (backend + mongo service) + Vitest con gates 68/70/65/68 | ✅ Completado (Sprint 3) |

---

## Inicio Rápido

```bash
# Clonar el repositorio
git clone https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym.git
cd Winnie-The-Gym

# Configurar variables de entorno
cp .env.example .env
# Editar .env con tus valores

# Levantar todos los servicios
docker compose up
```

> Necesitás tener Docker y Docker Compose instalados. Ver la [Guía de Setup](Guia-de-Setup) para instrucciones completas.

---

## Navegación de la Wiki

| Sección | Descripción |
|---|---|
| [Arquitectura del Sistema](Arquitectura-del-Sistema) | Visión técnica completa, capas, decisiones de diseño |
| [Módulos del Sistema](Modulos-del-Sistema) | Cada app de Django y su responsabilidad |
| [Roles y Permisos](Roles-y-Permisos) | Administrador, Recepcionista y Socio — qué puede hacer cada uno |
| [Sistema QR](Sistema-QR) | Cómo funciona el motor de acceso con QR dinámicos |
| [WebSockets y Aforo](WebSockets-y-Aforo) | Monitoreo de ocupación en tiempo real |
| [Guía de Setup](Guia-de-Setup) | Cómo correr el proyecto localmente |
| [Variables de Entorno](Variables-de-Entorno) | Referencia de todas las variables de configuración |
| [Estructura de Trabajo](Estructura-de-Trabajo) | Estrategia de ramas, convenciones y roles del equipo en el repositorio |
| [Estrategia de Branching](Estrategia-de-Branching) | Flujo de trabajo con Git — referencia técnica completa |
| [Definition of Done](Definition-of-Done) | Criterios de finalización de tareas |
| [Product Backlog](Product-Backlog) | User stories y prioridades |
| [Base de Datos](Base-de-Datos) | Esquema de base de datos |
| [API Reference](API-Reference) | Referencia completa de endpoints |
| [Plan de Gestión de la Configuración](Plan-de-Gestion-de-la-Configuracion) | Versionado, componentes, baseline y control de cambios |
| [CHANGELOG](CHANGELOG) | Historial de versiones y cambios significativos |
| [Templates y Convenciones](Templates-y-Convenciones) | Templates de PR e Issues, convenciones de commits y nomenclatura |
| [Testing](Testing) | Cobertura, gates (68/70/65/68), patrón factory, comandos y evidencia de ejecución |
| [Accesibilidad — Alto Contraste](Accesibilidad-Alto-Contraste) | RNF07: audit WCAG, modo alto contraste para credencial QR en exteriores |

---

## Repositorio Principal

[![GitHub](https://img.shields.io/badge/GitHub-Winnie--The--Gym-181717?style=for-the-badge&logo=github)](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym)
