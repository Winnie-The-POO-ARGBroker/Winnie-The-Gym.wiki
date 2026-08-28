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
| `rol` | CharField (choices) | `administrador` / `recepcionista` / `socio` |
| `google_id` | CharField (unique, nullable) | ID de Google OAuth |
| `foto` | URLField (blank) | URL de foto de perfil — **no es `ImageField`**, no hay upload de archivo |
| `is_profile_complete` | **property computada** (no persiste en DB) | `True` si `hasattr(self, 'socio')` — no es un `BooleanField` |
| `is_active` | BooleanField | Heredado de AbstractUser |
| `is_staff` | BooleanField | Heredado de AbstractUser |
| `date_joined` | DateTimeField | Heredado de AbstractUser |

---

### `Socio` (`apps/members`)

Perfil de gimnasio vinculado 1:1 a un `User` con `rol='socio'`.

| Campo | Tipo Django | Descripción |
|---|---|---|
| `usuario` | OneToOneField(User) | Usuario vinculado (nombre real del campo — no `user`) |
| `numero_socio` | CharField (unique) | Secuencia automática: S-00001, S-00002... (`nextval('socio_numero_seq')`) |
| `nombre` | CharField | Nombre |
| `apellido` | CharField | Apellido |
| `dni` | CharField (unique) | Documento de identidad |
| `telefono` | CharField | Teléfono de contacto |
| `certificado_medico_url` | URLField (blank) | Link al certificado médico |
| `estado` | CharField | `activo` / `suspendido` / `baja` |
| `fecha_baja` | DateField (nullable) | Fecha de baja suave |
| `observaciones` | TextField (blank) | Notas internas |
| `created_at` | DateTimeField (auto_now_add) | Alta del registro |
| `updated_at` | DateTimeField (auto_now) | Última modificación |

> No existen los campos `fecha_nacimiento` ni `genero`.

---

### `PlanMembresia` (`apps/memberships`)

Define los planes de membresía disponibles en el gimnasio.

| Campo | Tipo Django | Descripción |
|---|---|---|
| `nombre` | CharField (unique) | Nombre del plan (ej. "Plan Mensual") |
| `duracion_dias` | PositiveIntegerField | Duración en días |
| `precio` | DecimalField | Precio del plan (validado ≥ 0) |
| `clases_asignadas` | PositiveIntegerField | Clases incluidas por mes |
| `activo` | BooleanField | Si el plan está disponible para asignar |
| `created_at` / `updated_at` | DateTimeField | Timestamps |

> No existe el campo `descripcion`.

---

### `Membresia` (`apps/memberships`)

Membresía de un socio a un plan. El estado se evalúa de forma lazy en cada lectura (no hay cron que marque vencimientos).

| Campo | Tipo Django | Descripción |
|---|---|---|
| `socio` | ForeignKey(Socio) | Socio al que pertenece |
| `plan` | ForeignKey(PlanMembresia) | Plan asignado |
| `fecha_inicio` | DateField | Inicio de la membresía |
| `fecha_fin` | DateField | Fecha de vencimiento |
| `estado` | CharField | `activa` / `vencida` / `suspendida` / `cancelada` / `pendiente_pago` (reservado, nunca escribible vía API) |

> El estado `vencida` se determina comparando `fecha_fin` con `date.today()` al momento de la lectura. No hay campo booleano `is_expired` separado.

---

### `AccessLog` (`apps/access`)

Registro de cada intento de acceso al gimnasio (concedido o denegado). Tiene doble persistencia: los campos básicos en PostgreSQL para FK relations, y el documento completo en MongoDB para auditoría.

| Campo | Tipo Django | Descripción |
|---|---|---|
| `user` | ForeignKey(User, nullable) | Usuario cuyo QR fue escaneado |
| `timestamp` | DateTimeField (auto_now_add) | Momento exacto del intento |
| `access_type` | CharField | `ENTRY` / `EXIT` |
| `status` | CharField | `GRANTED` / `DENIED` |
| `denial_reason` | CharField (nullable) | Motivo de denegación si `status='DENIED'` |
| `qr_jti` | CharField (nullable) | JTI único del token QR usado |
| `scanned_by` | ForeignKey(User, nullable) | Recepcionista o admin que escaneó |

> Los nombres reales son `access_type`/`status`/`scanned_by` — **no** existen campos `granted` ni `validated_by`.

**Valores de `denial_reason`:** `TOKEN_EXPIRED`, `INVALID_SIGNATURE`, `INVALID_TOKEN`, `REPLAY_ATTACK`, `MEMBERSHIP_INACTIVE`, `NO_MEMBERSHIP`, `USER_SUSPENDED`, `UNKNOWN_USER`.

---

### `Clase` (`apps/classes`)

Clase grupal **recurrente semanal** (no una sesión puntual — ver nota en [Módulos del Sistema](Modulos-del-Sistema#appsclasses)).

| Campo | Tipo Django | Descripción |
|---|---|---|
| `nombre` | CharField | Nombre de la clase |
| `categoria` | CharField (choices) | funcional / spinning / crossfit / pilates / yoga / boxeo / hiit |
| `descripcion` | TextField (blank) | Descripción |
| `dia` | CharField (choices) | lunes … domingo |
| `hora` | TimeField | Horario de inicio |
| `duracion_min` | PositiveIntegerField | Duración en minutos |
| `sala` | CharField | Sala asignada |
| `instructor` | CharField | Nombre del instructor |
| `cupo_maximo` | PositiveIntegerField | Cupo de la clase |
| `lista_espera_max` | PositiveIntegerField | Tope de lista de espera |
| `cancelacion_horas` | PositiveIntegerField | Horas mínimas de anticipación para cancelar (no aplicado aún — no hay endpoint de cancelar) |
| `planes_habilitados` | JSONField | Planes que pueden inscribirse |
| `recurrencia` | CharField | Descripción textual de la recurrencia |
| `dias_recurrencia` | JSONField | Días de recurrencia |
| `estado` | CharField (choices) | activa / cancelada / finalizada |
| `created_at` / `updated_at` | DateTimeField | Timestamps |

### `InscripcionClase` (`apps/classes`)

| Campo | Tipo Django | Descripción |
|---|---|---|
| `clase` | ForeignKey(Clase) | Clase a la que pertenece |
| `socio` | ForeignKey(Socio) | Socio inscripto |
| `asistio` | BooleanField | Marca de asistencia |
| `en_espera` | BooleanField | Si quedó en lista de espera al inscribirse |
| `created_at` | DateTimeField (auto_now_add) | Momento de la inscripción |

`unique_together = ('clase', 'socio')`.

---

## Documentos en MongoDB

La colección `access_logs` en MongoDB almacena el log de auditoría completo de cada intento de acceso. La escritura es asíncrona (hilo daemon) para no bloquear la respuesta al recepcionista.

**Esquema del documento (referencial — MongoDB es schemaless):**

```json
{
  "_id": "ObjectId",
  "postgres_access_log_id": 42,
  "timestamp": "2026-08-25T10:30:00.123Z",
  "access_type": "ENTRY",
  "status": "GRANTED",
  "denial_reason": null,
  "user_id": 5,
  "scanned_by_id": 2,
  "qr_jti": "abc123def456"
}
```

> Esquema real tomado de `_async_mongo_log` en `apps/access/views.py` — más simple que lo documentado anteriormente (no incluye `user_email`, `numero_socio`, `membership_estado`, etc., que no se generan hoy).

---

## Secciones pendientes

- [ ] Diagrama entidad-relación (PostgreSQL)
- [ ] Índices y decisiones de performance
- [ ] Estrategia de migraciones y convenciones de naming
