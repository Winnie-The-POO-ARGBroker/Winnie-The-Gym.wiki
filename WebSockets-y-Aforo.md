<h1 align="center">⚡ WebSockets y Aforo en Tiempo Real</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Django%20Channels-ASGI-092E20?style=for-the-badge&logo=django" />
  <img src="https://img.shields.io/badge/Channel%20Layer-Redis-DC382D?style=for-the-badge&logo=redis" />
  <img src="https://img.shields.io/badge/Frontend-WebSocket%20API-61DAFB?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Estado-DISEÑO%20%2F%20NO%20IMPLEMENTADO-critical?style=for-the-badge" />
</p>

---

> ## ⚠️ Estado real (2026-08-28)
>
> **Todo el contenido de esta página describe el diseño propuesto — nada de esto está implementado en el backend real todavía.**
>
> - `core/asgi.py` (no `core/asgi.py (propuesto)`) define el ruteo WebSocket **vacío**: `'websocket': AuthMiddlewareStack(URLRouter([]))`.
> - No existen `apps/access/consumers.py` ni `apps/access/routing.py` en el repositorio.
> - No existe `process_successful_entry()` ni ningún `channel_layer.group_send()` en `apps/access/services.py` real.
> - En el frontend, `AforoMonitor.jsx` (`frontend/src/pages/recepcion/AforoMonitor.jsx`) usa una **conexión mock, activa solo en modo DEV** (comentario explícito en el código: "Mock WebSocket connection — only runs in DEV to avoid fake data in PROD"). No hay cliente WebSocket real ni hooks `useWebSocket`/`useOccupancy` en `frontend/src/hooks/`.
> - Seguimiento: [issue #34](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym/issues/34).
>
> Se conserva el resto de la página como referencia de diseño para cuando se implemente.

---

## 🎯 Objetivo

El dashboard del Admin muestra en tiempo real cuántas personas hay en el gimnasio en este momento. Sin necesidad de recargar la página ni hacer polling: cada vez que alguien ingresa o sale, el número se actualiza automáticamente en todos los browsers conectados.

---

## ¿Por Qué WebSockets y No Polling?

| Método | Cómo funciona | Problema |
|---|---|---|
| **Polling** | Frontend consulta cada N segundos: "¿cambió algo?" | Tráfico innecesario, latencia de hasta N segundos, no es "tiempo real" de verdad |
| **Long Polling** | Frontend espera que el server responda "cuando haya algo" | Complejo de implementar, no escala bien |
| **WebSocket** | Conexión persistente bidireccional. El server empuja cuando hay un evento | Latencia mínima, sin tráfico innecesario, genuinamente en tiempo real |

Para el dashboard de aforo, WebSockets es la elección correcta: el evento ocurre raramente pero necesita propagarse de inmediato.

---

## 🏗️ Arquitectura del Sistema de Aforo

```
┌───────────────────────────────────────────────────────────────┐
│                         FLUJO COMPLETO                        │
│                                                               │
│  Socio escanea QR                                             │
│       │                                                       │
│       ▼                                                       │
│  POST /api/access/validate/ (HTTP)                            │
│       │                                                       │
│       ▼                                                       │
│  apps.access — valida token QR                                │
│       │                                                       │
│       ├── Escribe log en MongoDB                              │
│       │                                                       │
│       └── publish_access_event() ──────────────────┐         │
│                                                     │         │
│                                         ┌───────────▼──────┐ │
│                                         │  Redis Channel   │ │
│                                         │  Layer           │ │
│                                         │                  │ │
│                                         │  group: occupancy│ │
│                                         └───────────┬──────┘ │
│                                                     │         │
│                                         ┌───────────▼──────┐ │
│                                         │ OccupancyConsumer│ │
│                                         │ (Django Channels) │ │
│                                         └───────────┬──────┘ │
│                                                     │         │
│                            WebSocket push           │         │
│            ┌────────────────────────────────────────┘         │
│            ▼                                                   │
│  ┌──────────────────┐  ┌──────────────────┐                  │
│  │  Admin Browser 1 │  │  Admin Browser 2 │  ← todos reciben │
│  │  Aforo: 23 → 24  │  │  Aforo: 23 → 24  │    el update     │
│  └──────────────────┘  └──────────────────┘                  │
└───────────────────────────────────────────────────────────────┘
```

---

## ⚙️ Implementación Backend — Django Channels

### Configuración de ASGI

```python
# core/asgi.py (propuesto)

import os
from django.core.asgi import get_asgi_application
from channels.routing import ProtocolTypeRouter, URLRouter
from channels.auth import AuthMiddlewareStack
from apps.access.routing import websocket_urlpatterns

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "core.settings.development")

application = ProtocolTypeRouter({
    "http": get_asgi_application(),
    "websocket": AuthMiddlewareStack(
        URLRouter(websocket_urlpatterns)
    ),
})
```

### Configuración del Channel Layer (Redis)

```python
# core/settings/base.py (propuesto)

CHANNEL_LAYERS = {
    "default": {
        "BACKEND": "channels_redis.core.RedisChannelLayer",
        "CONFIG": {
            "hosts": [(os.environ.get("REDIS_HOST", "redis"),
                       int(os.environ.get("REDIS_PORT", 6379)))],
        },
    },
}
```

### El Consumer de Aforo

```python
# apps/access/consumers.py

import json
from channels.generic.websocket import AsyncWebsocketConsumer

class OccupancyConsumer(AsyncWebsocketConsumer):
    """
    Consumer WebSocket para el dashboard de aforo en tiempo real.
    Solo los usuarios autenticados con rol admin o receptionist
    pueden conectarse.
    """
    GROUP_NAME = "occupancy"

    async def connect(self):
        # Verificar autenticación
        user = self.scope.get("user")
        if not user or not user.is_authenticated:
            await self.close()
            return
        
        if user.role not in ["admin", "receptionist"]:
            await self.close()
            return
        
        # Unirse al grupo de aforo
        await self.channel_layer.group_add(
            self.GROUP_NAME,
            self.channel_name
        )
        await self.accept()
        
        # Enviar el aforo actual al conectarse
        current_count = await self.get_current_occupancy()
        await self.send(json.dumps({
            "type": "occupancy.init",
            "count": current_count,
        }))

    async def disconnect(self, close_code):
        await self.channel_layer.group_discard(
            self.GROUP_NAME,
            self.channel_name
        )

    async def occupancy_update(self, event):
        """
        Recibe eventos publicados via channel_layer.group_send()
        y los reenvía al browser del cliente.
        """
        await self.send(json.dumps({
            "type": "occupancy.update",
            "event": event["event"],   # "entry" o "exit"
            "count": event["count"],   # aforo total actual
        }))

    @staticmethod
    async def get_current_occupancy() -> int:
        """Retorna el conteo actual de personas en el gimnasio."""
        from asgiref.sync import sync_to_async
        from .services import get_current_occupancy_count
        return await sync_to_async(get_current_occupancy_count)()
```

### Routing WebSocket

```python
# apps/access/routing.py

from django.urls import path
from . import consumers

websocket_urlpatterns = [
    path("ws/occupancy/", consumers.OccupancyConsumer.as_asgi()),
]
```

---

## ⚡ Publicación de Eventos desde el Servicio QR

Cuando una validación de QR es exitosa, el servicio de acceso publica en Redis:

```python
# apps/access/services.py

from channels.layers import get_channel_layer
from asgiref.sync import async_to_sync

def process_successful_entry(member_id: int):
    """
    Registra una entrada exitosa y notifica al dashboard en tiempo real.
    """
    # 1. Registrar la entrada en PostgreSQL (para conteo de aforo)
    EntryRecord.objects.create(member_id=member_id, event="entry")
    
    # 2. Calcular el nuevo aforo
    current_count = get_current_occupancy_count()
    
    # 3. Publicar el evento en Redis → Django Channels lo distribuye
    channel_layer = get_channel_layer()
    async_to_sync(channel_layer.group_send)(
        "occupancy",
        {
            "type": "occupancy.update",
            "event": "entry",
            "count": current_count,
        }
    )
```

---

## 🎨 Implementación Frontend

### Hook `useWebSocket`

```javascript
// hooks/useWebSocket.js

import { useEffect, useRef, useCallback } from 'react';
import { useAuthStore } from '../stores/authStore';

export function useWebSocket(url, onMessage) {
  const ws = useRef(null);
  const token = useAuthStore((s) => s.token);

  const connect = useCallback(() => {
    // Incluir el token JWT en la URL para autenticación
    ws.current = new WebSocket(`${url}?token=${token}`);

    ws.current.onopen = () => {
      console.log('[WS] Conectado al canal de aforo');
    };

    ws.current.onmessage = (event) => {
      const data = JSON.parse(event.data);
      onMessage(data);
    };

    ws.current.onclose = (event) => {
      if (event.code !== 1000) {
        // Reconexión automática en caso de pérdida de conexión
        setTimeout(connect, 3000);
      }
    };
  }, [url, token, onMessage]);

  useEffect(() => {
    connect();
    return () => ws.current?.close(1000);
  }, [connect]);
}
```

### Hook `useOccupancy`

```javascript
// hooks/useOccupancy.js

import { useState, useCallback } from 'react';
import { useWebSocket } from './useWebSocket';

const WS_URL = `${import.meta.env.VITE_WS_BASE_URL}/ws/occupancy/`;

export function useOccupancy() {
  const [count, setCount] = useState(null);
  const [lastEvent, setLastEvent] = useState(null);

  const handleMessage = useCallback((data) => {
    if (data.type === 'occupancy.init' || data.type === 'occupancy.update') {
      setCount(data.count);
      setLastEvent(data.event ?? null);
    }
  }, []);

  useWebSocket(WS_URL, handleMessage);

  return { count, lastEvent };
}
```

### Componente del Dashboard

```javascript
// pages/admin/Dashboard.jsx (fragmento)

import { useOccupancy } from '../../hooks/useOccupancy';

function OccupancyWidget() {
  const { count, lastEvent } = useOccupancy();

  if (count === null) return <Spinner />;

  return (
    <Card>
      <h2>Aforo Actual</h2>
      <p className="text-5xl font-bold">{count}</p>
      <p className="text-sm text-gray-500">
        personas en el gimnasio ahora
      </p>
      {lastEvent && (
        <Badge color={lastEvent === 'entry' ? 'green' : 'orange'}>
          {lastEvent === 'entry' ? '↑ Ingreso' : '↓ Salida'}
        </Badge>
      )}
    </Card>
  );
}
```

---

## 📊 Diagrama de Secuencia

```
Socio        Terminal         Backend            Redis         Dashboard
  │               │               │                │               │
  │── QR ────────▶│               │                │               │
  │               │── POST /validate/ ────────────▶│               │
  │               │               │── GRANTED      │               │
  │               │               │── log MongoDB  │               │
  │               │               │── group_send ─▶│               │
  │               │               │                │── push ──────▶│
  │               │◀── GRANTED ───│                │               │── count: 24
  │               │               │                │               │
```

---

## 🔧 Consideraciones Técnicas

| Aspecto | Decisión | Justificación |
|---|---|---|
| Autenticación WS | JWT en query param | Django Channels soporta auth middleware con JWT |
| Reconexión | Automática (3s delay) | Recuperación transparente ante pérdida de red |
| Estado inicial | Enviado al conectar | El dashboard siempre arranca con el conteo actual |
| Channel layer | Redis | Soporte nativo en Django Channels, ya está en el stack |
| Serialización | JSON | Estándar, simple, compatible con cualquier cliente |
