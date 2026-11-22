# Install on ZimaOS and CasaOS

> [!NOTE]
> **Not tested on this system yet.** We don't own this equipment, so these steps follow the maker's own guides and how other apps are installed there. If a step or menu name is wrong for you, please tell us in a **[GitHub issue](https://github.com/brq-ae/boltarr/issues)** (say which system and version) so we can fix this page.

Both use the same App Store screen, so the steps are the same.

> [!NOTE]
> **Intel/AMD (x86) only for now.** The Boltarr image doesn't run on ARM yet: a ZimaBoard, ZimaBlade or ZimaCube works, but CasaOS on a Raspberry Pi won't.

## 1. Import the compose file

**App Store** → **+** (top right) → **Install a customized app** → **Import** (top right) → **Docker Compose** tab. Paste this:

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
      - /DATA/AppData/boltarr:/app/data
    restart: unless-stopped
```

Press **Submit**, check the form it fills in (Network: **host**, the volume `/DATA/AppData/boltarr`), then **Install**.

Don't add a `networks:` list as well: with `network_mode: host` the import fails.

## 2. Open Boltarr

`http://<zima-ip>:12100`. On first start it asks you to create a login. See **[[Installation]]** → *First start*.

## Good to know

- **Host network:** Boltarr shares the box's IP and uses port **12100** directly. If 12100 is taken, add `environment: { PORT: "12101" }` under `boltarr:`.
- **Your data** is in `/DATA/AppData/boltarr` (database and settings). Keep it when you reinstall.
- **Updating:** use the app's update option when it shows one. If Boltarr still shows the old version afterwards (the version is shown next to the Boltarr name, top left), open the app's settings and press **Save** without changing anything: that downloads the image again. Take a backup first (**Settings → Data → ⬇ Backup**).
- **No hosts found:** open the app's settings and check Network is **host** and both capabilities (`NET_RAW`, `NET_ADMIN`) are there. See **[[Troubleshooting]]**.

Next: ➡ **[[First Scan]]**
