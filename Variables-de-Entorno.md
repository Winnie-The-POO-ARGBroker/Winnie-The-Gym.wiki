<h1 align="center">🔒 Variables de Entorno</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Backend-Django-092E20?style=for-the-badge&logo=django" />
  <img src="https://img.shields.io/badge/Config-dotenv-yellow?style=for-the-badge" />
</p>

> ⚠️ El archivo `.env` **nunca** se commitea al repositorio. Solo existe `.env.example` con valores de ejemplo. Para obtener los valores reales del entorno de desarrollo del equipo, consultar a Rodrigo o Magali.

---

## 📋 Referencia Completa

### 🔑 Django Core

| Variable | Ejemplo | Requerida | Descripción |
|---|---|:---:|---|
| `SECRET_KEY` | `django-insecure-xxxx...` | ✅ | Clave secreta de Django. En producción debe ser larga y aleatoria. Nunca la compartas. |
| `DJANGO_SETTINGS_MODULE` | `config.settings.development` | ✅ | Módulo de settings a usar. Opciones: `development`, `production` |
| `ALLOWED_HOSTS` | `localhost,127.0.0.1` | ✅ | Hosts permitidos, separados por comas. En producción: el dominio real. |
| `DEBUG` | `True` | ⚠️ | Solo `True` en desarrollo. **Nunca** `True` en producción. |

### 🐘 PostgreSQL

| Variable | Ejemplo | Requerida | Descripción |
|---|---|:---:|---|
| `DB_NAME` | `winnie_gym` | ✅ | Nombre de la base de datos |
| `DB_USER` | `winnie` | ✅ | Usuario de PostgreSQL |
| `DB_PASSWORD` | `winnie_pass` | ✅ | Contraseña del usuario de PostgreSQL |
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
| `MONGO_URI` | `mongodb://mongo:27017` | ✅ | URI de conexión a MongoDB |
| `MONGO_DB_NAME` | `winnie_audit` | ✅ | Nombre de la base de datos en MongoDB |
| `MONGO_USER` | _(vacío en dev)_ | ❌ | Usuario de MongoDB. Requerido en producción. |
| `MONGO_PASSWORD` | _(vacío en dev)_ | ❌ | Contraseña de MongoDB. Requerido en producción. |

### 🌐 CORS y Red

| Variable | Ejemplo | Requerida | Descripción |
|---|---|:---:|---|
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5173` | ✅ | Orígenes permitidos para CORS. En producción: el dominio del frontend. Sin trailing slash. |

---

## 📄 Archivo `.env.example`

Este es el template que sí se commitea al repo:

```env
# ==============================
# DJANGO CORE
# ==============================
SECRET_KEY=change-me-in-production
DJANGO_SETTINGS_MODULE=config.settings.development
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

# ==============================
# POSTGRESQL
# ==============================
DB_NAME=winnie_gym
DB_USER=winnie
DB_PASSWORD=winnie_pass
DB_HOST=db
DB_PORT=5432

# ==============================
# REDIS
# ==============================
REDIS_HOST=redis
REDIS_PORT=6379

# ==============================
# MONGODB
# ==============================
MONGO_URI=mongodb://mongo:27017
MONGO_DB_NAME=winnie_audit
MONGO_USER=
MONGO_PASSWORD=

# ==============================
# CORS
# ==============================
CORS_ALLOWED_ORIGINS=http://localhost:5173
```

---

## ⚠️ Consideraciones de Seguridad

1. **`SECRET_KEY`**: En desarrollo se puede usar cualquier valor. En producción debe generarse con:
   ```bash
   python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
   ```

2. **`DEBUG=True`**: Nunca en producción. Con DEBUG activo, Django muestra trazas completas de error en el browser — incluyendo variables de entorno y código fuente.

3. **MongoDB en producción**: Siempre con usuario y contraseña. La URI completa con auth sería:
   ```
   MONGO_URI=mongodb://usuario:contraseña@host:27017
   ```

4. **`.env` en `.gitignore`**: Verificar que esté listado. Si por error se commitea, rotar todas las credenciales inmediatamente.

---

## 🐳 Variables en Docker Compose

Las variables del `.env` son consumidas por el `docker-compose.yml` y pasadas a los contenedores:

```yaml
# docker-compose.yml (fragmento)
services:
  backend:
    env_file:
      - .env
    environment:
      - DB_HOST=db        # Override: en Docker el host es el nombre del servicio
      - REDIS_HOST=redis
      - MONGO_URI=mongodb://mongo:27017
```

> ⚠️ Los valores de `DB_HOST`, `REDIS_HOST` y `MONGO_URI` usan los **nombres de los servicios de Docker** (`db`, `redis`, `mongo`), no `localhost`. Esto es porque dentro de la red de Docker Compose, los servicios se comunican por nombre.
