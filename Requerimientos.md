# Requerimientos

| Código | Descripción |
|-------|-------------|
| RQ-1  | Autenticación de usuarios con correo y contraseña: registro, inicio de sesión y cierre de sesión. Contraseñas almacenadas con hash. |
| RQ-2  | Roles básicos: **usuario** (gestiona sus partituras, comenta y califica) y **administrador** (modera contenido y gestiona usuarios). |
| RQ-3  | Crear partitura: subir archivo **PDF** (solo .pdf, máx. 10 MB) y capturar metadatos: título, compositor, instrumento, género, dificultad, licencia (dominio público/original) y etiquetas opcionales. |
| RQ-4  | Listar partituras con paginación mostrando título, compositor, instrumento, género, dificultad, promedio de calificación y acciones (ver/descargar). |
| RQ-5  | Ver detalle de partitura: muestra metadatos completos y botón de descarga del PDF. |
| RQ-6  | Editar y eliminar **solo** las partituras propias; el administrador puede editar/eliminar cualquier registro. |
| RQ-7  | Búsqueda por coincidencia parcial (case-insensitive) por **título** o **compositor**. |
| RQ-8  | Filtros combinables por **instrumento**, **género** y **dificultad** en el listado de partituras. |
| RQ-9  | Evitar duplicados al crear: validar por combinación (título + compositor + instrumento) y por **hash** del PDF; avisar al usuario si ya existe. |
| RQ-10 | Descarga del PDF y registro del evento: usuario, fecha/hora y partitura descargada; contador de descargas por partitura. |
| RQ-11 | Calificaciones y comentarios: un usuario puede dejar **una** calificación (1–5) y comentario por partitura; puede editar o borrar su propio comentario. Promedio visible en el listado. |
| RQ-12 | Historial del usuario: ver **mis partituras subidas** y **mis descargas** (ordenadas por fecha). |
| RQ-13 | Validaciones y mensajes de error claros (campos requeridos, tamaño/formato de archivo, permisos por rol). |
| RQ-14 | Seguridad mínima: protección de rutas según rol, rate limit básico en login, sanitización de entradas para prevenir inyección XSS/SQL. |
