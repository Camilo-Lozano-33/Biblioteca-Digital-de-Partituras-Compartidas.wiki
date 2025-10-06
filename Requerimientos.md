## 🎼 Requerimientos Funcionales – Biblioteca Digital de Partituras Compartidas

| Código | Nombre funcional | Descripción | Rol | Usuario funcional |
|--------|------------------|-------------|-----|-------------------|
| RQ-1 | Carga de partituras | El sistema debe permitir subir archivos de partituras en formato **PDF** mediante un formulario accesible desde la interfaz principal. El archivo debe tener una extensión `.pdf` y un tamaño máximo de **10 MB**. Si no cumple con estas condiciones, el sistema mostrará un mensaje de error claro e impedirá la carga. | Usuario | Cliente |
| RQ-2 | Registro de información básica | Al subir una partitura, el usuario debe completar los campos obligatorios: **título**, **compositor**, **instrumento** y **género**. El sistema debe validar que todos los campos estén diligenciados antes de guardar el registro. | Usuario | Cliente |
| RQ-3 | Validación de duplicados | Antes de guardar una nueva partitura, el sistema debe validar que no exista otra con la misma combinación de **título + compositor + instrumento**. Si se detecta un duplicado, mostrará un mensaje de advertencia e impedirá la creación del registro. | Usuario | Cliente |
| RQ-4 | Listado general de partituras | El sistema debe mostrar un listado general con todas las partituras registradas, incluyendo los campos **título, compositor, instrumento y género**. El listado debe actualizarse automáticamente al agregar, editar o eliminar una partitura. | Usuario | Cliente |
| RQ-5 | Visualización de detalle | El sistema debe permitir al usuario consultar el detalle de una partitura seleccionada, mostrando todos sus metadatos y un botón para **descargar el archivo PDF**. | Usuario | Cliente |
| RQ-6 | Edición de partituras | El sistema debe permitir al usuario modificar los datos de una partitura existente. El formulario de edición debe mostrar los valores actuales y permitir guardar los cambios después de la validación. | Usuario | Cliente |
| RQ-7 | Eliminación de partituras | El sistema debe permitir eliminar partituras del listado general. Antes de proceder, el sistema debe solicitar confirmación al usuario mediante un cuadro de diálogo. | Usuario | Cliente |
| RQ-8 | Búsqueda de partituras | El sistema debe ofrecer una barra de búsqueda que permita localizar partituras por **coincidencia parcial** en los campos **título** y **compositor**, sin distinguir entre mayúsculas o minúsculas. | Usuario | Cliente |
| RQ-9 | Filtrado de partituras | El sistema debe permitir filtrar las partituras por **instrumento** o **género** mediante menús desplegables. El listado debe actualizarse automáticamente mostrando solo los registros que cumplan con los filtros seleccionados. | Usuario | Cliente |
| RQ-10 | Descarga de partituras | El sistema debe permitir descargar los archivos PDF directamente desde la vista de detalle de cada partitura. El enlace debe abrir o guardar el archivo sin errores. | Usuario | Cliente |
| RQ-11 | Contador de descargas | El sistema debe registrar y mostrar un contador del número total de descargas por partitura, actualizado automáticamente cada vez que un usuario descarga el archivo. | Usuario | Cliente |
| RQ-12 | Ordenamiento de partituras | El sistema debe permitir ordenar el listado de partituras alfabéticamente por **título** o **compositor**, y también por **más descargadas**. | Usuario | Cliente |
| RQ-13 | Validación de campos | El sistema debe realizar validaciones en tiempo real para los campos del formulario (por ejemplo, longitud mínima en el título, caracteres válidos en el compositor) y mostrar mensajes de error descriptivos cuando un campo no cumpla los requisitos. | Usuario | Cliente |
| RQ-14 | Mensajes de confirmación | Cada acción importante (guardar, editar, eliminar o descargar) debe generar un mensaje visual que confirme su éxito o informe si ocurrió un error. | Usuario | Cliente |
| RQ-15 | Diseño adaptable (responsive) | La interfaz debe adaptarse correctamente a distintos tamaños de pantalla (teléfono, tablet y escritorio), garantizando la correcta visualización de formularios, listados y botones de acción. | Usuario | Cliente |


