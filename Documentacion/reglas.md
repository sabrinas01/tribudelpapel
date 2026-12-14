# Reglas de Trabajo para Asistentes e IA

Lineamientos que cualquier asistente de IA o colaborador automatizado debe seguir al trabajar en **Tribu del papel**.

---

## 1. Fuente de verdad y alcance

- Toda decisión funcional o visual debe alinearse con la documentación del repositorio:
  - [PRD](prd.md)
  - [SRS](srs.md)
  - [UI Kit](ui-kit.md)
  - [Inventario de pantallas](inventario-pantallas.md)
- No asumir ni inventar requerimientos, integraciones, endpoints o métricas que no estén especificados en estos documentos o aprobados explícitamente por el equipo.

## 2. Flujo previo a la implementación

- **Análisis funcional exhaustivo:** antes de diseñar o programar una nueva funcionalidad, relevar y confirmar flujos, estados (éxito, error, vacío, carga), formatos, validaciones, casos borde y criterios de aceptación.
- **Diseño antes de código:** toda pantalla o flujo nuevo debe diseñarse y aprobarse (en Figma o Google Stitch) antes de comenzar a programar.

## 3. Estándares de diseño, UX y código

- **Tokens del UI Kit:** utilizar los colores (`#54DBC7`, `#006B5F`, neutros y estados), tipografía, radios y estados de componentes definidos en [UI Kit](ui-kit.md), manteniendo la sincronización entre Figma y código (`RNF-4`).
- **Mobile-First y accesibilidad:** respetar áreas táctiles mínimas de `48x48px` (`RNF-1`), navegación plana por *Filter Chips* en el MVP y objetivo de interactividad menor a 2 segundos (`RNF-2`).
- **Integraciones:** mantener la arquitectura preparada para integrar pasarelas de pago y servicios externos vía API REST (`RNF-3`).

## 4. Control de versiones (Git)

- Trabajar sobre la rama `develop` (o ramas de funcionalidad creadas desde `develop`) y reservar `main` para versiones estables y aprobadas.
- Escribir mensajes de commit claros y concretos que describan el cambio realizado.
- Nunca commitear credenciales, tokens, claves privadas ni archivos de configuración local sensibles.

## 5. Mantenimiento de la documentación

- Si un cambio modifica el alcance funcional, flujos o tokens visuales, actualizar el documento correspondiente (`prd.md`, `srs.md`, `ui-kit.md` o `inventario-pantallas.md`) en el mismo trabajo.
- Preservar la documentación y comentarios existentes que no formen parte del cambio solicitado.
