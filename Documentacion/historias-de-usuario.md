# 📋 Historias de Usuario: Tribu del papel

**Autor:** Sabrina Sanso - bitacorait  
**Proyecto:** Tribu del papel

## Objetivo del Negocio

El objetivo es crear un sitio web para ecommerce, donde se puedan comercializar los productos, se puedan visualizar videos del uso de los productos, y cuente con una sección donde se muestren las políticas de trabajo (envíos, devoluciones).

Debe contar con un carrito de compras y una pasarela de pago. El usuario antes de confirmar la compra debe poder visualizar el ticket con los detalles del pedido: nombre del producto, precio unitario, cantidad y precio final.

---

## Historia de usuario 01: Registro

- **COMO** usuario
- **QUIERO** una pantalla de registro
- **PARA** poder registrarme en la aplicación.

**Descripción:** El usuario debe poder registrarse en el sitio web para poder realizar compras.

**Criterios de aceptación:**
1. La pantalla deberá tener el logo de la empresa en la parte superior de la página.
2. La pantalla debe tener un campo de texto para ingresar el **Nombre** (este campo debe admitir letras mayúsculas y minúsculas, no debe admitir caracteres especiales, este campo es obligatorio completarlo).
3. La pantalla debe tener un campo de texto para ingresar el **Apellido** (este campo debe admitir letras mayúsculas y minúsculas, no debe admitir caracteres especiales, este campo es obligatorio completarlo).
4. La pantalla debe tener un campo de texto para ingresar el **DNI** (este campo debe admitir solo números, no debe admitir caracteres especiales, este campo es obligatorio completarlo).
5. La pantalla debe tener un campo de texto para poder crear la contraseña (se admiten letras, números y un carácter especial, debe tener una longitud mínima de 8 caracteres, este campo es obligatorio completarlo).
6. La pantalla debe tener un segundo campo de texto **“Repetir contraseña”** para reingresar la contraseña (se admiten letras, números y un carácter especial, debe tener una longitud mínima de 8 caracteres, este campo es obligatorio completarlo).
7. La pantalla debe tener un botón **“Registrarse”**; al hacer clic se debe mostrar un mensaje *“Se registro correctamente”*, sino se debe mostrar un mensaje de error *“Se produjo un error, intente registrarse nuevamente”*, y luego deberá ser redirigido a la pantalla de inicio de sesión.

---

## Historia de usuario 02: Inicio de sesión

- **COMO** usuario
- **QUIERO** una pantalla de inicio de sesión
- **PARA** poder ingresar a la aplicación.

**Descripción:** El usuario debe poder iniciar sesión en el sitio para poder navegar por él.

**Criterios de aceptación:**
1. La pantalla deberá tener el logo de la empresa en la parte superior de la página.
2. La pantalla debe tener un campo de texto para ingresar el usuario (el usuario debe ser el correo electrónico, ej.: `test@dominio.com`, debe admitir caracteres especiales, este campo es obligatorio completarlo).
3. La pantalla debe tener un campo de texto para ingresar la contraseña (se admiten letras, números y un carácter especial, debe tener una longitud mínima de 8 caracteres, este campo es obligatorio completarlo).
4. La pantalla debe tener un botón **“Olvide contraseña”**; al hacer clic en el botón el sistema lo direccionará a otra pantalla: `HU03`.
5. La pantalla debe tener un botón **“Iniciar sesión”**; al hacer clic el usuario será dirigido a una nueva pantalla.
6. La pantalla debe tener un botón **“Registrarse”**; al hacer clic el usuario será redirigido a la pantalla de registro: `HU01`, en el caso de que no esté registrado.

---

## Historia de usuario 03: Factor de Autenticación

- **COMO** usuario
- **QUIERO** una pantalla de recuperación de contraseña
- **PARA** poder ingresar mi factor de autenticación.

**Descripción:** El usuario debe poder ingresar un FA para recuperar la contraseña de su cuenta.

**Criterios de aceptación:**
1. La pantalla deberá tener el logo de la empresa en la parte superior de la página.
2. La pantalla debe mostrar un mensaje estático: *“Para recuperar la contraseña, deberá ingresar su número de teléfono, al cual se le enviará una clave de 4 dígitos”*.
3. La pantalla debe mostrar un mensaje estático: *“Ingrese su número de teléfono”*.
4. La pantalla deberá tener un campo para ingresar el número de teléfono (no debe contener el dígito 0, ni el dígito 15, este campo es obligatorio); si no se ingresa con el formato correcto, se debe mostrar un mensaje de error.
5. La pantalla debe mostrar un botón **“Continuar”**; al hacer clic disparará un mensaje de texto al número ingresado. Si no se ingresa el número de teléfono con el formato correcto, el botón debe mostrarse deshabilitado.
6. Si el PIN ingresado por el usuario coincide con el enviado, se habilitará el botón **“Continuar”**.
7. En una nueva pantalla se mostrará un mensaje estático: *“Ingrese el PIN que recibió por SMS”*.
8. La pantalla debe mostrar un campo para que el usuario ingrese el PIN. Si no se ingresa el PIN correcto debe mostrar un mensaje de error.
9. La pantalla debe mostrar un botón **“Continuar”**. Si no se ingresa el PIN correcto el botón se debe mostrar deshabilitado.
10. En otra pantalla debe tener un campo de texto **“Ingresar nueva contraseña”** para ingresar la contraseña (se admiten letras, números y un carácter especial, debe tener una longitud mínima de 8 caracteres).
11. La pantalla debe tener un segundo campo de texto **“Repetir contraseña”** para ingresar la contraseña (se admiten letras, números y un carácter especial, debe tener una longitud mínima de 8 caracteres).
12. Los campos **“Ingresar nueva contraseña”** y **“Repetir contraseña”** deben coincidir para poder avanzar con la recuperación. Si no coinciden se debe mostrar un mensaje de error y el botón **“Recuperar contraseña”** se debe mostrar deshabilitado.
13. La pantalla debe tener un botón **“Recuperar contraseña”**; luego de hacer clic, si las contraseñas ingresadas coinciden, se le deberá mostrar un mensaje *“Su contraseña ha sido reestablecida”* y será redirigido a la pantalla de inicio de sesión. Caso contrario mostrar un mensaje *“Se produjo un error, intente nuevamente”*.

---

## Historia de usuario 04: Recuperación de contraseña

- **COMO** usuario
- **QUIERO** una pantalla de recuperación de contraseña
- **PARA** poder iniciar sesión.

**Descripción:** El usuario debe poder recuperar la contraseña de su cuenta para poder iniciar sesión en el sitio.

**Criterios de aceptación:**
1. La pantalla deberá tener el logo de la empresa en la parte superior de la página.
2. La pantalla debe mostrar un mensaje estático: *“Para recuperar la contraseña, deberá ingresar su número de teléfono, al cual se le enviará una clave de 4 dígitos”*.
3. La pantalla debe mostrar un mensaje estático: *“Ingrese su número de teléfono”*.
4. La pantalla deberá tener un campo para ingresar el número de teléfono (no debe contener el dígito 0, ni el dígito 15, este campo es obligatorio).
5. La pantalla debe mostrar un botón **“Continuar”**; al hacer clic disparará un mensaje de texto al número ingresado.
6. Se deberá mostrar una pantalla en la que se visualice el mensaje de texto que le llega al usuario con el código correspondiente.
7. La pantalla debe mostrar un mensaje estático que le indique al usuario: *“Complete los siguientes campos para recuperar su contraseña”*.
8. La pantalla debe tener un campo de texto **“Ingresar nueva contraseña”** para ingresar la contraseña (se admiten letras, números y un carácter especial, debe tener una longitud mínima de 8 caracteres).
9. La pantalla debe tener un segundo campo de texto **“Repetir contraseña”** para ingresar la contraseña (se admiten letras, números y un carácter especial, debe tener una longitud mínima de 8 caracteres).
10. Los campos **“Ingresar nueva contraseña”** y **“Repetir contraseña”** deben coincidir para poder avanzar con la recuperación. Si no coinciden se debe mostrar un mensaje *“Las contraseñas ingresadas no coinciden”* y el botón **“Recuperar contraseña”** se debe mostrar deshabilitado.
11. La pantalla debe tener un botón **“Recuperar contraseña”**; luego de hacer clic, si las contraseñas ingresadas coinciden, se le deberá mostrar un mensaje *“Su contraseña ha sido reestablecida”* y será redirigido a la pantalla de inicio de sesión. Caso contrario mostrar un mensaje *“Se produjo un error, intente nuevamente”*.

---

## Historia de usuario 05: Home

- **COMO** usuario
- **QUIERO** una pantalla home
- **PARA** poder navegar por la pantalla principal.

**Descripción:** El usuario debe navegar por la pantalla principal del sitio.

**Criterios de aceptación:**
1. La pantalla debe tener el logo en la parte superior de la pantalla.
2. La pantalla debe contar con un menú hamburguesa que tendrá las siguientes secciones debajo de la imagen de la empresa: **INICIO**, **PRODUCTOS**, **TUTORIALES**, **CONTACTO**; también tendrá un botón **“Buscar”** y un botón **“Carrito de compras”** (el carrito de compras se mostrará vacío si no tiene productos agregados y mostrará un contador).
3. La pantalla debe mostrar un carrusel con los productos que sean más vendidos.
4. La pantalla debe mostrar un tercer carrusel con los testimonios de los clientes.
5. La pantalla deberá mostrar un buscador donde el usuario pueda ingresar el texto a buscar.

---

## Historia de usuario 06: Agregar productos al carro de compras

- **COMO** usuario
- **QUIERO** una pantalla
- **PARA** poder agregar productos al carro de compras.

**Descripción:** El usuario debe poder agregar los productos que desee y las cantidades que desee al carro de compras.

**Criterios de aceptación:**
1. El usuario debe estar en la pantalla de **“PRODUCTOS”**.
2. La pantalla debe contar con un menú hamburguesa que también tendrá un botón **“Buscar”** y un botón **“Carrito de compras”** (en el carrito de compras solo se mostrará el contador de productos agregados).
3. La pantalla debe tener un filtro con las siguientes categorías: **“Papelería”**, **“Útiles escolares”**, **“Oficina”**.
4. La pantalla mostrará una tarjeta de cada producto (*card*) en la que se debe poder visualizar: una imagen miniatura del producto, el nombre del producto, una breve descripción del producto (máximo 40 caracteres), un selector de cantidades y un botón **“Agregar”**. Luego de que el usuario presione el botón “Agregar” se debe mostrar un mensaje indicando que los productos se agregaron correctamente.

---

## Historia de usuario 07: Pagar compra

- **COMO** usuario
- **QUIERO** poder pagar mi carrito de compras
- **PARA** completar la compra.

**Descripción:** El usuario debe poder realizar el pago de su compra.

**Criterios de aceptación:**
1. La pantalla debe mostrar un listado de todos los productos que el usuario haya agregado al carrito, con los siguientes datos: cantidad, descripción, precio unitario, precio total.
2. La pantalla debe mostrar en el margen inferior derecho un botón **“Pagar”**; el usuario será dirigido al sitio externo **“Mercado pago”**.
