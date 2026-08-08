<h1 align="center">🗄️ Base de Datos</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Estado-En%20Construcción-orange?style=for-the-badge" />
</p>

> ⚠️ Esta página está siendo redactada. El esquema de base de datos se documentará una vez que los modelos de Django estén definidos y las migraciones generadas.

---

## Secciones previstas

- [ ] Diagrama entidad-relación (PostgreSQL)
- [ ] Descripción de cada tabla y sus campos
- [ ] Esquema de documentos en MongoDB (logs de auditoría y QR)
- [ ] Índices y decisiones de performance
- [ ] Relaciones y constraints entre tablas
- [ ] Estrategia de migraciones con Django

---

## Contexto

El sistema usa tres motores de base de datos:

| Motor | Uso |
|---|---|
| **PostgreSQL 16** | Datos transaccionales: usuarios, socios, membresías, clases, accesos |
| **MongoDB 7** | Logs de auditoría y eventos QR (esquema flexible, alto volumen) |
| **Redis 7** | Channel layer para WebSockets (no persiste datos de negocio) |

Ver [Arquitectura del Sistema](Arquitectura-del-Sistema) para más contexto sobre las decisiones de diseño.
