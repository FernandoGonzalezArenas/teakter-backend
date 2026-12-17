<!-- README.md de el backend de teakter -->

# Teakter (Backend) - Red social multimedia

Proyecto de red social multimedia para videos, publicaciones, mensajería, audio, etc. Actualmente en la fase de subida, reproduccion y administracion de los videos, ademas de microservicios para las interacciones, registro, verificacion y sesion de usuarios, entre otros microservicios. Ademas de el microservicio gateway que gestiona las llamadas a todos los microservicios.

## Arquitectura y flujo de la aplicación

Arquitectura de microservicios comunicados a través de feign client y RabbitMQ con el descubridor de servicios consul. Cada microservicio se organiza con su `pom.xml`, carpeta `src` que contiene el codigo organizado en capas (`repository`, `service`, `controller`, etc.) y pruebas unitarias.

- **gateway:** Gestiona las llamadas a los otros microservicios y extrae el token de la petición para adjuntar los datos al encabezado si la solicitud lo requiere.
- **auth:** Registra, verifica e inicia la sesión de los usuarios, ademas de crear y refrescar los tokens JWT.
- **user:** Crea el perfil de el usuario con los datos enviados desde auth, ademas de mostrar perfiles solicitados y actualizar el perfil de el usuario propietario.
- **video:** Sube, obtiene, reproduce y administra los videos filtrados por duracion. Ademas contiene un metodo para realizar busquedas por titulo y metodos para eliminar videos según diferentes situaciones.
- **comments:** Gestiona la creacion, lectura, actualizacion y eliminacion de comentarios de cada video realizados por los usuarios.
- **likes:** Gestiona los likes dados por los usuarios en los videos.
- **subscription:** Gestiona las suscripciones de los usuarios a los canales de otros usuarios.
- **notification:** Notifica a los usuarios sobre distintos eventos que tengan que ver con sus cuentas, ademas de manejar la verificacion de correo electronico al crear la cuenta en auth.
- **admin:** Administra las acciones de moderación de videos y usuarios, como eliminar o reportar contenido por distintas infracciones (solo accesible por usuarios con rol de administrador).

## Instrucciones de ejecucion

- 1.- Agregar las variables de entorno necesarias en el archivo .env-git (renombrar solo como .env) para que funcione la generacion de tokens, base de datos y almacenamiento, ya sea minio con claves locales o aws configurando los buckets en la plataforma de aws ademas de la politica de CROS y cloudfront. Tambien configurar el servicio de brevo para la verificacion de email o utilizar las credenciales de administrador.
- 2.- Correr los servicios y contenedores en docker con el comando `docker-compose up --build -d` las variables de el archivo .env deben tener todas su valor correspondiente para que los contenedores docker funcionen correctamente, ya sea con las credenciales de AWS o minio.
- 3.- En cada microservicio hay un archivo .http con los endpoints de ese microservicio para realizar pruebas.

## Métricas y ejemplos de uso

- **pruebas reales de endpoints:** En la raíz de cada microservicio hay un archivo http de pruebas de los endpoints de ese microservicio, con datos de ejemplo.
- **pruebas unitarias:** Cada microservicio tiene distintos test unitarios probando los metodos de sus capas.
