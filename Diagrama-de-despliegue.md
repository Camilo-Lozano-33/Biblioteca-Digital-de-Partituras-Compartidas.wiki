# Diagrama de despliegue

<img width="725" height="532" alt="image" src="https://github.com/user-attachments/assets/8ef2ae64-82a5-4638-9d3f-b86baaa9dcd8" />


### Diagrama de despliegue – Biblioteca Digital de Partituras

El diagrama representa la arquitectura de despliegue de la aplicación:

- **Usuario**: interactúa con el sistema desde un dispositivo móvil, escritorio o navegador web.
- **Dispositivo cliente (App Flutter)**: ejecuta la aplicación desarrollada en **Flutter (Dart)** y envía peticiones **HTTP/REST (JSON)** al servidor para gestionar la biblioteca de partituras.
- **Servidor de aplicación (Render u otro hosting)**: aloja el **backend Spring Boot (Java)**, que expone una **API RESTful**, contiene la lógica de negocio y procesa las solicitudes del cliente.
- **Base de datos PostgreSQL**: almacena los datos de las partituras (título, compositor, instrumento, género, dificultad, etc.). El backend se comunica con PostgreSQL mediante **JPA/SQL** para realizar las operaciones CRUD y devolver los resultados al frontend.