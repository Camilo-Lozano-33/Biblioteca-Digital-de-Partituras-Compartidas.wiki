# Backlog

## Product Backlog Priorizado

| Código | HU | PHU* | Sprint1 | Sprint2 | Sprint3 | Responsable |
|--------|----|------|---------|---------|---------|-------------|
| [HU001]  | Registro de usuario | S  | X |   |   | Camilo |
| HU002  | Subida de partituras | M  | X |   |   | Camilo |
| HU003  | Visualizar listado | S  | X |   |   | Camilo  |
| HU004  | Detalle de partitura | M  |   | X |   | Camilo  |
| HU005  | Gestión personal de partituras | M  |   | X |   | Camilo |
| HU006  | Búsqueda rápida | S  |   | X |   | Camilo |
| HU007  | Filtros de búsqueda | M  |   |   | X | Camilo |
| HU008  | Valoraciones y comentarios | L  |   |   | X | Camilo |
| HU009  | Descargas con registro | M  |   |   | X | Camilo |
| HU010  | Moderación y administración | L  |   |   | X | Camilo |

PHU* (Puntos de Historia de Usuario – Story points en escala de tallas)

---

## Sprint Backlog (1)

| Código | HU | PHU* | Responsable |
|--------|----|------|-------------|
| HU001  | Registro de usuario | S | Camilo |
| HU002  | Subida de partituras | M | Camilo |
| HU003  | Visualizar listado | S | Camilo |

---

## Sprint Backlog (2)

| Código | HU | PHU* | Responsable |
|--------|----|------|-------------|
| HU004  | Detalle de partitura | M | Camilo |
| HU005  | Gestión personal de partituras | M | Camilo |
| HU006  | Búsqueda rápida | S | Camilo |

---

## Sprint Backlog (3)

| Código | HU | PHU* | Responsable |
|--------|----|------|-------------|
| HU007  | Filtros de búsqueda | M | Camilo |
| HU008  | Valoraciones y comentarios | L | Camilo |
| HU009  | Descargas con registro | M | Camilo |
| HU010  | Moderación y administración | L | Camilo |


# TAREAS

---

## HU001 – Registro de usuario

| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 1.1 | Diseñar formulario de registro con campos correo y contraseña | 2 |
| 1.2 | Implementar validación de correo y longitud mínima de contraseña | 3 |
| 1.3 | Programar lógica de registro en base de datos con contraseñas en hash | 4 |
| 1.4 | Crear pantalla de inicio de sesión y cierre de sesión | 3 |
| 1.5 | Implementar manejo de errores en login/registro | 2 |
| 1.6 | Realizar pruebas unitarias de autenticación | 2 |
| 1.7 | Documentar endpoints de autenticación | 1 |
**Subtotal HU001: 17 horas**

---

## HU002 – Subida de partituras

| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 2.1 | Diseñar formulario de subida con selector de archivo PDF | 2 |
| 2.2 | Implementar validaciones de tamaño (≤10 MB) y formato PDF | 3 |
| 2.3 | Programar almacenamiento de archivo en servidor/repositorio | 4 |
| 2.4 | Registrar metadatos (título, compositor, instrumento, género, dificultad, etiquetas) | 4 |
| 2.5 | Integrar subida con el usuario autenticado | 2 |
| 2.6 | Pruebas de validación y carga de partituras | 2 |
| 2.7 | Documentación técnica de endpoints | 1 |
**Subtotal HU002: 18 horas**

---

## HU003 – Visualizar listado

| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 3.1 | Diseñar interfaz del listado con tabla y paginación | 3 |
| 3.2 | Programar consulta de partituras en base de datos | 3 |
| 3.3 | Mostrar información resumida (título, compositor, instrumento, género, dificultad, calificación) | 2 |
| 3.4 | Implementar navegación por páginas (paginación) | 2 |
| 3.5 | Pruebas de rendimiento con listados largos | 2 |
**Subtotal HU003: 12 horas**

---

## HU004 – Detalle de partitura

| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 4.1 | Diseñar vista de detalle con todos los metadatos | 3 |
| 4.2 | Implementar navegación desde el listado hasta el detalle | 2 |
| 4.3 | Programar carga de archivo PDF asociado | 3 |
| 4.4 | Mostrar calificación promedio y comentarios en detalle | 3 |
| 4.5 | Pruebas de integración de detalle con listado | 2 |
**Subtotal HU004: 13 horas**

---

## HU005 – Gestión personal de partituras

| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 5.1 | Habilitar botón de edición en las partituras propias | 2 |
| 5.2 | Programar actualización de metadatos en BD | 3 |
| 5.3 | Validar permisos para edición y eliminación | 2 |
| 5.4 | Implementar confirmación antes de eliminar | 1 |
| 5.5 | Realizar pruebas de edición y eliminación | 2 |
**Subtotal HU005: 10 horas**

---

## HU006 – Búsqueda rápida

| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 6.1 | Diseñar campo de búsqueda en interfaz | 1 |
| 6.2 | Programar búsqueda case-insensitive por título y compositor | 3 |
| 6.3 | Integrar resultados en listado dinámico | 2 |
| 6.4 | Validar búsquedas sin resultados | 1 |
| 6.5 | Realizar pruebas de búsqueda | 1 |
**Subtotal HU006: 8 horas**

---

## HU007 – Filtros de búsqueda

| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 7.1 | Diseñar menús desplegables para filtros (instrumento, género, dificultad) | 2 |
| 7.2 | Programar lógica de filtrado combinable | 3 |
| 7.3 | Integrar filtros con listado existente | 2 |
| 7.4 | Pruebas de validación de filtros múltiples | 2 |
**Subtotal HU007: 9 horas**

---

## HU008 – Valoraciones y comentarios

| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 8.1 | Diseñar componente de calificación (1 a 5 estrellas) | 2 |
| 8.2 | Programar registro de calificación y comentario por usuario | 3 |
| 8.3 | Mostrar calificación promedio en listado y detalle | 3 |
| 8.4 | Implementar edición y eliminación de comentarios propios | 3 |
| 8.5 | Pruebas de interacción y visualización de comentarios | 2 |
**Subtotal HU008: 13 horas**

---

## HU009 – Descargas con registro

| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 9.1 | Implementar botón de descarga en detalle de partitura | 2 |
| 9.2 | Programar registro de descargas (usuario, fecha, hora, partitura) | 3 |
| 9.3 | Mostrar contador de descargas en detalle | 2 |
| 9.4 | Probar descargas múltiples y registro en historial | 2 |
**Subtotal HU009: 9 horas**

---

## HU010 – Moderación y administración

| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 10.1 | Crear panel de administración para usuarios | 4 |
| 10.2 | Programar edición/eliminación de partituras y comentarios de otros usuarios | 3 |
| 10.3 | Implementar validaciones de permisos de administrador | 2 |
| 10.4 | Pruebas de moderación de contenido | 2 |
**Subtotal HU010: 11 horas**

