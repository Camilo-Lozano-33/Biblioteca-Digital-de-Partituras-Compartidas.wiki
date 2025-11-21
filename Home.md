Aplicación web diseñada para músicos y estudiantes que facilita la gestión y el acceso a partituras digitales. La plataforma permite subir, buscar, organizar y descargar partituras clasificadas por instrumento, género y artista, ofreciendo una experiencia personalizada y eficiente para el aprendizaje y la práctica musical.

| Integrantes              | Correo                                         | Rol           |
|--------------------------|------------------------------------------------|---------------|
| Kevin Camilo Lozano Castellanos    | [klozanoc@ucentral.edu.co](mailto:klozanoc@ucentral.edu.co) | Desarrollador |
| Giovanny Alexander Briceño    | [gbricenor@ucentral.edu.co](mailto:gbricenor@ucentral.edu.co) | Supervisor |


# Detalle

El Frontend se desarrolla con Flutter para construir una aplicación multiplataforma que funciona tanto en dispositivos móviles como en escritorio y web. La app se conecta a un backend REST para gestionar partituras, pero al mismo tiempo ofrece una experiencia de usuario rica, visual y enfocada en las necesidades de músicos, estudiantes y docentes. Ya para el backend se implementa con Spring Boot para exponer una API RESTful escalable que gestiona una biblioteca digital de partituras. Toda la lógica de negocio y la integración con la base de datos se centralizan en este servicio, que se conecta a PostgreSQL en producción a través de Render y utiliza JPA para la persistencia de datos.

Frontend
El frontend está desarrollado en Flutter usando el lenguaje Dart y actúa como la capa de presentación de toda la biblioteca digital de partituras. La aplicación consume los endpoints REST del backend para listar, crear, editar y eliminar partituras, y se encarga de mostrar esta información en una interfaz pensada para ser rápida, clara y usable durante la práctica musical.

La estructura se organiza en pantallas (screens), modelos (models), servicios de API (services) y widgets reutilizables (widgets), siguiendo un patrón de separación de responsabilidades que facilita el mantenimiento y la evolución del proyecto. El manejo de estado se realiza con Provider, lo que permite reaccionar a cambios de datos en tiempo real sin recargar innecesariamente la interfaz.

La aplicación ofrece varias vistas principales para gestionar la colección de partituras:

Pantalla de Inicio y Listado de Partituras:
Presenta la biblioteca en forma de tarjetas estilizadas donde cada partitura muestra título, compositor, instrumento, género y nivel de dificultad. Se utilizan gradientes, chips y carátulas de álbum obtenidas automáticamente para mejorar la identificación visual. Desde esta vista el usuario puede navegar rápidamente al detalle de cualquier partitura o acceder a la opción de subir una nueva.

Vista de Detalle de Partitura:
Muestra toda la información asociada a una partitura específica: título, compositor, instrumento, género, dificultad y carátula. Integra un visor de PDF embebido para previsualizar la partitura dentro de la propia aplicación y un botón para abrir el documento en una aplicación externa. Desde aquí el usuario puede editar la partitura, eliminarla o consultar metadatos adicionales sin abandonar la pantalla.

Pantalla de Carga y Edición:
Proporciona formularios validados para registrar o actualizar partituras. El usuario puede introducir campos obligatorios (como título y compositor) y opcionales (como dificultad o género), seleccionar el archivo PDF correspondiente y enviarlo al backend. Los campos usan componentes de formulario de Flutter (text fields, menús desplegables, validadores) que garantizan que la información esté completa y bien formada antes de realizar la llamada a la API.

Manejo de Errores, Estados y Feedback al Usuario:
La aplicación muestra indicadores de carga mientras se consultan los servicios remotos, mensajes de error cuando la API no está disponible o cuando los datos son inválidos, y SnackBar o diálogos de confirmación al realizar acciones sensibles como eliminar una partitura. De esta manera, el usuario siempre entiende qué está ocurriendo y puede corregir problemas sin perder su progreso.

Navegación y Experiencia de Uso:
La navegación entre pantallas se realiza mediante rutas y transiciones animadas que permiten un flujo natural entre el listado, el detalle y los formularios. Elementos como Hero animations, GradientScaffold y widgets personalizados mejoran la coherencia visual, mientras que el soporte multiplataforma de Flutter permite reutilizar el mismo código base para distintas plataformas con un aspecto consistente.

En conjunto, el frontend se encarga de transformar las operaciones técnicas de la API en una experiencia intuitiva para el usuario final, simplificando la organización, consulta y uso de la biblioteca digital de partituras desde cualquier dispositivo compatible con Flutter.


Backend
El backend está desarrollado en Java con Spring Boot y actúa como núcleo de la aplicación, encargado tanto de la gestión de partituras como del almacenamiento físico de los archivos PDF. La base de datos utilizada es PostgreSQL, lo que garantiza consistencia y robustez para las operaciones de escritura y lectura; el acceso se realiza mediante Spring Data JPA, utilizando entidades y repositorios tipados para mapear las partituras y sus metadatos (título, compositor, instrumento, género, dificultad, tamaño de archivo, fecha de subida y contador de descargas).
El almacenamiento de los PDFs se gestiona en disco mediante un servicio dedicado que valida la extensión, tamaño máximo permitido y genera nombres de archivo únicos, manteniendo el vínculo entre el registro en base de datos y el archivo físico. El desarrollo sigue una organización modular por capas (controller, service, repository, dto, entity, exception), facilitando la mantenibilidad, las pruebas y la evolución del sistema.

La API expone endpoints RESTful que cubren todo el ciclo de vida de las partituras:

Registro y subida de partituras:
Permite peticiones POST que reciben tanto los metadatos de la partitura como el archivo PDF. Antes de guardar, el backend valida que el archivo no esté vacío, que tenga extensión .pdf, que no supere el tamaño máximo configurado y que no exista ya una partitura duplicada con el mismo título, compositor e instrumento. Si la validación es correcta, se almacena el archivo en el sistema de ficheros y se crea el registro en la base de datos con un contador de descargas inicial igual a cero.

Edición y actualización de metadatos y archivo:
A través de peticiones PUT, el sistema permite modificar los datos principales de la partitura —como título, compositor, instrumento, género y nivel de dificultad— manteniendo reglas de unicidad para evitar registros duplicados. Opcionalmente, el usuario puede subir un nuevo PDF para reemplazar el existente; en ese caso, el backend elimina el archivo anterior, almacena el nuevo y actualiza la información asociada (nombre de archivo, tamaño y fecha de actualización).

Búsqueda, paginación y filtrado avanzado:
La API proporciona endpoints GET que permiten listar y buscar partituras con criterios combinados. Es posible filtrar por texto libre (título o compositor), por instrumento y por género musical, además de ordenar los resultados por distintos campos, como título, compositor o número de descargas. La respuesta se entrega de forma paginada, permitiendo al cliente controlar el tamaño de página y el índice de página para optimizar el consumo de datos desde el frontend.

Descarga controlada y conteo de descargas:
Para cada partitura, la API expone un endpoint específico de descarga que sirve el archivo PDF asociado. Cada vez que se completa una descarga válida, el backend incrementa de forma atómica el contador de descargas de esa partitura y lo persiste en la base de datos. Este mecanismo permite al frontend mostrar en tiempo real cuántas veces ha sido descargada cada partitura. Adicionalmente, el servicio incluye lógica de verificación de existencia del archivo y maneja adecuadamente los errores si el recurso no está disponible.

Eliminación segura de registros y archivos:
Mediante peticiones DELETE, el backend permite eliminar partituras individuales. El proceso garantiza la integridad del sistema eliminando tanto el registro en la base de datos como el archivo PDF correspondiente en el sistema de archivos, evitando archivos huérfanos y manteniendo el espacio de almacenamiento bajo control.

Gestión de errores y validaciones
El backend implementa validaciones a nivel de DTOs y entidades para asegurar la presencia de campos obligatorios (por ejemplo, título, compositor e instrumento), el formato correcto de la dificultad y las restricciones de tamaño y tipo de archivo. Los errores se gestionan a través de un manejador global de excepciones que devuelve respuestas claras y consistentes al cliente (mensajes de validación, errores de negocio como duplicados, y fallos inesperados del servidor), de modo que el frontend pueda informar al usuario de manera precisa y contextualizada.

