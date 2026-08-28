<h1 align="center">📱 Sistema QR de Acceso</h1>

<p align="center">
  <img src="https://img.shields.io/badge/App-apps.access-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Validación-menos%20de%202%20seg-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Logs-MongoDB-4EA94B?style=for-the-badge&logo=mongodb" />
</p>

---

## 🎯 Objetivo

El sistema QR de acceso permite controlar el ingreso físico al gimnasio de forma rápida y segura. Cada socio tiene un **código QR dinámico** en su app que el recepcionista escanea para validar su acceso. La validación completa (verificación de membresía + registro de entrada) ocurre en **menos de 2 segundos**.

---

## 🔑 Concepto: QR Dinámico

A diferencia de un QR estático (un código fijo que siempre es el mismo), el QR de Winnie The Gym es **dinámico**:

- Contiene un **token firmado con HMAC-SHA256** (no JWT — implementación custom en `apps/access/utils.py`), TTL configurable vía `QR_TOKEN_EXPIRATION_SECONDS` (default 30 segundos)
- El token expira y se renueva
- Protección anti-replay: cada token tiene un `jti` único que se consume atómicamente en Redis (`cache.add`) — si se reutiliza, se rechaza con `REPLAY_ATTACK`

Esto previene el fraude de compartir capturas de pantalla del QR entre socios.

```
QR estático (❌ inseguro):
  ┌─────────────────┐
  │  member_id=123  │  ← siempre igual, se puede compartir fácilmente
  └─────────────────┘

QR dinámico (✅ real, HMAC-SHA256 — no JWT):
  ┌──────────────────────────────────────────────────────────┐
  │  eyJ1c2VyX2lkIjoxMjMsImp0aSI6Ii4uLiJ9.<firma_hmac_b64>    │
  └──────────────────────────────────────────────────────────┘
    ↑ payload_base64url.signature_base64url — firmado con QR_SECRET_KEY
```

---

## 🔄 Flujo Completo de Acceso

### Generación del QR (en la app del socio)

```
1. Socio abre su app → navega a "Mi Credencial"

2. Frontend llama:
   GET /api/access/qr/generate/
   Authorization: Bearer <jwt_del_usuario>
   (permiso: IsAuthenticated)

3. Backend genera un token QR (generate_dynamic_qr_token, apps/access/utils.py):
   payload = {
     "user_id": 123,
     "jti": "<uuid4>",
     "iat": ahora,
     "exp": ahora + QR_TOKEN_EXPIRATION_SECONDS (default 30s)
   }
   → payload_b64.signature_b64 (HMAC-SHA256 con QR_SECRET_KEY)

4. Backend responde: { "qr_token": "...", "expires_in": 30, "expires_at": ..., "jti": "..." }
   → Frontend renderiza el QR (nota: en el frontend actual esta llamada real todavía
     no está conectada — CredencialDigitalPage opera en modo mock, ver #27)

5. El QR se refresca antes de que expire (implementación real: countdown en frontend)
```

### Validación del QR (en el terminal del recepcionista)

```
1. Recepcionista abre el terminal QR
   → Pantalla de escaneo (o input manual)

2. Socio muestra el QR en su teléfono

3. Terminal obtiene el qr_token

4. Frontend envía:
   POST /api/access/qr/scan/
   { "qr_token": "...", "access_type": "ENTRY" }
   Authorization: Bearer <jwt_del_recepcionista>
   (permiso: IsReceptionistOrAdmin)

5. Backend ejecuta la cadena de validación (ScanQRView, apps/access/views.py):

   a. ✅ Verificar firma HMAC del token
      → si inválida → DENIED, denial_reason="INVALID_SIGNATURE"

   b. ✅ Verificar que el token no expiró
      → si expirado → DENIED, denial_reason="TOKEN_EXPIRED"

   c. ✅ Consumir jti atómicamente (anti-replay, Redis cache.add)
      → si ya fue usado → DENIED, denial_reason="REPLAY_ATTACK"

   d. ✅ Resolver user_id del payload → buscar User
      → si no existe → DENIED, denial_reason="UNKNOWN_USER"

   e. ✅ Verificar que el usuario está activo (is_active)
      → si no → DENIED, denial_reason="USER_SUSPENDED"

   f. ✅ Verificar membresía activa (has_active_membership())
      → si no → DENIED, denial_reason="MEMBERSHIP_INACTIVE"

   g. ✅ Todo OK → GRANTED

   > No hay verificación de certificado médico — ese campo (`certificado_medico_url`)
   > no tiene lógica de vencimiento implementada.

6. Backend registra el evento en AccessLog (PostgreSQL, síncrono) + MongoDB (asíncrono, hilo daemon) — siempre, sea GRANTED o DENIED

7. Publicación de evento de aforo en Redis/WebSocket: **diseñado, no implementado** — ver [WebSockets y Aforo](WebSockets-y-Aforo)

8. Backend responde:
   { "status": "GRANTED", "message": "Acceso permitido", "denial_reason": null, "access_log": {...} }
   o
   { "status": "DENIED", "message": "Acceso denegado: MEMBERSHIP_INACTIVE", "denial_reason": "MEMBERSHIP_INACTIVE", "access_log": {...} }

9. Terminal muestra resultado visual (actualmente simulado — `AccesoTerminal.jsx` no está conectado a este endpoint real, ver #28):
   → Verde si GRANTED
   → Rojo/amarillo si DENIED
```

---

## 🏗️ Implementación Técnica

> El código de esta sección es el **real** (`apps/access/utils.py` y `apps/access/views.py`), no un JWT — es una implementación custom con `hmac` + `base64url`.

### Generación del QR Token

```python
# apps/access/utils.py

def generate_dynamic_qr_token(user) -> dict:
    """
    Genera un token QR dinámico firmado con HMAC-SHA256 (TTL default 30s).
    Omite PII (email) del payload expuesto en el código QR.
    """
    secret = settings.QR_SECRET_KEY.encode('utf-8')
    ttl = getattr(settings, 'QR_TOKEN_EXPIRATION_SECONDS', 30)
    now = int(time.time())
    jti = str(uuid.uuid4())

    payload = {'user_id': user.id, 'jti': jti, 'iat': now, 'exp': now + ttl}
    payload_b64 = _base64url_encode(json.dumps(payload, separators=(',', ':')).encode())
    signature = hmac.new(secret, payload_b64.encode('utf-8'), hashlib.sha256).digest()
    signature_b64 = _base64url_encode(signature)

    return {
        'qr_token': f"{payload_b64}.{signature_b64}",
        'expires_in': ttl,
        'expires_at': payload['exp'],
        'jti': jti,
    }
```

### Validación del QR Token (con anti-replay atómico)

```python
# apps/access/utils.py

def verify_and_consume_token(jti: str, ttl: int = None) -> tuple[bool, str | None]:
    """cache.add() = SET NX en Redis. Evita condición de carrera TOCTOU."""
    cache_key = f"qr_used:{jti}"
    try:
        is_first_use = cache.add(cache_key, True, ttl)
        if not is_first_use:
            return False, 'REPLAY_ATTACK'
        return True, None
    except Exception:
        # Fail-open degradado: si Redis cae, permite el paso (con warning en logs)
        return True, "REDIS_UNAVAILABLE"


def verify_dynamic_qr_token(qr_token_str: str, consume: bool = True) -> tuple[bool, str | None, dict | None]:
    """Verifica firma HMAC, expiración y (opcionalmente) consume el jti anti-replay."""
    payload_b64, signature_b64 = qr_token_str.rsplit('.', 1)
    secret = settings.QR_SECRET_KEY.encode('utf-8')

    expected_sig = hmac.new(secret, payload_b64.encode('utf-8'), hashlib.sha256).digest()
    if not hmac.compare_digest(expected_sig, _base64url_decode(signature_b64)):
        return False, 'INVALID_SIGNATURE', None

    payload = json.loads(_base64url_decode(payload_b64))
    if int(time.time()) > payload.get('exp', 0):
        return False, 'TOKEN_EXPIRED', payload

    if consume:
        is_valid_use, replay_error = verify_and_consume_token(payload.get('jti'))
        if not is_valid_use:
            return False, replay_error, payload

    return True, None, payload
```

### Registro en MongoDB (asíncrono)

```python
# apps/access/views.py (fragmento real de ScanQRView.post)

def _async_mongo_log(payload: dict):
    """Corre en un Thread daemon para no bloquear la respuesta HTTP si Mongo tiene latencia."""
    log_qr_event(payload)  # core/mongodb.py

# dentro de ScanQRView.post, tras crear el AccessLog:
mongo_payload = {
    "postgres_access_log_id": access_log.id,
    "timestamp": timezone.now().isoformat(),
    "access_type": access_type,
    "status": access_status,
    "denial_reason": denial_reason,
    "user_id": user_obj.id if user_obj else None,
    "scanned_by_id": scanned_by_user.id if scanned_by_user else None,
    "qr_jti": jti,
}
Thread(target=_async_mongo_log, args=(mongo_payload,), daemon=True).start()
```

> No existe un archivo `apps/access/mongo_logger.py` separado — la lógica vive inline en `views.py` + `core/mongodb.py` (`log_qr_event`, `get_mongo_db`).

---

## 📊 Logs de Auditoría en MongoDB

Cada evento de acceso (GRANTED o DENIED) se registra en MongoDB con el siguiente esquema real (`_async_mongo_log`, `apps/access/views.py`):

```json
{
  "_id": "ObjectId(...)",
  "postgres_access_log_id": 42,
  "timestamp": "2026-08-25T10:30:00.123Z",
  "access_type": "ENTRY",
  "status": "GRANTED",
  "denial_reason": null,
  "user_id": 5,
  "scanned_by_id": 2,
  "qr_jti": "abc123"
}
```

```json
{
  "_id": "ObjectId(...)",
  "postgres_access_log_id": 43,
  "timestamp": "2026-08-25T10:31:00.456Z",
  "access_type": "ENTRY",
  "status": "DENIED",
  "denial_reason": "MEMBERSHIP_INACTIVE",
  "user_id": 8,
  "scanned_by_id": 2,
  "qr_jti": "def456"
}
```

**¿Por qué MongoDB para los logs?**

- Alto volumen de escritura (múltiples accesos por hora)
- Esquema flexible (el payload puede evolucionar sin migraciones)
- No necesita joins ni transacciones ACID
- Queries de análisis de logs son más simples con documentos

---

## ⚡ Publicación de Eventos para el Aforo (diseñado — no implementado)

> ⚠️ Esta sección es **diseño propuesto**. `ScanQRView` real no publica nada en Redis ni llama a ningún `channel_layer.group_send()` — solo escribe en `AccessLog` + MongoDB. Ver el banner de estado en [WebSockets y Aforo](WebSockets-y-Aforo).

La idea es que, después de una validación GRANTED, el backend publique un mensaje en Redis que los consumers de Django Channels distribuyan a todos los clientes del dashboard:

```python
# apps/access/services.py (propuesto, no implementado)

from channels.layers import get_channel_layer
from asgiref.sync import async_to_sync

def publish_access_event(user_id: int, event_type: str):
    """
    Publica un evento de acceso en el channel layer de Redis.
    El OccupancyConsumer (propuesto) lo distribuiría al dashboard en tiempo real.
    event_type: 'entry' | 'exit'
    """
    channel_layer = get_channel_layer()
    async_to_sync(channel_layer.group_send)(
        "occupancy",
        {
            "type": "occupancy.update",
            "event": event_type,
            "user_id": user_id,
        }
    )
```

Ver [WebSockets y Aforo](WebSockets-y-Aforo) para el detalle completo del diseño propuesto y el gap real.

---

## 🎨 Experiencia en el Frontend

### Vista del socio — Credencial Digital

```
┌──────────────────────────────┐
│   📱 Mi Credencial           │
│                              │
│   [Foto]  Juan Pérez         │
│           Membresía: ACTIVA  │
│           Vence: 31/08/2026  │
│                              │
│   ┌──────────────────────┐   │
│   │  ▓▓  ▓  ▓▓▓  ▓  ▓▓  │   │
│   │  ▓   ▓  ▓    ▓  ▓   │   │  ← QR dinámico
│   │  ▓▓  ▓  ▓▓▓  ▓  ▓▓  │   │
│   └──────────────────────┘   │
│   Actualiza en: 3:42         │  ← Countdown al refresh
│                              │
└──────────────────────────────┘
```

### Vista del recepcionista — Terminal QR

```
┌──────────────────────────────┐
│   🔍 Terminal de Acceso      │
│                              │
│   ┌──────────────────────┐   │
│   │                      │   │
│   │    [CÁMARA ACTIVA]   │   │  ← Escáner QR
│   │                      │   │
│   └──────────────────────┘   │
│                              │
│   Escaneando...              │
│                              │
└──────────────────────────────┘

↓ Después de escanear ↓

┌──────────────────────────────┐
│   ✅ ACCESO CONCEDIDO        │  ← Verde
│                              │
│   [Foto]  Juan Pérez         │
│           Plan: Mensual Plus │
└──────────────────────────────┘

┌──────────────────────────────┐
│   ❌ ACCESO DENEGADO         │  ← Rojo
│                              │
│   Motivo: Membresía vencida  │
└──────────────────────────────┘
```
