Aplicación web diseñada para músicos y estudiantes que facilita la gestión y el acceso a partituras digitales. La plataforma permite subir, buscar, organizar y descargar partituras clasificadas por instrumento, género y artista, ofreciendo una experiencia personalizada y eficiente para el aprendizaje y la práctica musical.

| Integrantes              | Correo                                         | Rol           |
|--------------------------|------------------------------------------------|---------------|
| Kevin Camilo Lozano Castellanos    | [klozanoc@ucentral.edu.co](mailto:klozanoc@ucentral.edu.co) | Desarrollador |
| Giovanny Alexander Briceño    | [gbricenor@ucentral.edu.co](mailto:gbricenor@ucentral.edu.co) | Supervisor |

---

### Demostración de funcionamiento
[Video Demostración de aplicacion](https://drive.google.com/file/d/1dt9L0F2JoQbeWHvWcXtCV8tbghtgT4kk/view?usp=sharing)

---

## Arquitectura General

El proyecto se compone de dos módulos principales:

- **Frontend (Flutter)**: aplicación multiplataforma (móvil, escritorio y web) que consume una API REST para gestionar una biblioteca digital de partituras y ofrecer una experiencia visual pensada para músicos, estudiantes y docentes.
- **Backend (Spring Boot)**: servicio RESTful escalable en Java que centraliza la lógica de negocio, la gestión de archivos PDF y la persistencia de datos en PostgreSQL a través de Spring Data JPA.

---

## Frontend (Flutter)

El frontend está desarrollado en **Flutter** con **Dart** y actúa como la capa de presentación de la biblioteca de partituras. Consume los endpoints REST del backend para listar, crear, editar y eliminar partituras, mostrando la información en una interfaz rápida y clara optimizada para la práctica musical.

La app se organiza en:

- **Pantallas (`screens`)**
- **Modelos (`models`)**
- **Servicios de API (`services`)**
- **Widgets reutilizables (`widgets`)**

El manejo de estado se realiza con **Provider**, permitiendo reaccionar a cambios en tiempo real sin recargar innecesariamente la UI.

Vistas principales:

- **Listado de partituras**: muestra la biblioteca en tarjetas estilizadas con título, compositor, instrumento, género y dificultad, usando gradientes, chips y carátulas de álbum generadas automáticamente. Desde aquí se accede al detalle o al formulario de subida.
- **Detalle de partitura**: presenta toda la información de la partitura e integra un visor PDF embebido, además de acciones para editar o eliminar.
- **Carga y edición**: formularios validados para registrar/actualizar partituras, incluyendo campos obligatorios y opcionales y la selección del archivo PDF.
- **Gestión de estados y errores**: indicadores de carga, mensajes de error y `SnackBar`/diálogos de confirmación para acciones sensibles, manteniendo al usuario siempre informado.
- **Navegación y experiencia de uso**: rutas con transiciones animadas, `Hero` animations y un `GradientScaffold` que aportan coherencia visual y una experiencia fluida en todas las plataformas soportadas por Flutter.

En conjunto, el frontend transforma las operaciones técnicas de la API en una experiencia intuitiva, facilitando la organización, consulta y uso de la biblioteca de partituras desde cualquier dispositivo compatible con Flutter.

---

## Backend (Spring Boot)

El backend está desarrollado en **Java** con **Spring Boot** y actúa como núcleo de la aplicación. Gestiona tanto los registros de partituras como el almacenamiento físico de los archivos PDF.

Características principales:

- **Persistencia**: base de datos **PostgreSQL** mediante **Spring Data JPA**, mapeando entidades con metadatos como título, compositor, instrumento, género, dificultad, tamaño de archivo, fecha de subida y contador de descargas.
- **Almacenamiento de archivos**: servicio dedicado que valida extensión y tamaño, genera nombres únicos y mantiene el vínculo entre BD y archivo en disco.
- **Arquitectura por capas**: `controller`, `service`, `repository`, `dto`, `entity` y `exception`, favoreciendo mantenibilidad y pruebas.

Endpoints RESTful:

- **Registro y subida** (`POST`): recibe metadatos y PDF, valida formato y unicidad, guarda el archivo y crea el registro con contador de descargas en cero.
- **Edición y actualización** (`PUT`): permite modificar datos y, opcionalmente, reemplazar el PDF, actualizando la información asociada y manteniendo reglas de unicidad.
- **Búsqueda y paginación** (`GET`): lista y filtra partituras por texto libre, instrumento y género, con ordenación configurable y respuestas paginadas.
- **Descarga y conteo** (`GET` específico): sirve el PDF e incrementa de forma atómica el contador de descargas, verificando la existencia del archivo.
- **Eliminación segura** (`DELETE`): borra el registro en BD y el archivo asociado, evitando archivos huérfanos.

**Gestión de errores y validaciones**  
El backend aplica validaciones en DTOs/entidades (campos obligatorios, tipos y tamaños de archivo, reglas de negocio) y dispone de un manejador global de excepciones que devuelve respuestas claras y consistentes, permitiendo al frontend mostrar mensajes precisos y contextuales al usuario.
