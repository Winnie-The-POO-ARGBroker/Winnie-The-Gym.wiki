<h1 align="center">Roles y Permisos</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Auth-JWT%20+%20Google%20OAuth-black?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Roles-3-blue?style=for-the-badge" />
</p>

---

## Descripción General

El sistema implementa **control de acceso basado en roles (RBAC)**. Cada usuario tiene exactamente un rol asignado, almacenado en el campo `rol` del modelo `User`. El rol se incluye en el payload del JWT y el frontend lo usa para renderizar las vistas y rutas correspondientes. El backend lo verifica en cada endpoint mediante permission classes de DRF definidas en `apps/access/permissions.py`.

Los tres roles del sistema son: `administrador`, `recepcionista`, `socio`.

> El campo `is_profile_complete` del modelo `User` indica si el socio completó su registro inicial (nombre, DNI, teléfono, etc.). Los roles `administrador` y `recepcionista` siempre tienen `is_profile_complete=True` implícitamente — el guard `CompleteProfileRoute` los exime del redirect. Ver la sección de [Frontend](#en-el-frontend-react) para el detalle.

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
- **Clases:** ver el calendario y las clases disponibles (backend implementado — `apps/classes`); inscripción vía `POST /api/classes/clases/<pk>/inscribir/`. Frontend socio (`ClasesPage`) aún no conecta a esta API real.
- **Mi perfil:** ver y editar sus datos personales

### Permisos en la API

| Endpoint | Método | Acceso |
|---|---|---|
| `/api/access/qr/generate/` | GET | ✅ (requiere solo estar autenticado — `IsAuthenticated`, no exclusivo de socio en el código actual) |
| `/api/access/logs/` | GET | ✅ (solo sus propios logs) |
| `/api/memberships/me/` | GET | ✅ (solo su membresía activa) |
| `/api/memberships/me/renew/` | POST | ✅ |
| `/api/auth/profile/` | GET, PATCH | ✅ (solo sus datos) |
| `/api/classes/clases/` | GET | ✅ (lectura, `IsAuthenticated`) |
| `/api/classes/clases/<pk>/inscribir/` | POST | ✅ (`IsSocio`) |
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
| Inscribirse/ver clases | ✅ (gestión completa) | ✅ (gestión de inscripciones) | ✅ (inscribirse — backend listo, frontend en mock) |
| Generar reportes | ✅ | ❌ | ❌ |

---

## Implementación Técnica

### En el Backend (Django)

Las clases de permiso están en `apps/access/permissions.py`:

```python
# apps/access/permissions.py

from rest_framework.permissions import BasePermission

class IsReceptionistOrAdmin(BasePermission):
    """Permite acceso a recepcionistas, administradores, o staff/superuser de Django."""
    def has_permission(self, request, view):
        if not request.user or not request.user.is_authenticated:
            return False
        if request.user.is_staff or request.user.is_superuser:
            return True
        user_role = getattr(request.user, 'rol', None)
        return user_role in ('administrador', 'recepcionista')

class IsSocio(BasePermission):
    """Permite acceso solo a socios con perfil completo (registro Socio vinculado)."""
    def has_permission(self, request, view):
        return (
            request.user.is_authenticated
            and getattr(request.user, 'rol', None) == 'socio'
            and hasattr(request.user, 'socio')
        )

class IsAdminOnly(BasePermission):
    """Permite acceso solo a administradores o superusuarios."""
    def has_permission(self, request, view):
        return (
            request.user.is_authenticated
            and (
                getattr(request.user, 'rol', None) == 'administrador'
                or request.user.is_superuser
            )
        )
```

> Estas tres clases viven en `apps/access/permissions.py` pero se **reutilizan** desde `apps/members`, `apps/memberships` y `apps/classes` (import cruzado vía `from apps.access.permissions import ...`) — no hay un módulo de permisos separado por app.

**`STAFF_ROLES`** es la constante que agrupa los roles con acceso de staff. Se usa para evitar repetir la lista en múltiples lugares:

```python
# apps/access/permissions.py

STAFF_ROLES = ('administrador', 'recepcionista')

class IsReceptionistOrAdmin(BasePermission):
    def has_permission(self, request, view):
        if not request.user or not request.user.is_authenticated:
            return False
        if request.user.is_staff or request.user.is_superuser:
            return True
        return getattr(request.user, 'rol', None) in STAFF_ROLES
```

> El fix del Sprint 3 (PR #104) usó `STAFF_ROLES` para resolver el bug crítico donde los roles de staff eran redirigidos forzosamente a `/completar-perfil`. Ahora `CompleteProfileView` y la lógica de redirect eximen a los roles en `STAFF_ROLES`.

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

El rol viene en el payload del JWT. El hook `useAuth()` (`hooks/useAuth.js`, envuelve `authStore`) expone `user.rol`, y `ProtectedRoute` (`components/routing/ProtectedRoute.jsx`) protege las rutas por rol:

```javascript
// stores/authStore.js (Zustand)
const useAuthStore = create(persist((set) => ({
  user: null,
  accessToken: null,
  setAuth: (data) => set({ user: data.user, accessToken: data.access, refreshToken: data.refresh }),
  clearAuth: () => set({ user: null, accessToken: null, refreshToken: null }),
}), { name: 'auth-storage' }))

// components/routing/ProtectedRoute.jsx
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

**Guard `CompleteProfileRoute`:** exige que el socio tenga `is_profile_complete=True` antes de acceder al dashboard. Los roles de staff (`administrador`, `recepcionista`) están exentos de este redirect:

```jsx
// components/routing/CompleteProfileRoute.jsx
// Si el usuario es socio Y is_profile_complete es false, redirige a /completar-perfil.
// Los roles de staff pasan siempre, independientemente de is_profile_complete.
const STAFF_ROLES = ['administrador', 'recepcionista']

function CompleteProfileRoute({ children }) {
  const { user } = useAuth()
  if (user && !STAFF_ROLES.includes(user.rol) && !user.is_profile_complete) {
    return <Navigate to="/completar-perfil" replace />
  }
  return children
}
```

> La verificación del rol en el frontend es **solo para UX** (mostrar/ocultar rutas). La autorización real siempre se verifica en el backend. Un usuario no puede acceder a datos que no le corresponden aunque manipule el frontend.
