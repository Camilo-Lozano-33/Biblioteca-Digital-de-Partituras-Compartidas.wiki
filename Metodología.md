# Metodología

## ¿Qué es Scrum?
Scrum es un **marco de trabajo ágil** que permite organizar y gestionar proyectos de manera iterativa e incremental. Se basa en ciclos cortos llamados **sprints**, en los que se desarrolla un incremento funcional del producto. Scrum promueve la adaptación constante, la colaboración y la entrega de valor de forma continua.

---

## Plan de Sprints – Biblioteca de Partituras

### Sprint 1 
**Objetivo:** construir la base de la aplicación, incluyendo autenticación, gestión de roles y subida de partituras en PDF.  

**Requerimientos principales:**
- RQ-1: Autenticación de usuarios.
- RQ-2: Roles (usuario/admin).
- RQ-3: Subida de partituras en PDF con metadatos.
- RQ-4: Listado con paginación.
- RQ-13: Validaciones y mensajes de error.
- RQ-14 (parcial): Seguridad básica inicial.

**Entregables:**
- Registro e inicio de sesión.
- Subida de PDF válida con metadatos requeridos.
- Listado de partituras con paginación.
- Release `v0.1.0`.

---

### Sprint 2 
**Objetivo:** permitir al usuario encontrar, filtrar y mantener sus partituras.  

**Requerimientos principales:**
- RQ-5: Vista detalle de la partitura.
- RQ-6: Edición y eliminación de partituras propias.
- RQ-7: Búsqueda por título o compositor.
- RQ-8: Filtros por instrumento, género y dificultad.
- RQ-9: Validación de duplicados.
- RQ-12 (parcial): Historial de subidas y descargas.

**Entregables:**
- Vista de detalle con metadatos y botón de descarga.
- Búsqueda y filtros funcionando.
- Validación de duplicados por hash y reglas.
- Sección “Mis subidas/descargas”.
- Release `v0.2.0`.

---

### Sprint 3 
**Objetivo:** añadir interacción entre usuarios y finalizar el MVP.  

**Requerimientos principales:**
- RQ-10: Descargas con tracking.
- RQ-11: Calificaciones y comentarios.
- RQ-12 (final): Historial completo del usuario.
- RQ-14 (completo): Refuerzo de seguridad.

**Entregables:**
- Descargas con contador e historial.
- Calificaciones (1–5 estrellas) y comentarios editables.
- Moderación por parte del administrador.
- Documentación final y release `v1.0.0`.
