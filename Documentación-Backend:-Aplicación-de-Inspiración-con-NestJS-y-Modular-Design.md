## 1. Visión General del Proyecto

La aplicación de inspiración permite a los usuarios buscar y gestionar contenido creativo (videos, imágenes, frases). El flujo principal se divide en varias etapas:

- **Selección de Tipo**: El usuario elige el tipo de inspiración deseado (videos, imágenes, frases).
- **Búsqueda Inteligente**: Basada en la selección, aparece una barra de búsqueda que se llena con bloques de texto. La búsqueda utiliza Inteligencia Artificial para filtrar el internet y mostrar resultados al usuario.
- **Visualización y Selección de Resultados**: Los resultados de la búsqueda se muestran, y el usuario puede seleccionar los elementos que le interesan.
- **Tablero Personalizado**: Los elementos seleccionados se integran en un tablero editable, permitiendo al usuario manipular y organizar su inspiración.

Para la primera fase de entrega, nos centraremos en las pantallas de **Selección de Tipo** y **Búsqueda**.

## 2. Arquitectura
La arquitectura del proyecto sigue el modelo modular de NestJS. Se divide en módulos según funcionalidades (por ejemplo, un módulo de autenticación y un módulo de usuarios), cada uno con sus controladores (manejan las rutas HTTP) y servicios (contienen la lógica de negocio). Dentro de la aplicación, se muestran dos módulos principales: AuthModule (autenticación) y UsersModule (usuarios). Cada módulo contiene su Controller (p. ej. AuthController maneja las rutas que comienzan con /auth) y su Service (p. ej. AuthService con la lógica de autenticación). Los servicios pueden a su vez llamar a servicios de otros módulos (por ejemplo, el AuthService utiliza el UsersService para verificar credenciales o crear nuevos usuarios). Finalmente, los servicios acceden a la Base de Datos a través de entidades y repositorios de TypeORM (en este caso la entidad User en una base MySQL). En resumen, una solicitud viaja desde el cliente, es manejada por un controlador específico, que delega la operación al servicio correspondiente, el cual interactúa con la base de datos y devuelve una respuesta al cliente.

## 3. Patrón de Diseño General
El proyecto adopta una arquitectura modular proporcionada por NestJS, que sigue principios similares al patrón MVC pero adaptados a API REST. Los módulos de NestJS agrupan componentes relacionados: Controladores, Servicios (y otros proveedores como guardas o interceptores) y las Entidades/Repositorios de datos. Este diseño fomenta la separación de responsabilidades y el bajo acoplamiento:

* Controladores (Controllers): Son los encargados de recibir las peticiones HTTP en rutas específicas y retornar respuestas. En este proyecto, por ejemplo, el AuthController maneja rutas bajo /auth como registro y login, y delega la lógica al servicio correspondiente.

* Servicios (Services): Contienen la lógica de negocio y reglas de la aplicación. Por ejemplo, el AuthService verifica credenciales de usuario, crea nuevos usuarios cifrando su contraseña, y genera tokens JWT. Los servicios usan la inyección de dependencias para acceder a otros servicios o recursos (NestJS automáticamente provee instancias necesarias, como el UsersService dentro del AuthService).

* Proveedor de Datos (Repositorio/Entidad): A través de TypeORM, cada módulo (p. ej. UsersModule) define una entidad (p. ej. User) y utiliza un Repositorio para interactuar con la base de datos. Esto sigue el patrón Repository abstraiendo las operaciones de persistencia.

Este patrón de diseño principal (módulos con controladores y servicios usando inyección de dependencias) facilita un código mantenible. Cada componente tiene una única responsabilidad clara y las dependencias se administran de forma centralizada por el framework (principio de inversión de control). Además, la modularidad permite escalar la aplicación agregando nuevas funcionalidades (por ejemplo, un módulo nuevo para otra característica) sin afectar las existentes, cumpliendo con patrones de diseño sólidas y buenas prácticas.