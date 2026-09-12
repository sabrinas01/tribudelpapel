
# 📄 PRD: Tribu del papel (v1.0 - MVP)

**Proyecto:** Tribu del papel

**Plataforma:** App Móvil & Web Responsive (*Mobile-First*)

**Estado:** Definición de requerimientos técnicos basados en Figma

---

## 1. Visión & Objetivos del Producto

* **Visión:** Ser la plataforma e-commerce de librería y papelería más ágil, moderna e intuitiva del mercado, pensada para la compra rápida desde dispositivos móviles.
* **Objetivo del MVP:** Lanzar una aplicación web/móvil optimizada que permita a los usuarios explorar categorías en una estructura plana, seleccionar artículos y completar la compra sin fricción en menos de 3 minutos.

---

## 2. Sistema de Diseño y UI (Especificaciones Figma)

| Elemento | Especificación / Token | Uso en Interfaz |
| --- | --- | --- |
| **Color Primario** | `#54DBC7` | Destacados, botones de acción rápida, banners. |
| **Color Secundario** | `#006B5F` | Botones CTA principales, encabezados, estados interactivos. |
| **Neutros** | `#FFFFFF`, `#F8F9FA`, `#1A1D20` | Fondos de tarjetas, superficies y texto de alto contraste. |
| **Bordes / Estilo** | Soft UI / Esquinas redondeadas (`16px` - `24px`) | Tarjetas de productos, contenedores de búsqueda e insumos. |
| **Navegación** | Estructura plana por Píldoras/Chips | Categorías horizontales sin submenús profundos. |

---

## 3. Requerimientos Funcionales (Módulos del MVP)

### 3.0. Módulo 0: Autenticación

* **RF-0.1 (Registro):** Alta de cuenta con manejo explícito de caso exitoso y caso fallido.
* **RF-0.2 (Inicio de sesión):** Login con email/usuario y contraseña.
* **RF-0.3 (Recuperación de contraseña):** Flujo de recuperación con confirmación de éxito y validación de coincidencia de contraseñas.
* **RF-0.4 (Verificación en dos pasos - 2FA):** Verificación por número de teléfono: ingreso del número (con manejo de error), recepción de PIN e ingreso de PIN (con manejo de error).

### 3.1. Módulo 1: Catálogo & Navegación Principal (Home)

* **RF-1.1 (Barra de Búsqueda):** Input de búsqueda superior tipo *Sticky Bar* con soporte para búsqueda en tiempo real por nombre de producto o palabra clave.
* **RF-1.2 (Filtros de Categoría):** Carrusel horizontal deslizable con botones de píldora (*Filter Chips*) para filtrado plano directo ([Todos], [Cuadernos], [Escritura], [Arte], etc.).
* **RF-1.3 (Grilla de Productos):** Layout de 2 columnas para mobile con tarjetas redondeadas que muestran: foto, título, precio y un botón iconográfico de adición rápida al carrito en color primario (`#54DBC7`).
* **RF-1.4 (Navegación Inferior):** *Bottom Navigation Bar* fija con 4 accesos: **Inicio**, **Buscar**, **Favoritos** y **Carrito**.
* **RF-1.5 (Carrusel de Home):** Sección destacada con carrusel de productos más vendidos y testimonios de clientes.

### 3.2. Módulo 2: Detalle del Producto (PDP)

* **RF-2.1 (Visualización):** Galería de imágenes en formato carrusel horizontal con indicador de puntos.
* **RF-2.2 (Selección):** Contador de unidades (`+` / `-`) con diseño de esquinas suavizadas.
* **RF-2.3 (Acción Principal):** Botón flotante inferior (*Bottom Sticky CTA*) en color secundario (`#006B5F`) con el texto **"Agregar al Carrito"**.

### 3.3. Módulo 3: Carrito & Checkout Simplificado

* **RF-3.1 (Resumen):** Lista de artículos seleccionados con ajuste de cantidades y opción de eliminación directa.
* **RF-3.2 (Costos):** Desglose automático de subtotal, costo estimado de envío y total final.
* **RF-3.3 (Pago):** Checkout rápido optimizado para mobile en un solo paso (datos de entrega + integración de pasarela de pago) .

---

## 4. Requerimientos No Funcionales (RNF)

* **RNF-1 (Usabilidad y Accesibilidad):** Todas las áreas de toque (*touch targets*) deben cumplir con la norma de diseño mobile de al menos **48x48px**.
* **RNF-2 (Performance):** Tiempo de respuesta e interactividad de la interfaz inferior a 2 segundos en conexiones móviles.
* **RNF-3 (Estructura de Componentes):** Nombres de componentes y variables de diseño en Figma sincronizados con los tokens del proyecto.

---

## 5. Referencias

* **[UI Kit](ui-kit.md):** sistema de diseño completo (colores, tipografía, componentes).
* **[Inventario de pantallas](inventario-pantallas.md):** relevamiento del prototipo en Figma, incluye el detalle del flujo de autenticación/2FA.
