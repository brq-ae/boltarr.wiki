# Public Status Page

![Boltarr public status page](https://github.com/user-attachments/assets/de5f4f5a-3a1a-4767-b672-d9cbd43aa170)

*The sanitized public page — public names, up/down, uptime and last-hour tick bars. No IPs, ports, or internal detail.*


Boltarr can feed a **separate, public status page** — showing your users what's up — **without exposing Boltarr itself** (which holds your network map and SSH keys).

Boltarr only ever pushes a **sanitized** summary — public name, up/down, uptime, ticks, outages — **never IPs, ports, or internal detail** — one-way, over your LAN, to a small separate status app.

## Architecture

```
Boltarr (internal, LAN)  ──push (Bearer token)──►  Status app (public-facing)  ──►  visitors
```

The status app is a tiny container in the repo under [`statuspage/`](https://github.com/brq-ae/boltarr/tree/master/statuspage). Run it **on a separate host** from Boltarr.

> **Security:** keep Boltarr off the box that hosts the public page. The status app's `/push` endpoint is **LAN-only**: it refuses any push that came through a reverse proxy, even with the right token, so nobody can post fake statuses through your public address. Boltarr's push goes straight to the app over the LAN, so it keeps working. For a second layer you can also block `/push` at your proxy (e.g. `location /push { deny all; }` in Nginx).

## Set it up

**1. Deploy the status app** (on its own host): copy `.env.example` → `.env`, set a `STATUS_TOKEN`, `docker compose up -d`. It serves a read-only page on its port (default `12102`). The compose file pulls the prebuilt image `brqae/boltarr-statuspage:latest`.

- The container **runs as a normal user** (user/group `1000` by default). It hands its `data` folder to that user on start. To pick another user — e.g. `99`/`100` on Unraid — set `PUID` and `PGID` in `.env`. If the folder can't be handed over (some network shares refuse it), it logs a warning and runs as root.
- Optional settings in `.env`: `STATUS_ADMIN_PASSWORD` (turns on the admin login), `STATUS_COOKIE_SECURE`, `TRUST_PROXY`, `STATUS_PUSH_VIA_PROXY`. The comments in `.env.example` explain each one.

**2. Mark things public:**
- **Services** — the **Public** switch in the Services table, or **Public status page → show publicly** in the service panel, optionally with a **Public name**. A service shows when it is public **and** monitored or paused. Turning monitoring fully off removes it.
- **Hosts** — a host's **Edit** dialog → tick **Show on public status page** + a **Public name** (shown instead of the IP).

**3. Configure the push** in **Settings → Status page:**

- **Enabled**.
- **Status app URL** — the app's **LAN** address, e.g. `http://192.168.1.20:12102`. Not your public `https://status.example.com` address: pushes through a proxy are refused.
- **Token** — the same value as `STATUS_TOKEN` in the app's `.env`. **Generate** makes a random one for you to copy into `.env`.
- **Show "may be out of date" after** N minutes without an update from Boltarr (default 5) — see *The page* below.
- **🌐 Push now** — saves these values and pushes once, to check it works.

Under **Push now**, Boltarr shows the last result: **Last push OK** *time*, or **Last push failed** *time*: *the error*.

Like the ntfy token, a saved status page token is not sent to a new URL on its own. Type it again, or tick **Send my saved status page token to this new address**.

Boltarr pushes on any status change plus a heartbeat at least every ~60s — so the page stays fresh even if you lengthen the [probe interval](Services-and-Monitoring#how-often); only *detection* slows, not the page. One push can be up to **4 MB**, enough for large pages. (Older status app images allowed 512 KB — if you see *"The status page refused the update as too big (413)"*, update the status app image.)

![Settings → Status page with an example LAN URL (http://192.168.1.20:12102), the "may be out of date" minutes box, and Push now](images/settings-statuspage.png)

## The page

> 👁 **View level:** At Basic, the Public fields and the Services Public column are hidden until the status page is turned on (a service that's already public keeps them). See **[[View Levels]]**.

Up to three sections, each shown only if it has something to show:

- **Services** — your public services.
- **Hosts** — public hosts (server, NAS, etc.).
- **Networking** — public hosts whose device type is router / gateway / switch / unmanaged-switch / firewall / AP.

Each entry shows a status dot, an **uptime %**, and a **history bar** — both the window and the bar period are configurable (see *Display* below). **Click a card** to open that item's own recent outages.

The top banner reads **All systems operational**, **Some systems are down**, or **Maintenance in progress**. A legend explains the dot colours (**Operational / Down / Maintenance / Unknown**). Below the sections, a **Past incidents** timeline lists each outage with when it went down, when it recovered, and how long (e.g. `down 02:14 → back 03:26 · 1h 12m`).

**Paused services.** A public service you **pause** in Boltarr stays on the page:

- Without a reason it's tagged **Paused** (grey).
- With a reason it's tagged **Maintenance** (orange) with your note, and its history bars turn orange for that time.
- If you set an end time, it shows *"until …"*.
- Paused time is left out of the uptime %.

See [Pause and maintenance](Services-and-Monitoring#pause-and-maintenance).

**Maintenance planned in Boltarr** *(v0.28.0)*. When you plan maintenance in Boltarr (**Services → 🗓 Maintenance**) and it covers a public service or device, the page shows it by itself:

- **Before:** under **Upcoming maintenance**, with its time and your note, and on the month calendar.
- **During:** the **Maintenance in progress** banner, and the covered items tagged orange **Maintenance**.

It only shows public items. Maintenance that covers nothing public isn't sent to the page at all. You can't edit these windows on the status page; change them in Boltarr. See [Planned maintenance](Services-and-Monitoring#planned-maintenance).

**"Status may be out of date".** If no update has arrived from Boltarr for a while (5 minutes by default, set in Boltarr), an amber banner (the Maintenance colour) reads *"Status may be out of date — last update N min ago"*. It means Boltarr is stopped, or can't reach the status app — visitors know the page may not be current. It goes away by itself with the next push.

![the public page showing a paused service tagged "Maintenance" with its note, next to normal services](images/statuspage-maint-crop.png)

![the amber "Status may be out of date — last update N min ago" banner at the top of the page](images/statuspage-stale.png)

> **Router/AP/switch showing under "Hosts" instead of "Networking"?** Set the host's **device type** correctly (Edit Host), then push again. See **[[Troubleshooting]]**.

## Admin panel

![Boltarr status-page admin panel](https://github.com/user-attachments/assets/c0db94c1-192b-4e69-87c1-b0495470db8b)

*The admin panel — section gating, branding, display windows, announcements, and the maintenance controls, all managed from the page itself.*

The status page has its own **admin panel** — use the **Login** button on the page itself (set `STATUS_ADMIN_PASSWORD` in the status app's `.env`; leave it blank to turn login off). It uses a signed session cookie (~30 days) with CSRF protection, and limits login tries (8 failures → 15-minute lockout, plus an overall cap), so it's safe to expose over **HTTPS**. Logging in reveals a settings panel:

- **Visibility** — mark each section (**Services / Hosts / Networking**) **Public** or **Private**, or use **Make all Public / Make all Private**. Defaults: Services public, Hosts and Networking private. A private section is still received but shown **only to a logged-in admin** — so you can check private things from anywhere by logging in, while the public sees only what you choose. Gating is per *section*, not per item.

- **Branding** — set the page's **Brand name, Tagline, Footer text**, **logo**, a separate **favicon** (the browser-tab icon; **Same as logo** by default), the **Font** (**System (the visitor's own)**, **Inter**, or **Cairo (Latin + Arabic)** — bundled in the image, nothing loads from outside), and the full **colour palette** (accent, background, surface, operational/down/maintenance/unknown, optional **Gradient stripe on cards**). Everything is stored on the status app; the repo ships neutral defaults.

- **Display** — pick the **Uptime % (shown next to the name)** window and the **History bar period** independently, each one of **1 hour / 24 hours / 7 days / 30 days**. The 1-hour bar shows **one tick per check** (per-minute at the default interval).

- **Announcements** — post a banner (**Info / Maintenance / Critical**) with an optional start/end time. Shows at the top of the page.

- **Maintenance schedule** — schedule **planned, announced** maintenance directly on the status page (for work Boltarr doesn't need to know about; otherwise plan it in Boltarr, see above): one-off or recurring (**daily / weekly / monthly-by-date / monthly-Nth-weekday**) with a start/end time. Visitors see an upcoming list, a month calendar, and an "in progress" banner while a window is live. The status page's own **timezone** is set here (**Change zone**); it drives the calendar and maintenance windows.

- **Automated maintenance** — recurring **expected** downtime you *don't* want to announce (e.g. a nightly backup). Choose the **services/hosts it covers** and the days + time window. While a covered item dips *inside* its window, its **incident, tick square, and live dot turn amber "Scheduled maintenance"** instead of red — the downtime still **counts toward uptime**; only the *cause* is relabelled. If it runs **past** the window, the overrun stays red (so a genuinely long night still stands out). Never appears on the public calendar.

- **Past incidents** (inside *Automated maintenance*) — **Clear past incidents** hides everything resolved up to now (an ongoing incident stays; new ones still appear). Boltarr keeps its own 31-day history — this only clears the page's list.

> **Automated maintenance vs. pausing in Boltarr:** automated maintenance is set on the status page and only *relabels* a dip — the time still counts toward uptime. A **pause with a reason** is set in Boltarr, shows **Maintenance** on the page, and the time is left out of uptime.

**Automated maintenance in action.** Define a recurring window and tick the services it covers (below). While a covered service dips *inside* that window, its incident, tick and dot render amber **"Scheduled maintenance"** on the public page — while a genuine outage in the same view stays a normal incident.

![Automated maintenance window setup](https://github.com/user-attachments/assets/13167172-068f-4554-b5e9-cc180f23bb3e)

![Amber scheduled maintenance next to a real incident on the public page](https://github.com/user-attachments/assets/a6540a1c-4d9a-43ae-8c4f-f85aa96e1998)

## Exposing it to the internet

Point a subdomain (e.g. `status.example.com`) at the status app's `IP:12102` through your reverse proxy, **with HTTPS**.

- Keep `STATUS_COOKIE_SECURE=true` (the default). The admin login cookie needs HTTPS; over plain `http://` you won't stay logged in.
- Set a long, unique `STATUS_ADMIN_PASSWORD`.
- Behind a proxy, set `TRUST_PROXY=true` **only** if your proxy sets a correct `X-Forwarded-For` — the login limits then use the visitor's real address.
- Leave `STATUS_PUSH_VIA_PROXY=false` unless your Boltarr really must push through a proxy.

The full list is in the status app's [README](https://github.com/brq-ae/boltarr/tree/master/statuspage).
