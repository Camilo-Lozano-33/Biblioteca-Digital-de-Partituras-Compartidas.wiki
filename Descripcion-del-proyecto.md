# Enunciado del proyecto - Biblioteca digital de partituras 

Este proyecto consiste en el desarrollo de una aplicación móvil acompañada de una API para gestionar una biblioteca digital de partituras en la que los usuarios puedan subir y organizar partituras en formato PDF. Cada partitura se registrará con metadatos básicos como título, compositor, instrumento y género, permitiendo a estudiantes y músicos mantener su material accesible y ordenado.

La solución se centrará en operaciones CRUD para partituras, permitiendo subir, editar, visualizar y eliminar archivos de forma sencilla. Los usuarios podrán consultar el catálogo completo y aplicar búsquedas por coincidencia parcial (sin distinguir mayúsculas/minúsculas), así como filtrar por instrumento o género, facilitando la localización del repertorio de estudio o interpretación.

Para evitar duplicados, el sistema validará las partituras mediante la combinación de título + compositor + instrumento, garantizando que no se repitan entradas en la biblioteca. Cada registro incluirá la información básica del artista o compositor y los datos asociados al instrumento principal.

Se prioriza un MVP (Producto Mínimo Viable) realista y mantenible, desarrollado en un periodo de tres meses por una sola persona. No se contemplan funciones de inicio de sesión, autenticación o roles de usuario. El objetivo principal es ofrecer una herramienta práctica, funcional y confiable para almacenar, consultar y mantener ordenadas partituras digitales, asegurando una experiencia fluida con validaciones de campos y mensajes de error claros.