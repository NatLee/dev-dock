[Back to the README](../README.md)

# How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/dev-dock-flow-dark.webp">
    <img src="images/dev-dock-flow-light.webp" alt="Build: debian:bookworm-slim plus six install scripts gives the gui-vnc image. Run: supervisord starts docker-entrypoint.sh (VNC server on 5901 as DEFAULT_USER, noVNC on 6901) and sshd on 22; compose maps them to host ports 12345, 13579 and 24680">
  </picture>
</p>

**Building** runs six scripts on top of `debian:bookworm-slim`, in order: user setup, OS packages and
fonts, the desktop and VNC, VS Code / Firefox / AnyDesk, Miniconda, and permissions. TigerVNC comes from
the bundled `vnc-tools/tigervnc-1.16.0.x86_64.tar.gz` on x86_64 and from Debian's packages on arm64.

**Starting a container** runs `supervisord`, which keeps two programs alive:

- `docker-entrypoint.sh` sets the passwords from the environment, starts the VNC server on display `:1`
  (port 5901) as `DEFAULT_USER`, runs Xfce in it, and starts noVNC on port 6901, which turns the VNC
  session into a web page.
- `sshd` on port 22, with password login. `root` can log in too.

The desktop runs as `DEFAULT_USER`, not as root, so its home is `/home/<DEFAULT_USER>`. Passwords are applied
on every start, so a container picks up new values after you recreate it with different environment
variables.

## The Dev Dock family

This repo is the image. Two sibling repos turn it into a small self-hosted service where each person
logs in and gets their own desktop container on one machine:

| Repo | What it is |
|---|---|
| **dev-dock** (this repo) | Builds the `gui-vnc` image: desktop, VNC, noVNC and SSH in one container. |
| [dev-dock-manager-rust](https://github.com/NatLee/dev-dock-manager-rust) | **Recommended.** Web dashboard with a Rust API: per-user desktops, user management. |
| [dev-dock-manager](https://github.com/NatLee/dev-dock-manager) | The older version of the same dashboard, with a Django (Python) API. |

If you're setting this up today, use the Rust manager. Its README has the measured differences (image size,
memory, startup time, response times). Both managers include this repo as their `gui/` git submodule and build `gui-vnc` from it. When someone
clicks "create", the manager starts a `gui-vnc` container through the Docker socket, publishes only its SSH
port, and puts its noVNC page behind Traefik (a reverse proxy) at `/novnc/<name>/`. Everything else about
the container is the same as when you [run it yourself](usage.md).
