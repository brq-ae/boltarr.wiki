# Install on QNAP

> [!NOTE]
> **Not tested on this system yet.** We don't own this equipment, so these steps follow the maker's own guides and how other apps are installed there. If a step or menu name is wrong for you, please tell us in a **[GitHub issue](https://github.com/brq-ae/boltarr/issues)** (say which system and version) so we can fix this page.

Uses **Container Station 3**, QNAP's Docker app (from the App Center).

> [!NOTE]
> **Which models?** Boltarr runs on Intel/AMD and 64-bit ARM models that have **Container Station 3**. Older 32-bit ARM models can't run it.

## 1. Make a folder

**File Station** → the `Container` shared folder (created by Container Station) → **Create folder** → `boltarr`.

## 2. Create an application

**Container Station** → **Applications** → **Create**.

- **Application name:** `boltarr`
- **YAML:** paste this:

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
      - /share/Container/boltarr:/app/data
    restart: unless-stopped
```

Press **Validate YAML**, then **Create**. Container Station downloads the image and starts it.

## 3. Open Boltarr

`http://<qnap-ip>:12100`. On first start it asks you to create a login. See **[[Installation]]** → *First start*.

## Good to know

- **Host network:** Boltarr shares the QNAP's IP and uses port **12100** directly. If 12100 is taken, add `environment: { PORT: "12101" }` under `boltarr:`.
- **Don't use the Kata runtime:** it doesn't support host networking. The normal runtime is the default.
- **Your data** is in `Container/boltarr`. Container Station can't edit an application's settings: to change the YAML, delete the application and create it again. Your data in that folder stays.
- **Updating:** first **Images** → **Pull** → `brqae/boltarr:latest`. Then **Applications** → `boltarr` → **Edit** → **Recreate**. (Recreate alone reuses the image already on the NAS.) Take a backup first (**Settings → Data → ⬇ Backup**).
- **No hosts found:** see **[[Troubleshooting]]**.

Next: ➡ **[[First Scan]]**
