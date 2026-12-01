# Asistencia docente mediante geocercas

Prototipo académico para el equipo de CUTonalá, Universidad de Guadalajara. Permite registrar asistencia con ubicación, conservar excepciones justificadas pendientes, administrar campus/módulos/clases e inspeccionar una cadena criptográfica global. La autenticación es local y simulada; no hay conexión con plataformas institucionales.

Java 21, Spring Boot, PostgreSQL/PostGIS y React con Vite/TypeScript. Las versiones están fijadas en `backend/pom.xml`, `frontend/package-lock.json` y las imágenes de Docker.

## Compilación y ejecución con Docker

Esta es la opción recomendada para evaluar el proyecto. Docker compila la API y la interfaz con las versiones incluidas en sus imágenes y levanta PostgreSQL con PostGIS. Para este flujo solo necesitas Docker y un navegador.

### 1. Preparar el entorno

- En Windows o macOS, instala e inicia Docker Desktop con contenedores Linux. En Linux, inicia Docker Engine con el complemento Docker Compose.
- Comprueba que `docker info` muestre información del servidor y que `docker compose version` responda. La versión de Compose debe admitir `docker compose up --wait`.
- La primera compilación requiere conexión a Internet para descargar imágenes y dependencias. La imagen de PostGIS está fijada a `linux/amd64`. En equipos ARM, por ejemplo, Mac con Apple Silicon, Docker debe poder ejecutar imágenes de esa arquitectura mediante emulación.
- Abre una terminal en la raíz de la carpeta entregada, donde están `compose.yaml`, `backend/` y `frontend/`. Todos los comandos de esta sección se ejecutan desde ahí.

### 2. Crear el archivo `.env`

Si esta es la primera ejecución, copia la plantilla. Si ya tienes un `.env`, revísalo antes de arrancar para conservar tus valores.

En macOS o Linux, ejecuta este comando en la terminal.

```bash
cp .env.example .env
```

En Windows, ejecuta el siguiente comando en PowerShell.

```powershell
Copy-Item .env.example .env
```

Los valores de la plantilla permiten arrancar una instalación local. Puedes editarlos en `.env` antes de compilar.

| Variable | Valor de ejemplo | Uso |
| --- | --- | --- |
| `FRONTEND_PORT` | `8088` | Puerto de la interfaz web en tu equipo. |
| `BACKEND_PORT` | `8080` | Puerto local de la API, Swagger y la comprobación de salud. |
| `DB_PORT` | `5433` | Puerto local de PostgreSQL, útil al ejecutar el backend fuera de Docker. |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | `asistencia`, `asistencia`, `demo-change-me` | Nombre, usuario y contraseña con los que se crea una base nueva. |
| `DEMO_ADMIN_CODES` | `0000001` | Códigos de administrador de siete dígitos, conservando los ceros iniciales. Separa varios códigos con comas. |
| `COOKIE_SECURE` | `false` | Deja `false` para la ejecución local por HTTP. |
| `APP_CHAIN_ATTACK_ENABLED` | `true` | Habilita la demostración de integridad de la cadena en el perfil `demo`. |

### 3. Compilar el backend y el frontend

```sh
docker compose config --quiet
docker compose build backend frontend
```

El primer comando valida la configuración. El segundo descarga las dependencias y construye las dos imágenes de la aplicación. Maven empaqueta el backend como `asistencia-backend.jar`. En el frontend, `npm ci` instala las versiones del archivo de bloqueo y `npm run build` compila TypeScript y genera los archivos estáticos que sirve Nginx. PostgreSQL con PostGIS usa una imagen ya compilada.

### 4. Iniciar y verificar los servicios

```sh
docker compose up -d --wait
docker compose ps
```

Compose inicia `db`, `backend` y `frontend` en ese orden y espera a que pasen sus comprobaciones de salud. Con los puertos de la plantilla, puedes verificar el resultado así.

| Qué comprobar | Dónde | Resultado esperado |
| --- | --- | --- |
| Interfaz web | [http://localhost:8088](http://localhost:8088) | Aparece la pantalla de inicio de sesión. |
| Estado de la API | [http://localhost:8080/actuator/health](http://localhost:8080/actuator/health) | Respuesta HTTP 200 con `"status":"UP"`. |
| Documentación de la API | [Swagger UI](http://localhost:8080/swagger-ui.html) | Se muestra el catálogo de endpoints. |

Si cambiaste algún puerto en `.env`, usa el valor correspondiente en la URL. Para comprobar el acceso, ingresa en la interfaz con el código `0000001` de la plantilla y deja la contraseña en blanco. Debe abrirse el panel del administrador.

En el primer arranque, el backend inicializa el esquema desde `backend/src/main/resources/schema.sql` y crea el bloque Génesis y su cabecera. La base queda vacía de docentes, campus, geocercas, clases y asistencias. Los arranques posteriores reutilizan el esquema y el Génesis. Sigue la configuración inicial para preparar una demostración con datos.

## Configuración inicial

1. Definir los códigos administradores en `DEMO_ADMIN_CODES` antes de arrancar.
2. Ingresar con un código ADMIN configurado y crear campus, geocerca principal y módulos.
3. En Jefes, dar de alta por código de siete dígitos. Si no existe, se crea la cuenta con rol JEFE; al iniciar sesión abrirá su administración.
4. ADMIN o JEFE crea clases asignando un docente existente o un código; el código permite crear al docente automáticamente. Cada JEFE administra solo las clases que creó.
5. El docente registra asistencia o reporta una incidencia justificada. En Mis asistencias ve su estado y sus cambios.
6. En Asistencias, JEFE revisa pendientes de sus clases y ADMIN consulta todos. Confirmar requiere comentario y agrega un nuevo bloque.
7. Solo ADMIN abre Cadena para consultar todos los bloques y verificarla. El índice 0 es el génesis; los registros y revisiones empiezan desde el índice 1.
8. Con `APP_CHAIN_ATTACK_ENABLED=true`, la misma pantalla permite seleccionar un bloque, **Alterar bloque**, verificar la inconsistencia y **Restaurar contenido original**. Esta opción requiere el perfil `demo`.

El perfil `demo` permite entrar con un código de siete dígitos. El campo de contraseña se conserva editable y es opcional: puede quedar vacío o contener cualquier texto, sin validarlo, almacenarlo ni registrarlo. Los nombres son etiquetas locales como `Docente <código>` y `Administrador <código>`. Los códigos configurados no son cuentas precargadas. El rol JEFE se asigna en la base y se conserva al entrar. Otro perfil sin proveedor real configurado falla explícitamente.

## Detener, volver a levantar y diagnosticar

```sh
docker compose down
```

El comando detiene y elimina los contenedores. Los datos se conservan en el volumen `postgres_data`. Para continuar con los mismos datos, usa `docker compose up -d --wait`. Si modificas el código, vuelve a compilar al levantar los servicios con `docker compose up --build -d --wait`.

Si deseas empezar con una base vacía, los siguientes comandos **eliminan todos los datos del volumen** y vuelven a crear el esquema y el Génesis.

```sh
docker compose down -v
docker compose up -d --wait
```

Si un servicio tarda en iniciar o falla, consulta su estado y los últimos registros.

```sh
docker compose ps -a
docker compose logs --tail=100 db backend frontend
```

- Si Docker no responde, confirma que Docker Desktop o Docker Engine esté iniciado con `docker info`.
- Si un puerto está ocupado, cambia `FRONTEND_PORT`, `BACKEND_PORT` o `DB_PORT` en `.env` y repite el arranque.
- Si el backend informa un error de autenticación con PostgreSQL tras cambiar sus credenciales, usa las del volumen existente. Las variables `POSTGRES_USER` y `POSTGRES_PASSWORD` se aplican al crear la base por primera vez.
- Si el inicio de sesión por HTTP falla, revisa que `COOKIE_SECURE=false` y que hayas escrito un código de siete dígitos. Luego de editar `.env`, aplica la configuración con `docker compose up -d --wait`.

## Compilación y ejecución con herramientas locales

Este flujo permite desarrollar la API y la interfaz directamente en tu equipo y mantener únicamente PostgreSQL con PostGIS en Docker. Requiere **JDK 21** y **Node.js 22.14.0 con npm** (la versión de la imagen de compilación). Comprueba las versiones con `java -version`, `javac -version`, `node --version` y `npm --version` (`npm.cmd --version` en PowerShell). El proyecto incluye Maven Wrapper en `backend/` y descarga Maven 3.9.9 en su primera ejecución.

### 1. Iniciar PostgreSQL con PostGIS

Una vez preparado el `.env`, inicia la base de datos desde la raíz del proyecto.

```sh
docker compose up -d --wait db
```

Si ya estaba en ejecución la aplicación completa en Docker, desde la raíz ejecuta primero `docker compose stop frontend backend` para liberar los puertos de la aplicación. La base usa el puerto `5433` con la plantilla.

### 2. Compilar el backend y ejecutar el JAR

Abre una terminal en la raíz. Los valores de los ejemplos coinciden con la plantilla. Si editaste `.env`, ajusta el puerto, el nombre de la base, las credenciales y los códigos de administrador en los comandos de abajo. Al ejecutar Java directamente, debes establecer estas variables en la terminal.

En macOS o Linux, configura y compila el backend con estos comandos.

```bash
cd backend
export SPRING_PROFILES_ACTIVE=demo
export DATABASE_URL='jdbc:postgresql://localhost:5433/asistencia'
export DATABASE_USER='asistencia'
export DATABASE_PASSWORD='demo-change-me'
export DEMO_ADMIN_CODES='0000001'
export COOKIE_SECURE=false
sh ./mvnw clean package
```

En Windows, usa PowerShell para configurar y compilar el backend.

```powershell
Set-Location backend
$env:SPRING_PROFILES_ACTIVE='demo'
$env:DATABASE_URL='jdbc:postgresql://localhost:5433/asistencia'
$env:DATABASE_USER='asistencia'
$env:DATABASE_PASSWORD='demo-change-me'
$env:DEMO_ADMIN_CODES='0000001'
$env:COOKIE_SECURE='false'
.\mvnw.cmd clean package
```

`clean package` compila el backend, ejecuta sus pruebas y deja el JAR en `backend/target/asistencia-backend.jar`. Cuando se muestre `BUILD SUCCESS`, ejecuta este comando en la misma terminal, aún dentro de `backend/`.

```sh
java -jar target/asistencia-backend.jar
```

Mantén abierta la terminal mientras corre Java. El proxy del frontend local apunta a la API en el puerto `8080`. Comprueba que la API responda con `"status":"UP"` en su [endpoint de salud](http://localhost:8080/actuator/health).

Para ejecutar directamente desde el código durante el desarrollo, usa `sh ./mvnw spring-boot:run` en macOS o Linux, o `.\mvnw.cmd spring-boot:run` en PowerShell, desde `backend/` y con las mismas variables de entorno.

### 3. Compilar y ejecutar el frontend

Abre otra terminal en la raíz del proyecto. En macOS o Linux, ejecuta los siguientes comandos.

```bash
cd frontend
npm ci
npm run build
```

En Windows, ejecuta los siguientes comandos en PowerShell.

```powershell
Set-Location frontend
npm.cmd ci
npm.cmd run build
```

El resultado de la compilación queda en `frontend/dist/`. Desde `frontend/`, inicia el servidor de desarrollo con `npm run dev` en macOS o Linux, o `npm.cmd run dev` en PowerShell. Vite muestra en la terminal la URL de acceso, normalmente `http://localhost:5173`, y reenvía las llamadas de la API al backend local. Para servir y probar los archivos ya compilados con la misma configuración de la entrega, usa el flujo con Docker y Nginx.

Para probar la geolocalización, abre la interfaz en `localhost` y concede permiso de ubicación en el navegador. Si accedes desde otro dispositivo mediante una dirección de red, sirve la aplicación por HTTPS y configura `COOKIE_SECURE=true`. Para detener la ejecución local, pulsa `Ctrl+C` en ambas terminales y ejecuta `docker compose down` en la raíz.

## Carpetas

- `backend/`: API organizada por `models`, `dto`, `services`, `controllers`, `repositories`, `config`, `exceptions` y `utils`.
- `frontend/`: páginas React, mapa, formularios y cliente HTTP.
- `docs/`: [arquitectura](docs/arquitectura.md), [backend](docs/backend.md), [frontend](docs/frontend.md), [base de datos](docs/base-de-datos.md), [geocercas](docs/geocercas.md), [cadena](docs/cadena-de-bloques.md), [API](docs/api.md), [contrato](docs/contrato.md) y [limitaciones](docs/limitaciones.md).

Se incluyen pruebas de roles, autorización y eventos en `backend/src/test/java`. Para ejecutar solo las pruebas, usa `sh ./mvnw test` en macOS o Linux, o `.\mvnw.cmd test` en PowerShell, desde `backend/`. Consulta la evidencia y las limitaciones en el [historial de cambios y validaciones](docs/cambios-roles-revision.md).

La cadena es centralizada: los hashes permiten comprobar consistencia interna, pero no demuestran presencia física ni impiden que quien controle toda la base reescriba la evidencia.

## Demostración de integridad y ataque

1. Registrar al menos dos asistencias (o registrar una y confirmar su revisión) para tener movimientos encadenados. La configuración inicial anterior permite crear los registros desde la aplicación.
2. Como ADMIN, abrir **Cadena global** y verificar que aparezca **Cadena global íntegra**. Expandir los bloques muestra ID, fecha, datos, hash anterior y hash actual completos.
3. En **Simular alteración**, seleccionar un movimiento anterior y pulsar **Alterar bloque**. El backend añade `_simulacionAtaque` al payload guardado en PostgreSQL y conserva el hash almacenado y los enlaces. La pantalla vuelve a verificar e identifica el bloque cuyo hash ya no coincide.
4. Pulsar **Verificar de nuevo** para repetir la comprobación. Reiniciar la aplicación conserva tanto la alteración como su respaldo; la inconsistencia sigue siendo detectable.
5. Pulsar **Restaurar contenido original** para recuperar exactamente el payload respaldado y comprobar de nuevo la integridad. La restauración no recalcula hashes ni corrige otras alteraciones.

Mientras una cadena tiene hashes o enlaces corruptos, las nuevas escrituras de asistencia se rechazan y su transacción se revierte. El génesis se conserva como ancla inicial para el primer movimiento. Desactivar la simulación con `APP_CHAIN_ATTACK_ENABLED=false` oculta sus controles y rechaza sus escrituras en la API.

El payload contiene los datos del evento; el hash protege además ID, índice, fecha y hash anterior, dentro de una envoltura JSON canónica. Basta cambiar uno de esos valores sin actualizar el hash para detectar una inconsistencia. Véanse la [explicación del algoritmo](docs/cadena-de-bloques.md), la [auditoría contra la consigna](docs/auditoria-cadena.md) y la [guía para explicar el backend](docs/guia-backend.md). El informe técnico en PDF queda fuera de esta revisión.
