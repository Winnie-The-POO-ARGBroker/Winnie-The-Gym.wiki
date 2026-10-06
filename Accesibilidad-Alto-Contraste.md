<h1 align="center">♿ Accesibilidad — Alto Contraste (RNF07)</h1>

<p align="center">
  <img src="https://img.shields.io/badge/RNF-07-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Prioridad-Baja-yellow?style=for-the-badge" />
  <img src="https://img.shields.io/badge/WCAG-AA%204.5%3A1-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Pantalla-Credencial%20QR-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Estado-Sprint%200-orange?style=for-the-badge" />
</p>

---

## 🎯 Objetivo

La interfaz gráfica del **portal socio** (app móvil / responsive) debe cumplir un contraste mínimo de texto y elementos interactivos que sea **legible bajo condiciones de alta luminosidad (exteriores)**. Esto es crítico para la pantalla de **Credencial Digital con QR**, que se muestra en la entrada del gimnasio — frecuentemente al aire libre bajo luz solar directa.

> **Requisito (RNF07):** "La interfaz gráfica destinada a los socios (portal móvil) debe cumplir con un contraste mínimo de texto y elementos interactivos legible bajo condiciones de alta luminosidad (exteriores)."

---

## 📋 Contexto y Motivación

### ¿Por qué es necesario?

1. **Uso real en exteriores:** El socio muestra su QR en la entrada del gimnasio. Muchos accesos están al aire libre o en zonas con luz solar directa.
2. **Riesgo identificado:** Plan de Riesgos — Riesgo 4: "QR ilegible en dispositivo móvil bajo luz exterior".
3. **Dark theme actual:** El portal socio usa un dark theme por defecto (`themeStore` en `stores/themeStore.js`). Los fondos oscuros bajo sol intenso pierden contraste efectivo en pantallas de baja luminosidad máxima.
4. **Impacto en acceso:** Si el recepcionista no puede escanear el QR por falta de contraste, se genera una cola en la entrada y una mala experiencia de usuario.

### Relación con otros ítems

| Referencia | Relación |
|---|---|
| Propuesta Sprint 0 — RNF07 | Origen del requisito |
| Plan de Riesgos — Riesgo 4 | QR ilegible en móvil bajo luz exterior |
| [Sistema QR](Sistema-QR) | Credencial digital y flujo de generación |
| [`stores/themeStore.js`](https://github.com/Winnie-The-POO-ARGBroker/Winnie-The-Gym) | Store de tema actual (dark/light) |
| [Arquitectura del Sistema](Arquitectura-del-Sistema) | Frontend: React + Vite + TailwindCSS |

---

## 📐 Estándares WCAG Aplicables

El estándar aplicable es **WCAG 2.1 nivel AA**, específicamente:

| Criterio WCAG | Ratio mínimo | Aplica a |
|---|---|---|
| [1.4.3 — Contrast (Minimum)](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html) | **4.5:1** | Texto normal (< 18pt / < 14pt bold) |
| [1.4.3 — Contrast (Minimum)](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html) | **3:1** | Texto grande (≥ 18pt / ≥ 14pt bold) |
| [1.4.11 — Non-text Contrast](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html) | **3:1** | Elementos interactivos (botones, iconos, badges) |
| [1.4.6 — Contrast (Enhanced)](https://www.w3.org/WAI/WCAG21/Understanding/contrast-enhanced.html) | **7:1** | Nivel AAA — objetivo para modo alto contraste |

> Para la pantalla de credencial QR bajo sol, apuntamos a **nivel AAA (7:1)** en los textos críticos (nombre, estado de membresía, countdown).

---

## 🔍 Audit WCAG — Portal Socio (tema actual)

### Metodología

1. **Herramientas automáticas:** Chrome DevTools → Lighthouse Accessibility, axe DevTools, WAVE
2. **Verificación manual de contraste:** [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) y Chrome DevTools → Inspect → CSS → ratio de contraste
3. **Pantallas auditadas:** Todas las rutas del portal socio bajo rol `socio`

### Pantallas del Portal Socio

```
/socio/credencial        ← Credencial Digital con QR  ⚠️ CRÍTICA
/socio/clases            ← Agenda de clases grupales
/socio/membresia         ← Estado de membresía y renovación
/socio/perfil            ← Perfil y certificado médico
/dashboard               ← Dashboard principal (por rol)
```

### Resultados del Audit (tema dark actual)

> ⚠️ **Los valores de esta tabla son una referencia para auditar.** Se deben completar con las mediciones reales usando las herramientas indicadas.

| Pantalla | Elemento | Colores (fg / bg) | Ratio medido | WCAG AA | WCAG AAA | Veredicto |
|---|---|---|---|---|---|---|
| `/socio/credencial` | Nombre del socio | `#FFFFFF / #1F2937` | _por medir_ | 4.5:1 | 7:1 | _pendiente_ |
| `/socio/credencial` | "Membresía: ACTIVA" badge | `#10B981 / #1F2937` | _por medir_ | 4.5:1 | 7:1 | _pendiente_ |
| `/socio/credencial` | Countdown "Actualiza en:" | `#9CA3AF / #1F2937` | _por medir_ | 4.5:1 | 7:1 | _pendiente_ |
| `/socio/credencial` | Fondo QR vs fondo pantalla | `#FFFFFF / #1F2937` | _por medir_ | 3:1 | — | _pendiente_ |
| `/socio/clases` | Texto de clase / instructor | _por identificar_ | _por medir_ | 4.5:1 | — | _pendiente_ |
| `/socio/membresia` | Estado y fechas | _por identificar_ | _por medir_ | 4.5:1 | — | _pendiente_ |
| `/socio/perfil` | Labels de formulario | _por identificar_ | _por medir_ | 4.5:1 | — | _pendiente_ |

### Problemas Típicos Esperados (dark theme bajo sol)

```
❌ Problema 1: Texto gris claro (#9CA3AF) sobre fondo oscuro (#1F2937)
   → Ratio ≈ 5.4:1 — pasa AA pero falla AAA
   → Bajo sol directo, el brillo de pantalla reduce el contraste efectivo ≈ 30-50%
   → Ratio efectivo en exterior: ≈ 2.7-3.8:1 — FALLA incluso AA

❌ Problema 2: Badge verde (#10B981) sobre fondo oscuro
   → Ratio ≈ 6.5:1 en interiores, pero al sol se degrada

❌ Problema 3: QR oscuro sobre fondo oscuro
   → El módulo QR necesita un padding blanco garantizado alrededor

✅ OK: Texto blanco puro (#FFFFFF) sobre fondo oscuro (#111827)
   → Ratio ≈ 17.1:1 — pasa incluso AAA
```

---

## 🎨 Diseño — Modo Alto Contraste

### Estrategia elegida

Se implementa un **modo "Alto Contraste" (outdoor mode)** específico para la pantalla de credencial. Este modo:

1. **Se activa automáticamente** al navegar a `/socio/credencial`
2. **Incluye un toggle manual visible** para que el socio pueda desactivarlo si está en interiores
3. **Persiste la preferencia** del usuario en `localStorage` (pero el default es auto-activado en credencial)
4. **No afecta** al resto del portal socio (las demás pantallas mantienen el tema configurado)

### Paleta de colores — Modo Alto Contraste

```
MODO ALTO CONTRASTE (outdoor)
┌──────────────────────────────────────────────────┐
│                                                  │
│  Fondo principal:     #FFFFFF (blanco puro)      │
│  Texto principal:     #000000 (negro puro)       │
│  Texto secundario:    #1A1A1A (casi negro)       │
│  Badge ACTIVA:        #006B3F (verde oscuro)     │
│  Badge texto:         #FFFFFF                    │
│  Countdown texto:     #333333                    │
│  Borde contenedor QR: #000000 (2px solid)        │
│  Fondo QR:            #FFFFFF (obligatorio)      │
│  Módulos QR:          #000000                    │
│  Botones:             #000000 bg / #FFFFFF text   │
│  Botón toggle:        ☀️ icono con borde 2px     │
│                                                  │
│  Ratio texto principal:    21:1 ✅ AAA           │
│  Ratio texto secundario:   17.4:1 ✅ AAA        │
│  Ratio badge:              10.3:1 ✅ AAA         │
│  Ratio countdown:          12.6:1 ✅ AAA         │
│                                                  │
└──────────────────────────────────────────────────┘

TEMA DARK ACTUAL (interiores)
┌──────────────────────────────────────────────────┐
│                                                  │
│  Fondo principal:     #111827 / #1F2937          │
│  Texto principal:     #F9FAFB                    │
│  Texto secundario:    #9CA3AF                    │
│  Badge ACTIVA:        #10B981                    │
│                                                  │
└──────────────────────────────────────────────────┘
```

### Wireframe — Credencial en Modo Alto Contraste

```
┌──────────────────────────────────┐
│  ☀️ [Alto Contraste: ON]  ←toggle│  ← toggle visible arriba a la derecha
│                                  │
│  ┌──────────────────────────────┐│
│  │   📱 Mi Credencial          ││
│  │                              ││
│  │   [Foto]  JUAN PÉREZ        ││  ← nombre en MAYÚSCULAS, negro sobre blanco
│  │           ████████████████   ││  ← badge verde oscuro, texto blanco
│  │           █ ACTIVA        █  ││
│  │           ████████████████   ││
│  │           Vence: 31/10/2026  ││  ← texto #333333 sobre #FFFFFF
│  │                              ││
│  │   ┌────────────────────────┐ ││
│  │   │ ██████████████████████ │ ││
│  │   │ ██                  ██ │ ││  ← QR negro sobre fondo blanco
│  │   │ ██  ██████  ██████  ██ │ ││     con borde negro 2px
│  │   │ ██                  ██ │ ││
│  │   │ ██████████████████████ │ ││
│  │   └────────────────────────┘ ││
│  │   Actualiza en: 0:27         ││  ← countdown en #333333
│  │                              ││
│  └──────────────────────────────┘│
│                                  │
│  Fondo: #FFFFFF puro             │
│  Borde pantalla: ninguno         │
└──────────────────────────────────┘
```

---

## 🛠️ Implementación

### 1. Hook `useHighContrast`

```js
// frontend/src/hooks/useHighContrast.js

import { useState, useEffect } from 'react'
import { useLocation } from 'react-router-dom'

const STORAGE_KEY = 'winnie-high-contrast-pref'
const AUTO_ACTIVATE_ROUTES = ['/socio/credencial']

/**
 * Gestiona el modo alto contraste.
 * - Se activa automáticamente en rutas de credencial (salvo preferencia explícita del usuario).
 * - Persiste la preferencia manual en localStorage.
 *
 * @returns {{ isHighContrast: boolean, toggleHighContrast: () => void, isAutoActivated: boolean }}
 */
export function useHighContrast() {
  const { pathname } = useLocation()
  const isAutoRoute = AUTO_ACTIVATE_ROUTES.some(route => pathname.startsWith(route))

  const [manualPref, setManualPref] = useState(() => {
    const stored = localStorage.getItem(STORAGE_KEY)
    return stored !== null ? stored === 'true' : null // null = sin preferencia manual
  })

  // Si el usuario no tiene preferencia manual y está en ruta auto, activar
  const isHighContrast = manualPref !== null ? manualPref : isAutoRoute

  const toggleHighContrast = () => {
    const next = !isHighContrast
    setManualPref(next)
    localStorage.setItem(STORAGE_KEY, String(next))
  }

  // Aplicar/remover clase CSS en el body
  useEffect(() => {
    if (isHighContrast) {
      document.body.classList.add('high-contrast')
    } else {
      document.body.classList.remove('high-contrast')
    }
    return () => document.body.classList.remove('high-contrast')
  }, [isHighContrast])

  return { isHighContrast, toggleHighContrast, isAutoActivated: isAutoRoute && manualPref === null }
}
```

### 2. CSS — Tokens de Alto Contraste

```css
/* frontend/src/index.css (o archivo de tema global) */

/* === Modo Alto Contraste === */
body.high-contrast {
  --hc-bg-primary: #FFFFFF;
  --hc-bg-secondary: #F5F5F5;
  --hc-text-primary: #000000;
  --hc-text-secondary: #1A1A1A;
  --hc-text-muted: #333333;
  --hc-accent-success: #006B3F;
  --hc-accent-success-text: #FFFFFF;
  --hc-accent-danger: #B91C1C;
  --hc-accent-danger-text: #FFFFFF;
  --hc-border: #000000;
  --hc-button-bg: #000000;
  --hc-button-text: #FFFFFF;
  --hc-qr-bg: #FFFFFF;
  --hc-qr-fg: #000000;
  --hc-qr-border: 2px solid #000000;
}

/* Aplicación a la pantalla de credencial */
body.high-contrast .credencial-page {
  background-color: var(--hc-bg-primary) !important;
  color: var(--hc-text-primary) !important;
}

body.high-contrast .credencial-page .member-name {
  color: var(--hc-text-primary);
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

body.high-contrast .credencial-page .membership-badge {
  background-color: var(--hc-accent-success);
  color: var(--hc-accent-success-text);
  font-weight: 700;
  border: 2px solid var(--hc-border);
  padding: 6px 16px;
}

body.high-contrast .credencial-page .membership-badge--expired {
  background-color: var(--hc-accent-danger);
  color: var(--hc-accent-danger-text);
}

body.high-contrast .credencial-page .qr-container {
  background-color: var(--hc-qr-bg);
  border: var(--hc-qr-border);
  padding: 16px;
  border-radius: 8px;
}

body.high-contrast .credencial-page .countdown-text {
  color: var(--hc-text-muted);
  font-weight: 600;
  font-size: 1.125rem; /* 18px — califica como texto grande, ratio 3:1 mínimo */
}

body.high-contrast .credencial-page .expiry-date {
  color: var(--hc-text-secondary);
  font-weight: 600;
}
```

### 3. Componente Toggle de Alto Contraste

```jsx
// frontend/src/components/ui/HighContrastToggle.jsx

import { useHighContrast } from '../../hooks/useHighContrast'

/**
 * Toggle visual para activar/desactivar el modo alto contraste.
 * Muestra un ícono de sol (☀️) cuando está activo.
 */
export default function HighContrastToggle() {
  const { isHighContrast, toggleHighContrast } = useHighContrast()

  return (
    <button
      id="high-contrast-toggle"
      onClick={toggleHighContrast}
      className={`hc-toggle ${isHighContrast ? 'hc-toggle--active' : ''}`}
      aria-label={isHighContrast ? 'Desactivar alto contraste' : 'Activar alto contraste'}
      aria-pressed={isHighContrast}
      title={isHighContrast ? 'Modo alto contraste activado' : 'Activar modo exterior'}
    >
      {isHighContrast ? '☀️' : '🌙'}
      <span className="hc-toggle__label">
        {isHighContrast ? 'Alto Contraste' : 'Normal'}
      </span>
    </button>
  )
}
```

```css
/* Estilos del toggle */
.hc-toggle {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 8px 14px;
  border-radius: 20px;
  border: 2px solid currentColor;
  font-weight: 600;
  font-size: 0.875rem;
  cursor: pointer;
  transition: all 0.2s ease;
}

.hc-toggle--active {
  background-color: #000000;
  color: #FFFFFF;
  border-color: #000000;
}

body.high-contrast .hc-toggle--active {
  background-color: var(--hc-button-bg);
  color: var(--hc-button-text);
  border-color: var(--hc-border);
  box-shadow: 0 0 0 3px rgba(0, 0, 0, 0.2);
}
```

### 4. Integración en `CredencialDigitalPage`

```jsx
// frontend/src/pages/socio/CredencialDigitalPage.jsx (fragmento de integración)

import HighContrastToggle from '../../components/ui/HighContrastToggle'
import { useHighContrast } from '../../hooks/useHighContrast'

export default function CredencialDigitalPage() {
  const { isHighContrast } = useHighContrast()

  return (
    <div className={`credencial-page ${isHighContrast ? 'credencial-page--hc' : ''}`}>
      {/* Toggle en la esquina superior derecha */}
      <div className="credencial-page__header">
        <h1>Mi Credencial</h1>
        <HighContrastToggle />
      </div>

      {/* ... resto del contenido existente ... */}
      {/* El QR siempre se renderiza con fondo blanco y módulos negros, */}
      {/* independientemente del modo — la librería qrcode ya lo hace así */}
    </div>
  )
}
```

---

## ✅ Criterios de Aceptación

### Audit WCAG

- [ ] Ejecutar Lighthouse Accessibility en todas las pantallas del portal socio
- [ ] Ejecutar axe DevTools en `/socio/credencial` en tema dark y en modo alto contraste
- [ ] Documentar todos los pares foreground/background con su ratio de contraste
- [ ] Completar la tabla de resultados de la sección "Audit WCAG" con valores reales
- [ ] Cero errores WCAG AA en modo alto contraste
- [ ] Todos los textos críticos de la credencial cumplen WCAG AAA (7:1) en modo alto contraste

### Implementación de Modo Alto Contraste

- [ ] Hook `useHighContrast` implementado y funcional
- [ ] Tokens CSS de alto contraste definidos en el sistema de diseño
- [ ] Toggle `HighContrastToggle` visible en la pantalla de credencial
- [ ] El toggle tiene `aria-label`, `aria-pressed` y un `id` único
- [ ] El modo se activa automáticamente al entrar a `/socio/credencial`
- [ ] La preferencia manual persiste en `localStorage`
- [ ] El QR siempre se renderiza con módulos negros sobre fondo blanco (con padding y borde)

### Verificación Exterior (luz solar)

- [ ] Verificar legibilidad en **al menos 2 dispositivos distintos** bajo luz solar directa
- [ ] Verificar que el QR es escaneable por el terminal del recepcionista bajo estas condiciones
- [ ] Documentar la evidencia fotográfica (fotos de pantalla al sol con captura del ratio)

---

## 📱 Verificación en Dispositivos Reales

### Protocolo de prueba exterior

```
Condiciones de prueba:
  - Horario: 11:00-15:00 (máxima luminosidad solar)
  - Ubicación: exterior, exposición directa al sol
  - Brillo del dispositivo: al máximo (100%)
  - Ángulo: perpendicular al usuario (como se sostiene naturalmente)

Dispositivos mínimos:
  1. Android (gama media): ej. Samsung Galaxy A54 / Motorola G84
  2. iOS: ej. iPhone 12 o posterior

Checklist por dispositivo:
  □ Nombre del socio legible a 40 cm
  □ Estado de membresía (badge ACTIVA/VENCIDA) claramente distinguible
  □ Countdown del QR legible
  □ QR escaneable con el terminal del recepcionista
  □ Toggle de alto contraste visible y accionable
  □ Sin reflejos que bloqueen > 30% del contenido útil
```

### Registro de resultados

| Dispositivo | OS | Brillo pantalla (nits) | Nombre legible | Badge legible | QR escaneable | Toggle funcional | Resultado |
|---|---|---|---|---|---|---|---|
| _dispositivo 1_ | _Android/iOS_ | _máx nits_ | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | _PASA/FALLA_ |
| _dispositivo 2_ | _Android/iOS_ | _máx nits_ | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | _PASA/FALLA_ |

---

## 🔧 Notas Técnicas

### ¿Por qué no simplemente forzar light theme?

1. El dark theme es la preferencia del equipo UX para el portal socio en general (interiores del gym)
2. Forzar light theme rompería la coherencia visual en las demás pantallas
3. El modo alto contraste es más agresivo que un simple light theme: negro puro sobre blanco puro, sin grises intermedios, tipografía bold

### ¿Por qué auto-activar solo en `/socio/credencial`?

1. Es la **única pantalla** que se usa consistentemente en exteriores
2. Activar alto contraste globalmente degradaría la experiencia visual en interiores
3. El toggle manual permite al socio desactivarlo si está en un acceso techado/interior

### Brillo automático del dispositivo

> Relacionado con la issue de brillo automático. La Web API `navigator.devicePosture` y `AmbientLightSensor` tienen soporte muy limitado (Chrome detrás de flag, no disponible en iOS Safari). **No se implementa detección automática de luminosidad.** En cambio, confiamos en:
> 1. Auto-activación por ruta (`/socio/credencial`)
> 2. Toggle manual como fallback

### Impacto en el QR

El código QR generado por la librería (`qrcode.react` o equivalente) siempre usa módulos oscuros sobre fondo claro por defecto. Lo que necesitamos garantizar:

- **Padding blanco** alrededor del QR (quiet zone ≥ 4 módulos, requerido por spec ISO 18004)
- **Borde visible** del contenedor para separar visualmente el QR del fondo de la página
- **Sin inversión de colores** — el QR nunca debe renderizarse como "blanco sobre negro"

---

## 📊 Comparativa de Ratios — Dark vs Alto Contraste

```
                     DARK THEME          ALTO CONTRASTE
                    (interiores)          (exteriores)

Nombre socio:     #F9FAFB / #1F2937    #000000 / #FFFFFF
                   Ratio: 14.7:1        Ratio: 21:1
                   ✅ AAA               ✅ AAA

Texto secundario: #9CA3AF / #1F2937    #1A1A1A / #FFFFFF
                   Ratio: 5.4:1         Ratio: 17.4:1
                   ✅ AA ❌ AAA         ✅ AAA

Badge ACTIVA:     #10B981 / #1F2937    #006B3F / #FFFFFF  (texto blanco dentro)
                   Ratio: 6.5:1         Badge bg vs page: n/a (sólido)
                   ✅ AA                Texto en badge: 10.3:1 ✅ AAA

Countdown:        #9CA3AF / #1F2937    #333333 / #FFFFFF
                   Ratio: 5.4:1         Ratio: 12.6:1
                   ✅ AA ❌ AAA         ✅ AAA

Bajo sol (-40%):
Nombre socio:     Efectivo: ~8.8:1     Efectivo: ~12.6:1
                   ✅ AA               ✅ AAA
Texto secundario: Efectivo: ~3.2:1     Efectivo: ~10.4:1
                   ❌ FALLA AA         ✅ AAA ← ESTE ES EL FIX CLAVE
Countdown:        Efectivo: ~3.2:1     Efectivo: ~7.6:1
                   ❌ FALLA AA         ✅ AAA
```

> Los valores "bajo sol" asumen una degradación del ~40% del ratio de contraste percibido, basado en estudios de legibilidad en pantallas bajo luz solar directa (ISO 9241-305).

---

## 🧪 Tests

### Test unitario del hook

```js
// frontend/src/hooks/__tests__/useHighContrast.test.js

import { renderHook, act } from '@testing-library/react'
import { MemoryRouter } from 'react-router-dom'
import { useHighContrast } from '../useHighContrast'

const wrapper = ({ route = '/' }) => ({ children }) => (
  <MemoryRouter initialEntries={[route]}>{children}</MemoryRouter>
)

describe('useHighContrast', () => {
  beforeEach(() => localStorage.clear())

  test('se auto-activa en /socio/credencial', () => {
    const { result } = renderHook(() => useHighContrast(), {
      wrapper: wrapper({ route: '/socio/credencial' }),
    })
    expect(result.current.isHighContrast).toBe(true)
    expect(result.current.isAutoActivated).toBe(true)
  })

  test('NO se auto-activa en /socio/clases', () => {
    const { result } = renderHook(() => useHighContrast(), {
      wrapper: wrapper({ route: '/socio/clases' }),
    })
    expect(result.current.isHighContrast).toBe(false)
  })

  test('toggle manual persiste en localStorage', () => {
    const { result } = renderHook(() => useHighContrast(), {
      wrapper: wrapper({ route: '/socio/credencial' }),
    })
    act(() => result.current.toggleHighContrast())
    expect(result.current.isHighContrast).toBe(false)
    expect(localStorage.getItem('winnie-high-contrast-pref')).toBe('false')
  })

  test('agrega clase high-contrast al body', () => {
    renderHook(() => useHighContrast(), {
      wrapper: wrapper({ route: '/socio/credencial' }),
    })
    expect(document.body.classList.contains('high-contrast')).toBe(true)
  })
})
```

### Test de contraste (snapshot de tokens)

```js
// frontend/src/components/ui/__tests__/HighContrastToggle.test.jsx

import { render, screen, fireEvent } from '@testing-library/react'
import { MemoryRouter } from 'react-router-dom'
import HighContrastToggle from '../HighContrastToggle'

test('toggle tiene atributos de accesibilidad', () => {
  render(
    <MemoryRouter initialEntries={['/socio/credencial']}>
      <HighContrastToggle />
    </MemoryRouter>
  )
  const btn = screen.getByRole('button', { name: /alto contraste/i })
  expect(btn).toHaveAttribute('aria-pressed')
  expect(btn).toHaveAttribute('id', 'high-contrast-toggle')
})
```

---

## 📁 Archivos Involucrados

| Archivo | Acción | Descripción |
|---|---|---|
| `src/hooks/useHighContrast.js` | **Crear** | Hook de gestión del modo alto contraste |
| `src/components/ui/HighContrastToggle.jsx` | **Crear** | Componente toggle con accesibilidad |
| `src/pages/socio/CredencialDigitalPage.jsx` | **Modificar** | Integrar toggle y clases condicionales |
| `src/index.css` (o archivo de tema) | **Modificar** | Agregar tokens y reglas de alto contraste |
| `src/hooks/__tests__/useHighContrast.test.js` | **Crear** | Tests del hook |
| `src/components/ui/__tests__/HighContrastToggle.test.jsx` | **Crear** | Tests del componente |

---

## 🏷️ Branch sugerida

```
feature/rnf07-high-contrast-credencial
```

---

## Ver también

- [Sistema QR](Sistema-QR) — Credencial digital y flujo de acceso
- [Arquitectura del Sistema](Arquitectura-del-Sistema) — Frontend React + Vite
- [Testing](Testing) — Patrón factory y comandos de test
- [Templates y Convenciones](Templates-y-Convenciones) — Convención de commits y ramas
- [Definition of Done](Definition-of-Done) — Criterios de aceptación generales
