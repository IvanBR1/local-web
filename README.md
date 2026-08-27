# Local Web

Entorno local reutilizable para desarrollar aplicaciones Node con un flujo tipo
Netlify: las ramas de trabajo usan hot reload y los commits de `main` generan y
publican el build de producción. Cada proyecto tiene su dominio `.test` detrás de
un proxy Nginx común. No incluye bases de datos; puede conectarse a las de
Laradock, a otros contenedores o a servicios publicados en el host.

Actualmente está preparado y probado con:

- Vue, React, Astro y cualquier aplicación basada en Vite, normalmente en 5173.
- Next.js y otros servidores Node, normalmente en 3000.
- WebSockets y HMR a través de Nginx.
- Node 24, npm, Corepack, Git, Python y herramientas para compilar módulos nativos.
- MySQL, PostgreSQL, Redis u otros servicios externos.

## Arquitectura

```text
navegador
  http://mi-app.test
          |
          v
  Nginx :80 (local-web-proxy)
          |
          v
  mi-app:5173 o mi-app:3000
          |
          +---- host.docker.internal:3306 (base publicada por Laradock)
          |
          +---- mysql:3306 (contenedor unido a la red local-web)
```

El código de las aplicaciones no se copia al repositorio de infraestructura. Se
monta desde carpetas hermanas, mientras `node_modules` y la caché de npm viven en
volúmenes Docker.

```text
web/
├── local-web/             # este repositorio: Docker, Nginx y plantillas
├── arquitecturamasr/      # aplicación existente
├── tienda/                # futura aplicación
└── panel/                 # futura aplicación
```

## Estructura del repositorio

```text
local-web/
├── bin/local-web                         # comando principal
├── compose.yaml                          # proxy y red compartida
├── docker/node/Dockerfile                # runtime Node reutilizable
├── nginx/nginx.conf                      # configuración general
├── nginx/sites/00-default.conf           # sitio por defecto y healthcheck
├── projects/arquitecturamasr.compose.yaml
└── examples/
    ├── vite.compose.yaml
    ├── next.compose.yaml
    ├── site.conf.template
    └── external-database.env.example
```

## Requisitos

- Docker Engine y Docker Compose.
- El puerto 80 libre, o un puerto alternativo en `.env`.
- Cada dominio `.test` resolviendo a `127.0.0.1` en el host.

Para comprobar un dominio existente:

```bash
getent hosts arquitecturamasr.test
```

Para uno nuevo, agrega una entrada equivalente a esta en el mecanismo DNS local
que ya utilices o en `/etc/hosts`:

```text
127.0.0.1 tienda.test
```

## Inicio rápido

Desde `local-web`:

```bash
cp .env.example .env
./bin/local-web config
./bin/local-web hooks:install ../arquitecturamasr \
  arquitecturamasr.test arquitecturamasr \
  arquitecturamasr-dev 5173 arquitecturamasr-build
```

Después abre `http://arquitecturamasr.test`. El instalador detecta la rama actual:
en una rama de trabajo inicia Vite; en `main` sirve el último build. El primer
inicio siempre ejecuta un build completo, muestra en la terminal cualquier error,
construye el runtime e instala dependencias con `npm ci`. Los siguientes inicios
reutilizan el volumen si `package-lock.json` no cambió.

El estado esperado es:

```text
local-web-proxy                 healthy
local-web-arquitecturamasr-dev-1    Up
```

## Flujo tipo Netlify

Los hooks se instalan sólo en `.git/hooks` del proyecto, no se registran en sus
commits ni se comparten con el remoto.

La instalación de hooks hace un primer build incluso si el proyecto ya existía.
Si TypeScript, Vite o npm fallan, la salida se conserva en la terminal y el flujo
se detiene antes de anunciar una publicación correcta. Cada ejecución guarda
también un log local en `logs/<servicio-build>.log`; la carpeta está ignorada por
Git.

En cualquier rama distinta de `main`:

- Nginx envía el dominio al servidor Vite.
- Guardar un archivo activa HMR; no ejecuta `npm run build`.
- Los commits de la rama no construyen ni publican nada.

En `main`:

- `post-commit` y `post-merge` ejecutan `npm run build`.
- `dist/` se monta de sólo lectura dentro de Nginx.
- Nginx cambia al sitio estático y se recarga automáticamente.
- El dominio muestra el último commit compilado.

Al hacer `git checkout` o `git switch`, el hook `post-checkout` cambia el dominio
entre modo desarrollo y modo estático. También puedes construir manualmente:

```bash
./bin/local-web build
```

Sin argumentos compila todos los servicios terminados en `-build`. Este comando
es útil para probar la publicación, pero no hace falta ejecutarlo al editar.

## Conflicto con el Nginx de Laradock

Un solo contenedor puede publicar el puerto 80 del host. Si Laradock ya lo ocupa,
puedes elegir entre estas dos modalidades.

### Usar Local Web como proxy principal

Detén únicamente Nginx de Laradock. MySQL, PostgreSQL, Redis y `workspace` pueden
seguir activos:

```bash
cd /ruta/a/laradock
docker compose stop nginx

cd /home/ivan/dev/web/local-web
./bin/local-web up
```

Para volver a Laradock:

```bash
cd /home/ivan/dev/web/local-web
./bin/local-web down

cd /ruta/a/laradock
docker compose start nginx
```

### Probar ambos al mismo tiempo

Usa un puerto alternativo sólo en el archivo `.env` local:

```dotenv
HTTP_PORT=8088
NODE_IMAGE=node:24-bookworm-slim
```

Luego abre `http://arquitecturamasr.test:8088`. `.env` está ignorado por Git.

## Agregar una aplicación Vite, Vue, React o Astro

Supongamos que el código vive en la carpeta hermana `../tienda`.

1. Copia la plantilla. Usa el sufijo `.local.compose.yaml` si la configuración
   no debe versionarse:

   ```bash
   cp examples/vite.compose.yaml projects/tienda.local.compose.yaml
   ```

2. En el archivo copiado sustituye:

   - `mi-vite-app` por `tienda`.
   - `../mi-vite-app` por `../tienda`.
   - `mi-vite-app.test` por `tienda.test`.
   - `mi_vite_app_node_modules` por `tienda_node_modules`.

3. Crea la configuración Nginx local:

   ```bash
   ./bin/local-web hooks:install ../tienda \
     tienda.test tienda tienda-dev 5173 tienda-build
   ```

4. Asegura que `tienda.test` resuelva a `127.0.0.1`. El instalador ya inicia el
   modo que corresponde a la rama actual. Para comprobarlo:

   ```bash
   ./bin/local-web ps
   ```

El script detecta y combina automáticamente todos los archivos
`projects/*.compose.yaml` y `projects/*.local.compose.yaml`.

## Agregar una aplicación Next.js

La plantilla incluida usa desarrollo en el puerto 3000 y publicación estática en
`out/`, equivalente al flujo de build de Netlify. El proyecto Next debe habilitar
la exportación estática en `next.config.mjs`:

```js
const nextConfig = { output: 'export' }
export default nextConfig
```

Después copia y adapta la plantilla igual que la de Vite:

```bash
cp examples/next.compose.yaml projects/panel.local.compose.yaml
./bin/local-web hooks:install ../panel \
  panel.test panel panel-dev 3000 panel-build
```

Edita el archivo copiado para cambiar `mi-next-app`, `../mi-next-app` y el volumen
por los valores de `panel`. Si la aplicación necesita SSR, Server Actions o rutas
dinámicas en tiempo de ejecución, no uses `output: 'export'`: conserva un servicio
Node de producción y usa `site:add` para que Nginx lo trate como upstream.

Para Express, Nuxt u otro servidor Node, cambia el comando y el puerto siguiendo
ese mismo patrón de proxy; las bases externas continúan disponibles mediante
`host.docker.internal` o la red `local-web`.

## Dominios y Git

`site:add` siempre genera `nginx/sites/<dominio>.local.conf`. Estos archivos son
leídos por Nginx, pero están ignorados por Git. El dominio usado para la prueba,
por ejemplo, vive en:

```text
nginx/sites/arquitecturamasr.test.local.conf
```

La plantilla genérica `examples/site.conf.template` sí se versiona. Para eliminar
un dominio local:

```bash
./bin/local-web site:remove tienda.test
./bin/local-web reload
```

Las definiciones de proyectos pueden seguir la misma regla:

- `projects/tienda.local.compose.yaml`: local e ignorada.
- `projects/tienda.compose.yaml`: compartida y versionada.

Flujo Git recomendado al agregar una plantilla compartida:

```bash
git status --short
git add projects/tienda.compose.yaml examples/
git diff --cached --check
git commit -m "feat: agrega entorno local para tienda"
```

No agregues `.env`, secretos ni archivos `*.local.*` al repositorio.

## Conectar bases de datos externas

Local Web no crea bases de datos. Hay dos estrategias.

### Opción 1: puerto publicado en el host

Es la forma más simple con Laradock existente. Usa estos valores dentro del
contenedor de la aplicación:

```dotenv
DB_HOST=host.docker.internal
DB_PORT=3306
DB_DATABASE=app
DB_USERNAME=app
DB_PASSWORD=secret
```

Para PostgreSQL usa normalmente 5432 y para Redis 6379. El archivo
`examples/external-database.env.example` sirve como referencia y no contiene
credenciales reales.

### Opción 2: red Docker compartida

Conecta el servicio externo a la red creada por este entorno:

```yaml
services:
  mysql:
    networks:
      local_web:
        aliases:
          - mysql

networks:
  local_web:
    external: true
    name: local-web
```

La aplicación usará `DB_HOST=mysql` y el puerto interno 3306. Esta opción evita
publicar el puerto de la base en el host. La red `local-web` es `attachable`, así
que también admite contenedores iniciados desde otros proyectos Compose.

## Comandos diarios

| Comando | Acción |
| --- | --- |
| `./bin/local-web up` | Inicia el proxy y servicios sin perfil. |
| `./bin/local-web build` | Compila todas las apps y recarga Nginx. |
| `./bin/local-web dev arquitecturamasr-dev` | Inicia desarrollo con HMR. |
| `./bin/local-web up proxy` | Inicia o recrea sólo el proxy. |
| `./bin/local-web down` | Detiene el entorno sin borrar volúmenes. |
| `./bin/local-web restart arquitecturamasr-dev` | Reinicia una app de desarrollo. |
| `./bin/local-web reload` | Valida y recarga Nginx. |
| `./bin/local-web ps` | Muestra estado y salud. |
| `./bin/local-web logs arquitecturamasr-dev` | Sigue logs de una app. |
| `./bin/local-web logs proxy` | Sigue logs de Nginx. |
| `./bin/local-web config` | Muestra el Compose combinado. |
| `./bin/local-web help` | Muestra la ayuda completa. |

`down` conserva los volúmenes de dependencias. No se usa `down -v` para evitar
borrar accidentalmente las instalaciones almacenadas.

Los errores de compilación quedan en `logs/arquitecturamasr-build.log`. Los logs
de procesos en ejecución se consultan con `./bin/local-web logs <servicio>`.

## Verificación manual

Validar Nginx y recargarlo:

```bash
./bin/local-web reload
```

Comprobar el healthcheck cuando se usa el puerto 80:

```bash
curl --fail http://127.0.0.1/_local-web/health
```

Con un puerto alternativo:

```bash
curl --fail http://127.0.0.1:8088/_local-web/health
curl --resolve arquitecturamasr.test:8088:127.0.0.1 \
  http://arquitecturamasr.test:8088/
```

La prueba realizada con `arquitecturamasr` confirmó respuesta HTML, carga de
`/src/main.ts`, Node 24 y conexión desde la app a MySQL de Laradock en
`host.docker.internal:3306`.

## Solución de problemas

### `Bind for 0.0.0.0:80 failed: port is already allocated`

Otro proxy, normalmente Nginx de Laradock, ya usa el puerto. Detén sólo ese
servicio o configura `HTTP_PORT=8088` en `.env`.

### El dominio no abre

Comprueba que resuelva a loopback y que el proxy esté activo:

```bash
getent hosts mi-app.test
./bin/local-web ps
```

### Nginx devuelve 502

El dominio existe, pero el contenedor o puerto upstream no coincide. Revisa el
nombre del servicio, el alias de red, el puerto y los logs:

```bash
./bin/local-web config
./bin/local-web logs mi-app
./bin/local-web logs proxy
```

### Vite rechaza el host

La definición del proyecto debe incluir el dominio exacto:

```yaml
environment:
  __VITE_ADDITIONAL_SERVER_ALLOWED_HOSTS: mi-app.test
```

### No se reflejan cambios de archivos

En Vite activa `CHOKIDAR_USEPOLLING=true`; en Next activa
`WATCHPACK_POLLING=true`. Las plantillas incluidas ya establecen estos valores.

### Cambió `package-lock.json`

Reinicia la aplicación. El comando detecta que el lockfile es más reciente y
vuelve a ejecutar `npm ci` dentro del volumen:

```bash
./bin/local-web restart mi-app
```
