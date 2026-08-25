<h1 align="center">Roles y Permisos</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Auth-JWT%20+%20Google%20OAuth-black?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Roles-3-blue?style=for-the-badge" />
</p>

---

## Descripción General

El sistema implementa **control de acceso basado en roles (RBAC)**. Cada usuario tiene exactamente un rol asignado, almacenado en el campo `rol` del modelo `User`. El rol se incluye en el payload del JWT y el frontend lo usa para renderizar las vistas y rutas correspondientes. El backend lo verifica en cada endpoint mediante permission classes de DRF definidas en `apps/access/permissions.py`.

Los tres roles del sistema son: `administrador`, `recepcionista`, `socio`.

---

## Administrador

<img src="https://img.shields.io/badge/Rol-administrador-red?style=flat-square" />

El administrador tiene acceso completo al sistema. Es el rol de gestión del gimnasio: dueño, gerente o encargado.

### Acceso a vistas

- **Dashboard principal:** métricas generales, aforo actual en tiempo real, ingresos del mes
- **Gestión de socios:** CRUD completo (crear, ver, editar, dar de baja)
- **Gestión de membresías:** crear y editar planes, asignar membresías
- **Terminal QR:** también puede validar accesos (hereda permisos de recepcionista)
- **Panel de auditoría:** ver todos los logs históricos de accesos

### Permisos en la API

| Endpoint | Método | Acceso |
|---|---|---|
| `/api/members/socios/` | GET, POST | ✅ |
| `/api/members/socios/<pk>/` | GET, PATCH | ✅ |
| `/api/members/socios/<pk>/dar-baja/` | POST | ✅ |
| `/api/memberships/planes/` | GET, POST, PATCH | ✅ |
| `/api/memberships/membresias/` | GET, POST, PATCH | ✅ |
| `/api/access/qr/scan/` | POST | ✅ |
| `/api/access/logs/` | GET (todos) | ✅ |

---

## Recepcionista

<img src="https://img.shields.io/badge/Rol-recepcionista-orange?style=flat-square" />

El recepcionista es el personal de mostrador. Su función principal es operar la terminal de control de acceso QR y consultar el estado de los socios.

### Acceso a vistas

- **Terminal QR:** escanear y validar códigos QR de socios
- **Ver estado de socio:** consultar si un socio tiene membresía activa
- **Aforo en tiempo real:** ver cuántas personas hay en el gimnasio en este momento
- **No puede:** crear/editar socios, gestionar planes, dar de baja socios

### Permisos en la API

| Endpoint | Método | Acceso |
|---|---|---|
| `/api/access/qr/scan/` | POST | ✅ |
| `/api/access/logs/` | GET (todos) | ✅ |
| `/api/members/socios/` | GET | ✅ (solo lectura) |
| `/api/members/socios/<pk>/` | GET | ✅ (solo lectura) |
| `/api/members/socios/<pk>/dar-baja/` | POST | ❌ |
| `/api/memberships/planes/` | PATCH, POST | ❌ |
| `/api/memberships/membresias/` | POST | ❌ |

---

## Socio

<img src="https://img.shields.io/badge/Rol-socio-green?style=flat-square" />

El socio es el miembro del gimnasio. Solo puede ver y gestionar su propia información. No puede ver datos de otros socios.

### Acceso a vistas

- **Credencial digital:** ver su QR personal para ingresar al gimnasio
- **Mi membresía:** ver el plan activo, fecha de vencimiento y renovar
- **Clases:** ver el calendario de clases disponibles (pendiente de implementación backend)
- **Mi perfil:** ver y editar sus datos personales

### Permisos en la API

| Endpoint | Método | Acceso |
|---|---|---|
| `/api/access/qr/generate/` | GET | ✅ (solo su propio QR) |
| `/api/access/logs/` | GET | ✅ (solo sus propios logs) |
| `/api/memberships/me/` | GET | ✅ (solo su membresía activa) |
| `/api/memberships/me/renew/` | POST | ✅ |
| `/api/auth/profile/` | GET, PATCH | ✅ (solo sus datos) |
| `/api/members/socios/` | GET (todos) | ❌ |
| `/api/access/qr/scan/` | POST | ❌ |

---

## Comparativa de Roles

| Funcionalidad | administrador | recepcionista | socio |
|---|:---:|:---:|:---:|
| Ver dashboard con métricas | ✅ | ❌ | ❌ |
| Gestionar socios (CRUD) | ✅ | ❌ | ❌ |
| Ver listado de socios | ✅ | ✅ | ❌ |
| Gestionar planes de membresía | ✅ | ❌ | ❌ |
| Ver propia membresía | ✅ | ❌ | ✅ |
| Renovar membresía propia | ❌ | ❌ | ✅ |
| Dar de baja a un socio | ✅ | ❌ | ❌ |
| Validar QR de acceso | ✅ | ✅ | ❌ |
| Ver propio QR | ❌ | ❌ | ✅ |
| Ver logs de acceso (todos) | ✅ | ✅ | ❌ |
| Ver propios logs de acceso | ❌ | ❌ | ✅ |
| Ver aforo en tiempo real | ✅ | ✅ | ❌ |
| Generar reportes | ✅ | ❌ | ❌ |

---

## Implementación Técnica

### En el Backend (Django)

Las clases de permiso están en `apps/access/permissions.py`:

```python
# apps/access/permissions.py

from rest_framework.permissions import BasePermission

class IsReceptionistOrAdmin(BasePermission):
    """Permite acceso a recepcionistas y administradores."""
    def has_permission(self, request, view):
        return (
            request.user.is_authenticated
            and request.user.rol in ('administrador', 'recepcionista')
        )

class IsSocio(BasePermission):
    """Permite acceso solo a socios con perfil completo."""
    def has_permission(self, request, view):
        return (
            request.user.is_authenticated
            and request.user.rol == 'socio'
            and hasattr(request.user, 'socio')
        )

class IsAdminOnly(BasePermission):
    """Permite acceso solo a administradores o superusuarios."""
    def has_permission(self, request, view):
        return (
            request.user.is_authenticated
            and (request.user.rol == 'administrador' or request.user.is_superuser)
        )
```

```python
# Uso en una vista
from apps.access.permissions import IsReceptionistOrAdmin

class QRScanView(APIView):
    permission_classes = [IsReceptionistOrAdmin]

    def post(self, request):
        # Solo administrador y recepcionista llegan hasta aquí
        ...
```

### En el Frontend (React)

El rol viene en el payload del JWT. El `authStore` lo expone via el campo `user.rol`, y `ProtectedRoute` protege las rutas por rol:

```javascript
// stores/authStore.js
const useAuthStore = create((set) => ({
  user: null,
  setAuth: (user, token) => {
    set({ user, accessToken: token });
  },
}));

// components/ProtectedRoute.jsx
// Prop `roles` acepta array de roles permitidos
<ProtectedRoute roles={['administrador']}>
  <AdminDashboard />
</ProtectedRoute>

<ProtectedRoute roles={['administrador', 'recepcionista']}>
  <AccesoTerminal />
</ProtectedRoute>

<ProtectedRoute roles={['socio']}>
  <CredencialDigitalPage />
</ProtectedRoute>
```

El campo en el objeto `user` es `user.rol` (no `user.role`). Los valores son `'administrador'`, `'recepcionista'` y `'socio'` en español, tal como se almacenan en la base de datos.

> La verificación del rol en el frontend es **solo para UX** (mostrar/ocultar rutas). La autorización real siempre se verifica en el backend. Un usuario no puede acceder a datos que no le corresponden aunque manipule el frontend.
