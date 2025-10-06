# Metodología

## ¿Qué es Scrum?
Scrum es un **marco de trabajo ágil** que permite organizar y gestionar proyectos de manera iterativa e incremental. Se basa en ciclos cortos llamados **sprints**, en los que se desarrolla un incremento funcional del producto. Scrum promueve la adaptación constante, la colaboración y la entrega de valor de forma continua.

En este proyecto, se aplica Scrum para construir gradualmente una **biblioteca digital de partituras**, centrada en la subida, organización y visualización de archivos PDF con datos básicos de artista e instrumento.

---

## Plan de Sprints – Biblioteca Digital de Partituras Compartidas

### Sprint 1 
**Objetivo:** establecer la estructura base de la aplicación y habilitar la subida de partituras con sus datos básicos.  

**Requerimientos principales:**
- RQ-1: Subida de partituras en formato PDF.  
- RQ-2: Registro de metadatos básicos (título, artista e instrumento).  
- RQ-3: Validación de formato del archivo.  
- RQ-4: Diseño de la interfaz de carga.  
- RQ-5: Mensajes de validación y error durante la subida.  

**Entregables:**
- Interfaz funcional para cargar archivos PDF.  
- Validación del tipo de archivo y datos requeridos.  
- Almacenamiento correcto de metadatos en la base de datos.  
- Release `v0.1.0`.

---

### Sprint 2 
**Objetivo:** permitir visualizar y gestionar las partituras subidas.  

**Requerimientos principales:**
- RQ-6: Listado general de partituras.  
- RQ-7: Visualización de detalles de una partitura.  
- RQ-8: Opción para editar y eliminar partituras subidas.  
- RQ-9: Estructura de base de datos para gestión de partituras.  
- RQ-10: Validaciones de integridad en operaciones CRUD.  

**Entregables:**
- Lista interactiva de partituras con información básica.  
- Vista detallada con metadatos y botón de descarga.  
- Funciones de edición y eliminación operativas.  
- Release `v0.2.0`.

---

### Sprint 3 
**Objetivo:** mejorar la experiencia del usuario y optimizar la búsqueda y filtrado del contenido.  

**Requerimientos principales:**
- RQ-11: Búsqueda por coincidencia parcial (título, artista o instrumento).  
- RQ-12: Filtros por instrumento o género musical.  
- RQ-13: Diseño visual mejorado del listado y detalles.  
- RQ-14: Descarga de partituras con registro interno de actividad.  
- RQ-15: Documentación técnica y manual de usuario.  

**Entregables:**
- Búsqueda y filtros funcionales e integrados al listado.  
- Sistema básico de registro de descargas.  
- Interfaz refinada para una experiencia más intuitiva.  
- Documentación completa y release final `v1.0.0`.
