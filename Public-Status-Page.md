# Public Status Page

![The public status page on a phone: "Prowlarr is down" at the top, Happening now with the owner's note, a notice, and Services with history bars](images/statuspage-visitor.png)

*The public page, made to read well on a phone. It follows each visitor's light/dark setting unless you pick your own colours.*

Boltarr can feed a **separate, public status page** that shows your family, friends or users what's working, **without exposing Boltarr itself** (which holds your network map and SSH keys).

Boltarr only sends **what you ticked as public**: the public name, up/down, uptime and history. It also sends your look, notices, notes and planned maintenance. It **never sends IPs, ports or internal details**. The page only ever receives; it can't reach back into Boltarr.

> **New in v0.39.0:** the status page is **display-only**. Its old admin panel and login are gone, so there's nothing on the page to break into. Everything is set in **Boltarr → Settings → Status page**. See [Upgrading from v0.38 or older](#upgrading-from-v038-or-older).

## How it fits together

```
Boltarr (internal)  ──home network: push with a token──►  status page  ──HTTPS──►  visitors
```

The status page is a small container from the repo's [`statuspage/`](https://github.com/brq-ae/boltarr/tree/master/statuspage) folder (image `brqae/boltarr-statuspage`, for amd64 and arm64, so a Raspberry Pi works). Run it **on a separate box** from Boltarr.

## Set it up

**1. Start the status page** (on its own box): copy `.env.example` to `.env`, set a `STATUS_TOKEN`, then run `docker compose up -d`. It serves the page on port `12102`.

- The container **runs as a normal user** (`1000` by default; on Unraid set `PUID=99` and `PGID=100` in `.env`).
- Updates are accepted **only from home-network addresses** and **never through a reverse proxy**, even with the right token. Nobody can post a fake status through your public address.

**2. Connect Boltarr** in **Settings → Status page → 🌐 Public status page**:

- **Enabled**.
- **Status app URL**: the page's **home-network** address, e.g. `http://192.168.1.20:12102`. Don't use your public `https://status.example.com` address: updates through a proxy are refused.
- **Token**: the same value as `STATUS_TOKEN` in the page's `.env`. **Generate** makes one for you to copy.
- **Show "Status unknown" after** N minutes without an update (default 5). See [When Boltarr goes quiet](#when-boltarr-goes-quiet).
- **🌐 Push now** sends once to check it works. The line under it shows **Last push OK 14:41 (1 min ago)** or **Last push failed** with the reason. It keeps itself up to date while the tab is open.

Boltarr sends on every change, and at least once a minute anyway.

**3. Choose what visitors see** (next section), then set the look.

![Settings → Status page: the Look card with themes and colours, and a live preview of the page beside it](images/settings-statuspage.png)

## What visitors see

Only items with the **🌐 public tick** are sent. Everything else stays in Boltarr and can't leak.

- **Services**: the **Public** switch in the Services table, or **show publicly** in a service's panel. Add a **Public name** if you don't want the real one shown. A service shows while it's public **and** monitored or paused.
- **Devices**: **Show on public status page** + a **Public name** in the device's Edit window.
- **Network**: public devices whose type is router, gateway, switch, unmanaged switch, firewall or access point.

The **👁 What visitors see** card lists all three groups. Each has a switch to make every item in it public or private at once (with Undo), and you can tick items one by one.

> **Need to check your private equipment from outside?** Use Boltarr itself over a VPN (WireGuard, Tailscale). The public page only ever has the public items.

### The page, top to bottom

1. **The answer**: **Everything is working**, **Plex is down** (or **3 things are down**), **Planned maintenance in progress** or **Status unknown**.
2. **Happening now**: what's down or in maintenance right now, with how long, and your note if you left one. Hidden when all is well.
3. **Notices** you post from Boltarr.
4. **Services, Devices and Network**, each with a summary like "1 of 6 down". Every item shows its state word, its uptime and its **history bars**. **Tap an item** to see its recent outages.
5. **Upcoming maintenance** from Boltarr's planned maintenance.
6. **Past incidents**: who was down, when, and for how long.
7. **Footer**: your footer text and **Times in …** (Boltarr's timezone).

Each state has its own shape **and** word, so the page doesn't depend on colour alone:

| Shape | State |
|-------|-------|
| ● | Working |
| ▲ | Down |
| rounded square | Maintenance |
| ○ | Unknown |
| ‖ | Paused |

The bars use the "working" colour for a good stretch, orange for **part of the time**, the "down" colour for **all of it**, and the maintenance colour for planned work.

The page refreshes every minute while it's open. It keeps your place, and any item you opened stays open.

## The look

In **Settings → Status page → 🎨 Look**, with a live preview beside it (press **Down / Working / Unknown** to see each state):

- **Theme**: start from the default (checked for easy reading in light and dark) or a ready-made one, then change any **colour**. Each colour shows how easy it is to read (**Easy to read / A bit faint / Hard to read**) and can suggest a clearer shade. It's only advice: your choice is kept.
- **Stripe**: up to three colours, as a line along the top of the page or on top of each card.
- **Page name**, **tagline**, **footer**.
- **Logo** and **tab icon** (PNG, JPEG, WebP, ICO or SVG, up to 256 KB). Boltarr sends them only when they change.
- **Font**: **System** (each device's own), **Inter** (the same everywhere) or **Cairo** (for Arabic text). Fonts ship inside the image; nothing loads from outside.
- **Light or dark**: follow each visitor's phone, or always light, or always dark.
- **History bars show**: **30 days**, **7 days** (one bar per day), **24 hours** (one per hour) or **the last hour** (one per check).

**Save look** sends it with the next update. **Back to the default look** undoes your changes.

## Notices and notes

- **📣 Notices**: a title, a message and a kind (**Info / Maintenance / Important**), with an optional start and end time. A notice shows only between those times.
- **"We're on it" notes**: in a public service's or device's panel, write a short note (up to 300 characters) such as *"Back by 18:00"*. It shows under the item while it's down or in maintenance, and **clears itself when the item is back up**.

## Planned maintenance

Maintenance you plan in **Boltarr → Services → 🗓 Maintenance** that covers a public item shows by itself:

- **Before:** under **Upcoming maintenance**, with its time, your note and what it covers.
- **During:** the covered items show **Maintenance** (not "down"), and the answer at the top reads **Planned maintenance in progress**.

Maintenance that covers nothing public isn't sent. See [Planned maintenance](Services-and-Monitoring#planned-maintenance).

A public service you **pause** stays on the page: **Paused** without a reason, **Maintenance** with one (your reason shown). Paused time is left out of the uptime. See [Pause and maintenance](Services-and-Monitoring#pause-and-maintenance).

## When Boltarr goes quiet

If no update arrives for the minutes you set (5 by default), the page **never pretends all is well**:

- the answer reads **Status unknown**, with when Boltarr last sent news;
- every item and bar turns grey.

It goes back to normal with the next update.

![The page after Boltarr stopped sending: "Status unknown — Last update 17 min ago", every item grey with "Last known at…"](images/statuspage-stale.png) Point an outside monitor (e.g. Uptime Kuma) at **`/healthz`**: it answers `ok` while updates are fresh and **503** when they've stopped.

## Exposing it to the internet

Point a subdomain (e.g. `status.example.com`) at the page's `IP:12102` through your reverse proxy, **with HTTPS**. There's no login to protect, so there's nothing else to harden. Optional extras in the page's `.env`:

- `STATUS_ALLOWED_HOSTS=status.example.com,192.168.1.20`: the page answers only to these names.
- `STATUS_PUSH_VIA_PROXY=true`: only if your Boltarr really must send through a proxy (not recommended).

For a second layer, block `/push` at the proxy too (Nginx: `location /push { deny all; }`). The full list is in the page's [README](https://github.com/brq-ae/boltarr/tree/master/statuspage).

## Upgrading from v0.38 or older

**Update both Boltarr and the status page image.**

- **Devices are made private once.** To be safe, updating Boltarr unticks every device's public tick a single time. Tick the ones you want back in **👁 What visitors see**. **Services keep their ticks**: check the list, in case one shouldn't be public.
- The page's **admin panel and login are gone.** Branding, visibility, announcements and the calendar now live in Boltarr. `STATUS_ADMIN_PASSWORD`, `STATUS_SESSION_SECRET`, `STATUS_COOKIE_SECURE` and `TRUST_PROXY` are no longer used; you can delete them from `.env`.
- Your old look isn't copied over: set it again in **🎨 Look** (a few clicks).
- **Old Boltarr + new page:** the page keeps your old branding and shows only the sections that were public before. A small line asks you to update Boltarr.
- **New Boltarr + old page:** Boltarr's **[[Problems]]** page says **"Your status page is an older version — update its image"**.
- **Old "Automated maintenance"** on the page was already retired in v0.38.0. Plan maintenance in Boltarr instead.
