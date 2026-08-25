<h1 align="center">Base de Datos</h1>

<p align="center">
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
</p>

---

## Motores de Base de Datos

| Motor | Versión | Uso |
|---|---|---|
| **PostgreSQL** | 16 | Datos transaccionales: usuarios, socios, membresías, accesos |
| **MongoDB** | 7 | Logs de auditoría QR (esquema flexible, alto volumen, escritura asíncrona) |
| **Redis** | 7 | Anti-replay de tokens QR (SET NX atómico) · Channel layer para WebSockets (no persiste datos de negocio) |

Ver [Arquitectura del Sistema](Arquitectura-del-Sistema) para más contexto sobre las decisiones de diseño.

---

## Modelos en PostgreSQL

Todos los modelos Django a continuación viven en PostgreSQL. Las migraciones se generan con `python manage.py makemigrations` y se aplican con `python manage.py migrate`.

---

### `User` (`apps/users`)

Extiende `AbstractUser`. El campo `email` es el `USERNAME_FIELD`.

| Campo | Tipo Django | Descripción |
|---|---|---|
| `email` | EmailField (unique) | Identificador principal de login |
| `rol` | CharField | `administrador` / `recepcionista` / `socio` |
| `google_id` | CharField (nullable) | ID de Google OAuth (nullable) |
| `foto` | ImageField (nullable) | Foto de perfil (nullable) |
| `is_profile_complete` | BooleanField | `False` hasta completar onboarding |
| `is_active` | BooleanField | Heredado de AbstractUser |
| `is_staff` | BooleanField | Heredado de AbstractUser |
| `date_joined` | DateTimeField | Heredado de AbstractUser |

---

### `Socio` (`apps/members`)

Perfil de gimnasio vinculado 1:1 a un `User` con `rol='socio'`.

| Campo | Tipo Django | Descripción |
|---|---|---|
| `user` | OneToOneField(User) | Usuario vinculado |
| `numero_socio` | CharField (unique) | Secuencia automática: S-00001, S-00002... |
| `nombre` | CharField | Nombre |
| `apellido` | CharField | Apellido |
| `dni` | CharField | Documento de identidad |
| `telefono` | CharField | Teléfono de contacto |
| `fecha_nacimiento` | DateField | Fecha de nacimiento |
| `genero` | CharField | Género |
| `estado` | CharField | `activo` / `suspendido` / `baja` |
| `fecha_baja` | DateField (nullable) | Fecha de baja suave |
| `updated_at` | DateTimeField (auto_now) | Última modificación |
| `observaciones` | TextField (nullable) | Notas internas |

---

### `PlanMembresia` (`apps/memberships`)

Define los planes de membresía disponibles en el gimnasio.

| Campo | Tipo Django | Descripción |
|---|---|---|
| `nombre` | CharField | Nombre del plan (ej. "Plan Mensual") |
| `duracion_dias` | IntegerField | Duración en días |
| `precio` | DecimalField | Precio del plan |
| `descripcion` | TextField | Descripción del plan |
| `clases_asignadas` | IntegerField | Clases incluidas por mes |
| `activo` | BooleanField | Si el plan está disponible para asignar |

---

### `Membresia` (`apps/memberships`)

Membresía de un socio a un plan. El estado se evalúa de forma lazy en cada lectura (no hay cron que marque vencimientos).

| Campo | Tipo Django | Descripción |
|---|---|---|
| `socio` | ForeignKey(Socio) | Socio al que pertenece |
| `plan` | ForeignKey(PlanMembresia) | Plan asignado |
| `fecha_inicio` | DateField | Inicio de la membresía |
| `fecha_fin` | DateField | Fecha de vencimiento |
| `estado` | CharField | `activa` / `vencida` / `suspendida` / `cancelada` |

> El estado `vencida` se determina comparando `fecha_fin` con `date.today()` al momento de la lectura. No hay campo booleano `is_expired` separado.

---

### `AccessLog` (`apps/access`)

Registro de cada intento de acceso al gimnasio (concedido o denegado). Tiene doble persistencia: los campos básicos en PostgreSQL para FK relations, y el documento completo en MongoDB para auditoría.

| Campo | Tipo Django | Descripción |
|---|---|---|
| `user` | ForeignKey(User) | Usuario que intentó el acceso |
| `timestamp` | DateTimeField (auto_now_add) | Momento exacto del intento |
| `granted` | BooleanField | `True` si el acceso fue concedido |
| `denial_reason` | CharField (nullable) | Motivo de denegación si `granted=False` |
| `qr_jti` | CharField | JTI único del token QR usado |
| `validated_by` | ForeignKey(User, nullable) | Recepcionista o admin que escaneó |

**Valores de `denial_reason`:** `token_expired`, `token_invalid`, `token_replayed`, `socio_inactive`, `membership_expired`, `membership_not_found`.

---

## Documentos en MongoDB

La colección `access_logs` en MongoDB almacena el log de auditoría completo de cada intento de acceso. La escritura es asíncrona (hilo daemon) para no bloquear la respuesta al recepcionista.

**Esquema del documento (referencial — MongoDB es schemaless):**

```json
{
  "_id": "ObjectId",
  "pg_access_log_id": 42,
  "user_id": 5,
  "user_email": "socio@ejemplo.com",
  "numero_socio": "S-00003",
  "timestamp": "2026-08-25T10:30:00.123Z",
  "granted": true,
  "denial_reason": null,
  "qr_jti": "abc123def456",
  "validated_by_id": 2,
  "validated_by_email": "recep@gimnasio.com",
  "membership_estado": "activa",
  "membership_plan": "Plan Mensual"
}
```

---

## Secciones pendientes

- [ ] Diagrama entidad-relación (PostgreSQL)
- [ ] Índices y decisiones de performance
- [ ] Estrategia de migraciones y convenciones de naming
