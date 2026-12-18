# Installation

Boltarr ships as a Docker image (`brqae/boltarr:latest`). Each release is also tagged with its version (e.g. `brqae/boltarr:0.27.0`), so you can stay on one version or go back to an earlier one. Pick the method that matches your setup.

**Step-by-step for your system:** [[TrueNAS|Install on TrueNAS]] · [[Synology|Install on Synology]] · [[QNAP|Install on QNAP]] · [[ZimaOS / CasaOS|Install on ZimaOS and CasaOS]] · [[Portainer, Dockge or OpenMediaVault|Install with Portainer Dockge or OpenMediaVault]] · Raspberry Pi, Unraid and Proxmox are below.

> [!IMPORTANT]
> **Boltarr is a network scanner — it needs host networking.** Docker's default
> **bridge** network sandboxes the container, so nmap can't reach your LAN: you
> get no host discovery, no MAC addresses, and degraded liveness. Use
> **host networking** for any real deployment. Bridge is only fine if you plan to
> add everything manually.

---

## Docker (recommended)

```bash
curl -O https://raw.githubusercontent.com/brq-ae/boltarr/master/docker-compose.yml
docker compose up -d
```

The provided `docker-compose.yml` uses **host networking** by default:

```yaml
services:
  boltarr:
    image: brqae/boltarr:latest
    container_name: boltarr
    network_mode: host          # scan/ping the real LAN (shares the host's network + IP)
    cap_add:
      - NET_RAW                  # raw sockets for nmap
      - NET_ADMIN
    volumes:
      - ./data:/app/data         # persists the database + config
    restart: unless-stopped
```

With host networking there's **no port mapping** — Boltarr binds `:12100` directly on the host. Open:

```
http://<host-ip>:12100
```

> **Tip:** run Boltarr on its own box, separate from any internet-facing service (like the public status page) — it holds your network map and SSH keys.

### First start: create a login

On a brand-new install, Boltarr first asks you to **choose a password** (8 or more characters; the username `admin` is already filled in, and **Suggest one** makes one for you). We recommend it: anyone who can open Boltarr can change things on your network map. You can also click **Skip — anyone on your Wi-Fi can change or reset Boltarr** and set it later in Settings. See **[[Login and Security]]**.

![the first-start "Welcome — choose a password" screen](images/welcome-setup.png)

### Pin a version (optional)

`latest` always gets the newest release. To stay on one version, use its tag instead:

```yaml
    image: brqae/boltarr:0.27.0
```

Version tags exist from v0.24.0 on. To go back after an update, change the tag to the earlier version and run `docker compose up -d`. Boltarr upgrades its database when a new version starts, so **take a backup before every update** (**[[Backup and Restore]]**). If the older version has trouble with the upgraded data, restore that backup.

---

## Raspberry Pi and other ARM boards

Boltarr runs on **64-bit ARM** (since v0.30.1): Raspberry Pi 3, 4 and 5, Pi 400, Zero 2 W, and ARM boards and NAS boxes with a 64-bit system. Docker picks the right image by itself; the steps are the same as **Docker** above.

1. Install **Raspberry Pi OS Lite (64-bit)** with Raspberry Pi Imager. It must say **64-bit**: the older 32-bit system can't run Boltarr. Pi 1, Pi 2 and the first Zero can only run 32-bit, so they can't run it.
2. Install Docker: `curl -fsSL https://get.docker.com | sudo sh`
3. Make a folder for Boltarr, get the compose file and start it:
   ```bash
   mkdir boltarr && cd boltarr
   curl -O https://raw.githubusercontent.com/brq-ae/boltarr/master/docker-compose.yml
   sudo docker compose up -d
   ```

Tested on a **Raspberry Pi 3** (1 GB): Boltarr uses about 90 MB of memory. A full scan of a /24 network with the default options took about 20 minutes there; a Pi 4 or 5 is much quicker. Use a network cable rather than Wi-Fi for steadier scans.

---

## Proxmox / unprivileged LXC

Running Docker **inside** an unprivileged LXC? Uncomment the AppArmor toggle in `docker-compose.yml`:

```yaml
    security_opt:
      - apparmor=unconfined
```

Without it you'll hit `docker-default profile could not be loaded`. It's safe — Proxmox applies its own AppArmor profile to the whole LXC. Keep `network_mode: host` for scanning.

**LXC prerequisites** (Proxmox UI → your LXC → Options): enable **Nesting** (`nesting=1`) and **keyctl** (`keyctl=1`).

---

## Unraid

Install via **Community Applications** (search `boltarr`), or add the template manually:

1. **Docker → Add Container → Template URL**
2. Paste: `https://raw.githubusercontent.com/brq-ae/boltarr/master/templates/unraid.xml`
3. Set your data path (default `/mnt/user/appdata/boltarr`), click **Apply**.

The template sets **Network Type: Host** and adds `--cap-add=NET_RAW --cap-add=NET_ADMIN` so scanning works — leave those as-is.

You can fill in the AI settings in the template, or leave them empty and set the AI up later in **⚙ Settings → AI**. The password reset command works from the container's console: **Docker** tab → Boltarr icon → **Console** → `reset-password`.

---

## Bundled Ollama (local AI)

```bash
docker compose -f docker-compose.ollama.yml up -d
docker exec boltarr-ollama-1 ollama pull llama3.2
```

The bundle already points Boltarr at `http://ollama:11434` with the model `llama3.2`. Pulled a different model? Set it in **⚙ Settings → AI → Default Model**.

Note: this bundle uses bridge networking (so Boltarr can reach Ollama by name), so **LAN scanning won't work** from it. If you need both, run Ollama separately and point the main `docker-compose.yml` at it:

```yaml
    environment:
      LLM_PROVIDER: ollama
      LLM_BASE_URL: http://192.168.1.50:11434
      LLM_MODEL: llama3.1:8b
```

See **[[AI Assistant]]** for the **Context** setting and what the AI can do.

---

## Manual (no Docker)

```bash
git clone https://github.com/brq-ae/boltarr.git
cd boltarr
# needs Python 3.11+ and nmap installed (e.g. sudo apt install nmap)
bash run.sh        # first run creates a venv, installs deps, starts the server
```

Runs on the host directly, so scanning works natively. App at `http://<host-ip>:12100`.

---

## Persisting data

Your database (`boltarr.db`) and settings (`config.yaml`) live in the mapped `./data` volume — keep it to survive restarts and upgrades. See **[[Configuration]]** for what's in there, and **[[Backup and Restore]]** for backups.

---

## Updating

```bash
docker compose pull
docker compose up -d
```

- Boltarr upgrades its database by itself when the new version starts. Take a backup first, as always (**Settings → Data → ⬇ Backup**).
- After an update, **refresh Boltarr once with Ctrl+Shift+R** (Cmd+Shift+R on Mac) so your browser loads the new pages.
- Using the **[[Public Status Page]]**? Update its image too: some releases need both.
- Have scripts that change things through the API? Since v0.26.2 they must send the `X-Boltarr: 1` header, even with login off. See **[[Login and Security]]**.

Manual install: `git pull`, then start it again with `bash run.sh`.

## Next step

➡ **[[First Scan]]** — discover your network.
