
# 📄 Especificación de Requerimientos de Software (SRS)

## 1. Introducción al Proyecto

El proyecto "Tribu del papel" consiste en desarrollar una aplicación y un sitio web para comercializar artículos de librería. El objetivo principal de este Producto Mínimo Viable (MVP) es lanzar una aplicación web/móvil optimizada que permita a los usuarios explorar el catálogo, seleccionar artículos y completar una compra rápida en menos de tres minutos.

## 2. Descripción General del Sistema

La plataforma está fundamentada en principios de agilidad y accesibilidad, apuntando a un uso sin fricciones.

* 
**Enfoque de Plataforma:** Se desarrollará priorizando la experiencia móvil (Mobile-First), abarcando tanto una App Móvil como una Web Responsive.


* 
**Estrategia de Navegación:** El sistema utilizará una estructura plana de categorías horizontales sin recurrir a submenús profundos.


* 
**Estilo Visual Base:** La interfaz adoptará un estilo de "Soft UI" amigable, caracterizado por el uso de esquinas redondeadas de entre 16px y 24px.



---

## 3. Requerimientos Funcionales (RF)

A continuación se detallan las capacidades que el sistema debe proveer, organizadas por módulos de usuario.

| Módulo | Código | Descripción del Requerimiento |
| --- | --- | --- |
| **Autenticación** | RF-0.1 | El sistema permitirá el registro de una nueva cuenta, contemplando de forma explícita los casos de registro exitoso y fallido.

 |
|  | RF-0.2 | El sistema permitirá el inicio de sesión de usuarios ya registrados.

 |
|  | RF-0.3 | El sistema proveerá un flujo de recuperación de contraseña, incluyendo la validación de coincidencia de contraseñas y la confirmación de recuperación exitosa.

 |
|  | RF-0.4 | El sistema implementará verificación en dos pasos (2FA) por número de teléfono: ingreso del número (con manejo de error), recepción de un PIN por ese medio, e ingreso del PIN (con manejo de error).

 |
| **Home y Catálogo** | RF-1.1 | Se implementará un input de búsqueda superior tipo *Sticky Bar* que soporte búsqueda en tiempo real por nombre de producto o palabra clave.

 |
|  | RF-1.2 | El sistema integrará un carrusel horizontal deslizable compuesto por botones de píldora (*Filter Chips*) para un filtrado plano directo.

 |
|  | RF-1.3 | La grilla de productos para móviles debe mostrar un layout de dos columnas, incluyendo foto, título, precio y un botón iconográfico de adición rápida al carrito.

 |
|  | RF-1.4 | La vista principal incluirá una barra de navegación inferior fija (*Bottom Navigation Bar*) con cuatro accesos: Inicio, Buscar, Favoritos y Carrito.

 |
|  | RF-1.5 | La pantalla de Inicio incluirá un carrusel destacado de productos más vendidos y testimonios de clientes.

 |
| **Detalle de Producto (PDP)** | RF-2.1 | La ficha del artículo presentará una galería de imágenes en formato carrusel horizontal apoyada por un indicador visual de puntos.

 |
|  | RF-2.2 | El usuario dispondrá de un contador interactivo para la selección de unidades (+ / -) con esquinas suavizadas.

 |
|  | RF-2.3 | La pantalla contará con un botón flotante inferior (*Bottom Sticky CTA*) que ejecutará la acción de "Agregar al Carrito".

 |
| **Carrito y Checkout** | RF-3.1 | La vista del carrito mostrará una lista de los artículos seleccionados, permitiendo ajustar las cantidades o eliminar productos de forma directa.

 |
|  | RF-3.2 | El sistema calculará y mostrará un desglose automático que incluya el subtotal, el costo estimado del envío y el total final a pagar.

 |
|  | RF-3.3 | Se habilitará un proceso de *checkout* rápido en un solo paso, combinando los datos de entrega con la integración de la pasarela de pago.

 |

---

## 4. Requerimientos No Funcionales (RNF)

* 
**RNF-1 Usabilidad y Accesibilidad:** Todas las áreas interactivas (*touch targets*) de la aplicación deben medir al menos 48x48px para cumplir con las normativas estándar de diseño móvil.


* 
**RNF-2 Rendimiento:** El tiempo de respuesta y la interactividad general de la interfaz deberá mantenerse por debajo de los 2 segundos operando bajo conexiones móviles.


* 
**RNF-3 Escalabilidad del Sistema:** El código base debe estar preparado de antemano para poder integrar pasarelas de pago externas mediante el uso de API REST.


* 
**RNF-4 Mantenibilidad del Código:** Los nombres de los componentes y las variables desarrolladas deberán estar estrictamente sincronizados con los tokens definidos en el archivo de Figma del proyecto.



---

## 5. Especificaciones de Interfaz de Usuario (UI)

* 
**Color Primario:** El valor `#54DBC7` se destinará a los elementos destacados, *banners* y botones de acción rápida.


* 
**Color Secundario:** El valor `#006B5F` será utilizado para los botones principales (*CTA*), encabezados y estados interactivos.


* 
**Colores Neutros:** La paleta se completará con los valores `#FFFFFF`, `#F8F9FA` y `#1A1D20` para aplicarse en fondos de tarjetas, superficies generales y textos de alto contraste.

---

## 6. Referencias

* **[UI Kit](ui-kit.md):** especificación completa del sistema de diseño (tipografía, estados de componentes, tarjeta de producto).
* **[Inventario de pantallas](inventario-pantallas.md):** relevamiento del prototipo en Figma, con el detalle de todas las pantallas del flujo de autenticación/2FA.