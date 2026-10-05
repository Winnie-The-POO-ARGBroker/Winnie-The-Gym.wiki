<h1 align="center">🚀 Guía de Setup</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Docker-Requerido-2496ED?style=for-the-badge&logo=docker" />
  <img src="https://img.shields.io/badge/Docker%20Compose-5%20servicios-2496ED?style=for-the-badge" />
</p>

---

## 📋 Prerrequisitos

Antes de empezar, asegurate de tener instalado:

| Herramienta | Versión mínima | Cómo verificar |
|---|---|---|
| Git | 2.x | `git --version` |
| Docker | 24.x | `docker --version` |
| Docker Compose | 2.x (plugin) | `docker compose version` |

> ⚠️ En macOS usá **Docker Desktop**. En Linux, instalá el Docker Engine + el plugin compose. En Windows, Docker Desktop con WSL2.

---

## ⚡ Setup Rápido (para el equipo)

```bash
# 1. Clonar el repositorio
git clone https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym.git
cd Winnie-The-Gym

# 2. Configurar variables de entorno (el .env real vive en backend/, no en la raíz)
cp backend/.env.example backend/.env
# Editar backend/.env con los valores del equipo (pedir a Rodrigo o Magali)
# Falta agregar GOOGLE_CLIENT_ID y GOOGLE_CLIENT_SECRET manualmente — no están en .env.example (ver Variables de Entorno)

# 3. Levantar todos los servicios
docker compose up

# Esperar a que todos los servicios estén healthy.
# El backend tarda ~30 segundos la primera vez.
```

Cuando veas esto, todo está listo:

```
winnie-backend  | Django version 5.0.6, using settings '...'
winnie-backend  | Starting ASGI/Channels development server at http://0.0.0.0:8000/
winnie-frontend | VITE v5.x.x  ready in XXX ms
winnie-frontend | ➜  Local:   http://localhost:5173/
```

---

## 🐳 Servicios de Docker

| Servicio | Imagen | Puerto local | Descripción |
|---|---|---|---|
| `db` | `postgres:16-alpine` | `5432` | Base de datos principal |
| `redis` | `redis:7-alpine` | `6379` | Channel layer para WebSockets |
| `mongo` | `mongo:7` | `27017` | Logs de auditoría y QR |
| `backend` | `python:3.12-slim` | `8000` | API Django REST + Channels |
| `frontend` | `node:20-alpine` | `5173` | App React con Vite (HMR) |

---

## 🔒 Variables de Entorno

Necesitás un archivo `backend/.env` (no en la raíz del proyecto). Ver la página [Variables de Entorno](Variables-de-Entorno) para la referencia completa de cada variable — incluye el bloque SMTP y QR que falta acá abajo, y el gap de `GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET`.

Estructura real de `backend/.env.example`:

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

> ⚠️ **Nunca** commitees `backend/.env` con valores reales — está en `.gitignore`. Solo se commitea `backend/.env.example`. `DJANGO_SETTINGS_MODULE` **no** va en `.env` — se inyecta directo en `docker-compose.yml`.

---

## 🛠️ Comandos Útiles

### Levantar y detener servicios

```bash
# Levantar en foreground (ver logs)
docker compose up

# Levantar en background
docker compose up -d

# Ver logs de un servicio específico
docker compose logs -f backend
docker compose logs -f frontend

# Detener todos los servicios
docker compose down

# Detener y eliminar volúmenes (⚠️ borra la DB)
docker compose down -v
```

### Django — gestión del backend

```bash
# Correr migraciones
docker compose exec backend python manage.py migrate

# Crear superusuario (Admin)
docker compose exec backend python manage.py createsuperuser

# Abrir shell de Django
docker compose exec backend python manage.py shell

# Cargar datos de ejemplo (fixtures)
docker compose exec backend python manage.py loaddata fixtures/initial_data.json
```

### Datos de demo — seed_demo_users

El comando `seed_data` crea 6 usuarios de demo con credenciales conocidas, listos para usar sin configuración adicional:

```bash
docker compose exec backend python manage.py seed_data
```

**Usuarios creados:**

| Usuario | Email | Password | Rol | Estado |
|---|---|---|---|---|
| Admin | `admin@winniegym.com` | `admin1234` | administrador | activo |
| Recepcionista | `recepcion@winniegym.com` | `recep1234` | recepcionista | activo |
| Socio 1 | `socio1@winniegym.com` | `socio1234` | socio | activo, perfil completo |
| Socio 2 | `socio2@winniegym.com` | `socio1234` | socio | activo, perfil completo |
| Socio 3 | `socio3@winniegym.com` | `socio1234` | socio | activo, perfil completo |
| Socio Pendiente | `socio.pendiente@winniegym.com` | `socio1234` | socio | `is_profile_complete=False` |

> El usuario `socio.pendiente` sirve para probar el flujo de completar perfil (`/completar-perfil`) y el guard `CompleteProfileRoute`. Al loguearse, es redirigido a esa pantalla en lugar del dashboard.

### Base de datos

```bash
# Conectar al PostgreSQL
docker compose exec db psql -U winnie -d winnie_gym

# Hacer backup
docker compose exec db pg_dump -U winnie winnie_gym > backup.sql

# Conectar a MongoDB
docker compose exec mongo mongosh winnie_audit
```

### Frontend

```bash
# Instalar nuevas dependencias (se aplican en el siguiente up)
docker compose exec frontend npm install nombre-paquete

# Correr en modo local (sin Docker, para desarrollo frontend puro)
cd frontend
npm install
npm run dev
```

---

## 🔄 Reconstruir Imágenes

Si cambiaste dependencias (`requirements.txt` o `package.json`), necesitás reconstruir:

```bash
# Reconstruir solo el backend
docker compose build backend

# Reconstruir todo
docker compose build

# Reconstruir y levantar en un paso
docker compose up --build
```

---

## ✅ Verificar que Todo Funciona

Después de `docker compose up`, verificar:

```bash
# 1. Health check de la API
curl http://localhost:8000/api/health/
# Respuesta esperada: {"status": "ok", "service": "winnie-the-gym-api", "version": "0.1.0"}

# 2. Django Admin
# Abrir en el browser: http://localhost:8000/admin

# 3. Frontend
# Abrir en el browser: http://localhost:5173
```

---

## 🐛 Problemas Comunes

<details>
<summary>El backend falla al iniciar con "could not connect to server"</summary>

El backend arrancó antes de que PostgreSQL estuviera listo. Esto no debería pasar porque hay healthchecks configurados, pero si ocurre:

```bash
docker compose down
docker compose up
```

Si persiste, verificar que el servicio `db` esté healthy:

```bash
docker compose ps
```

</details>

<details>
<summary>Error de CORS en el browser</summary>

Verificar que `CORS_ALLOWED_ORIGINS` en el `.env` incluya exactamente `http://localhost:5173` (sin trailing slash).

</details>

<details>
<summary>Puerto ya en uso</summary>

Si algún puerto ya está ocupado (5432, 6379, 27017, 8000, 5173), detener el proceso que lo usa o cambiar el puerto en el `docker-compose.yml` (solo el puerto del host, no el del contenedor).

```bash
# Ver qué usa el puerto 8000 en macOS/Linux
lsof -i :8000
```

</details>

<details>
<summary>Los cambios en el backend no se reflejan</summary>

El backend de Django tiene auto-reload por defecto. Si no recarga, verificar que el archivo se guardó y que el volumen esté montado correctamente en el `docker-compose.yml`.

</details>

---

## 🌐 URLs de Acceso

| Servicio | URL |
|---|---|
| Frontend (App React) | http://localhost:5173 |
| Backend API | http://localhost:8000/api/ |
| Django Admin | http://localhost:8000/admin |
| Health Check | http://localhost:8000/api/health/ |
