# 🎨 UI Kit: Tribu del papel

## 1. Fundaciones Visuales

### 1.1. Paleta de Colores

| Categoría | Token | Valor | Uso sugerido |
| --- | --- | --- | --- |
| Colores de marca | `color-brand-primary` | `#54DBC7` | Elementos destacados, banners, acentos importantes |
| | `color-brand-secondary` | `#006B5F` | Botones principales (CTA), enlaces, encabezados de sección |
| Neutros claros | `color-neutral-white` | `#FFFFFF` | Fondos de contenedores, tarjetas, texto sobre fondo oscuro |
| | `color-neutral-light-bg` | `#F8F9FA` | Fondo general de la aplicación/sitio web |
| | `color-neutral-border` | `#E9ECEF` | Líneas divisorias, bordes de inputs y tarjetas |
| Neutros oscuros | `color-neutral-dark-text` | `#1A1D20` | Texto principal, títulos de alta prioridad |
| | `color-neutral-muted` | `#6C757D` | Texto secundario, descripciones cortas, placeholders |
| Estados | `color-status-success` | `#28A745` | Confirmación de compra, stock disponible |
| | `color-status-error` | `#DC3545` | Error en formularios, fuera de stock |

### 1.2. Tipografía

Tipografía moderna y legible (ej. Google Sans, Inter o Roboto), con escala modular:

| Estilo | Tamaño / Peso / Line-height | Uso |
| --- | --- | --- |
| Heading 1 | 32px / Bold / 1.25 | Títulos de páginas principales |
| Heading 2 | 24px / SemiBold / 1.3 | Secciones del catálogo, títulos de tarjetas |
| Subtitle | 18px / Medium / 1.4 | Categorías, nombres de productos destacados |
| Body Regular | 16px / Regular / 1.5 | Descripciones de productos, textos informativos |
| Caption | 12px / Regular / 1.4 | Precios anteriores, detalles técnicos, avisos de stock |

### 1.3. Iconografía y Formas

- **Estilo de iconos:** líneas delgadas y limpias (outlined), consistentes con una identidad de librería moderna.
- **Iconos core:** carrito de compras, buscar (lupa), usuario/perfil, favoritos (corazón), ubicación, filtros, papel/hoja.
- **Border radius:**
  - `radius-sm` (4px): checkboxes, inputs individuales.
  - `radius-md` (8px): botones, tarjetas de productos, alertas emergentes.
  - `radius-lg` (16px): modales, bottom sheets en la app móvil.

## 2. Componentes de Interfaz

### 2.1. Botones

| Tipo | Estado | Fondo | Texto | Borde |
| --- | --- | --- | --- | --- |
| Principal (Primary CTA) | Default | `#006B5F` | `#FFFFFF` | — |
| | Hover / Presionado | `#004D44` | `#FFFFFF` | — |
| | Deshabilitado | `#E9ECEF` | `#6C757D` | — |
| Secundario | Default | Transparente | `#006B5F` | 1px sólido `#006B5F` |
| | Hover / Presionado | `#54DBC7` (10% opacidad) | `#006B5F` | 1px sólido `#006B5F` |
| Acento (Brand Highlight) | Default | `#54DBC7` | `#1A1D20` | — |

### 2.2. Campos de Entrada

- **Inactivo:** fondo `#FFFFFF`, borde `#E9ECEF`, placeholder `#6C757D`.
- **Activo (focus):** borde `#006B5F` (2px).
- **Error:** borde `#DC3545`, con mensaje de validación inferior en rojo.

### 2.3. Tarjeta de Producto

1. **Contenedor:** fondo `#FFFFFF`, borde suave `#E9ECEF`, esquinas de 8px.
2. **Área visual:** espacio superior cuadrado para la foto del artículo.
3. **Información:** categoría en texto atenuado (`color-neutral-muted`), nombre del producto en texto principal (`color-neutral-dark-text`), precio destacado (18px / SemiBold).
4. **Acción rápida:** botón iconográfico inferior derecho (ícono de carrito sobre fondo `#54DBC7`) para agregar directamente.

## 3. Decisiones de diseño confirmadas

- **Estilo visual:** amigable y suave, con esquinas bien redondeadas (mínimo 16px a 24px).
- **Navegación (MVP):** exclusivamente plana, mediante carruseles horizontales de píldoras/chips.
- **Navegación (backlog / wishlist):** categorías jerárquicas con submenús anidados, a futuro.
- **Plataforma:** Mobile-first, con áreas interactivas de 48x48px mínimo para uso ágil a una mano.

Ver también: [Inventario de pantallas](inventario-pantallas.md) para el detalle de flujos ya prototipados en Figma.
