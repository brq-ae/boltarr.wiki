# Login & Security

Boltarr holds your network map, your SSH key list and the keys for your AI and alerts. Anyone who can open it can also change things: start scans, edit hosts, pause monitoring. This page covers how to lock it down.

- **[Optional login](#login)** — one admin password.
- **[Login service in front](#login-service-in-front-trusted-proxy)** — let Authelia, Authentik or similar sign you in.
- **[Forgot the password?](#forgot-the-password)** — a reset command inside the image.
- **[Scripts and the API](#scripts-and-the-api-the-x-boltarr-header)** — the `X-Boltarr` header.
- **[API keys](API-Keys)** — let another app read Boltarr's data (read-only).
- **[Addresses Boltarr opens at](#addresses-boltarr-opens-at)** — why Boltarr may say *"didn't open at …"*, and how to allow your address.
- **[Reverse proxies](API-Keys#behind-a-reverse-proxy)** — let Boltarr see the real device behind Nginx Proxy Manager, Traefik, Caddy or a tunnel.
- **[Browser security](#browser-security-strict-mode)** — strict mode and **Settings → Login & Security**.
- **[Saved secrets](#saved-secrets-stay-where-they-were-saved)** — keys and tokens aren't sent to a new address on their own.

---

## Login

Login is **optional**, with one admin account (username + password).

- **New install:** the first time you open Boltarr it asks for a password (**Welcome — choose a password**). The username is already filled in (`admin`, **Change** if you like), so you type one password (8+ characters). **Suggest one** makes a strong one for you to copy into your password manager. The screen also shows the reset command with **Copy**, in case you forget it later. You can pick **Skip — anyone on your Wi-Fi can change or reset Boltarr** and set it later in Settings.
- **Upgraded from an older version:** login stays off, so nothing changes by itself. Turn it on in **Settings → Login & Security**.
- While login is off, a small **🔓 Login off** marker sits in the top bar on every page (on a phone, just 🔓). Tap it to read what it means: *any device on your Wi-Fi, including a kid's laptop, can see and change everything in Boltarr, including your saved tokens*. **Set a password** opens the Login settings. The marker stays until a password is set.
- Home's **Needs attention** also starts with that warning, with **Set a password** and **Not now** (hides that row for 30 days in that browser). On a brand-new install it's a step in Home's checklist instead. See **[[Home Screen]]**.

![the "Welcome — choose a password" screen on a fresh install](images/welcome-setup.png)

### Turn login on

**⚙ Settings → Login & Security**: enter a **Username** (default `admin`) and a **Password (8+ characters)** twice, then click **Turn on login**.

How it works:

- **Keep me logged in on this device** (ticked by default): that browser stays logged in until it goes **60 days without a visit**. Each time you use Boltarr the 60 days start again, so a device you use every week never asks; an old tablet or a lost phone logs itself out. Untick it on a shared computer: you're logged out when the browser closes.
- Updating Boltarr doesn't log you out.
- **Before the few things you can't undo, Boltarr asks for your password again**, even while you're logged in: **Restore**, **Factory reset**, a **backup without a password**, adding or trusting a **reverse proxy**, the **login service** settings, and **creating an API key**. Once typed, these stay unlocked for 5 minutes in that browser. Signed in through a login service (Authelia, Authentik)? Boltarr never sees that password, so you type **CONFIRM** instead. Everyday changes never ask. With login off, nothing asks.
- After 5 wrong passwords from one address, each new try has to wait. The wait starts at 15 seconds, doubles each time, and stops at 5 minutes. A correct login clears it.
- **⎋ Log out** in the top bar logs that browser out.
- **Change password** (current password + new one twice) logs out every **other** browser. The one you're using stays in.
- **Turn off login** needs the current password.

![Settings → Login & Security → 🔒 Login while login is off (Username, Password, Turn on login)](images/settings-login.png)

### Login service in front (trusted proxy)

> 👁 **View level:** Login service in front is Advanced only. At Basic and Intermediate it's hidden, unless you already use it. See **[[View Levels]]**.

Does Boltarr sit behind a login service like **Authelia** or **Authentik**? Boltarr can trust it, so you only sign in once.

The login service checks who you are, then passes your username to Boltarr in a header (usually `Remote-User`). Boltarr only believes that header when the request comes from an address you listed. Anyone else who sends it is ignored.

Set it up (login must be on first):

1. **Settings → Login & Security → 🔀 Reverse proxies**: add the login service's address as Boltarr sees it (e.g. `172.18.0.5`) and tick **may also say who is logged in**. *(Before v0.33.0 this was the "Its IP address(es)" box; upgrading moves your addresses there with the tick on.)*
2. **Settings → Login & Security → 🔒 Login → Login service in front**: the **User header** with the username (default `Remote-User`).
3. Tick **Trust the login service** and click **Save**.

Boltarr checks the address the request **arrives from** (never a forwarded one), so listing a proxy only to see real addresses — tick off — never lets it sign anyone in.

> ⚠️ Use the login service's **own** address. A whole range (like `172.18.0.0/16`) trusts every device or container in it to say who is logged in. Boltarr marks a range **Whole range** and warns before adding one.

When you're signed in through the login service, the **⎋ Log out** button is hidden: log out in the login service instead.

### Forgot the password?

Run the reset command on the machine Boltarr runs on. It **turns login off** and logs out every browser. Then open Boltarr (no password needed) and set a new one in **Settings → Login & Security**.

| Setup | Command |
|---|---|
| Docker | `docker exec boltarr reset-password` (use your container's name if it isn't `boltarr`) |
| Unraid | **Docker** tab → Boltarr icon → **Console** → type `reset-password` |
| Without Docker | in the Boltarr folder: `venv/bin/python -m backend.reset_password` |

The login page has the same help under **Forgot your password?**. The reset also turns off **Trust the login service**, so set that up again afterwards.

---

## Addresses Boltarr opens at

*New in v0.35.0.* A trick called **DNS rebinding** lets a website you visit point its own web address at your Boltarr and then use it through your browser. Without a password that would give it everything. So Boltarr checks **the address you opened it at** (the name in your browser's address bar):

- **Always works:** an IP address (e.g. `http://192.168.1.20:12100`), `localhost`, a plain name (`nas`), home names ending in `.local`, `.lan`, `.home`, `.internal`, `.localdomain` or `.home.arpa`, a tunnel or proxy running on the Boltarr machine itself, a **[listed reverse proxy](API-Keys#behind-a-reverse-proxy)**, and API keys.
- **Any other address** (like `boltarr.example.com`) must be **allowed**: **Settings → Login & Security → 🌐 Addresses**. Refused addresses appear there under **Recently refused** with an **Allow** button. **Only allow names you type into your browser yourself** — an address you don't recognise may be a website trying to reach Boltarr. **✕** dismisses one from the list (it stays refused); if it's refused again it comes back with its count, marked *Came back after you dismissed it*.
- **With login on**, a stranger's address can't use your login anyway, so only the login screen itself is checked. Addresses you were already using when you upgraded keep working.
- **Without a password**, an unknown address shows *"Boltarr didn't open at …"*. Open Boltarr by its **IP address** and allow it — the IP always works.
- **Upgrading from an earlier version:** a reverse proxy running **in Docker on the same machine** (like Nginx Proxy Manager) isn't refused for about 30 days; Boltarr shows a bar with **List it as a reverse proxy**.
- **Tailscale names** (`*.ts.net`) need allowing once; Tailscale IPs (100.x) always work.
- **Locked out anyway?** Set the environment variable `BOLTARR_ALLOWED_HOSTS=*` on the container and restart: the check is off (Settings says so). Remove it once you've allowed your address.

## Scripts and the API: the `X-Boltarr` header

Boltarr blocks forged requests from other websites. Without this, a page you visit could tell your browser to send a change to Boltarr behind your back.

So every **change** to Boltarr's API (`POST`, `PUT`, `PATCH`, `DELETE` on `/api/…`) must carry the header `X-Boltarr: 1`. The Boltarr page always sends it. Other websites can't add it. Reading (`GET`) doesn't need it.

This applies **with login on and with login off** (since v0.26.2). If you have scripts that call the API, add the header:

```bash
curl -X POST -H "X-Boltarr: 1" http://192.168.1.10:12100/api/…
```

Without it, the request is refused with `403 Missing X-Boltarr header`. With login on, a script also needs to log in first (or come through your trusted login service).

---

## Browser security (strict mode)

> 👁 **View level:** Allowed dashboards and Strict mode are Advanced only. See **[[View Levels]]**.

Every Boltarr page tells your browser exactly what it may load (a *Content Security Policy*):

- Scripts, styles, fonts and data come only from Boltarr itself. Nothing loads from outside, so Boltarr works fully offline.
- **Strict mode** (on by default since v0.23.5): the browser refuses any code written into the page. If code were ever slipped into a hostname, a note or a scan result, the browser won't run it.
- Other sites can't show Boltarr inside a frame, which stops click-trick attacks.

### Settings → Login & Security

![Settings → Login & Security with the Login, Allowed dashboards and Strict mode cards](images/settings-security.png)

- **Allowed dashboards** — want to show Boltarr inside a dashboard like Homarr, Organizr or Home Assistant? Add the dashboard's address to **Dashboard addresses**, exactly as it appears in your browser's address bar (e.g. `https://homarr.example`, `http://10.0.0.5:7575`). Separate several with commas. With login on, the dashboard should be on the same domain as Boltarr (e.g. both under `example.com`); otherwise the browser won't keep you logged in inside the frame.
- **Strict mode** — shows whether it's on, and lists anything the browser blocked. **Show details** opens the list; **Clear** empties it. An empty list is what you want.

### If a button stops working

If something stops working after an update and **🛡 Security** lists blocked items, you can switch strict mode off. Set this in the container's environment and restart:

```yaml
    environment:
      BOLTARR_ALLOW_INLINE_SCRIPTS: "1"
```

This goes back to the older, looser rule. Please also [open an issue](https://github.com/brq-ae/boltarr/issues) so it can be fixed.

---

## Saved secrets stay where they were saved

Your AI key, ntfy token and status page token are hidden in Settings (shown as dots). Since v0.26.2, Boltarr won't send a hidden secret to a **new address** on its own. That stops someone who can reach your Settings from changing the address to their own server and catching your key.

So if you change one of these addresses:

| Secret | Address it belongs to |
|---|---|
| AI key | **Settings → AI → Base URL** (or the provider) |
| ntfy token | **Settings → Alerts → Server** |
| Status page token | **Settings → Status page → Status app URL** |

…you have two choices:

- **Type the key or token again**, or
- tick the box that appears under it, e.g. **Send my saved AI key to this new address.** (also *…saved ntfy token…* and *…saved status page token…*).

Either way the secret stays saved. If you do neither, Save is refused with a message telling you what to do.

---

## Good habits

- Turn login on, especially if other people or devices share your network.
- Don't put Boltarr on the internet directly. If you need it from outside, put it behind a VPN or a login service.
- Run Boltarr on its own box, apart from internet-facing services such as the public status page. See **[[Public Status Page]]**.
- Protect backups with a password: they hold your keys and tokens. See **[[Backup and Restore]]**.
