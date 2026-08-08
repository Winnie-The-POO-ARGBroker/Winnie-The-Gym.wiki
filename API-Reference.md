<h1 align="center">🔌 API Reference</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Estado-En%20Construcción-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Base%20URL-/api/-gray?style=for-the-badge" />
</p>

> ⚠️ Esta página está siendo redactada. La referencia completa de endpoints se documentará a medida que los módulos se implementen.

---

## Endpoints disponibles actualmente

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/health/` | Health check del servicio |
| `GET` | `/admin/` | Panel de administración de Django |

**Health check response:**
```json
{
  "status": "ok",
  "service": "winnie-the-gym-api",
  "version": "0.1.0"
}
```

---

## Secciones previstas

- [ ] Autenticación — endpoints de login, OAuth, refresh token
- [ ] Socios (`/api/members/`) — CRUD completo
- [ ] Membresías (`/api/memberships/`) — planes y suscripciones
- [ ] Clases (`/api/classes/`) — sesiones y reservas
- [ ] Acceso QR (`/api/access/`) — generación y validación
- [ ] Reportes (`/api/reports/`) — exportación PDF/CSV
- [ ] Formato de errores y códigos de respuesta
- [ ] Autenticación en headers (Bearer token)
- [ ] Paginación y filtros
- [ ] WebSocket — protocolo de mensajes del canal de aforo

---

## Convenciones

- Todos los endpoints usan prefijo `/api/`
- Autenticación: `Authorization: Bearer <jwt_token>` en el header
- Formato de respuesta: JSON
- Paginación: por implementar (probablemente `?page=X&page_size=Y`)
- Errores: formato estándar DRF con campo `detail` o `errors`
