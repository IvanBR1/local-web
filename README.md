# Local Web

Entorno local estilo Netlify para aplicaciones Node, sin bases de datos incluidas.
Nginx publica varios dominios `.test` en el puerto 80 y envía cada dominio al
contenedor correspondiente. Cada proyecto continúa en su propia carpeta hermana.

## Requisitos

- Docker Engine con Compose.
- Cada dominio `.test` debe resolver a `127.0.0.1` en el host.
- Puertos 80 libre, o cambiar `HTTP_PORT` en `.env`.

## Inicio rápido

```bash
cp .env.example .env
./bin/local-web config
./bin/local-web up
./bin/local-web ps
```

Abrir `http://arquitecturamasr.test`. Los cambios en el código se reflejan con
hot reload; las dependencias viven en volúmenes Docker y no ensucian el proyecto.

### Si Laradock ya usa el puerto 80

Un solo proxy puede publicar el puerto 80. Para usar Local Web como entrada y
mantener MySQL u otros servicios de Laradock activos, detén únicamente su Nginx:

```bash
cd /ruta/a/laradock
docker compose stop nginx
cd /ruta/a/local-web
./bin/local-web up
```

No es necesario detener `mysql`, `postgres`, `redis` ni `workspace`. Para hacer
una prueba simultánea sin tocar Laradock, configura `HTTP_PORT=8088` en el `.env`
local y abre `http://arquitecturamasr.test:8088`.

## Agregar una aplicación hermana

Para Vue, React, Vite o Astro:

```bash
cp examples/vite.compose.yaml projects/tienda.compose.yaml
./bin/local-web site:add tienda.test tienda 5173
```

Editar `projects/tienda.compose.yaml` y sustituir `mi-vite-app` por `tienda`, la
ruta `../mi-vite-app` por `../tienda` y el dominio permitido por `tienda.test`.
Después:

```bash
./bin/local-web up
./bin/local-web reload
```

Para Next.js se usa `examples/next.compose.yaml` y el puerto 3000. El mismo patrón
funciona con Express, Nuxt y otros servidores Node: cambia el comando y el puerto.

Los archivos `*.local.compose.yaml` y `*.local.conf` se ignoran en Git para sitios
privados. Usa nombres sin `.local` si quieres versionarlos.

## Bases de datos externas

Este entorno no inicia bases. Hay dos formas de conectarse:

1. Si MySQL/PostgreSQL/Redis ya publica un puerto en el host, usar
   `host.docker.internal` y el puerto publicado. Ver
   `examples/external-database.env.example`.
2. Para comunicación directa entre contenedores, conectar el servicio externo a
   la red `local-web`:

```yaml
services:
  mysql:
    networks:
      local_web:
        aliases: [mysql]

networks:
  local_web:
    external: true
    name: local-web
```

En la aplicación, usar `DB_HOST=mysql` y el puerto interno de la imagen (3306,
5432, etc.). Laradock también puede mantener sus redes actuales y usar la primera
opción sin cambios.

## Comandos

```bash
./bin/local-web help
./bin/local-web logs proxy
./bin/local-web restart arquitecturamasr
./bin/local-web down
```

`down` conserva los volúmenes de dependencias. Para inspeccionar la combinación
de todos los archivos de `projects/`, usar `./bin/local-web config`.

## Archivos locales y Git

Las configuraciones Nginx creadas con `site:add` terminan en `.local.conf` y no
se registran en Git. Por ejemplo, la prueba de este repositorio usa
`nginx/sites/arquitecturamasr.test.local.conf`, visible para Docker pero ignorado
por Git. La plantilla reutilizable sí está versionada en `examples/`.
