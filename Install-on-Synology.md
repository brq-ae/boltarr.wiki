# Install on Synology

> [!NOTE]
> **Not tested on this system yet.** We don't own this equipment, so these steps follow the maker's own guides and how other apps are installed there. If a step or menu name is wrong for you, please tell us in a **[GitHub issue](https://github.com/brq-ae/boltarr/issues)** (say which system and version) so we can fix this page.

Uses **Container Manager** (DSM 7.2 or newer), the Synology app that runs Docker.

> [!NOTE]
> **Intel/AMD (x86) models only for now.** The Boltarr image doesn't run on ARM yet. Most "+" models (DS224+, DS923+, DS1522+…) are x86. To check yours, search for your model on Synology's site and look at the CPU. Models that can't run Container Manager can't run Boltarr either.

## 1. Make a folder

**File Station** → the `docker` shared folder (created when you install Container Manager) → **Create folder** → `boltarr`. Inside it, create one more folder: `data`.

## 2. Create a project

**Container Manager** → **Project** → **Create**.

- **Project name:** `boltarr`
- **Path:** the `docker/boltarr` folder from step 1
- **Source:** **Create docker-compose.yml**, and paste:

```yaml
services:
  boltarr:
    image: brqae/boltarr:latest
    container_name: boltarr
    network_mode: host          # needed so Boltarr can scan your network
    cap_add:
      - NET_RAW                  # nmap needs these two
      - NET_ADMIN
    volumes:
      - ./data:/app/data         # docker/boltarr/data
    restart: unless-stopped
```

Press **Next**. Skip the Web Station page (leave it off), then **Done**. Container Manager downloads the image and starts it.

## 3. Open Boltarr

`http://<synology-ip>:12100`. On first start it asks you to create a login. See **[[Installation]]** → *First start*.

## Good to know

- **Host network:** Boltarr shares the Synology's IP and uses port **12100** directly. If 12100 is taken, add `environment: { PORT: "12101" }` under `boltarr:`.
- **Firewall:** if you use the DSM firewall, allow port 12100 (**Control Panel → Security → Firewall**).
- **Updating:** **Project** → `boltarr` → **Stop**, then **Action** → **Build**. That downloads the newest image and starts it again. Take a backup first (**Settings → Data → ⬇ Backup**).
- **No hosts found:** check the project's YAML still has `network_mode: host` and both `cap_add` lines. See **[[Troubleshooting]]**.

Next: ➡ **[[First Scan]]**
