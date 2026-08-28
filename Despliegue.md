<h1 align="center">🚀 Plan de Despliegue</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-Vercel-black?style=for-the-badge&logo=vercel" />
  <img src="https://img.shields.io/badge/Backend-Render-46E3B7?style=for-the-badge&logo=render" />
  <img src="https://img.shields.io/badge/DB%20+%20Storage-Supabase-3ECF8E?style=for-the-badge&logo=supabase" />
  <img src="https://img.shields.io/badge/MongoDB-Atlas-4EA94B?style=for-the-badge&logo=mongodb" />
  <img src="https://img.shields.io/badge/Redis-Upstash-00C805?style=for-the-badge" />
</p>

> Estrategia de hosting para el proyecto final académico. Todas las plataformas elegidas tienen **free tier permanente**. Costo objetivo: $0/mes.

---

## Stack de Hosting

| Servicio | Plataforma | Plan | Costo |
|---|---|---|---|
| Frontend (React + Vite) | **Vercel** | Hobby (free) | $0 |
| Backend (Django + Channels) | **Render** | Free | $0 |
| PostgreSQL + Storage de fichas médicas | **Supabase** | Free (500MB DB + 1GB Storage) | $0 |
| MongoDB | **MongoDB Atlas** | M0 (512MB) | $0 |
| Redis | **Upstash** | Free (10k req/día) | $0 |
| Monitoreo / Keep-alive | **UptimeRobot** | Free | $0 |

---

## Por qué Supabase y no Neon

Supabase y Neon ofrecen PostgreSQL gratuito con capacidades similares. Elegimos **Supabase** porque resuelve dos necesidades del proyecto con un solo servicio:

| | Supabase | Neon |
|---|---|---|
| PostgreSQL (500MB free) | ✅ | ✅ |
| Storage de archivos (1GB free) | ✅ | ❌ |
| URLs firmadas con expiración | ✅ | ❌ |
| Permisos por archivo | ✅ | ❌ |
| Cold start al escalar a cero | No | Sí (~1s) |

El proyecto tiene como requisito el almacenamiento de **fichas médicas** de los socios (PDFs e imágenes). Sin Supabase, necesitaríamos un servicio adicional como Cloudinary o Amazon S3. Con Supabase, PostgreSQL y el Storage de archivos están en el mismo lugar con el mismo free tier.

> ⚠️ Supabase ofrece también Auth, API REST auto-generada y Realtime — esas features **no se usan** en este proyecto porque Django ya maneja auth y DRF maneja la API. Supabase se usa exclusivamente como PostgreSQL + Storage.

---

## Servicios y Configuración

### Frontend — Vercel

Deploy automático desde GitHub. Cada push a `main` genera un nuevo deploy.

**Variables de entorno en Vercel:**
```
VITE_API_URL=https://tu-app.onrender.com/api
VITE_WS_BASE_URL=wss://tu-app.onrender.com
VITE_GOOGLE_CLIENT_ID=<google_client_id>
```

---

### Backend — Render

Render free tier tiene una limitación: el servicio **se duerme tras 15 minutos de inactividad** y tarda ~30 segundos en despertar. Se mitiga con UptimeRobot (ver sección Keep-alive).

**Tipo de servicio:** Web Service
**Runtime:** Docker (usa el `Dockerfile` del proyecto)
**Puerto:** 8000

**Variables de entorno en Render:**
```
SECRET_KEY=<django_secret_key>
DJANGO_SETTINGS_MODULE=core.settings.production
ALLOWED_HOSTS=tu-app.onrender.com
CORS_ALLOWED_ORIGINS=https://tu-app.vercel.app

DB_HOST=<supabase_host>
DB_NAME=postgres
DB_USER=postgres
DB_PASSWORD=<supabase_password>
DB_PORT=5432

SUPABASE_URL=https://<project>.supabase.co
SUPABASE_KEY=<supabase_anon_key>
SUPABASE_BUCKET=fichas-medicas

MONGO_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/
MONGO_DB_NAME=winnie_audit

REDIS_URL=rediss://<upstash_url>:6379
QR_SECRET_KEY=<secret>
QR_TOKEN_EXPIRATION_SECONDS=30

# SMTP (ver Variables de Entorno — faltan en este ejemplo)
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=<smtp_host>
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=<smtp_user>
EMAIL_HOST_PASSWORD=<smtp_password>
DEFAULT_FROM_EMAIL=Winnie Gym <noreply@winniegym.com>

# Google OAuth — requeridas por core/settings/base.py pero ausentes de backend/.env.example (ver Variables de Entorno)
GOOGLE_CLIENT_ID=<google_client_id>
GOOGLE_CLIENT_SECRET=<google_client_secret>
```

---

### PostgreSQL + Storage — Supabase

Free tier: 500MB de base de datos, 1GB de Storage, sin vencimiento.

**Setup:**
1. Crear proyecto en [supabase.com](https://supabase.com)
2. En **Settings → Database** → copiar connection string para Django
3. En **Storage** → crear bucket `fichas-medicas` con acceso privado
4. Copiar `URL` y `anon key` desde **Settings → API**
5. Configurar las variables en Render

**Integración en Django para fichas médicas:**

```python
# Subir ficha médica al bucket de Supabase
import httpx

def upload_ficha_medica(socio_id: int, file_bytes: bytes, filename: str) -> str:
    url = f"{settings.SUPABASE_URL}/storage/v1/object/fichas-medicas/{socio_id}/{filename}"
    headers = {
        "Authorization": f"Bearer {settings.SUPABASE_KEY}",
        "Content-Type": "application/pdf",
    }
    httpx.put(url, content=file_bytes, headers=headers)
    return f"{settings.SUPABASE_URL}/storage/v1/object/sign/fichas-medicas/{socio_id}/{filename}"
```

Las fichas se guardan con la ruta `fichas-medicas/<socio_id>/<filename>` y se accede via URLs firmadas con tiempo de expiración configurable.

---

### MongoDB — Atlas

Free tier M0: 512MB, sin vencimiento, cluster compartido.

1. Crear cuenta en [mongodb.com/atlas](https://www.mongodb.com/atlas)
2. Crear cluster M0 (Free)
3. Agregar IP de Render a la whitelist (o `0.0.0.0/0` para desarrollo)
4. Copiar connection string → configurar como `MONGO_URI` en Render

---

### Redis — Upstash

Redis serverless. Free tier: 10.000 comandos/día, 256MB. Suficiente para anti-replay QR y channel layer de WebSockets.

1. Crear cuenta en [upstash.com](https://upstash.com)
2. Crear database Redis
3. Copiar la URL TLS (`rediss://...`) → configurar como `REDIS_URL` en Render

---

## Keep-alive — UptimeRobot

Render free tier duerme el servicio tras 15 minutos sin tráfico. UptimeRobot lo mantiene activo con pings cada 5 minutos.

**Setup:**
1. Crear cuenta en [uptimerobot.com](https://uptimerobot.com) (free)
2. Add New Monitor → HTTP(S)
3. URL: `https://tu-app.onrender.com/api/health/`
4. Intervalo: **5 minutos**

Esto también sirve como monitor de uptime — si el backend cae, UptimeRobot notifica por email.

---

## WebSockets en Render Free

Render free tier **corta conexiones WebSocket inactivas a los 90 segundos**. Estrategia de mitigación:

**1. Heartbeat client-side (implementar en `useWebSocket.js`)**

El frontend envía un ping cada 30 segundos para mantener viva la conexión:

```javascript
ws.current.onopen = () => {
  heartbeat.current = setInterval(() => {
    if (ws.current?.readyState === WebSocket.OPEN) {
      ws.current.send(JSON.stringify({ type: 'ping' }))
    }
  }, 30000)
}

ws.current.onclose = () => {
  clearInterval(heartbeat.current)
  // reconexión automática existente...
}
```

**2. Para la demo: abrir el dashboard 2-3 minutos antes**

La conexión WebSocket queda establecida y caliente antes de la presentación. Con el heartbeat activo, no se cae durante la demo.

---

## Diagrama de Infraestructura

```
Browser
  │
  ├─── HTTPS ──────────────────────→ Vercel (React SPA)
  │
  ├─── HTTPS/REST ─────────────────→ Render (Django API :8000)
  │                                       │
  └─── WSS ────────────────────────→     │ (Django Channels)
                                         │
                              ┌──────────┼──────────┐
                              │          │          │
                        Supabase    Upstash    Atlas
                        PG + Storage  Redis    MongoDB
                        fichas médicas

UptimeRobot ──── ping cada 5min ──→ Render /api/health/
```

---

## Checklist de Deploy

- [ ] Cuenta creada en Vercel, Render, Supabase, Atlas, Upstash, UptimeRobot
- [ ] Settings de producción en Django (`core/settings/production.py`)
- [ ] Bucket `fichas-medicas` creado en Supabase Storage (acceso privado)
- [ ] Variables de entorno configuradas en Render y Vercel
- [ ] IP de Render agregada a Atlas whitelist
- [ ] `ALLOWED_HOSTS` y `CORS_ALLOWED_ORIGINS` con las URLs reales
- [ ] Migraciones corridas en producción (`python manage.py migrate`)
- [ ] Superusuario creado en producción
- [ ] UptimeRobot apuntando a `/api/health/`
- [ ] WebSocket heartbeat implementado en `useWebSocket.js`
- [ ] Demo probada end-to-end antes de la presentación
