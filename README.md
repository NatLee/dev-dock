<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/family-dark.webp">
    <img src="docs/images/family-light.webp" alt="The Dev Dock family: dev-dock builds the gui-vnc desktop image; dev-dock-manager (Django) and dev-dock-manager-rust (Rust) include it as the gui/ submodule and start one gui-vnc container per environment through the Docker socket">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/NatLee/dev-dock/actions/workflows/ci.yml"><img src="https://github.com/NatLee/dev-dock/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://hub.docker.com/r/natlee/gui-vnc"><img src="https://img.shields.io/docker/pulls/natlee/gui-vnc" alt="Docker pulls"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/NatLee/dev-dock" alt="License: MIT"></a>
</p>

# Dev Dock (GUI)

Dev Dock is a Docker image with a whole Linux desktop inside: Xfce on Debian, VS Code, Firefox, Miniconda
and the usual command-line tools. You open the desktop in a browser (noVNC), in any VNC client, or skip the
desktop and SSH in. Build it once, start as many containers as you like, and everyone gets the same dev box.

> Supports **x86_64** and **arm64** (aarch64). Build the image on the same architecture as the host so Firefox
> and VS Code run natively.

![The Xfce desktop in a browser, with Firefox, VS Code, a file manager and htop open](./docs/images/cover.png)

## What's inside

* **Xfce** desktop (lightweight)
* **TigerVNC** (port 5901) + **noVNC** (port 6901, browser access)
* **OpenSSH** (port 22)
* **VS Code** (launched with `--no-sandbox` for container compatibility)
* **Firefox**
* **AnyDesk**
* **Miniconda** in `/opt/conda`
* **fcitx5** Chinese input (e.g. Pinyin); use `fcitx5-configtool` to add or switch input methods
* Git, vim, tmux, htop and other common dev tools

## Quick start

```bash
git clone https://github.com/NatLee/dev-dock.git
cd dev-dock
docker compose build
docker compose up -d
```

With the default `docker-compose.yml` (every password is `test`; change them before anyone else can reach it):

| To open | Use |
|---|---|
| Desktop in a browser | `http://localhost:13579/?password=test` |
| Desktop in a VNC client | `localhost:12345` |
| A shell | `ssh test@localhost -p 24680` |

The image is about 5.2 GB, so be patient with the first build, or [pull a pre-built one](docs/usage.md#pull-from-docker-hub).

## Need more than one desktop?

Two sibling repos turn this image into a small self-hosted service where each person logs in and gets their
own desktop:

| Repo | What it is |
|---|---|
| **dev-dock** (this repo) | Builds the `gui-vnc` image: desktop, VNC, noVNC and SSH in one container. |
| [dev-dock-manager-rust](https://github.com/NatLee/dev-dock-manager-rust) | **Recommended.** Web dashboard with a Rust API: per-user desktops, user management. |
| [dev-dock-manager](https://github.com/NatLee/dev-dock-manager) | The older version of the same dashboard, with a Django (Python) API. |

## Documentation

| Page | What's in it |
|---|---|
| [Build, run and configure](docs/usage.md) | Building, Docker Hub tags, NVIDIA GPU, ports, passwords and all parameters |
| [How it works](docs/how-it-works.md) | What the build does, what runs in the container, how the managers use it |

## License

[MIT](./LICENSE)
