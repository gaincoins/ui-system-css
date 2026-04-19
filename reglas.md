**7 Principios Base** para guiarte en esta implementación manual:

### 1. Convención de Nombres Estricta (Sintaxis)
Sin un compilador que interprete lógica, el nombre de la clase debe ser literalmente lo que hace.
*   **Regla:** `propiedad-abreviada` + `-` + `valor`.
*   **Ejemplo:** `.m-4` (margin 4), `.text-center`, `.bg-blue`.
*   **Por qué:** Permite que cualquier desarrollador lea el HTML y entienda el estilo sin ver el CSS.
*   **Consejo:** Mantén una "hoja de trucos" (cheatsheet) documentada, ya que no habrá autocompletado inteligente sin plugins.

### 2. Variables CSS como "Archivo de Configuración"
Ya no puedes usar un `tailwind.config.js`. Tu configuración vive en `:root`.
*   **Regla:** Define todos los valores repetitivos (colores, espacios, fuentes) como Custom Properties.
*   **Implementación:**
    ```css
    :root {
      --space-4: 1rem;
      --color-primary: #3b82f6;
    }
    .p-4 { padding: var(--space-4); }
    .bg-primary { background-color: var(--color-primary); }
    ```
*   **Beneficio:** Si quieres cambiar el espaciado base, solo lo cambias en `:root` y se actualiza everywhere.

### 3. Gestión de Especificidad con `@layer`
En CSS puro, el orden de escritura importa mucho. Si escribes `.text-red` después de `.text-blue`, ganará el rojo. Esto es peligroso.
*   **Regla:** Usa la regla `@layer` para definir prioridades explícitas.
*   **Orden recomendado:**
    1.  `@layer base` (Reset, estilos de etiquetas HTML).
    2.  `@layer components` (Clases compuestas como `.btn`).
    3.  `@layer utilities` (Clases atómicas como `.p-4`).
*   **Código:**
    ```css
    @layer base, components, utilities;
    /* Aunque escribas utilities antes en el archivo, 
       los components tendrán prioridad si hay conflicto */
    ```

### 4. Variantes de Estado (Hover, Focus) con Escapado
Tailwind usa `hover:bg-red`. En CSS puro, no puedes tener dos selectores en uno, pero puedes simularlo usando la barra invertida `\` para escapar los dos puntos en el nombre de la clase.
*   **Regla:** Crea clases que incluyan el estado en el nombre y usa el pseudo-elemento correspondiente.
*   **Implementación:**
    ```css
    /* Clase en HTML: class="hover:bg-primary" */
    .hover\:bg-primary:hover {
      background-color: var(--color-primary);
    }
    ```
*   **Nota:** El `\: ` es necesario para que el CSS entienda que los dos puntos son parte del nombre de la clase, no un selector de pseudo-clase estándar.

### 5. Responsividad Manual (Media Queries)
Sin compilador, no puedes escribir `md:w-50` y esperar que se genere la media query automáticamente. Tienes que envolver las clases.
*   **Regla:** Agrupa las utilidades responsivas dentro de sus `@media` correspondientes.
*   **Implementación:**
    ```css
    /* Mobile First por defecto */
    .w-full { width: 100%; }

    /* Tablet */
    @media (min-width: 768px) {
      .md\:w-1/2 { width: 50%; }
      .md\:flex { display: flex; }
    }
    ```
*   **Consecuencia:** Tu archivo CSS será más largo porque debes declarar las clases dentro de los breakpoints.

### 6. Limitación Consciente del Inventario
En Tailwind JIT, puedes usar `mt-[13px]` y se genera al vuelo. En CSS puro, **si no lo escribes, no existe**.
*   **Regla:** Define un conjunto limitado y cerrado de utilidades. No intentes cubrir el 100% de casos posibles.
*   **Ejemplo:** Decide que solo tendrás escalas de margen del 1 al 10 (`m-1`...`m-10`). No escribas `m-11`, `m-12` a menos que sea estrictamente necesario.
*   **Objetivo:** Mantener el archivo `.css` bajo de peso (idealmente menos de 50kb - 100kb sin comprimir).

### 7. Organización Modular (Importación)
No escribas todo en un solo archivo `style.css` de 5000 líneas.
*   **Regla:** Usa `@import` (nativo del CSS) para separar por categorías.
*   **Estructura de carpetas:**
    ```text
    /css
      main.css        (Archivo principal con los @import)
      /tokens         (variables.css)
      /base           (reset.css)
      /utilities      (spacing.css, colors.css, layout.css)
      /components     (buttons.css, cards.css)
    ```
*   **En `main.css`:**
    ```css
    @import 'tokens/variables.css';
    @import 'base/reset.css';
    @import 'utilities/spacing.css';
    /* ... */
    ```
*   **Nota:** En producción, idealmente deberías concatenar estos archivos manualmente o con una herramienta muy simple, ya que `@import` puede causar múltiples peticiones HTTP si no se maneja bien.

---

### Resumen de la Estructura Base (Plantilla)

Aquí tienes un esqueleto listo para copiar y empezar tu implementación manual:

```css
/* 1. DEFINICIÓN DE CAPAS */
@layer base, utilities, components;

/* 2. TOKENS (CONFIGURACIÓN) */
@layer base {
  :root {
    --space-1: 0.25rem;
    --space-2: 0.5rem;
    --color-primary: #3b82f6;
  }
}

/* 3. UTILIDADES (ESCRITAS MANUALMENTE) */
@layer utilities {
  /* Spacing */
  .p-4 { padding: var(--space-4); }
  .m-4 { margin: var(--space-4); }

  /* Colors */
  .bg-primary { background-color: var(--color-primary); }
  
  /* States (Hover) */
  .hover\:bg-primary:hover { background-color: var(--color-primary); }

  /* Responsive (Manual Media Query) */
  @media (min-width: 768px) {
    .md\:p-8 { padding: var(--space-8); }
  }
}

/* 4. COMPONENTES (OPCIONAL) */
@layer components {
  .btn {
    padding: var(--space-2) var(--space-4);
    border-radius: 0.25rem;
  }
}
```

### Ventajas y Desventajas de este enfoque (CSS Puro)

| Ventajas | Desventajas |
| :--- | :--- |
| **Cero Dependencias:** No necesitas `npm`, `node`, ni build steps. | **Mantenimiento Alto:** Cambiar una escala requiere Buscar/Reemplazar manual. |
| **Navegador Nativo:** Funciona en cualquier navegador moderno sin polyfills. | **Archivo Más Grande:** Tienes que incluir clases que quizás no uses (no hay tree-shaking). |
| **Fácil de Entender:** Lo que ves en el CSS es lo que hay. | **Sin Validación:** Si escribes `p-5` y no existe en el CSS, no hay error, simplemente no hace nada. |
| **Rápido para Prototipos:** Copiar y pegar en un `<style>` tag. | **Responsividad Tediosa:** Escribir media queries para cada clase utilitaria cansa rápido. |

### Conclusión
Si tu objetivo es **aprender**, **crear un sistema pequeño** o **evitar la complejidad de build tools**, esta es una ruta excelente. Te obligará a entender realmente cómo funciona la cascada CSS.
