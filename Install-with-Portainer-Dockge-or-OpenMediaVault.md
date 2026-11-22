# Install with Portainer, Dockge or OpenMediaVault

> [!NOTE]
> **Not tested in these tools yet.** We haven't run Boltarr with Portainer, Dockge or OpenMediaVault ourselves, so these steps follow each tool's own guides and how other apps are installed there. If a step or menu name is wrong for you, please tell us in a **[GitHub issue](https://github.com/brq-ae/boltarr/issues)** (say which tool and version) so we can fix this page.

All three run a docker compose file you paste in. Use this one:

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
      - /srv/boltarr:/app/data   # a folder on the host; change if you like
    restart: unless-stopped
```

> [!IMPORTANT]
> **Use a full path for the data folder** (one that starts with `/`), like `/srv/boltarr`. A short path like `./data` points somewhere hidden inside the tool's own folders, and is easy to lose.

> [!NOTE]
> **Runs on Intel/AMD and 64-bit ARM** (e.g. a Raspberry Pi 3, 4 or 5 with a 64-bit system). Docker picks the right one by itself.

## Portainer

**Stacks** → **Add stack** → name `boltarr` → **Web editor** → paste the file → **Deploy the stack**.

Update: **Stacks** → `boltarr` → **Editor** → **Update the stack** with **Re-pull image and redeploy** on.

## Dockge

**+ Compose** → name `boltarr` → paste the file → **Deploy**.

Dockge keeps each stack in its own folder (usually `/opt/stacks/boltarr`), so `./data:/app/data` is also fine here.

Update: open `boltarr` → **Update**.

## OpenMediaVault

Needs the **compose** plugin (**System → Plugins → openmediavault-compose**). OMV 7 or newer.

**Services → Compose → Files** → **+ Add** → name `boltarr` → paste the file → **Save** → select it → **Up**.

For the data folder, a path on one of your data disks is a good choice, e.g. `/srv/dev-disk-by-uuid-…/appdata/boltarr`.

Update: select `boltarr` → **Pull**, then **Up**.

## Then

Open `http://<host-ip>:12100`. On first start it asks you to create a login. See **[[Installation]]** → *First start*.

- **Host network:** Boltarr shares the host's IP and uses port **12100** directly. If 12100 is taken, add `environment: { PORT: "12101" }` under `boltarr:`.
- Take a backup before each update (**Settings → Data → ⬇ Backup**).
- **No hosts found:** see **[[Troubleshooting]]**.

Next: ➡ **[[First Scan]]**
