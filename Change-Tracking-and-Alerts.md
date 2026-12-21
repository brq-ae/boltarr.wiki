# Change Tracking & Alerts

![Boltarr change feed](https://github.com/user-attachments/assets/82380e08-14a3-4521-a965-10a250699a29)

*The change feed — new hosts, opened/closed ports, MAC and hostname changes, and up/down transitions.*


Boltarr compares every scan with the last known state, records what changed, and can notify you. Two stages: **record** → **alert**.

> Everything is always recorded to the Changes feed; **alerts are the subset that push to ntfy**.

## Tracking — what gets recorded

**Settings → Monitoring → 🔔 Changes history** controls which change types are logged:

- **New host** · **Port opened** · **Port closed** · **MAC changed** · **Hostname changed** · **Host offline** · **Host online**
  - *MAC changed* also covers (v0.34.0): **Also answers as …** (a device answering with a MAC Boltarr hadn't seen for it) and **Possible IP conflict** (two real network cards answering at once — see **[[Device Names and MACs]]**).
- **Keep history for** N days (default 90).

See them in **Activity → Changes** (whole-network feed; click a row to jump to that host, **Clear all** empties it) or a host's **Changes** tab. *(Before v0.37.0 this was Scans → Changes.)*

- The feed also shows when a **monitored service went down or came back up** (from **[[Services and Monitoring]]**; only real changes between up and down — not paused or "not set up"). Since v0.39.1 an outage that's over is **one row**: *Service Plex was down 12m (14:02–14:14)*. One that's still going says *went down — still down*. Since v0.41.0 the same goes for devices (*Was offline for 4m (09:10–09:14)*) and, with the [internet check](Home-Screen#internet-check) on, the internet (*The internet was down 14m*). Service history is kept as long as the Changes history.
- **All · Devices · Services** above the feed shows everything, only device changes, or only service up/down.
- The other tab, **Activity → Problems**, lists what Boltarr *couldn't* do (an alert that couldn't be sent, a failed scan…) — see **[[Problems]]**.

A few rules keep the feed honest:

- **Port closed** is only recorded for ports a scan actually covered, so a shallow scan never false-flags a deeper scan's ports.
- A host that **timed out** in a scan (the scan shows **completed with problems**) keeps its ports as they were. It is not counted as "all ports closed".
- A **brand-new device** gets one "new device" event that lists its open ports, instead of one "port opened" event per port.
- **Hostname changed** means the name the *network* reports changed. A name you typed yourself (or set with an AI card) is never overwritten by a scan, and doesn't trigger this.
- A host's second address (alias) keeps its own ports, so they don't flip between open and closed on every scan.
- **Host offline / online** come from the liveness sweep (see **[[Services and Monitoring]]**). A failed sweep changes nothing, so it can't fill the feed with false "offline" events.

## Alerts — what pushes to ntfy

**Settings → Alerts → 🔔 Device & network alerts** turns recorded changes into notifications:

- **Alert for** — scope by classification: **Static hosts only** (default) / **Dynamic hosts only** / **All hosts (static + dynamic)**. Unknown-classified hosts *never* alert. (So "Static only" pings you about your fixed-IP gear but not roaming phones.) A host is static or dynamic from its subnet's DHCP range, or from **Classification** in its **Edit** dialog — see **[[Subnets and IP History]]**.
- **New devices, per network** — under the per-type toggles, each network can choose which **new** devices alert: *Use the general setting* (default), *Static hosts only*, *Dynamic hosts only*, *Every new device* or *Never* (e.g. Guest Wi-Fi). It only decides **New host** alerts; offline, port and MAC alerts always follow **Alert for**. *Every new device* also covers a network with no DHCP range set (where addresses are "unknown" and would otherwise never alert). When networks overlap, the smallest one that holds the address decides.
- **"New host" means a device seen for the first time.** A known MAC address, or a known network name, turning up on a new address is the same device moving — no alert. See **[[Device Names and MACs]]**.
- **Per-type toggles** — choose which change types push. Defaults: New host, Port opened, Host offline and Host online on; Port closed, MAC changed and Hostname changed off.
- **MAC changed** also sends *Also answers as …* and *Possible IP conflict* (both off unless you tick it).
- **Router answered by another device's network card** — *on by default*, for every scope. Your router's (or gateway's / firewall's) address starts answering with the network card of another device: what someone pretending to be your router looks like. It needs the device type set to router, gateway or firewall.
- **API key being refused** — *on by default*. A valid API key was refused 3 times in a row, so the app using it isn't getting data. See **[[API Keys]]**.
- **Attach device MAC to alerts (offline/online, scan summary, digest)** — handy for spotting a **roaming device** that keeps its MAC while its IP hops between access points.
- **Include alias IPs in offline/online alerts** — a host's extra IPs are pinged on their own. Untick to keep their offline/online in the feed without sending alerts.

### How alerts are delivered

- **Host offline / online** — sent **straight away**, one message per change (offline is high priority). During quiet hours they are collected and sent as **one summary** when quiet hours end.
- **Summary after each scan** — one grouped message per scan, e.g. *"3 network changes — “Nightly” schedule, static devices in Home LAN"*, listing only what changed, with before → after for names and MACs (e.g. *"🏷️ 1 hostname change: 192.168.1.9: pc-typo → pc-office"*). Scans from a **🔕 Silent** schedule send no summary (see **[[Scheduled Scans]]**); during quiet hours the summary is skipped too. Either way the changes stay in the feed and go into the next daily digest.
- **Daily digest at** HH:MM (default 08:00) — a roundup of the last 24 hours. See below.

Per-host opt-outs live in the host's **Edit** dialog: **Don't alert on MAC change for this host** and **Don't tell me when this device is away**. All alerts follow **quiet hours** — see **[[Notifications]]**.

## Daily digest

One message a day, at the time you set. It has up to three sections:

- **Network changes** — the alert-worthy changes from the last 24 hours, grouped per device with ×N counts. A device that kept going offline and online is rolled into one **Flapping** line.
- **Services** — monitored services that were down in the last 24 hours, or are down now. Untick **Include service outages** to leave this out.
- **DHCP warnings** — new warnings, such as a static host inside the DHCP pool, an important device on a pool address, or a pool that is almost full. Each warning is sent once (and again only if it clears and comes back). See **[[Subnets and IP History]]**.

If there's nothing to report, no digest is sent. If ntfy can't be reached, Boltarr keeps trying every minute for the rest of the day.

**AI summary.** Tick **Add a short AI summary to the digest** to put 2–3 plain sentences at the top, written by your AI server (**[[AI Assistant]]**). Pick the model next to it (empty = the default model from **Settings → AI**). If the AI doesn't answer within 60 seconds, the digest is sent without it. It's off by default.

**Preview digest** shows what the digest would say right now, using what's on screen. Nothing is sent and nothing is marked as reported. **Past digests** below it lists earlier digests that had an AI summary.

![Settings → Alerts → 🔔 Device & network alerts with the digest options and an open "Preview digest" box](images/settings-changes-digest.png)

## Typical setup

- Keep **all** change types recorded (so the feed is complete).
- Alerts: **Static** scope, with New host + Port opened + Offline/online on; Port closed and Hostname changed off (noisier). Summary after each scan for real-time, plus the daily digest as a safety net.
- Make noisy nightly scans **🔕 Silent** — their findings still arrive in the morning digest.

Needs **[[Notifications]]** configured for the push part.
