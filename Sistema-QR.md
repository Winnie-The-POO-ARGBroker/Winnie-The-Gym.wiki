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

- Contiene un **token JWT de corta duración** (por ejemplo, 5 minutos)
- El token expira y se renueva automáticamente
- Si alguien captura el QR de un socio, no puede reutilizarlo después de que expire

Esto previene el fraude de compartir capturas de pantalla del QR entre socios.

```
QR estático (❌ inseguro):
  ┌─────────────────┐
  │  member_id=123  │  ← siempre igual, se puede compartir fácilmente
  └─────────────────┘

QR dinámico (✅ seguro):
  ┌──────────────────────────────────────────────────────────┐
  │  eyJhbGciOiJIUzI1NiJ9.eyJtZW1iZXJfaWQiOjEyMywiZXhwIj  │
  │  oiMTczNTY5NjAwMH0.signature                            │
  └──────────────────────────────────────────────────────────┘
    ↑ JWT con member_id + expiración + firma criptográfica
```

---

## 🔄 Flujo Completo de Acceso

### Generación del QR (en la app del socio)

```
1. Member abre su app → navega a "Mi Credencial"

2. Frontend llama:
   GET /api/access/qr/
   Authorization: Bearer <jwt_del_usuario>

3. Backend genera un QR token:
   a. Crea un JWT específico para QR:
      payload = {
        "member_id": 123,
        "type": "qr_access",
        "iat": ahora,
        "exp": ahora + 5 minutos
      }
   b. Firma el JWT con una SECRET_KEY separada

4. Backend responde con el token
   → Frontend renderiza el QR usando la librería qrcode

5. El QR se refresca automáticamente cada X minutos
   (el frontend maneja el ciclo de vida via polling o timer)
```

### Validación del QR (en el terminal del recepcionista)

```
1. Recepcionista abre el terminal QR
   → Pantalla de escaneo con cámara activa

2. Socio muestra el QR en su teléfono

3. Terminal escanea el QR → obtiene el token JWT

4. Frontend envía:
   POST /api/access/validate/
   { "token": "eyJhbGci..." }
   Authorization: Bearer <jwt_del_recepcionista>

5. Backend ejecuta la cadena de validación:

   a. ✅ Verificar firma del JWT del QR
      → si inválida → DENIED: "QR inválido"
   
   b. ✅ Verificar que el token no expiró
      → si expirado → DENIED: "QR expirado"
   
   c. ✅ Resolver member_id del payload
      → buscar Member en PostgreSQL
   
   d. ✅ Verificar que el socio está activo
      → si suspendido/inactivo → DENIED: "Socio inactivo"
   
   e. ✅ Verificar membresía activa y vigente
      → si vencida → DENIED: "Membresía vencida"
   
   f. ✅ Verificar certificado médico vigente (si aplica)
      → si vencido → DENIED: "Certificado médico vencido"
   
   g. ✅ Todo OK → GRANTED

6. Backend registra el evento en MongoDB (siempre, sea GRANTED o DENIED)

7. Si GRANTED: backend publica evento en Redis para actualizar aforo

8. Backend responde en < 2 segundos:
   { "status": "GRANTED", "member": { "name": "...", "photo": "..." } }
   o
   { "status": "DENIED", "reason": "Membresía vencida" }

9. Terminal muestra resultado visual:
   → Verde + nombre + foto si GRANTED
   → Rojo + motivo si DENIED
```

---

## 🏗️ Implementación Técnica

### Generación del QR Token

```python
# apps/access/services.py

import jwt
from datetime import datetime, timedelta
from django.conf import settings

def generate_qr_token(member_id: int) -> str:
    """
    Genera un JWT de corta duración para uso en QR de acceso.
    Usa una secret key separada de la de autenticación general.
    """
    payload = {
        "member_id": member_id,
        "type": "qr_access",
        "iat": datetime.utcnow(),
        "exp": datetime.utcnow() + timedelta(minutes=settings.QR_TOKEN_EXPIRY_MINUTES),
    }
    return jwt.encode(payload, settings.QR_SECRET_KEY, algorithm="HS256")
```

### Validación del QR Token

```python
# apps/access/services.py

def validate_qr_token(token: str) -> dict:
    """
    Valida el QR token y retorna el resultado de la validación.
    Registra el evento en MongoDB independientemente del resultado.
    """
    result = {"status": "DENIED", "reason": None, "member": None}
    
    try:
        payload = jwt.decode(token, settings.QR_SECRET_KEY, algorithms=["HS256"])
        
        if payload.get("type") != "qr_access":
            result["reason"] = "Token inválido"
            return result
        
        member = Member.objects.select_related("subscription").get(
            id=payload["member_id"]
        )
        
        if not member.is_active:
            result["reason"] = "Socio inactivo"
            return result
        
        if not member.has_active_membership():
            result["reason"] = "Membresía vencida"
            return result
        
        result["status"] = "GRANTED"
        result["member"] = {"name": member.full_name, "photo": member.photo_url}
        
    except jwt.ExpiredSignatureError:
        result["reason"] = "QR expirado"
    except jwt.InvalidTokenError:
        result["reason"] = "QR inválido"
    except Member.DoesNotExist:
        result["reason"] = "Socio no encontrado"
    
    return result
```

### Registro en MongoDB

```python
# apps/access/mongo_logger.py

from pymongo import MongoClient
from django.conf import settings
from datetime import datetime

def log_access_event(token_payload: dict, result: dict, validated_by_id: int):
    """
    Registra cada intento de acceso en MongoDB para auditoría.
    Se llama siempre, independientemente de si el acceso fue GRANTED o DENIED.
    """
    client = MongoClient(settings.MONGO_URI)
    db = client[settings.MONGO_DB_NAME]
    
    db.access_logs.insert_one({
        "timestamp": datetime.utcnow(),
        "member_id": token_payload.get("member_id"),
        "validated_by": validated_by_id,
        "status": result["status"],
        "reason": result.get("reason"),
        "member_name": result.get("member", {}).get("name"),
    })
```

---

## 📊 Logs de Auditoría en MongoDB

Cada evento de acceso (GRANTED o DENIED) se registra en MongoDB con el siguiente esquema:

```json
{
  "_id": "ObjectId(...)",
  "timestamp": "2026-08-08T10:30:00Z",
  "member_id": 123,
  "member_name": "Juan Pérez",
  "validated_by": 5,
  "status": "GRANTED",
  "reason": null
}
```

```json
{
  "_id": "ObjectId(...)",
  "timestamp": "2026-08-08T10:31:00Z",
  "member_id": 456,
  "member_name": "Ana García",
  "validated_by": 5,
  "status": "DENIED",
  "reason": "Membresía vencida"
}
```

**¿Por qué MongoDB para los logs?**

- Alto volumen de escritura (múltiples accesos por hora)
- Esquema flexible (el payload puede evolucionar sin migraciones)
- No necesita joins ni transacciones ACID
- Queries de análisis de logs son más simples con documentos

---

## ⚡ Publicación de Eventos para el Aforo

Después de una validación GRANTED, el backend publica un mensaje en Redis que los consumers de Django Channels distribuyen a todos los clientes del dashboard:

```python
# apps/access/services.py

from channels.layers import get_channel_layer
from asgiref.sync import async_to_sync

def publish_access_event(member_id: int, event_type: str):
    """
    Publica un evento de acceso en el channel layer de Redis.
    El OccupancyConsumer lo distribuye al dashboard en tiempo real.
    event_type: 'entry' | 'exit'
    """
    channel_layer = get_channel_layer()
    async_to_sync(channel_layer.group_send)(
        "occupancy",
        {
            "type": "occupancy.update",
            "event": event_type,
            "member_id": member_id,
        }
    )
```

Ver [WebSockets y Aforo](WebSockets-y-Aforo) para la implementación completa del consumer.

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
