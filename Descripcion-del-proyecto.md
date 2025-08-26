# Enunciado del proyecto - Biblioteca digital de partituras compartidas

Este proyecto consiste en el desarrollo de una aplicación movil (API + cliente) para gestionar una biblioteca digital de partituras en la que los usuarios puedan subir, organizar, buscar y descargar partituras en formato PDF. Cada partitura se registrará con metadatos como título, compositor, instrumento, género y dificultad, permitiendo a estudiantes y músicos mantener su material accesible y ordenado.

La solución se centrará en operaciones CRUD para partituras y en un sistema de autenticación sencillo (correo + contraseña), con roles básicos usuario y administrador. Se implementarán búsquedas por coincidencia parcial (sin distinguir mayúsculas/minúsculas) y filtros por instrumento, género y dificultad, facilitando localizar repertorio de estudio o interpretación. Para evitar duplicados, se validará la subida mediante la combinación título + compositor + instrumento.

El sistema registrará descargas (quién y cuándo) y permitirá calificaciones y comentarios simples por partitura (1 a 5 estrellas y texto), de modo que la comunidad pueda identificar material de mejor calidad. El administrador podrá moderar partituras y comentarios inapropiados.

Se prioriza un MVP (Producto Minimo Viable) realista y mantenible por una sola persona en 3 meses: sin pasarelas de pago, sin microservicios ni integraciones complejas. Se contemplan mensajes de error claros y validaciones de campos para ofrecer una experiencia de uso fluida y confiable, respetando las condiciones de licencia declaradas por cada usuario.