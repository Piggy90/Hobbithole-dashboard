<p align="center">
  <img src="public/images/banner.png" alt="Hobbithole Dashboard — zero-config homelab dashboard" width="100%">
</p>

<p align="center">
  <strong>A blazing fast, responsive, self-configuring dashboard for your homelab.</strong><br>
  Smart Docker auto-detection, a cinematic weather widget, and cross-device
  settings sync via a tiny config API.
</p>

<p align="center">
  <img alt="Latest release" src="https://img.shields.io/github/v/release/Piggy90/Hobbithole-dashboard?style=flat-square">
  <img alt="Docker pulls" src="https://img.shields.io/docker/pulls/piggyoriginal/hobbithole-dashboard?style=flat-square">
  <img alt="Docker image" src="https://img.shields.io/badge/docker-piggyoriginal%2Fhobbithole--dashboard-2496ED?style=flat-square">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green?style=flat-square">
  <img alt="Stars" src="https://img.shields.io/github/stars/Piggy90/Hobbithole-dashboard?style=flat-square">
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#whats-new">What's new</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#license">License</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Piggy90/Hobbithole-dashboard/main/public/images/dashboard-showcase.gif" alt="Hobbithole Dashboard Showcase" width="100%">
</p>

## Features

**Auto-detection & tiles**

- **Smart Docker Detection** — auto-detects containers via image name + dashboard-icons CDN (1000+ apps)
- **Discover containers that have no tile** — on open, the dashboard looks at running containers
- **Pinned label `hobbithole.tile=<tile id>`** — when the container name and the port do not point at the same container, this compose label wins
- **Dynamic IP Auto-Detection**
- **Live status dots** — green/red ping on every tile
- **⋯ Tile menu** — pin / edit / delete
- **Container quick actions** — Start / Stop / Restart on tiles; matches by port **or** container/compose name

**Widgets**

- **Live App Widgets** — server-side fetched, cached per type (SABnzbd, Pi-hole, Sonarr/Radarr, Jellyfin, Plex, …)
- **Cinematic Weather Widget** — expandable hourly (3-hour blocks) + 7-day outlook, search location by city name (no coordinates needed), animated backdrop (rain, snow, sun; toggle in settings), Buienradar / Open-Meteo hybrid (free; no API key for Open-Meteo)
- **Live weather radar** — Weerenradar (Europe) + RainViewer global; home widget + expanded panel
- **Canvas mode** — free-place home widgets; preference synced via config-api. Canvas widgets stay on screen on narrower windows, and clicking a widget name opens that widget's settings
- **Command Palette** (`Cmd/Ctrl+K`) — fuzzy launcher for apps + actions
- **Clock in the header** — time and date under the title

**Look & feel**

- **Theme engine** — curated experiences (Classic, Glass Ocean, Midnight Neon, Nordic Frost)
- **Customizable look** — accent color, card transparency, wallpapers, animated weather backdrop
- **Cross-device wallpapers** — static image, dynamic time-of-day slots (5), and live video; files under config-api `data/wallpapers/`
- **Responsive UI** (desktop/mobile aware)
- **Drag & Drop** layout

**Control & metrics**

- **First-Run Wizard** (zero setup)
- **Cross-device settings sync** via lightweight config API
- **Proxmox / VM control** — status + start/stop/restart for VMs and LXCs
- **USB & External Storage Management** — safely unmount USB / external SSDs (SIGNAL or NATIVE eject, see [Configuration](#configuration))
- **Live p95 Resource Metrics** — on-demand CPU/RAM benchmark for containers
- **Optional authentication** — open / zero-config by default, login when you want it (see [Configuration](#configuration))

## Quick start

Install via Docker Compose:

```yaml
services:
  dashboard:
    image: piggyoriginal/hobbithole-dashboard:latest
    container_name: hobbithole-dashboard
    restart: unless-stopped
    ports:
      - "8086:80"
    volumes:
      # Required for automatic Docker container detection
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - dashboard_net
    depends_on:
      - config-api

  config-api:
    image: piggyoriginal/hobbithole-config-api:latest
    container_name: hobbithole-config-api
    restart: unless-stopped
    # Optional — lock auth on (or set false to force off). Omit = UI can toggle.
    # environment:
    #   - AUTH_ENABLED=true
    #   - SESSION_SECRET=change-me-long-random   # optional; auto file if omitted when auth on
    volumes:
      # Persistent settings (cross-device sync) + auth data under data/auth/
      - ./data:/app/data
      # Optional: enables the Container Manager / Portainer "local" widget + container actions
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - dashboard_net

networks:
  dashboard_net:
    driver: bridge
```

**Before `docker compose up -d`, create the data folder:**

```
mkdir -p data && chmod 777 data
```

Then open `http://<your-server>:8086` and follow the first-run wizard.

Or pull the images directly:

```
docker pull piggyoriginal/hobbithole-dashboard
docker pull piggyoriginal/hobbithole-config-api
```

> **Upgrade tip:** always pull **both** images (`hobbithole-dashboard` **and**
> `hobbithole-config-api`) to the **same version**. The API is required for sync,
> wallpapers, themes, widgets, and auth.

## Configuration

### Optional authentication

Default remains **open / zero-config**. When you want login (e.g. before nginx / NPM / Cloudflare):

1. **UI (recommended):** Settings → Security → enable “Secure this dashboard”. First browser creates the admin.
2. **Compose lock (ops):** set `AUTH_ENABLED=true` on **config-api** (optional `SESSION_SECRET`).
3. **Do not** put port `8086` on the public internet without auth (or reverse-proxy auth).

### USB eject

The dashboard supports two methods for safely unmounting external drives:

1. **`SIGNAL` Mode (Default)**: The container writes a signal file. A simple script on your host (provided in the GitHub repo) monitors these signals and performs the actual `umount`. This is the safest method as it doesn't require extra Docker permissions.
2. **`NATIVE` Mode**: The dashboard performs the `umount` command directly from within the container.
   - **Requirement**: You must add `privileged: true` to the `config-api` service in your Docker Compose.
   - **Environment Variable**: Set `USB_EJECT_METHOD=native` on the `config-api` service.

## What's new

**v1.10.4** — Canvas widgets stay on screen on narrower windows; click a widget
name to open that widget's settings.

**v1.10.3** — Discover containers that have no tile; pinned label
`hobbithole.tile=<tile id>`; clock in the header.

Full history: see [CHANGELOG.md](CHANGELOG.md).

## FAQ

**Do I need both containers?**
Yes. The dashboard is the UI; the config-api provides cross-device settings sync,
wallpapers, themes, widgets and auth. Always run both on the same version.

**Is it safe to expose port 8086 to the internet?**
Not without authentication. Either enable the built-in login (Settings →
Security) or put it behind a reverse proxy with auth. See
[Optional authentication](#optional-authentication).

**A container got the wrong tile. How do I pin the right one?**
Add the compose label `hobbithole.tile=<tile id>` to the container — the label
wins over name/port matching.

**Where are my settings stored?**
In the config-api `data/` folder (including auth data under `data/auth/` and
wallpapers under `data/wallpapers/`). Back up that folder and your setup
survives reinstalls.

## License

MIT — see [LICENSE](LICENSE).
