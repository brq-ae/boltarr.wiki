# Install on TrueNAS SCALE

> [!NOTE]
> **Not tested on this system yet.** We don't own this equipment, so these steps follow the maker's own guides and how other apps are installed there. If a step or menu name is wrong for you, please tell us in a **[GitHub issue](https://github.com/brq-ae/boltarr/issues)** (say which system and version) so we can fix this page.

Boltarr installs as a **custom app** from a short YAML file. You need **TrueNAS SCALE 24.10 or newer** (the versions that use Docker).

> [!NOTE]
> **Intel/AMD (x86) only for now.** The Boltarr image doesn't run on ARM yet. All TrueNAS SCALE systems are x86, so this is fine.

## 1. Make a folder for Boltarr's data

**Datasets** → pick your pool → **Add Dataset** → name it `boltarr`. You can also use a folder inside an existing apps dataset. Boltarr keeps its database and settings here.

Note the full path, e.g. `/mnt/tank/apps/boltarr` (`tank` is your pool name).

## 2. Install via YAML

**Apps** → **Discover Apps** → the **⋮** menu (top right) → **Install via YAML**.

- **Name:** `boltarr`
- **Custom Config:** paste this, with **your** path from step 1:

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
      - /mnt/tank/apps/boltarr:/app/data   # change to your path
    restart: unless-stopped
```

Press **Save**. TrueNAS downloads the image and starts it.

## 3. Open Boltarr

`http://<truenas-ip>:12100`. On first start it asks you to create a login. See **[[Installation]]** → *First start*.

## Good to know

- **Host network:** Boltarr shares the TrueNAS IP and uses port **12100** directly. There's no port mapping. If something else already uses 12100, add `environment: { PORT: "12101" }` under `boltarr:` and open that port instead.
- **Updating:** TrueNAS tells you when a newer image is out: **Apps** → `boltarr` → **Update**. Take a backup first (**Settings → Data → ⬇ Backup**).
- **Pin a version:** use `brqae/boltarr:0.30.0` instead of `latest`.
- **It won't start / no hosts found:** check that `network_mode: host` and both `cap_add` lines are there. See **[[Troubleshooting]]**.

Next: ➡ **[[First Scan]]**
