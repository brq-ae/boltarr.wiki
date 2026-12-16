# Services & Monitoring

![Boltarr Services list with detail panel](https://github.com/user-attachments/assets/bd917b32-de46-41e8-ba4a-6379ac138ae5)

*Monitored services with live status; the detail panel shows uptime (24h / 7d / 30d) and recent outages.*


Track the services each host runs, watch them (and the hosts themselves) go up and down, and see uptime history.

## Services registry

The **Services** tab lists services per host — name, host, port/protocol, status, optional URL and icon. Add them with **+ Service**, or **⊕ Bulk** to add several (e.g. a host's containers) at once. Tick rows → **Delete selected** to remove in bulk.

Each service links to a host, so Boltarr always knows *which machine* runs it.

Other tools on the toolbar:

- **All hosts** filter and a text filter (name, port, URL, public name…).
- **Columns ▾** to hide columns you don't need.
- **⤓ Export ▾** to download the rows you see as CSV or JSON — see **[[Search and Export]]**.

Click a row to open its **detail panel** on the right. Change fields there and press **Save**, or use **✎ Edit** for the full edit dialog (which also has **Delete**).

## Uptime monitor

Turn on **monitoring** for a service and Boltarr checks it on a timer. Use the **Monitor** switch in the table, the **Monitor** switch in the detail panel, or **Monitor this service** in the edit dialog. The table and the panel always show the same state.

While a service is monitored, its **Status** (running / stopped) is set by the monitor. You can't change it by hand.

![the Services table with the Monitor and Public switches, showing one service On, one Paused (grey) and one Maint (orange)](images/services-table.png)

### How it's checked

Pick **how** in **Monitor check**:

- **HTTP(S)** → a request to the service's **URL**. Boltarr reads only the reply headers, never the page itself, so an endless stream (a camera feed, for example) can't hang the check. Redirects are followed and certificate errors are ignored.
  - **Up:** any reply **below 500** — so 200, a redirect, a login page (401/403) or even a 404 all count as up. The app answered.
  - **Down:** a **5xx** reply (500, 502, 503…), a connection error, or a timeout. A 502 or 503 usually means a reverse proxy is up but the app behind it isn't answering.
- **TCP** → a connection test to a **port**. The port accepting the connection = up.
- **Ping (ICMP)** → is the target **IP reachable** (does it reply to a ping). Handy for a device or container with no useful port or URL — but it's reachability only, it doesn't prove the service itself works.

**Check target.** TCP and Ping check an IP that **defaults to the linked host**, but you can **override** it (the **Monitor target IP** field) — so a service can *run on* host A while its check points at a **container's own IP**. HTTP uses the URL. The check runs from wherever Boltarr runs, so the target must be reachable from there. (Tip: a URL by bare IP fails if the server does hostname/vhost routing — use TCP to the port, or a URL the server actually answers.)

Changing the **Port** also updates a URL that Boltarr built from the old port. A URL you typed yourself is never changed.

### Accepted replies

Each service has an optional **Accepted replies** box (HTTP(S) checks only). It decides which reply numbers count as **up**:

- **Empty** (the default) — any reply below 500 is up. Right for most services.
- A **range**, a **list**, or both — e.g. `200-299`, `200,301,302` or `200-299,401`. Numbers 100–599.

Use it to be **stricter** (e.g. `200-299`, so a login page or redirect counts as down), or to **allow** a number that is normal for your app (e.g. a service that always answers 503 on its front page). The **hints** link next to the box opens a short guide to the common reply numbers.

![the "Accepted replies — hints" popup open over the service panel](images/accepted-replies-hints.png)

### "Not set up"

A monitored service with nothing to check — an HTTP(S) check with no URL, a TCP check with no port, or a hand-drawn node with no IP — shows a grey dot and **"Not set up — add a web address or port"**. It never sends an alert. Fill in the missing field and the next check picks it up.

### How often

The **probe interval** is set in **Settings → Monitoring → ◈ Service checks** — **Probe each service every N seconds** (**15–600, default 60**). A longer interval is lighter but slower to notice an outage (detection is accurate to about ±the interval, and a blip shorter than it can be missed); the down-alert grace can't fire faster than one check. This interval also sets the width of one tick on the status page's **1-hour** bar (one tick per check).

![Settings → Monitoring → Service checks with the probe interval](images/settings-monitoring.png)

Checks run **side by side** (several at once), and each has its own time limit. A check that takes longer than about 20 seconds counts as down. So one slow or stuck service can't hold up the others.

### Results

- A live **up/down dot** next to the service name (flips on the first failed check).
- **Uptime %** for the last **24 h / 7 days / 30 days** and a list of recent **outages**, in the detail panel. History is kept ~31 days and pruned automatically. **↺ Reset uptime** in the panel starts a service's history fresh (**Settings → Data → ↺ Reset all uptime** does it for everything).
- **Explain** next to each outage: Boltarr gathers the facts (was the whole device down, what else went down at the same moment, the path to the router, dependencies, repeats at the same time of day, recent scan changes) and, if you have an AI set up, words a likely cause. Without an AI you still get the facts. **↻ Explain again** lets you pick another model. See **[[AI Assistant]]**.
- **Alerts** (via **[[Notifications]]**): a **down** alert once a service has been continuously down past the grace period (**Alert after service down for**, default 5 minutes), and a **recovery** alert when it comes back. A recovery always follows a down alert that was sent, even during quiet hours (it then comes in the summary when they end).
- The daily digest can also list service outages from the last 24 hours — see **[[Change Tracking and Alerts]]**.

## Pause and maintenance

Sliding the **Monitor** switch off doesn't just turn it off — it opens the **Pause monitoring** box:

- **Reason** *(optional, shown on the status page)* — e.g. "Updating to the new version".
- **Until** *(optional, at most 30 days)* — Boltarr turns monitoring back on by itself at that time. Leave it empty to pause until you turn it back on.
- **Pause** — pauses it.
- **Turn monitoring off** — stops monitoring for good.

What you see:

| | In Boltarr | On the status page |
|---|---|---|
| **Paused** (no reason) | grey **Paused** switch | stays listed, tagged **Paused** |
| **Maintenance** (with a reason) | orange **Maint** switch | stays listed, tagged orange **Maintenance** with your note, orange history bars |
| **Off** | **Off** switch | removed from the page |

While paused there are **no alerts**, and the paused time is **left out of uptime** — it counts as "no data", not as up or down. Hover over the switch to see the reason and end time. Sliding the switch back on ends the pause straight away.

You can also pause from the AI chat (**[[AI Assistant]]**): it suggests a card, and nothing happens until you click **Do it**.

![the "Pause monitoring" box with a Reason and an Until time filled in](images/pause-box.png)

## Quiet services

*New in v0.38.0.* For a service that drops out often and doesn't matter much (a game server, a camera that sleeps at night): open its **✎ Edit** and tick **🔕 Quiet — keep checking, but don't send instant alerts**.

- It is still **checked**, its **uptime** still counts, and down / back up still show in **Activity → Changes**, the **daily digest** and on the **[[Public Status Page]]**. Only the instant phone alerts stop.
- Never a "down" without its "back up": if a "down" alert already went out when you make it quiet, you still get the matching "back up".
- Turn quiet **off** while it's down and you get "is down" within a minute.
- Its device still alerts normally when it goes offline.
- A **🔕** shows next to the service in the list and in its panel, and **Settings → Alerts** counts quiet services in its 🔕 line.

> 👁 **View level:** the Quiet tick box is shown from Intermediate (at Basic only once a service is quiet).

## Planned maintenance

> 👁 **View level:** the 🗓 Maintenance tab is shown from Intermediate. At Basic it's hidden, unless you already use it. See **[[View Levels]]**.

*New in v0.28.0; its own tab and repeating windows since v0.38.0.* Know you'll be working on something next Sunday night? Plan it ahead, and Boltarr pauses and resumes monitoring for you.

Open **Services → 🗓 Maintenance** (a tab next to List and Topology) → **＋ Plan maintenance**, or press **🗓 Plan maintenance for this** in a device's or service's panel (the form opens on top, with it already ticked). Fill in:

- **Title**: e.g. "NAS disk upgrade". It's shown on the status page and as the pause reason.
- **Note** *(optional)*: e.g. "Files and photos are unavailable meanwhile". Also shown on the status page.
- **Starts / Ends**: in Boltarr's timezone (**Settings → General**).
- **Devices** and/or **Services**: what the work covers. Picking a device covers **all its services**. Each list has a filter box, and ticked items stay at the top.
- **Repeats** *(optional, folded)*: **Every week on** the days you tick, **Every month on day** N (31 = the month's last day in shorter months), or **Every month on the** first / second / third / fourth / last weekday — plus an optional **Until** date. The start sets the time of day and the first date; the end sets how long each run lasts. Each run lasts exactly that long, even on the nights the clocks change.

![the Plan maintenance form with a title, note, start and end, one device and one service ticked](images/maint-form.png)

**What happens:**

| When | What Boltarr does |
|---|---|
| **Before it starts** | Nothing changes yet. The status page lists it under **Upcoming maintenance**. |
| **While it runs** | Each covered service that is being monitored pauses with the title as its reason: orange **Maint**, **no alerts**, no downtime counted (see [Pause and maintenance](#pause-and-maintenance)). The covered devices' "went offline" / "back online" alerts are held. |
| **When it ends** | Monitoring comes back on by itself. A covered device that is **still offline** sends its normal "went offline" alert then. |

The tab lists **Running now**, **Repeating**, **Upcoming** and **Done** (folded):

- **Running now**: **+30 min** and **+1 h** if you're running late, **✎ Edit** (title, note and end; what it covers can't change once it has started), and **✓ Done** to end it now.
- **Repeating**: one line per series, e.g. *"Weekly backup · Every Sunday 03:00–04:00 · next: Sun 21 Dec"*. **Show the next runs** lists them with **Skip this one** (a skipped date has an **undo**) and **✎ Change**, which asks **This time only** (that run shows *(changed)*) or **Every time**. **✎ Edit (every time)** and **Delete** act on the whole series; deleting it lets a run that is happening now finish.
- **Upcoming**: one-off windows, **✎ Edit** or **Delete**.
- **Done**: stays for 14 days, then goes by itself. **Remove** takes it away sooner.

A device's or service's panel shows **🛠 Next maintenance: …** when one is planned for it.

![the Planned maintenance list with one window in progress and one planned](images/maint-list.png)

A line above the Services table shows maintenance in progress, or the next one coming up this week. Click it to open the list.

![the Services page with the "Maintenance in progress" line above the table](images/maint-banner.png)

Good to know:

- If you pause or resume a covered service **by hand** during the window, it stays the way you set it. The window won't turn it back on.
- A service that's **off** (not monitored) stays off.
- Windows start and end within a minute of their time. If Boltarr was stopped through the whole window, it simply ends when Boltarr starts again (a repeating run Boltarr missed isn't made up afterwards).
- Two windows that overlap on the same service: it stays paused until the **last** one ends (since v0.38.0).
- On the **[[Public Status Page]]** only **public** services and devices are shown. Maintenance that covers nothing public stays private.

## Host up/down & uptime (liveness)

A light background **ping sweep** (`nmap -sn`) marks every known host online/offline — the dot next to each IP. Configure it in **Settings → Monitoring → 📡 Device up/down** (**Sweep every** N minutes, default 3; **offline after** N missed sweeps, default 3).

- A host goes offline after a few missed sweeps in a row, and back online on the first reply (brief blips don't false-alarm).
- If a subnet's sweep **fails** or runs too long, that round is skipped for that subnet and nothing there changes. A broken sweep never marks a whole subnet offline.
- A host's extra IPs (aliases) are pinged too, and keep their own online/offline.
- Transitions record a change event and — for hosts in your alert scope, unless opted out — send an immediate alert. See **[[Change Tracking and Alerts]]**.
- **Host uptime:** the host panel's **Info** tab has a **Liveness** section with online/offline, 24 h / 7 days / 30 days uptime %, outages (each with **Explain**) and **↺ Reset uptime**, just like services.

## Host ↔ service correlation

Because services know their host, Boltarr connects the dots:

- Each service row shows its **host's up/down** dot next to the host IP.
- A down service whose **host is offline** gets a **"host offline"** chip — instant root cause (*"why are 8 services down? → the server's down."*).
- **Alert hold:** when a host goes offline and its **offline alert was really sent**, its services' down alerts are **held**, so you get one host alert instead of a flood. If the host alert wasn't sent (for example the host is outside your alert scope, or you opted it out), the services alert as normal — so you always hear about it. Recoveries are never held. Toggle with **Suppress service-down alerts when the host is offline** in **Settings → Alerts → ◈ Service alerts** (on by default).

The Services table refreshes these by itself (about every 20 seconds) while it's open.

## Public status page

Turn on the **Public** switch (table) or **Public status page → show publicly** (panel) to show a service on an external status page, with an optional **Public name**. Hosts can be made public too. See **[[Public Status Page]]**.
