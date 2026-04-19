Para implementar un sistema de diseño robusto, escalable y con modos de densidad (Compacto, Base, Grande) usando **solo CSS puro** y unidades `rem`, debes seguir una arquitectura de **Tokens Semánticos**.

Aquí tienes la guía detallada de nomenclatura, estructura y la implementación de los 3 modos de vista.

### 1. Reglas de Nomenclatura (Naming Convention)

Para que el sistema sea mantenible, los nombres de las variables (tokens) deben seguir un patrón predecible. Te sugiero la estructura:

`--{dominio}-{categoria}-{propiedad}-{escala/variante}`

*   **Dominio:** `ui` (para diferenciar de variables de negocio o JS).
*   **Categoría:** `color`, `space`, `font`, `radius`.
*   **Propiedad:** `primary`, `bg`, `size`, `padding`.
*   **Escala:** `1`, `2`, `4`, `sm`, `lg`.

**Ejemplos:**
*   `--ui-color-brand-primary` (Color de marca principal)
*   `--ui-space-4` (Espacio nivel 4)
*   `--ui-font-size-base` (Tamaño de fuente base)

### 2. Implementación de Tokens y Modos de Densidad

La clave para los modos **Compacto, Base y Grande** no es cambiar el CSS de cada componente, sino **redefinir los valores de las variables** según el atributo de densidad seleccionado en el `<html>` o `<body>`.

Usaremos `rem` para que todo escale proporcionalmente respecto al tamaño de fuente raíz (normalmente 16px).

```css
/* =========================================
   1. CONFIGURACIÓN DE CAPAS
   ========================================= */
@layer tokens, base, utilities, components;

/* =========================================
   2. TOKENS (DESIGN SYSTEM)
   ========================================= */
@layer tokens {
  /* --- MODO BASE (Por defecto) --- */
  :root {
    /* 1. COLORES (Estándar UI/UX: Contraste WCAG AA/AAA) */
    /* Primario: Acción principal */
    --ui-color-brand-primary: #2563eb;       /* Azul accesible */
    --ui-color-brand-primary-hover: #1d4ed8;
    
    /* Secundario: Acción secundaria o acento */
    --ui-color-brand-secondary: #7c3aed;     /* Violeta */
    --ui-color-brand-secondary-hover: #6d28d9;

    /* Neutros (Para textos y fondos) */
    --ui-color-text-main: #111827;           /* Gris muy oscuro (casi negro) */
    --ui-color-text-muted: #6b7280;          /* Gris medio para descripciones */
    --ui-color-bg-body: #ffffff;
    --ui-color-bg-surface: #f9fafb;          /* Gris muy claro para tarjetas */
    --ui-color-border: #e5e7eb;

    /* 2. ESPACIADO (Escala de 4px base convertida a rem) */
    /* 1rem = 16px (asumiendo root standard) */
    --ui-space-1: 0.25rem; /* 4px */
    --ui-space-2: 0.5rem;  /* 8px */
    --ui-space-3: 0.75rem; /* 12px */
    --ui-space-4: 1rem;    /* 16px */
    --ui-space-6: 1.5rem;  /* 24px */
    --ui-space-8: 2rem;    /* 32px */

    /* 3. TIPOGRAFÍA */
    --ui-font-family: system-ui, -apple-system, sans-serif;
    --ui-font-size-xs: 0.75rem;  /* 12px */
    --ui-font-size-sm: 0.875rem; /* 14px */
    --ui-font-size-base: 1rem;   /* 16px */
    --ui-font-size-lg: 1.125rem; /* 18px */
    --ui-font-size-xl: 1.25rem;  /* 20px */
    
    /* Line-height ajustado para legibilidad */
    --ui-line-height-tight: 1.25;
    --ui-line-height-normal: 1.5;

    /* 4. BORDES */
    --ui-radius-sm: 0.25rem;
    --ui-radius-md: 0.375rem;
    --ui-radius-lg: 0.5rem;
  }

  /* --- MODO COMPACTO (Densidad Alta) --- */
  /* Ideal para dashboards con mucha data. Espacios reducidos, fuentes ligeramente menores. */
  :root[data-density="compact"] {
    /* Reducimos la escala de espacios ~20% */
    --ui-space-1: 0.15rem; 
    --ui-space-2: 0.35rem;
    --ui-space-3: 0.55rem;
    --ui-space-4: 0.75rem; /* Antes 1rem */
    --ui-space-6: 1rem;
    --ui-space-8: 1.5rem;

    /* Fuentes ligeramente más pequeñas */
    --ui-font-size-sm: 0.75rem;
    --ui-font-size-base: 0.875rem; /* 14px */
    --ui-font-size-lg: 1rem;
    
    /* Line-height más ajustado para ahorrar verticalidad */
    --ui-line-height-normal: 1.35; 
  }

  /* --- MODO GRANDE (Densidad Baja / Accesibilidad) --- */
  /* Ideal para pantallas táctiles o usuarios con dificultad visual. */
  :root[data-density="large"] {
    /* Aumentamos espacios ~25% */
    --ui-space-1: 0.35rem;
    --ui-space-2: 0.75rem;
    --ui-space-3: 1rem;
    --ui-space-4: 1.25rem; /* Antes 1rem */
    --ui-space-6: 2rem;
    --ui-space-8: 2.5rem;

    /* Fuentes más grandes */
    --ui-font-size-sm: 1rem;
    --ui-font-size-base: 1.125rem; /* 18px */
    --ui-font-size-lg: 1.375rem;

    /* Line-height más amplio para lectura cómoda */
    --ui-line-height-normal: 1.6;
  }
}

/* =========================================
   3. BASE (RESET & GLOBAL)
   ========================================= */
@layer base {
  *, *::before, *::after {
    box-sizing: border-box;
  }

  body {
    font-family: var(--ui-font-family);
    font-size: var(--ui-font-size-base); /* Usa el token */
    line-height: var(--ui-line-height-normal); /* Usa el token */
    color: var(--ui-color-text-main);
    background-color: var(--ui-color-bg-body);
    margin: 0;
  }
}

/* =========================================
   4. UTILITIES (Ejemplos de uso de tokens)
   ========================================= */
@layer utilities {
  /* Colores */
  .text-primary { color: var(--ui-color-brand-primary); }
  .bg-surface { background-color: var(--ui-color-bg-surface); }
  
  /* Espaciado (Usan las variables que cambian según densidad) */
  .p-4 { padding: var(--ui-space-4); }
  .m-4 { margin: var(--ui-space-4); }
  .gap-4 { gap: var(--ui-space-4); }
  
  /* Tipografía */
  .text-sm { font-size: var(--ui-font-size-sm); }
  .text-lg { font-size: var(--ui-font-size-lg); }
}

/* =========================================
   5. COMPONENTES (Ejemplo Práctico)
   ========================================= */
@layer components {
  .btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    /* El padding usa el token, así que crecerá en modo Grande */
    padding: var(--ui-space-2) var(--ui-space-4); 
    font-size: var(--ui-font-size-sm);
    font-weight: 600;
    border-radius: var(--ui-radius-md);
    cursor: pointer;
    border: 1px solid transparent;
    transition: all 0.2s;
  }

  .btn-primary {
    background-color: var(--ui-color-brand-primary);
    color: #ffffff; /* Contraste asegurado */
  }

  .btn-primary:hover {
    background-color: var(--ui-color-brand-primary-hover);
  }

  .card {
    background-color: var(--ui-color-bg-surface);
    border: 1px solid var(--ui-color-border);
    border-radius: var(--ui-radius-lg);
    padding: var(--ui-space-6); /* Espacio interno adaptable */
  }
}
```

### 3. Cómo activar los modos en HTML

No necesitas JavaScript complejo. Solo cambia el atributo `data-density` en la etiqueta `<html>` o `<body>`.

```html
<!-- VISTA BASE (Por defecto, no necesita atributo) -->
<html lang="es">
  <body>
    <button class="btn btn-primary">Botón Base</button>
  </body>
</html>

<!-- VISTA COMPACTA -->
<html lang="es" data-density="compact">
  <body>
    <!-- Los paddings y fuentes se reducirán automáticamente -->
    <button class="btn btn-primary">Botón Compacto</button>
  </body>
</html>

<!-- VISTA GRANDE -->
<html lang="es" data-density="large">
  <body>
    <!-- Los paddings y fuentes aumentarán automáticamente -->
    <button class="btn btn-primary">Botón Grande</button>
  </body>
</html>
```

### 4. Consideraciones de UI/UX en esta implementación

Para que esto sea un estándar profesional, ten en cuenta lo siguiente en tu CSS:

1.  **Contraste de Color (WCAG):**
    *   En el ejemplo, `--ui-color-text-main` es muy oscuro (`#111827`) sobre fondo blanco. Esto cumple con AA/AAA.
    *   Evita usar el color primario puro para texto pequeño sobre blanco si es muy claro. Usa las variantes `hover` o más oscuras para texto.

2.  **Touch Targets (Zonas táctiles):**
    *   En el modo **Grande**, asegúrate de que los botones (`.btn`) tengan al menos **44px de alto**.
    *   Como estamos usando `padding: var(--ui-space-2) var(--ui-space-4)` y aumentando el `font-size` en modo grande, el botón crecerá naturalmente.
    *   *Tip:* En `:root[data-density="large"]`, puedes forzar un `min-height: 44px` en la clase `.btn` si las variables no son suficientes.

3.  **Jerarquía Visual:**
    *   Aunque el modo Compacto reduce todo, **no reduzcas demasiado el contraste** ni el `line-height`. En el ejemplo, ajusté `--ui-line-height-normal` a `1.35` en compacto (mínimo recomendado para texto pequeño) y `1.6` en grande para facilitar la lectura.

4.  **Persistencia (JavaScript Mínimo):**
    *   Aunque el CSS es puro, para guardar la preferencia del usuario necesitarás un tiny script que guarde la elección en `localStorage` y aplique el atributo al cargar:
    ```javascript
    // Ejemplo mínimo JS para persistencia
    const density = localStorage.getItem('ui-density') || 'base';
    document.documentElement.setAttribute('data-density', density);
    ```

### 5. Ventajas de este enfoque

1.  **Mantenibilidad Centralizada:** Si quieres que el modo "Compacto" sea aún más pequeño, solo cambias los valores en `:root[data-density="compact"]`. No tocas ni un solo componente.
2.  **Proporcionalidad:** Al usar `rem` en los valores de las variables, si en el futuro decides cambiar el tamaño base del navegador, todo tu sistema respeta esa decisión.
3.  **Rendimiento:** El navegador solo recalcula las variables CSS, es extremadamente rápido comparado con cambiar clases en miles de elementos.
4.  **Accesibilidad:** El modo `large` sirve como una herramienta nativa de accesibilidad para usuarios que necesitan más espacio y texto más grande sin usar el zoom del navegador (que a veces rompe layouts).

Esta estructura te da una base sólida, profesional y escalable sin depender de herramientas de compilación.