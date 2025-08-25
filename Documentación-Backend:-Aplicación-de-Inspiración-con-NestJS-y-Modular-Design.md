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

### 3.1 Principios SOLID aplicados en NestJS

NestJS es un framework orientado a TypeScript y diseño por clases, lo que facilita seguir los principios SOLID de la ingeniería de software. A continuación se describe cómo estos principios se reflejan o se cumplen en la estructura de este backend:

#### 3.1.1 Principio de Responsabilidad Única (Single Responsibility Principle)

Cada componente del backend tiene una responsabilidad específica y única. Por ejemplo, el AuthController sólo se encarga de recibir y responder peticiones de autenticación, mientras que el AuthService contiene únicamente la lógica de autenticación (validar credenciales, generar JWT, etc.). De igual forma, el UsersService se ocupa solo de la gestión de usuarios (crear usuarios, buscarlos en la base de datos). Esta separación garantiza que cada clase/módulo haga solo una cosa, facilitando su comprensión y mantenimiento.

#### 3.1.2 Principio de Abierto/Cerrado (Open/Closed Principle)

El diseño modular de NestJS permite extender funcionalidades sin modificar el código existente. Por ejemplo, si en el futuro se quisiera agregar un método de autenticación adicional (como OAuth), se podría crear un nuevo servicio o módulo que implemente esa lógica sin tener que cambiar el funcionamiento interno de AuthService ya existente. Los controladores y servicios están abiertos a extensión (podemos añadir nuevas rutas, nuevos servicios) pero cerrados a modificaciones en su contrato básico. Además, el uso de interfaces (por ejemplo, en repositorios o servicios) permitiría cambiar implementaciones sin alterar quien las usa.

#### 3.1.3 Principio de Sustitución de Liskov (Liskov Substitution Principle)

NestJS favorece el uso de abstracciones e interfaces. En este proyecto, los servicios o módulos podrían implementarse de múltiples formas mientras cumplan el contrato esperado. Por ejemplo, el UsersService utiliza un repositorio TypeORM por detrás; si quisiéramos sustituir la base de datos (digamos usar MongoDB en lugar de MySQL), podríamos crear otra implementación del servicio o repositorio que cumpla los mismos métodos. Desde la perspectiva del controlador o del AuthService, seguiría funcionando ya que cualquier clase derivada o implementadora que respete la interfaz puede sustituir a la original sin romper la aplicación.

#### 3.1.4 Principio de Segregación de Interfaces (Interface Segregation Principle)

Este principio indica que es mejor tener interfaces específicas en vez de una general gigante. En NestJS, la estructuración en módulos y servicios especializados refleja este principio. Por ejemplo, el servicio de usuarios (UsersService) expone solo métodos relacionados con usuarios (crear, buscar por email, etc.), y el servicio de autenticación (AuthService) expone únicamente métodos de autenticación (login, register). No existe una única clase grande que haga todo; en cambio, se segregan las “interfaces” (en la práctica, las clases y sus métodos públicos) según la funcionalidad. Esto hace que cada parte del código dependa solo de lo que realmente utiliza.

#### 3.1.5 Principio de Inversión de Dependencias (Dependency Inversion Principle)

NestJS está construido sobre el concepto de inyección de dependencias, lo que significa que los módulos de alto nivel no crean por sí mismos las instancias de módulos de bajo nivel, sino que dependen de abstracciones o de la infraestructura de NestJS para obtener esas instancias. En este backend, por ejemplo, el AuthService no crea directamente un UsersService, sino que NestJS se lo inyecta en el constructor. De esta forma, AuthService (nivel alto) no está acoplado a una implementación concreta de UsersService (nivel bajo), sino a la abstracción definida por NestJS (el token de proveedor del UsersService). Esto cumple inversión de dependencias: los detalles (ej. cómo se obtiene el usuario de la BD) dependen de abstracciones (p. ej. método findByEmail) y no al revés. Esto también facilita la pruebas unitarias, ya que se podrían mockear las dependencias.

En conjunto, gracias a NestJS y su estructura, el proyecto sigue los principios SOLID: cada clase con responsabilidad única, posibilidad de extensión sin modificar código existente, intercambiabilidad de componentes siguiendo contratos, interfaces especializadas por funcionalidad y dependencias invertidas mediante inyección. Esto resulta en un backend más mantenible, escalable y fácil de probar.

## 4. Ventajas de la Arquitectura NestJS

- **Escalabilidad:** Modularidad y DI permiten crecer sin pérdida de control.
- **Mantenibilidad:** Código organizado y fácil de extender.
- **Testabilidad:** Inyección de dependencias y separación clara de responsabilidades.
- **Flexibilidad:** Compatible con múltiples transportes (HTTP, WebSockets, gRPC, GraphQL).
- **Consistencia:** Arquitectura de inspiración Angular que estandariza buenas prácticas.

## 5. Diagrama UML Inical
<img width="1143" height="1031" alt="image" src="https://github.com/user-attachments/assets/f9859b92-53f3-4ab8-b76d-83c9463525f9" />

