<h1 align="center">🔒 Variables de Entorno</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Backend-Django-092E20?style=for-the-badge&logo=django" />
  <img src="https://img.shields.io/badge/Config-dotenv-yellow?style=for-the-badge" />
</p>

> ⚠️ El archivo `.env` **nunca** se commitea al repositorio. Solo existe `backend/.env.example` (y `frontend/.env.example`) con valores de ejemplo. El `.env` real vive en `backend/.env` y es consumido por Docker Compose vía `env_file`. Para obtener los valores reales del entorno de desarrollo del equipo, consultar a Rodrigo o Magali.

---

## 📋 Referencia Completa

> Actualizada contra `backend/.env.example` real (2026-08-28). La variable `DEBUG` **no existe** en el `.env.example` del proyecto — no la agregues salvo que sea necesario para un caso puntual.

### 🔑 Django Core

| Variable | Ejemplo | Requerida | Descripción |
|---|---|:---:|---|
| `SECRET_KEY` | `your-secret-key-here-change-in-production` | ✅ | Clave secreta de Django. En producción debe ser larga y aleatoria. Nunca la compartas. |
| `ALLOWED_HOSTS` | `localhost,127.0.0.1,backend` | ✅ | Hosts permitidos, separados por comas. En producción: el dominio real. |

> `DJANGO_SETTINGS_MODULE` **no se define en `.env`** — se inyecta directamente en `docker-compose.yml` (`environment: - DJANGO_SETTINGS_MODULE=core.settings.development`), y el paquete real es `core.settings.*` (no `config.settings.*`).

### 🐘 PostgreSQL

| Variable | Ejemplo | Requerida | Descripción |
|---|---|:---:|---|
| `DB_NAME` | `winnie_gym_db` | ✅ | Nombre de la base de datos |
| `DB_USER` | `postgres` | ✅ | Usuario de PostgreSQL |
| `DB_PASSWORD` | `postgres` | ✅ | Contraseña del usuario de PostgreSQL |
| `DB_HOST` | `db` | ✅ | Host de la DB. En Docker: nombre del servicio (`db`). En local: `localhost` |
| `DB_PORT` | `5432` | ✅ | Puerto de PostgreSQL. Default: `5432` |

### 📨 Redis

| Variable | Ejemplo | Requerida | Descripción |
|---|---|:---:|---|
| `REDIS_HOST` | `redis` | ✅ | Host de Redis. En Docker: nombre del servicio (`redis`). En local: `localhost` |
| `REDIS_PORT` | `6379` | ✅ | Puerto de Redis. Default: `6379` |

### 🍃 MongoDB

| Variable | Ejemplo | Requerida | Descripción |
|---|---|:---:|---|
| `MONGO_URI` | `mongodb://admin:admin@mongo:27017/` | ✅ | URI de conexión a MongoDB (incluye credenciales) |
| `MONGO_DB_NAME` | `winnie_gym_logs` | ✅ | Nombre de la base de datos en MongoDB |
| `MONGO_USER` | `admin` | ✅ | Usuario de MongoDB — **tiene valor por defecto en `.env.example`** (`admin`), no viene vacío |
| `MONGO_PASSWORD` | `admin` | ✅ | Contraseña de MongoDB — ídem, viene con default `admin` en el ejemplo (cambiar en producción) |

### 🌐 CORS y Red

| Variable | Ejemplo | Requerida | Descripción |
|---|---|:---:|---|
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5173,http://frontend:5173` | ✅ | Orígenes permitidos para CORS, separados por comas. En producción: el dominio del frontend. |

### 📧 SMTP / Email

| Variable | Ejemplo | Requerida | Descripción |
|---|---|:---:|---|
| `EMAIL_BACKEND` | `django.core.mail.backends.smtp.EmailBackend` | ✅ | Backend de envío de mails de Django |
| `EMAIL_HOST` | `smtp.gmail.com` | ✅ | Servidor SMTP |
| `EMAIL_PORT` | `587` | ✅ | Puerto SMTP |
| `EMAIL_USE_TLS` | `True` | ✅ | Usar TLS |
| `EMAIL_HOST_USER` | `tu_correo@gmail.com` | ✅ | Usuario/cuenta SMTP |
| `EMAIL_HOST_PASSWORD` | `tu_app_password` | ✅ | Contraseña/app password SMTP |
| `DEFAULT_FROM_EMAIL` | `Winnie Gym <noreply@winniegym.com>` | ✅ | Remitente por defecto de las notificaciones |

### 🔳 QR Dinámico

| Variable | Ejemplo | Requerida | Descripción |
|---|---|:---:|---|
| `QR_SECRET_KEY` | generar con `python -c "import secrets; print(secrets.token_hex(32))"` | ✅ | Clave HMAC para firmar los tokens QR dinámicos |
| `QR_TOKEN_EXPIRATION_SECONDS` | `30` | ✅ | TTL del token QR en segundos |

### 🔐 Google OAuth — gap detectado

`core/settings/base.py` (líneas 121-122) requiere `GOOGLE_CLIENT_ID` y `GOOGLE_CLIENT_SECRET` vía `config('GOOGLE_CLIENT_ID')` / `config('GOOGLE_CLIENT_SECRET')` (django-decouple), pero **ninguna de las dos está en `backend/.env.example`**. Del lado frontend, `VITE_GOOGLE_CLIENT_ID` es requerida por `main.jsx` pero tampoco está en `frontend/.env.example` (solo existe `VITE_API_URL`). Esto es un gap real del repo, no solo de la wiki — cualquiera que clone el proyecto desde cero y siga `.env.example` al pie de la letra **no podrá levantar el login con Google** sin que alguien del equipo le pase estos tres valores manualmente.

| Variable | Dónde se usa | En `.env.example` |
|---|---|:---:|
| `GOOGLE_CLIENT_ID` | `backend/core/settings/base.py` | ❌ falta |
| `GOOGLE_CLIENT_SECRET` | `backend/core/settings/base.py` | ❌ falta |
| `VITE_GOOGLE_CLIENT_ID` | `frontend/src/main.jsx` | ❌ falta |

---

## 📄 Archivo `.env.example` real (`backend/.env.example`)

```env
SECRET_KEY=your-secret-key-here-change-in-production
DB_NAME=winnie_gym_db
DB_USER=postgres
DB_PASSWORD=postgres
DB_HOST=db
DB_PORT=5432
REDIS_HOST=redis
REDIS_PORT=6379
ALLOWED_HOSTS=localhost,127.0.0.1,backend
CORS_ALLOWED_ORIGINS=http://localhost:5173,http://frontend:5173
MONGO_URI=mongodb://admin:admin@mongo:27017/
MONGO_DB_NAME=winnie_gym_logs
MONGO_USER=admin
MONGO_PASSWORD=admin

# SMTP Email Configuration
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=tu_correo@gmail.com
EMAIL_HOST_PASSWORD=tu_app_password
DEFAULT_FROM_EMAIL=Winnie Gym <noreply@winniegym.com>

# Dynamic QR Settings
QR_SECRET_KEY=REPLACE_WITH_OUTPUT_OF: python -c "import secrets; print(secrets.token_hex(32))"
QR_TOKEN_EXPIRATION_SECONDS=30
```

`frontend/.env.example`:

```env
VITE_API_URL=http://localhost:8000/api
```

---

## ⚠️ Consideraciones de Seguridad

1. **`SECRET_KEY`**: En desarrollo se puede usar cualquier valor. En producción debe generarse con:
   ```bash
   python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
   ```

2. **MongoDB**: el `.env.example` ya trae `MONGO_USER=admin` / `MONGO_PASSWORD=admin` por defecto — **cambiar en producción**, no dejar las credenciales de ejemplo.

3. **`QR_SECRET_KEY`**: nunca reutilizar el valor placeholder del ejemplo — generar uno propio por ambiente con el comando indicado.

4. **`.env` en `.gitignore`**: Verificar que esté listado. Si por error se commitea, rotar todas las credenciales inmediatamente.

---

## 🐳 Variables en Docker Compose

El `.env` real vive en `backend/.env` y se pasa al contenedor `backend` vía `env_file` (no `environment:` inline). `DJANGO_SETTINGS_MODULE` se inyecta aparte, directo en `docker-compose.yml`:

```yaml
# docker-compose.yml (real)
services:
  db:
    environment:
      POSTGRES_DB: ${DB_NAME:-winnie_gym_db}
      POSTGRES_USER: ${DB_USER:-postgres}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-postgres}

  mongo:
    environment:
      MONGO_INITDB_ROOT_USERNAME: ${MONGO_USER:-admin}
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_PASSWORD:-admin}
      MONGO_INITDB_DATABASE: ${MONGO_DB_NAME:-winnie_gym_logs}

  backend:
    env_file:
      - ./backend/.env
    environment:
      - DJANGO_SETTINGS_MODULE=core.settings.development

  frontend:
    environment:
      - VITE_API_URL=/api
```

> Dentro de la red de Docker Compose los servicios se resuelven por **nombre de servicio** (`db`, `redis`, `mongo`), no por `localhost` — por eso `DB_HOST=db` y no `DB_HOST=localhost` en `.env.example`.
