# 🤖 Hermes Agent

Agente de IA de [Nous Research](https://hermes-agent.nousresearch.com/) corriendo en [yoda](HARDWARE.md#yoda) bajo el perfil Docker `ai`. Corre el *gateway* supervisado por `s6-overlay` (si el proceso muere, se reinicia solo) y sirve la **webapp** de v1.0.0 (la Desktop en el navegador) con basic auth en el puerto `9120`.

## Índice

- [Qué es y qué no](#qué-es-y-qué-no)
- [Acceso](#acceso)
- [Configuración](#configuración)
- [Secretos](#secretos)
- [Modelo](#modelo)
- [Operación](#operación)
- [Logs](#logs)
- [Actualizar](#actualizar)
- [Límites de seguridad](#límites-de-seguridad)
- [Backup](#backup)

## Qué es y qué no

**Es** un agente conversacional con memoria, sesiones y su propia UI web, que sale a Internet hacia la API del proveedor de modelo.

**No es** un administrador de la infraestructura. Deliberadamente no monta `docker.sock`, no tiene el repo montado y no puede desplegar nada. Tampoco entra por nginx: se consume directo en LAN/Tailscale.

## Acceso

```
http://yoda:9120        (o http://<ip-de-yoda>:9120)
```

Pide usuario y password (los `HERMES_DASHBOARD_BASIC_AUTH_*` de `ansible/.env`; el prefijo del nombre es legado, en v1.0.0 el proveedor `basic` de la webapp los reutiliza). El puerto no se publica a Internet.

> [!NOTE]
> Es HTTP en claro dentro de la LAN, así que el navegador no la trata como *secure context*: portapapeles, micrófono y notificaciones quedan limitados. Para esas funciones haría falta HTTPS (túnel o reverse proxy con TLS); chatear y administrar funciona igual.

### Dashboard retirado

El dashboard standalone (`hermes dashboard`, puerto `9119`) está **deprecado y en retirada** en v1.0.0. Lo eliminamos del despliegue: ya no se publica `9119` ni se define `HERMES_DASHBOARD=1`. La webapp es su sustituto y comparte las mismas credenciales.

## Configuración

Dos capas que no hay que confundir:

| Archivo | Quién manda |
|---|---|
| `services/docker/hermes/config/config.yaml` (repo) | **Seed**: el rol lo copia a `$PATH_DATA/persistence/hermes/config.yaml` con `force: false` — nunca sobreescribe |
| `$PATH_DATA/persistence/hermes/config.yaml` (runtime) | Fuente de verdad real. La webapp y `hermes config set` lo reescriben |

Consecuencia práctica: cambiar el seed en el repo **no** afecta a un Hermes ya desplegado. Para cambiarlo de verdad:

```bash
docker exec hermes hermes config set model.provider opencode-go
docker exec hermes hermes config set model.default <modelo>
docker restart hermes
```

Excepción deliberada: el rol `hermes` **sí** asegura `webapp.enabled` y `webapp.host` en el config de runtime (con `hermes config set`, en un contenedor one-off antes de arrancar el gateway). No es una preferencia del usuario sino parte del despliegue: sin `host: 0.0.0.0` la webapp no es alcanzable desde fuera del contenedor y el puerto `9120` no existiría.

Todo el estado mutable vive en `$PATH_DATA/persistence/hermes`: `config.yaml`, `.env`, `SOUL.md`, `sessions/`, `memories/`, `skills/`, `logs/`.

## Secretos

En `ansible/.env` (gitignored):

| Variable | Uso |
|---|---|
| `OPENCODE_GO_API_KEY` | Key del plan OpenCode Go; se inyecta como variable de entorno del contenedor |
| `HERMES_DASHBOARD_USER` / `_PASSWORD` | Credenciales de la webapp (el prefijo es legado) |
| `HERMES_DASHBOARD_SECRET` | Firma de sesiones; generar con `openssl rand -hex 32` |

`run.sh` las pasa al playbook con `-e`; el rol las exporta al ejecutar `docker compose`. Nada de esto se escribe en el repo.

## Modelo

Valor inicial del seed:

```yaml
model:
  provider: opencode-go
  default: deepseek-v4.1-flash
```

Desde v1.0.0 `model` es un mapping: `provider` elige el proveedor y `default` el id. `opencode-go` usa **namespace plano** (el id es `deepseek-v4.1-flash`, no `vendor/modelo`) y se autentica con `OPENCODE_GO_API_KEY`. La lista de modelos disponibles depende del plan contratado.

Para cambiarlo en un despliegue existente (el seed no se reaplica):

```bash
docker exec hermes hermes config set model.provider opencode-go
docker exec hermes hermes config set model.default <modelo>
docker restart hermes
```

## Operación

```bash
cd ~/services/homelab/services/docker

# estado
PATH_DATA=/server docker compose --profile ai ps
docker stats --no-stream hermes

# arrancar / parar / reiniciar
PATH_DATA=/server docker compose --profile ai up -d
PATH_DATA=/server docker compose --profile ai stop
docker restart hermes

# consola del agente dentro del contenedor
docker exec -it hermes /opt/hermes/.venv/bin/hermes

# estado del gateway y de la webapp
docker exec hermes hermes gateway status
docker exec hermes hermes webapp --status
```

El contenedor tiene `restart: unless-stopped` y el gateway está supervisado: un crash se recupera en segundos sin reiniciar el contenedor.

## Logs

```bash
docker logs -f hermes                          # gateway + webapp en vivo
tail -F /server/persistence/hermes/logs/gateways/default/current   # rotado, sobrevive reinicios
docker exec hermes hermes logs --follow        # logs internos del agente
```

## Actualizar

La imagen está pinneada (`nousresearch/hermes-agent:v1.0.0`). Actualizar = cambiar el tag en `services/docker/hermes/compose.yaml`, commit y `bash run.sh yoda --tags hermes`. `preflight` valida que el tag exista y tenga variante `arm64`.

> [!NOTE]
> `hermes update` **no** sirve para actualizar la aplicación dentro del contenedor: la imagen es inmutable (`/opt/hermes` es de sólo lectura). La única vía es cambiar el tag y recrear.

> [!IMPORTANT]
> El seed de `config.yaml` **no** se reaplica (`force: false`): al subir de versión, el `config.yaml` de yoda conserva el formato de la versión anterior y Hermes lo migra en el primer arranque. Revisar `docker logs hermes` por avisos de configuración tras el salto.

## Límites de seguridad

- Sin `docker.sock`: no crea, borra ni inspecciona contenedores.
- Sin repo montado: no despliega.
- `memory: 2g`: si se desboca, el cgroup mata a Hermes — no a yoda.
- Webapp con basic auth obligatorio y sólo en LAN/Tailscale.

Riesgo aceptado: la webapp es HTTP en claro dentro de la LAN. Ver [`SECURITY.md`](SECURITY.md#hermes-agent).

Si en algún momento se necesita que el agente *vea* contenedores, la vía es darle acceso de lectura por una API intermedia y **no** montar el socket directo; montar el socket convierte al agente en root del host y con ello al DNS de la casa en material fungible.

## Backup

Entra en el backup general (`$PATH_DATA`):

```bash
tar -czf backup-homelab-$(date +%Y%m%d).tar.gz -C $(dirname $PATH_DATA) $(basename $PATH_DATA)
```

Restaurar = reponer `persistence/hermes` y volver a levantar el perfil `ai`.
