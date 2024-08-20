## **Requisitos no funcionales**
### Rendimiento
* El sistema debe ser capaz de manejar hasta 1000 usuarios concurrentes sin degradación significativa en el rendimiento.
* El tiempo de respuesta para cualquier operación de consulta o actualización no debe exceder los 2 segundos bajo condiciones normales de operación.
### Escalabilidad
* El sistema debe ser capaz de escalar horizontalmente para soportar un incremento en el número de clientes y mascotas registrados, así como en la cantidad de datos médicos almacenados.
* El sistema debe ser capaz de expandirse sin requerir una reestructuración significativa de la arquitectura subyacente.
### Seguridad
* La aplicación debe asegurar que los datos sensibles, como la información personal de los clientes y el historial médico de las mascotas, estén protegidos mediante mecanismos de cifrado.
* Deben implementarse políticas de autenticación robustas, incluyendo el uso de contraseñas seguras y la autenticación multifactor (MFA).
***
## Plan de instalación

1. Requisitos previos:
    - Servidor web Apache 2.x
    - PHP 7.x
    - MySQL 5.x
    - Acceso a la base de datos
2. Descarga del software:
    - Descargar el paquete de instalación del software desde el sitio web oficial
3. Instalación del software:
    - Descomprimir el paquete de instalación en el directorio raíz del servidor web
    - Ejecutar el script de instalación (install.php)
    - Seguir las instrucciones en pantalla para completar la instalación
4. Configuración del software:
    - Configurar la conexión a la base de datos
    - Configurar el servidor de correo electrónico (opcional)
    - Configurar las preferencias del software (opcional)
5. Pruebas del software:
    - Realizar pruebas para asegurarse de que el software esté funcionando correctamente
***
## Especificaciones de prueba y ejecución:
### Pruebas Funcionales
#### Actividades:
* Crear registros de clientes y verificar que se asignen correctamente los datos.
* Añadir y modificar registros de mascotas.
* Comprobar la integridad del historial médico y el calendario de vacunación.
### Pruebas de Integración
#### Actividades:
* Probar la actualización de datos en cascada (ej. modificación de datos de clientes que afectan a sus mascotas).
* Verificar la sincronización de datos entre diferentes módulos.
### Pruebas de Usabilidad
#### Actividades:
* Realizar pruebas con usuarios finales simulando la creación de registros y consultas del historial médico.
* Recolectar feedback sobre la navegación y accesibilidad de las funciones clave.
***
## Arquitectura del sistema 
### Arquitectura de capas

1. Presentación: HTML, CSS, JavaScript (front-end)
    - Páginas web para interactuar con el usuario
    - Formularios para ingresar y editar datos
2. Aplicación: PHP (back-end)
    - Lógica de negocio para procesar y almacenar datos
    - Conexión a la base de datos
3. Base de datos: MySQL
    - Almacenamiento de datos de pacientes, propietarios, citas, etc.
4. Servidor: Apache
    - Servidor web para hospedar la aplicación

## Arquitectura de componentes

1. Módulo de registro de pacientes
    - Permite registrar y editar información de pacientes
2. Módulo de registro de propietarios
    - Permite registrar y editar información de propietarios
3. Módulo de citas
    - Permite registrar y editar citas
4. Módulo de historial médico
    - Permite registrar y editar historial médico de pacientes
5. Módulo de informes
    - Permite generar informes de pacientes y citas
