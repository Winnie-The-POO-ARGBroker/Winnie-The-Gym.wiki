<h1 align="center">🔐 Roles y Permisos</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Auth-JWT%20+%20Google%20OAuth-black?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Roles-3-blue?style=for-the-badge" />
</p>

---

## Descripción General

El sistema implementa **control de acceso basado en roles (RBAC)**. Cada usuario tiene exactamente un rol asignado al momento de su creación. El rol se incluye en el payload del JWT y el frontend lo usa para renderizar las vistas y rutas correspondientes. El backend lo verifica en cada endpoint mediante permission classes de DRF.

---

## 👑 Admin

<img src="https://img.shields.io/badge/Rol-Admin-red?style=flat-square" />

El Admin tiene acceso completo al sistema. Es el rol de gestión del gimnasio: dueño, gerente o encargado.

### Acceso a vistas

- **Dashboard principal:** métricas generales, aforo actual en tiempo real, ingresos del mes
- **Gestión de socios:** CRUD completo (crear, ver, editar, dar de baja)
- **Gestión de membresías:** crear y editar planes, asignar suscripciones, registrar pagos
- **Gestión de clases:** crear tipos de clases y sesiones, ver asistentes, cancelar sesiones
- **Terminal QR:** también puede validar accesos (hereda permisos de Receptionist)
- **Reportes:** generar y descargar reportes en PDF/CSV
- **Panel de auditoría:** ver logs históricos de accesos

### Permisos en la API

| Endpoint | Método | Acceso |
|---|---|---|
| `/api/members/` | GET, POST | ✅ |
| `/api/members/{id}/` | GET, PUT, DELETE | ✅ |
| `/api/memberships/plans/` | GET, POST, PUT | ✅ |
| `/api/memberships/subscriptions/` | GET, POST | ✅ |
| `/api/memberships/payments/` | POST | ✅ |
| `/api/classes/` | GET, POST, PUT, DELETE | ✅ |
| `/api/classes/sessions/` | GET, POST, PUT, DELETE | ✅ |
| `/api/access/validate/` | POST | ✅ |
| `/api/access/logs/` | GET | ✅ |
| `/api/reports/*` | GET | ✅ |

---

## 🏷️ Receptionist

<img src="https://img.shields.io/badge/Rol-Receptionist-orange?style=flat-square" />

El Receptionist es el personal de mostrador. Su función principal es operar la terminal de control de acceso QR y consultar el estado de los socios.

### Acceso a vistas

- **Terminal QR:** escanear y validar códigos QR de socios
- **Ver estado de socio:** consultar si un socio tiene membresía activa, certificado médico vigente
- **Aforo en tiempo real:** ver cuántas personas hay en el gimnasio en este momento
- **No puede:** crear/editar socios, ver reportes financieros, gestionar clases

### Permisos en la API

| Endpoint | Método | Acceso |
|---|---|---|
| `/api/access/validate/` | POST | ✅ |
| `/api/members/{id}/` | GET | ✅ (solo lectura) |
| `/api/members/` | POST, PUT, DELETE | ❌ |
| `/api/memberships/*` | POST, PUT, DELETE | ❌ |
| `/api/reports/*` | GET | ❌ |
| `/api/classes/sessions/{id}/attendees/` | GET | ✅ |

---

## 🏃 Member

<img src="https://img.shields.io/badge/Rol-Member-green?style=flat-square" />

El Member es el socio del gimnasio. Solo puede ver y gestionar su propia información. No puede ver datos de otros socios.

### Acceso a vistas

- **Credencial digital:** ver su QR personal para ingresar al gimnasio
- **Mi membresía:** ver el plan activo, fecha de vencimiento y estado
- **Clases:** ver el calendario de clases disponibles
- **Mis reservas:** ver, hacer y cancelar sus propias reservas de clases
- **Mi perfil:** ver y editar sus datos personales básicos

### Permisos en la API

| Endpoint | Método | Acceso |
|---|---|---|
| `/api/access/qr/` | GET | ✅ (solo el QR propio) |
| `/api/auth/user/` | GET, PUT | ✅ (solo sus datos) |
| `/api/memberships/subscriptions/` | GET | ✅ (solo la propia) |
| `/api/classes/sessions/` | GET | ✅ |
| `/api/classes/sessions/{id}/reserve/` | POST, DELETE | ✅ |
| `/api/members/` | GET (todos) | ❌ |
| `/api/access/logs/` | GET | ❌ |
| `/api/reports/*` | GET | ❌ |

---

## 🔄 Comparativa de Roles

| Funcionalidad | Admin | Receptionist | Member |
|---|:---:|:---:|:---:|
| Ver dashboard con métricas | ✅ | ❌ | ❌ |
| Gestionar socios (CRUD) | ✅ | ❌ | ❌ |
| Ver detalle de un socio | ✅ | ✅ | ❌ |
| Gestionar planes de membresía | ✅ | ❌ | ❌ |
| Ver propia membresía | ✅ | ❌ | ✅ |
| Registrar pagos | ✅ | ❌ | ❌ |
| Crear/editar clases | ✅ | ❌ | ❌ |
| Ver calendario de clases | ✅ | ✅ | ✅ |
| Reservar clases | ❌ | ❌ | ✅ |
| Validar QR de acceso | ✅ | ✅ | ❌ |
| Ver propio QR | ❌ | ❌ | ✅ |
| Ver aforo en tiempo real | ✅ | ✅ | ❌ |
| Generar reportes | ✅ | ❌ | ❌ |
| Ver logs de auditoría | ✅ | ❌ | ❌ |

---

## 🛡️ Implementación Técnica

### En el Backend (Django)

```python
# apps/users/permissions.py

from rest_framework.permissions import BasePermission

class IsAdmin(BasePermission):
    def has_permission(self, request, view):
        return request.user.is_authenticated and request.user.role == 'admin'

class IsReceptionist(BasePermission):
    def has_permission(self, request, view):
        return request.user.is_authenticated and request.user.role == 'receptionist'

class IsAdminOrReceptionist(BasePermission):
    def has_permission(self, request, view):
        return request.user.is_authenticated and request.user.role in ['admin', 'receptionist']

class IsMember(BasePermission):
    def has_permission(self, request, view):
        return request.user.is_authenticated and request.user.role == 'member'
```

```python
# Uso en un ViewSet
class AccessValidationView(APIView):
    permission_classes = [IsAdminOrReceptionist]
    
    def post(self, request):
        # Solo Admin y Receptionist llegan hasta aquí
        ...
```

### En el Frontend (React)

El rol viene en el payload del JWT. El `authStore` lo expone, y el router protege las rutas:

```javascript
// stores/authStore.js
const useAuthStore = create((set) => ({
  user: null,
  role: null,
  setAuth: (user, token) => {
    const payload = parseJWT(token);
    set({ user, role: payload.role, token });
  },
}));

// Router — rutas protegidas por rol
<Route path="/admin/*" element={
  <ProtectedRoute allowedRoles={['admin']}>
    <AdminLayout />
  </ProtectedRoute>
} />

<Route path="/receptionist/*" element={
  <ProtectedRoute allowedRoles={['admin', 'receptionist']}>
    <ReceptionistLayout />
  </ProtectedRoute>
} />
```

> ⚠️ La verificación del rol en el frontend es **solo para UX** (mostrar/ocultar rutas). La autorización real siempre se verifica en el backend. Un usuario no puede acceder a datos que no le corresponden aunque manipule el frontend.
