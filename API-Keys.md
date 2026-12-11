# API Keys (read-only API)

Let another app read what Boltarr knows, so it doesn't need its own scanner: a dashboard widget (Homepage, Homarr), Home Assistant, an inventory app, or your own script. *New in v0.32.0; optional "Only from" and reverse proxies in v0.33.0.*

- **[What a key can read](#what-a-key-can-read)**
- **[Make a key](#make-a-key)**
- **[Use it](#use-it)**
- **[The key list](#the-key-list)**
- **[Behind a reverse proxy](#behind-a-reverse-proxy)**
- **[Revoke, expiry and restores](#revoke-expiry-and-restores)**
- **[With login off](#with-login-off)**

---

## What a key can read

A key can **only read**, and only these five addresses:

| Address | What you get |
|---|---|
| `GET /api/v1/hosts` | Every device: IP, name, MAC, maker, OS, type, online, first/last seen, its other IPs, its open ports |
| `GET /api/v1/hosts/<ip>` | One device (its main IP or one of its other IPs) |
| `GET /api/v1/services` | Every service: name, device IP, port, whether it's monitored, up/down, paused, last check, last change |
| `GET /api/v1/subnets` | Every subnet: name, range, DHCP pool |
| `GET /api/v1/change-events?since_id=<n>&limit=<n>` | What changed (new device, went offline, port opened…), oldest first, after the id you give. `limit` is at most 500 |

Each answer has a fixed list of fields. Your **notes**, service **addresses** (which can hold a username and password), AI text, settings, SSH keys and backups are **never** in it. Anything else — another address, or any change (`POST`, `PUT`, `DELETE`) — is refused with `403`.

**Keeping up with changes:** remember the highest `id` you've seen and ask again with `since_id=<that id>`, e.g. once a minute. The answer also has `oldest_id` (the oldest change Boltarr still keeps), `latest_id` and `more` (true = ask again for the rest).

## Make a key

**⚙ Settings → Login & Security → 🔑 API keys** (shown on the Advanced level; at other levels it shows once you have a key, or search for "api key").

1. **Name** — what it's for, e.g. *Homepage widget*.
2. **Only from** — where the key may be used from:
   - **Any address** — the default. The key works from anything that can reach Boltarr, like API keys from Stripe or Cloudflare. It can only read, and you can revoke it any time.
   - **Home network** — private addresses (192.168.x, 10.x, 172.16–31.x, Tailscale 100.64–127.x, this machine) and your own IPv6 network. This becomes the default once you've listed a [reverse proxy](#behind-a-reverse-proxy), because Boltarr can then see the real caller.
   - **Only these addresses…** — one or more addresses or ranges, separated by commas, e.g. `192.168.1.20, 10.0.10.0/24`.
3. **Expires** — never (the default), 30 days, 90 days or a year. A week before a key expires, Boltarr sends one alert through ntfy/Telegram.
4. **Create key.** The key (it starts with `blt_`) is shown **once** — copy it into the other app. Boltarr only keeps a fingerprint (hash) of it, so it can't show it again. Lost it? Revoke it and make a new one.

Keys can only be made (or edited) while **login is on** (see [With login off](#with-login-off)).

**Edit** next to a key changes its *Only from* later.

## The key list

Each key shows what you need to keep it tidy:

- **Only from** — any address, the home network, or the addresses you gave.
- **Last used** — when, and **from which address** (updated at most once a minute).
- **Refused from …** — when a valid key was used from a place its *Only from* doesn't allow: the address Boltarr saw, how often, and when last. This is where to look when an app gets `403`.
- **Not used for 90 days** — a key nothing has used for a long time is often a forgotten one. Revoke it if you don't need it.
- **Alert when a key keeps being refused** (v0.35.1): when a **valid** key is refused **3 times in a row** (from an address its *Only from* doesn't allow), Boltarr sends **one** alert — *"API key "Inventory" is being refused"* — so you know its app stopped getting data. It alerts again only after the key has worked once more. Wrong keys never alert. Switch: **Settings → Alerts → API key being refused** (on by default).
- **Switched off** / **Expired** — see [Revoke, expiry and restores](#revoke-expiry-and-restores).

## Behind a reverse proxy

If the other app reaches Boltarr through **Nginx Proxy Manager, Traefik, Caddy, SWAG, Cloudflare Tunnel** or similar, Boltarr sees the **proxy's** address, not the app's. With *Only from* set to the app's address, the key is then refused (`403`), and the key's row says **Refused from <the proxy's address>** — usually with *"This looks like a reverse proxy"* and a button to add it.

**⚙ Settings → Login & Security → 🔀 Reverse proxies**: add your proxy's own IP address. From then on:

- A request **arriving from a listed proxy**: Boltarr believes the address the proxy passes on (`X-Forwarded-For`, read from the right, so a caller can't fake it by sending its own header).
- A request **from anywhere else**: that header is ignored — a device can't pretend to be another by writing it.
- *Only from* and **Home network** now see the **real** caller, so a leaked key used through your proxy from outside your home is refused.

Tips:

- **If you remove a proxy from the list later**, Boltarr sees the proxy's address again, so keys limited to the apps behind it are refused (`403`). Boltarr asks before removing, and the key's row then shows *Refused from <the proxy's address>* with a button to add it back.
- List the proxy's **own address**, not a whole range: every device in a listed range could claim to be any address (Boltarr marks ranges *Whole range*).
- **Cloudflare Tunnel, Caddy or Tailscale serve on the same machine as Boltarr:** their requests come from `127.0.0.1` — add `127.0.0.1` as a reverse proxy.
- **NPM in Docker on the same machine:** its address is a Docker one (often `172.17.0.1` or `172.18.0.x`) — the *Refused from* line shows exactly which.
- Each proxy has a tick **may also say who is logged in** (off by default) — only for a login service such as Authelia or Authentik, see [Login and Security](Login-and-Security#login-service-in-front-trusted-proxy).

## Use it

Send the key in the `Authorization` header:

```bash
curl -H "Authorization: Bearer blt_..." http://<boltarr-ip>:12100/api/v1/hosts
```

- A key in the address (`?api_key=…`) is refused: addresses end up in logs.
- A wrong, revoked, expired or switched-off key gets `401` (`Invalid API key`).
- A **valid** key used from a place its *Only from* doesn't allow gets `403` (`This API key isn't allowed from this address`). The address Boltarr saw is shown only in Settings, on the key's row — not to the caller.

## Revoke, expiry and restores

- **Revoke** removes the key at once; the next request with it fails. It can't be turned back on.
- An **expired** key stops working on its expiry date and stays in the list (marked *Expired*) until you revoke it.
- **Restoring a backup never brings back a revoked key.** A restore keeps today's key list as it is, so keys you revoked stay revoked and keys made after the backup keep working. The restore check says *"API keys: your N current keys are kept"*.
- **Restoring onto a brand-new Boltarr** (no keys yet): the backup's keys come back **switched off**. Turn on the ones you still use (**Turn on** next to each key).
- A backup holds only the keys' fingerprints, never a usable key.

## With login off

With login off, everything in Boltarr is already open to anything on your network — so `/api/v1` is open too, **without a key**, and a key adds no protection. That's why:

- **New keys can only be made while login is on.** Otherwise anyone on your network could quietly make a key that keeps working after you turn login on.
- Keys you already have **keep working** if you turn login off later (a key that's sent is still checked, so a revoked one still fails).
- The card says so: *"Login is off, so other apps can already read Boltarr without a key — and so can anything else on your network."*

To protect Boltarr, turn on login: [Login and Security](Login-and-Security).
