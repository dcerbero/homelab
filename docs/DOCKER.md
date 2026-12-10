# 🐋 Docker Compose — Servicios

Todos los servicios se despliegan con Docker Compose usando perfiles independientes. Cada servicio vive en su propia carpeta con su `compose.yaml`, y el archivo principal los incluye a todos — así un servicio se puede arrancar solo o con todo el stack. La máquina destino depende del perfil: DNS/dashboard/infra en [yoda](HARDWARE.md#yoda), media en [anton](HARDWARE.md#anton) (**apagado desde 2026-11-24**). El perfil `metrics` (Prometheus/Grafana) está **en pausa**: no tiene máquina asignada.

## Índice

- [Estructura](#estructura)
- [Perfiles](#perfiles)
- [Despliegue](#despliegue)
- [Healthchecks](#healthchecks)
- [Variables de Entorno](#variables-de-entorno)
- [Servicios](#servicios)
- [Almacenamiento Persistente](#almacenamiento-persistente)
- [Backup](#backup)
- [Actualización de Servicios](#actualización-de-servicios)

## Estructura

```text
services/docker/
├── compose.yaml              ← Archivo principal con includes
├── heimdall/compose.yaml     ← Perfil: dashboard
├── pihole/compose.yaml       ← Perfil: dns
├── nginx/compose.yaml        ← Perfil: infra
├── nginx/config/conf.d/default.conf  ← Config del proxy
├── jellyfin/compose.yaml     ← Perfil: media-streaming
├── transmission/compose.yaml ← Perfil: media-download
├── prowlarr/compose.yaml     ← Perfil: media-download
├── flaresolverr/compose.yaml ← Perfil: media-download
├── sonarr/compose.yaml       ← Perfil: media-download
├── radarr/compose.yaml       ← Perfil: media-download
├── bazarr/compose.yaml       ← Perfil: media-download
├── seerr/compose.yaml        ← Perfil: media-download
├── cadvisor/compose.yaml     ← Perfil: monitoring
├── node-exporter/compose.yaml← Perfil: monitoring
├── hermes/compose.yaml       ← Perfil: ai (Hermes Agent)
├── hermes/config/config.yaml ← Seed del modelo (se copia solo si no existe)
├── smartctl-exporter/compose.yaml ← Perfil: smart (SMART de discos, solo anton)
├── prometheus/compose.yaml   ← Perfil: metrics
├── prometheus/config/prometheus.yml  ← Config de scrape
├── grafana/compose.yaml      ← Perfil: metrics
└── grafana/config/           ← Provisioning (datasource + dashboards, seed en `grafana/seed/`)
```

## Perfiles

| Perfil | Servicios | Descripción |
|---|---|---|
| `dns` | Pi-hole | DNS y bloqueo de anuncios |
| `dashboard` | Heimdall | Panel de control |
| `infra` | nginx | Proxy reverso |
| `ai` | Hermes Agent | Agente de IA con webapp ([yoda](HARDWARE.md#yoda)) |
| `media-streaming` | Jellyfin | Streaming multimedia (rol `media`, [anton](HARDWARE.md#anton)) |
| `media-download` | Transmission, Prowlarr, Sonarr, Radarr, Bazarr, Seerr, FlareSolverr | Descarga y gestión (rol `media`, [anton](HARDWARE.md#anton)) |
| `monitoring` | cAdvisor, node-exporter | Exporters de métricas (yoda y anton) |
| `smart` | smartctl-exporter | Salud SMART de discos (solo [anton](HARDWARE.md#anton)) |
| `metrics` | Prometheus, Grafana | Backend y dashboards — **en pausa, sin máquina asignada** |

## Despliegue

Todos los servicios se despliegan via **Ansible** (`bash run.sh yoda`). No se ejecuta `docker compose` manualmente para el aprovisionamiento — así el estado del repo es siempre la fuente de verdad y un `git pull` + `run.sh` devuelve todo a como debe estar.

Para administración manual (logs, reinicios, estado):

```bash
cd services/docker/
docker compose --all-profiles ps
docker compose --all-profiles logs -f svcPihole
docker compose --all-profiles restart svcSonarr
```

## Healthchecks

Todos los servicios exponen estado `healthy`/`unhealthy` en `docker ps` y en cAdvisor (métrica `container_health_state`). Un healthcheck es una sonda que el daemon de Docker ejecuta **dentro** del contenedor contra el endpoint HTTP de la propia app; no expone ningún puerto ni endpoint extra.

| Servicio | Origen del healthcheck | Sonda |
|---|---|---|
| Pi-hole | embebido en la imagen | `dig pi.hole @127.0.0.1` |
| nginx | compose | `curl -sS http://localhost/` (sin `-f`: 502 por backend caído ≠ unhealthy) |
| Heimdall | compose | `curl -fsS http://localhost/` |
| Transmission | compose | `curl -fsS http://localhost:9091/transmission/web/` |
| Prowlarr | compose | `curl -fsS http://localhost:9696/ping` |
| Sonarr | compose | `curl -fsS http://localhost:8989/ping` |
| Radarr | compose | `curl -fsS http://localhost:7878/ping` |
| Bazarr | compose | `curl -fsS http://localhost:6767/` |
| Seerr | compose | `wget --spider http://localhost:5055/api/v1/settings/public` |
| FlareSolverr | compose | `curl -fsS http://localhost:8191/` |
| Jellyfin | compose | `curl -fsS http://localhost:8096/health` |
| cAdvisor | embebido en la imagen | `wget .../healthz` |
| node-exporter | compose | `wget http://localhost:9100/metrics` |
| Hermes Agent | compose | socket a `127.0.0.1:9120` (la imagen no publica endpoint de salud propio) |
| Prometheus | compose | `wget http://localhost:9090/-/healthy` |
| Grafana | compose | `curl -fsS http://localhost:3000/api/health` |

> [!NOTE]
> Pi-hole y cAdvisor traen su `HEALTHCHECK` definido en la imagen: no se define en el compose, porque definir uno lo sobreescribiría. El healthcheck no reinicia contenedores `unhealthy` (el `restart` solo actúa si el proceso muere); su valor es reporte de estado.
>
> Prometheus y Grafana siguen en esta tabla porque sus `compose.yaml` viven en el repo, pero **no están desplegados** (stack de métricas en pausa, ver [`MONITORING.md`](MONITORING.md)).

## Variables de Entorno

`PATH_DATA` se resuelve desde `inventory/host_vars/<host>.yml` en Ansible. Para administración manual, crear `services/docker/.env`:

```env
PATH_DATA=<ruta_datos_persistentes>
```

Al arrancar el perfil `ai` a mano hay que exportar además las variables de Hermes (Ansible las pasa desde `ansible/.env`):

```env
OPENCODE_GO_API_KEY=<key de OpenCode Go>
HERMES_DASHBOARD_USER=<usuario>
HERMES_DASHBOARD_PASSWORD=<password>
HERMES_DASHBOARD_SECRET=<openssl rand -hex 32>
```

## Servicios

### Pi-hole (dns)

DNS server con bloqueo de anuncios. Crítico para la infraestructura.

- **Puertos:** `53:53` (TCP/UDP) — DNS, `8085:80` — Web admin
- **Volúmenes:** `$PATH_DATA/persistence/pihole/etc-pihole-v2`, `$PATH_DATA/persistence/pihole/etc-dnsmasq.d`
- **Upstream DNS:** Quad9 (9.9.9.9) y Cloudflare Family (1.1.1.2)
- **Healthcheck:** embebido en la imagen — `dig pi.hole @127.0.0.1` (consulta local, sin depender de internet)
- **Web UI:** Acceso vía nginx proxy (puerto 80)
- **Cache:** 20,000 entradas, TTL máximo 30 min
- **Logs:** 7 días, máx 50MB

### Heimdall (dashboard)

Panel de control con acceso rápido a todos los servicios.

- **Volúmenes:** `$PATH_DATA/persistence/heimdall/config`
- **Detrás de nginx** como proxy reverso

### nginx (infra)

Proxy reverso para los servicios web.

- **Puertos:** `80:80`, `443:443`
- **Config:** `services/docker/nginx/config/conf.d/` (montada `:ro` desde el repo)
- Por defecto redirige todo a Heimdall
- El rol Ansible hace `compose up` (recrea el contenedor cuando cambia imagen o mounts) y luego un `nginx -s reload` (aplica cambios de contenido en `conf.d/` sin recrear)

### Hermes Agent (ai)

Agente de IA conversacional (Nous Research) con webapp propia (la Desktop en el navegador).

- **Puertos:** `9120:9120` — webapp servida por el gateway
- **Volúmenes:** `$PATH_DATA/persistence/hermes` → `/opt/data` (config, sesiones, memoria, skills, logs)
- **Modelo:** `opencode-go` (`model: {provider, default}` en `config.yaml`); key en `OPENCODE_GO_API_KEY`
- **Auth:** basic auth obligatorio (`HERMES_DASHBOARD_BASIC_AUTH_*`, prefijo legado). La imagen falla cerrado en bind no-loopback sin proveedor de auth
- **Sin `docker.sock`:** el agente no crea ni borra contenedores a propósito — el socket es root equivalente en el host
- **Límites:** `memory: 2g`, `cpus: 2.0` (yoda comparte RAM con Pi-hole)
- **Config:** seed en `services/docker/hermes/config/config.yaml` (copiado con `force: false`); el rol garantiza `webapp.enabled`/`webapp.host` en runtime, el resto lo manda `hermes config set`
- Operación (modelos, logs, upgrade de tag) en [`HERMES.md`](HERMES.md)

### Jellyfin (media-streaming)

Servidor de streaming multimedia. Solo en [anton](HARDWARE.md#anton) (tags `amd64-`). Config detallada y decisiones en [`media/JELLYFIN.md`](media/JELLYFIN.md).

- **Puertos:** `8096:8096`
- **Volúmenes:** `$PATH_DATA/persistence/jellyfin/library`, `$PATH_DATA/media/tvseries`, `$PATH_DATA/media/movies`, `/dev/shm` (transcode temp tmpfs — el default del contenedor son 64MB)
- **Hardware:** `/dev/dri/renderD128` + driver `i965` (VA-API, H.264/MPEG2/VC1). **No QSV**: el ffmpeg bundled trae libva con iHD hardcodeado (gen8+) y no hace fallback; VA-API sí (ver `media/JELLYFIN.md`)
- **Groups:** `video` (44) + `render` (gid 993 de anton) — necesarios para acceder a `renderD128`
- **Config aplicada:** HW accel VA-API, HW encode on, HW decode **off** (el pipeline decode-HW→`scale_vaapi` falla en gen7; el decode por software es barato en el i5), transcode temp `/dev/shm`, HDR tone mapping off, throttling on, HEVC/VP9/AV1 off
- **Red:** acceso remoto bloqueado (`EnableRemoteAccess=false`) con `LocalNetworkSubnets=100.64.0.0/10` para que Tailscale siga funcionando

### Transmission (media-download)

Cliente Torrent.

- **Puertos:** `8082:9091` (Web UI), `51413` (Torrent TCP/UDP)
- **Volúmenes:** `$PATH_DATA/persistence/transmission/config`, `$PATH_DATA/media` (mount común `/media` — hardlinks de import con Sonarr/Radarr)
- **Healthcheck:** autentica con `USER`/`PASS` (env del contenedor, con `$$` para escapar la interpolación de Compose) — el Web UI devuelve 401 sin credenciales (RPC auth activado)

### Sonarr (media-download)

Gestión de series. Se integra con Transmission para descargas.

- **Puerto:** `8084:8989`
- **Volúmenes:** `$PATH_DATA/persistence/sonarr/data`, `$PATH_DATA/media` (mount común `/media` — hardlinks de import)

### Prowlarr (media-download)

Indexador de torrents. Se integra con Sonarr y Radarr (apps de Prowlarr).

- **Puerto:** `8083:9696`
- **Volúmenes:** `$PATH_DATA/persistence/prowlarr`

### Radarr (media-download)

Gestión de películas. Se integra con Transmission para descargas. Formato de archivos recomendado en [`media/FORMATOS.md`](media/FORMATOS.md).

- **Puerto:** `8085:7878`
- **Volúmenes:** `$PATH_DATA/persistence/radarr`, `$PATH_DATA/media` (mount común `/media` — hardlinks de import)

### Bazarr (media-download)

Gestión de subtítulos para la biblioteca (Español Latino + English). Sonarr/Radarr no descargan subs; Bazarr escribe los `.srt` junto al vídeo en `/media`.

- **Puerto:** `8086:6767`
- **Volúmenes:** `$PATH_DATA/persistence/bazarr`, `$PATH_DATA/media` (mount común — subs sidecar)
- **Proveedores:** Subdl (API key personal) + gratuitos sin cuenta (ver [`media/README.md`](media/README.md#subtítulos-bazarr))

### Seerr (media-download)

Frontend de peticiones de contenido (ex-Jellyseerr). Conecta Jellyfin + Sonarr + Radarr: los usuarios piden películas/series y Seerr las envía al arr stack respetando el perfil "Homelab 1080p (H.264)".

- **Puerto:** `8087:5055`
- **Volúmenes:** `$PATH_DATA/persistence/seerr`
- **Conexiones (config runtime):** Jellyfin (API key), Sonarr y Radarr (`svcSonarr:8989`, `svcRadarr:7878`)

### FlareSolverr (media-download)

Helper de Prowlarr para indexadores con protección Cloudflare (1337x, EZTV). Corre Chrome headless (~1-1.5GB RAM). Solo red interna.

- **Puertos:** ninguno (Prowlarr lo alcanza como `http://svcFlareSolverr:8191` en la red de Docker)
- **Volúmenes:** ninguno (stateless)
- **Uso:** Prowlarr → Settings → Indexers → FlareSolverr URL → `http://svcFlareSolverr:8191`

### cAdvisor (monitoring)

Métricas de uso de recursos de todos los contenedores.

- **Puerto:** `9101:8080` en [yoda](HARDWARE.md#yoda) y [anton](HARDWARE.md#anton) (se consulta vía Tailscale)
- **Volúmenes:** monta `/`, `/var/run`, `/sys`, `/var/lib/docker`, `/dev/disk` (solo lectura)
- **Intervalos:** housekeeping 10s, max housekeeping 15s, global 1m
- **Nota:** desde que el stack de métricas se pausó, ningún Prometheus lo scrapea; el contenedor sigue corriendo como exporter disponible

### node-exporter (monitoring)

Métricas del host (CPU, RAM, disco, red, temperatura).

- **Puerto:** `9100:9100`
- **Volúmenes:** monta `/proc`, `/sys`, `/` (solo lectura)
- **Colectores:** por defecto (incluye `node_hwmon` para temperatura del RPi)
- **Despliegue:** en [yoda](HARDWARE.md#yoda) no tiene rol propio; lo levanta el rol `cadvisor` vía el perfil `monitoring` (`docker compose --profile monitoring up`)
- **Nota:** igual que cAdvisor, hoy no tiene consumidor porque Prometheus no está desplegado

### Prometheus (metrics — en pausa)

Backend de métricas. **No está desplegado**: vivía en [talos](HARDWARE.md#talos) y su rol salió del play de esa VM; el código y la config siguen en el repo para reubicarlo.

- **Puerto:** sin bind al host (interno)
- **Config:** directorio `services/docker/prometheus/config/` (montado `:ro`; `--config.file=/etc/prometheus/config/prometheus.yml`) — se monta el directorio, no el archivo, para que el reload SIGHUP del rol lea los cambios que aplica `git pull` (el mount de archivo único se queda con el inode viejo)
- **Volúmenes:** `$PATH_DATA/persistence/prometheus` (TSDB)
- **Retención:** 15 días
- **Targets (config actual, obsoleta para un nuevo host):** self, node-exporter y cAdvisor de [talos](HARDWARE.md#talos) (internos, ya inexistentes) + [yoda](HARDWARE.md#yoda) y [anton](HARDWARE.md#anton) vía Tailscale (`yoda:9100`, `yoda:9101`, `anton:9100`, `anton:9101`) + smartctl de anton (`anton:9633`). El label `instance` se renombra vía `relabel_configs` a `talos`/`yoda`/`anton` para el dashboard. **Al reactivar en otra máquina hay que reescribir los targets de talos** (o eliminarlos si talos deja de exportar métricas).
- **Recarga de config:** el rol `monitoring` ejecuta `docker exec prometheus kill -HUP 1` (SIGHUP) tras cada deploy

### Grafana (metrics — en pausa)

Dashboards y visualización. **No está desplegado** desde que se retiró el stack de talos; se reactivará junto con Prometheus. Cuando corría, el acceso era por Tailscale (`http://<ip-host>:3000`).

- **Puerto:** `3000:3000`
- **Admin:** usuario `admin`, password en `GRAFANA_ADMIN_PASSWORD` (secreto de `ansible/.env`)
- **Provisioning:** datasource + provider en `services/docker/grafana/config/provisioning/` (montado `:ro`)
- **Dashboards:** gestionados desde el repo (`seed/homelab.json` es la fuente de verdad; el rol `monitoring` lo copia a `$PATH_DATA/persistence/grafana/dashboards/` con `force: yes` y reinicia el contenedor en cada deploy para aplicar el provisioning). No editables desde la UI (`allowUiUpdates: false` en el provisioning): cualquier cambio se hace en el seed y se despliega con `git pull` + `run.sh <host>`.
- **Volúmenes:** `$PATH_DATA/persistence/grafana`

## Almacenamiento Persistente

```text
$PATH_DATA/
├── persistence/            (estado durable de cada servicio)
│   ├── heimdall/config
│   ├── jellyfin/library
│   ├── pihole/
│   │   ├── etc-pihole-v2
│   │   └── etc-dnsmasq.d
│   ├── prowlarr/
│   ├── sonarr/data
│   ├── transmission/config
│   ├── prometheus/            (TSDB; restos del stack en pausa)
│   └── grafana/               (restos del stack en pausa)
│       ├── (estado de Grafana)
│       └── dashboards/        (editables desde la UI)
└── media/                  (biblioteca compartida entre servicios)
    ├── downloads
    ├── movies
    ├── tvseries
    └── watch
```

### Ownership de los directorios de datos

Ansible garantiza la creación y propiedad de los directorios de datos (no se depende del auto-create de Docker, que los crearía como `root` y rompería los permisos):

- `system-setup` crea el esqueleto `$PATH_DATA/persistence` y el árbol `$PATH_DATA/media/*`
- Cada rol de servicio asegura su propio directorio de persistencia (`heimdall`, `pihole`)
- Todos con owner/group `1000:1000` (uid del primer usuario del sistema), que es el uid que usan las imágenes linuxserver.io vía `PUID`/`PGID`

> [!NOTE]
> `pihole` corre como root en su imagen oficial, así que no le importa el owner; se fija `1000:1000` solo por uniformidad.
>
> Excepción: Grafana corre con uid `472` (su imagen oficial), por eso sus directorios y el seed de dashboards se crean con `472:0`.

## Backup

Los datos persistentes están en `$PATH_DATA`. Para respaldar:

```bash
# Backup completo
tar -czf backup-homelab-$(date +%Y%m%d).tar.gz -C $(dirname $PATH_DATA) $(basename $PATH_DATA)

# Backup solo de configuraciones (excluye media)
tar -czf backup-config-$(date +%Y%m%d).tar.gz \
  --exclude='media/downloads' \
  --exclude='media/movies' \
  --exclude='media/tvseries' \
  -C $(dirname $PATH_DATA) $(basename $PATH_DATA)
```

> Programar con cron si se desea automatización.

## Actualización de Servicios

```bash
cd services/docker/

# Actualizar todos los servicios (todos los perfiles)
docker compose --all-profiles pull
docker compose --all-profiles up -d

# Actualizar un servicio específico
docker compose pull svcPihole
docker compose up -d svcPihole

# Limpiar imágenes antiguas
docker image prune -a
```
