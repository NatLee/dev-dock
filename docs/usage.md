[Back to the README](../README.md)

# Build, run and configure

## Build and run

Build on the **same architecture** as the host (e.g. on Apple Silicon, build there) to avoid
"Dynamic loader not found" for Firefox/VS Code.

```bash
docker compose build
docker compose up -d
```

Be patient with the first build: it downloads a few hundred packages plus VS Code, Firefox and Miniconda.
On GitHub's runners a clean build takes about 3 to 4 minutes (x86_64 and arm64) and the image is about
5.2 GB. On a desktop machine behind a slower connection it took 10 to 26 minutes, almost all of it downloads.

With the default `docker-compose.yml` (container name `test`, every password `test`):

| To open | Use |
|---|---|
| Desktop in a browser | `http://localhost:13579/?password=test` |
| Desktop in a VNC client | `localhost:12345`, password `test` |
| A shell | `ssh test@localhost -p 24680`, password `test` |

`./dev-bash.sh` opens a root shell in that container and `./dev-restart.sh` restarts it.

## Pull from Docker Hub

Pre-built images are on [natlee/gui-vnc](https://hub.docker.com/r/natlee/gui-vnc).

Every published GitHub release builds and pushes a new image with
[`.github/workflows/publish.yml`](../.github/workflows/publish.yml): it builds natively on an x86_64 and an
arm64 runner, runs the same smoke test as CI on each, and only then pushes both under one tag, so Docker
picks the right architecture for you:

| Tag | What it is |
|---|---|
| `latest` | the newest release |
| `2.1.0` and so on | a specific release (the GitHub tag `v2.1.0` without the `v`) |

```bash
docker pull natlee/gui-vnc:latest

docker run -d \
  -p 12345:5901 -p 13579:6901 -p 24680:22 \
  -v /etc/localtime:/etc/localtime:ro \
  -e VNC_PW=mypassword \
  -e DEFAULT_USER=dev -e DEFAULT_USER_PASSWORD=dev \
  -e ROOT_PASSWORD=root \
  --name gui natlee/gui-vnc:latest
```

Then open `http://localhost:13579/?password=mypassword`.

The two tags from before the workflow existed stay up: `20260208-arm64` (arm64 only) and `20241202-x86`
(x86_64 only, built from a 2024 version of this repo). Until the first release goes through the workflow,
`latest` doesn't exist yet; build the image yourself as shown above.

Maintainers can also start the workflow by hand (Actions → Publish to Docker Hub → Run workflow) with a
version tag. Untick "push" to only build and smoke-test both architectures. It logs in with the repository
secrets `DOCKER_USERNAME` and `DOCKER_TOKEN` (a Docker Hub access token).

## NVIDIA GPU

Install [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) on the host, then use the GPU compose file:

```bash
docker compose -f docker-compose.nvidia.yml build
docker compose -f docker-compose.nvidia.yml up -d
```

## Connection

| Service | Port in the container | How to connect |
|--------|----------------|-----------------|
| VNC    | 5901           | VNC client → `<HOST_IP>:<PORT>` |
| noVNC  | 6901           | Browser → `http://<HOST_IP>:<PORT>/?password=<VNC_PW>` |
| SSH    | 22             | `ssh <user>@<HOST_IP> -p <PORT>` (user: `root` or `DEFAULT_USER`) |

`docker-compose.yml` maps them to host ports **12345** (VNC), **13579** (noVNC) and **24680** (SSH).

## Parameters (environment / run options)

| Variable | Default | Description |
|----------|---------|-------------|
| `VNC_PW` | vncpassword | VNC (and noVNC) password |
| `VNC_RESOLUTION` | 1600x900 | Desktop resolution |
| `VNC_VIEW_ONLY` | false | If true, `VNC_PW` only gets a view-only session (you can watch, not click or type) |
| `DEFAULT_USER` | user | Non-root user the desktop runs as (e.g. AnyDesk needs one) |
| `DEFAULT_USER_PASSWORD` | user | Password for `DEFAULT_USER` |
| `ROOT_PASSWORD` | root | Root password |
| `LANG` | en_US.UTF-8 | Locale (e.g. `zh_TW.UTF-8` for Chinese) |

### Example: docker run

```bash
docker run -d \
  -p 12345:5901 -p 13579:6901 -p 24680:22 \
  -v /etc/localtime:/etc/localtime:ro \
  -v /path/on/host:/root/Desktop \
  -e VNC_PW=mypassword \
  -e VNC_RESOLUTION=1920x1080 \
  -e DEFAULT_USER=dev -e DEFAULT_USER_PASSWORD=dev \
  -e ROOT_PASSWORD=root \
  -e LANG=zh_TW.UTF-8 \
  --name gui gui-vnc
```

Build the image first (from this directory): `docker compose build` → image name is `gui-vnc`.

A folder mounted under `/root` (like `/root/Desktop` above, or `./desktop` in `docker-compose.yml`) is
root's. You reach it over SSH as root or from a root shell. It does not show up on the VNC desktop, because
that desktop belongs to `DEFAULT_USER`.

### Useful run options

* Map ports: `-p 12345:5901 -p 13579:6901 -p 24680:22`
* Timezone: `-v /etc/localtime:/etc/localtime:ro`
* Mount folder: `-v <HOST_PATH>:<CONTAINER_PATH>`
