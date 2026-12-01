# API Keys (read-only API)

Let another app read what Boltarr knows, so it doesn't need its own scanner: a dashboard widget (Homepage, Homarr), Home Assistant, an inventory app, or your own script. *New in v0.32.0.*

- **[What a key can read](#what-a-key-can-read)**
- **[Make a key](#make-a-key)**
- **[Use it](#use-it)**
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
2. **The app's IP address** — the **one** address the other app connects from. The key works **only from there**. Boltarr checks the real connection address, never an `X-Forwarded-For` header.
   - App in Docker on the same machine as Boltarr? Use the address Boltarr sees it from (often the Docker network's gateway, e.g. `172.17.0.1`).
3. **Expires** — never, 30 days, 90 days or a year.
4. **Create key.** The key (it starts with `blt_`) is shown **once** — copy it into the other app. Boltarr only keeps a fingerprint (hash) of it, so it can't show it again. Lost it? Revoke it and make a new one.

Keys can only be made while **login is on** (see [With login off](#with-login-off)).

## Use it

Send the key in the `Authorization` header:

```bash
curl -H "Authorization: Bearer blt_..." http://<boltarr-ip>:12100/api/v1/hosts
```

- A key in the address (`?api_key=…`) is refused: addresses end up in logs.
- A wrong, revoked or expired key, or a request from another address, gets `401` with no further detail.
- The list shows when each key was **last used** (updated at most once a minute).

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
