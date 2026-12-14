# Docker Web Server

A reusable reverse proxy with automatic Let's Encrypt certificates. Backend web
applications opt in by setting a few environment variables on their own
containers — this stack needs no per-site configuration and does not change when
the site it fronts is renamed.

## NGINX proxy
`jwilder/nginx-proxy`: Provides virtual host routing of requests on port 80/443
to nginx containers registered with their host name.

## NGINX proxy companion
`nginxproxy/acme-companion`: Generates certificates for https using Let's Encrypt.

## Configuration

Copy `.env.example` to `.env` and adjust:

| Variable | Default | Purpose |
|---|---|---|
| `HOSTNAME` | — | Hostname given to the proxy containers themselves. Not the site hostname. |
| `NETWORK_MODE` | `bridge` | Docker network for the proxy containers. |
| `PROXY_CONTAINER_NAME` | `nginx-proxy` | Container name for the proxy; the companion is pointed at it by name. |

### Why the proxy container is named explicitly

acme-companion normally locates the proxy through `volumes_from`, which requires
it to read its **own** container ID. That lookup fails on **Docker 29+**, where
the companion then exits with `can't get nginx-proxy container ID` and
restart-loops. Setting `NGINX_PROXY_CONTAINER` to a known container name avoids
the mechanism entirely. Only one proxy can bind ports 80/443 on a host, so a
fixed name is safe.

### Choosing `NETWORK_MODE`

nginx-proxy discovers backends through the Docker socket and connects to them
**by container IP**, so the proxy and its backends must sit on the same network.
If they do not, every request returns `503`.

- **`bridge`** (default) — use when your backend containers also set
  `network_mode: bridge`.
- **A user-defined network** — `network_mode` cannot name one. Remove the
  `network_mode` lines from `docker-compose.yml` and use a `networks` block
  instead (see the comment at the bottom of that file), then have every backend
  join the same network.

Valid `network_mode` values are only: `bridge`, `host`, `none`,
`service:<name>`, `container:<name>`.

## Development machine setup

1. Install Docker and Docker Compose
   https://docs.docker.com/get-docker

2. Clone the Docker Web Server
   ```
   git clone https://github.com/dylangmiles/docker-webserver.git docker-webserver
   ```

3. Create the `.env` file
   ```
   cp .env.example .env      # then set HOSTNAME
   ```

4. Run `./create-local-crt.sh` to generate `.local` and `localhost` self signed
   certificates into `data/certs`.

5. Add `data/certs/local.crt` and `data/certs/localhost.crt` to your locally
   trusted certificate store.

## Production Server Setup

1. Install Docker and Docker Compose
   https://docs.docker.com/get-docker

2. Clone the Docker Web Server
   ```
   git clone https://github.com/dylangmiles/docker-webserver.git docker-webserver
   ```

3. Create the `.env` file
   ```
   cp .env.example .env      # then set HOSTNAME
   ```

Ports 80 and 443 must be reachable from the internet, otherwise Let's Encrypt
cannot complete the HTTP-01 challenge and no certificate will be issued.

## Persistent data

Everything the stack must keep lives under `data/` (gitignored):

| Path | Holds |
|---|---|
| `data/certs` | Issued certificates and keys, served by the proxy |
| `data/acme.sh` | acme.sh's ACME account keys and per-certificate renewal config |

Both are needed to move the stack to a new directory or host without reissuing
every certificate. `data/acme.sh` was not persisted before this mount was added:
to carry the state over from a container started without it, copy it out first
with `docker cp <old-companion>:/etc/acme.sh data/acme.sh`.

Container logs are capped (`logging:` in `docker-compose.yml`, 5 × 50 MB per
container), because Docker keeps json-file logs forever by default.

## Override proxy parameters
To override NGINX parameters you can edit `my_proxy.conf`. Note that
`client_max_body_size` there caps upload size for every site behind the proxy —
the default nginx value of 1M is small enough to break file uploads in most
applications.

## Start the services
```
docker compose up -d
```

## Set up a dependent web application

When setting up web applications in other docker compose configurations you can
use environment variables to allow the proxy to route requests.

```shell
# .env file for dependent web application

FQDN=web.myapp.example
EMAIL=admin@myapp.example
```

```yaml
# docker-compose.yml file of a dependent web application running on the server
services:

  ...

  web:
    ...
    environment:

      ...

      ## Variables which the proxy and server containers use to route to this
      ## application based on the host name
      - VIRTUAL_HOST=${FQDN}
      - LETSENCRYPT_HOST=${FQDN}
      - LETSENCRYPT_EMAIL=${EMAIL}
```

**Set these on the container that actually serves HTTP, and only that one.**
nginx-proxy discovers backends by the presence of `VIRTUAL_HOST`, so if the
variable reaches other containers in the application — for example because they
share an `env_file` — the proxy registers them as additional upstreams for the
same site and round-robins across containers that do not serve HTTP, producing
intermittent `503`s. Prefer a differently-named variable in a shared `.env`
(such as `FQDN` above) mapped onto `VIRTUAL_HOST` on the web service only.

The web application's containers must be on the same network as the proxy — see
[Choosing `NETWORK_MODE`](#choosing-network_mode) above. With the default
`bridge`, the application's containers should also use `network_mode: bridge`.
