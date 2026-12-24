# wdcaddyserver

Servidor Caddy con WebDAV, compresión gzip/zstd y autenticación básica por
rutas. Pensado para servir aplicaciones SPA de un solo HTML y sus datos
WebDAV desde la misma raíz, como alternativa a dufs.

Autor: Ángel

## Qué hace

- Sirve páginas y SPA desde `/srv`, comprimidas con **zstd/gzip**
  (`encode`), excepto las respuestas `PROPFIND`, que van sin comprimir
  para no romper clientes WebDAV.
- WebDAV completo en la misma raíz: `PROPFIND`, `GET`, `PUT`, `DELETE`,
  `MKCOL`, `COPY`, `MOVE`, `LOCK`, `UNLOCK` (módulo
  [mholt/caddy-webdav](https://github.com/mholt/caddy-webdav), compilado
  con `xcaddy` en el `Dockerfile`).
- **Rutas anónimas** sin usuario ni contraseña (ejemplo en el
  `Caddyfile`: `/index.html`, `/moon.png`, `/dav/web/*`,
  `/dav/syncthing/syncc/wdmedia/*`). Edita esa lista con tus rutas.
- El resto pide **usuario y contraseña** con basic auth. Basic auth sobre
  HTTP solo es razonable en red local; fuera de la LAN usa HTTPS.

## Arranque con Docker Compose

```bash
docker compose up -d --build
```

Eso compila la imagen (Caddy + WebDAV) y levanta el servidor en
`http://localhost:8080`. La raíz servida es `./srv` en el host, montada
en `/srv` dentro del contenedor: pon ahí tus SPA y carpetas de datos, o
apunta `WD_ROOT` a tu carpeta real (por ejemplo `/media` o tu raíz
actual de dufs, para conservar rutas como `/dav/...` y `/media/...`).

Usuario inicial: `angel`, contraseña inicial: `cambiame`. Cámbiala antes
de usarlo en serio.

## Configuración

Copia `.env.example` a `.env` y ajusta:

- `WD_PORT`: puerto en el host (por defecto `8080`).
- `WD_ROOT`: carpeta del host servida como raíz (por defecto `./srv`).
- `WD_USER`: usuario de basic auth.
- `WD_HASH`: hash bcrypt de la contraseña. Genera uno con:

```bash
docker compose run --rm wdcaddyserver caddy hash-password
```

En `.env` y en `docker-compose.yml` cada `$` del hash debe duplicarse
como `$$`, porque Compose lo interpreta como variable.

Las rutas anónimas y protegidas se editan en el `Caddyfile` (matcher
`@anonimas` / `@protegidas`); reinicia el contenedor tras cambiarlo:
`docker compose restart`.

## Imagen multiarquitectura

El workflow `.github/workflows/docker.yml` compila y publica en GHCR
`ghcr.io/sj1873828/wdcaddyserver:latest` para `linux/amd64`,
`linux/arm64` y `linux/arm/v7` en cada push a `main` y manualmente desde
Actions. Si el paquete nace privado, hazlo público en GitHub → Packages
para poder tirar de la imagen sin login. Sin Actions, el
`docker-compose.yml` compila la imagen en local igualmente.

## Notas de migración desde dufs

- Las rutas absolutas de las SPA (`/dav/...`, `/media/...`) se conservan
  si montas en `/srv` la misma raíz que servía dufs.
- No hay interfaz de gestión de archivos como la de dufs: es servidor
  web + WebDAV. Para navegar carpetas, `file_server browse` da un
  listado básico.
- Prueba primero en otro puerto con una SPA y su carpeta de datos:
  listado `PROPFIND`, guardar con `PUT`, borrar con `DELETE` y que la
  página llegue comprimida (`Content-Encoding: gzip` o `zstd`).

## Archivos

- `Dockerfile`: compila Caddy con el módulo WebDAV.
- `Caddyfile`: compresión, rutas anónimas/protegidas, WebDAV y estáticos.
- `docker-compose.yml`: crea el servidor.
- `.env.example`: variables de ejemplo.
- `srv/index.html`: página de prueba.
- `.github/workflows/docker.yml`: imagen multiarquitectura en GHCR.
