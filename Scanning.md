# Scanning

![Boltarr scan history](https://github.com/user-attachments/assets/1054db17-8d73-4c23-97e5-d43ae6f02c75)

*Scan Log: completed runs alongside skipped ones, each with the reason it was skipped.*


Boltarr uses **nmap** to find the devices on your network and the ports they have open. Every scan updates the host list, the map and the change feed.

The **Scans** page has three sub-tabs: **Run · Schedules · Scan Log**. What scans find changed is in **Activity → Changes** (see **[[Change Tracking and Alerts]]**); a scan that failed is also listed in **Activity → Problems** (see **[[Problems]]**).

> **Quick start:** on the **Subnets** page, every subnet has a **▶ Scan** button. It runs a scan with the standard settings (top 1000 ports, service + version, OS detection). Use **Scans → Run** when you want to choose the options yourself.

## How a scan works

A scan runs in two steps:

1. **Discovery** — a quick ping sweep of the whole range to see which addresses answer.
2. **Detail scan** — each device that answered is scanned one by one for open ports (and services and OS, if you asked for them).

While it runs, the **Scan Log** shows "discovering…", then "scanning N%" (the share of devices done) and a running timer.

## Run — the nmap builder

> 👁 **View level:** At Simple, Run shows only Target and Profile. Ports, Options and Timing show from Homelab. Time limit per host, NSE scripts, the Command preview and ＋ Save as profile are Full only. See **[[View Levels]]**.

Build a scan from options. A live **Command preview** shows exactly the nmap command that will run.

- **Target** — the subnet to scan.
- **Profile** — a saved set of options (see below). Picking one fills in the fields.
- **Ports:**
  - **None — discovery only** (`-sn`): who's online, no port scan. Fast.
  - **Top 1000 (default)** — nmap's 1000 most common ports.
  - **Top N…** — the N most common ports.
  - **All 65,535** (`-p-`). Thorough, slow.
  - **Custom range…** — for example `22,80,443,8000-8100`.
- **Options:**
  - **Service+version (`-sV`)** — find out what's running on each open port.
  - **OS detection (`-O`)** — guess the operating system.
  - **Skip discovery (`-Pn`)** — don't ping first; every address gets the port scan. Use it for devices that ignore ping. It's much slower, so Boltarr refuses it on ranges bigger than 4,096 addresses.
  - **UDP (`-sU`)** — also scan UDP ports (slower).
- **Timing** — how fast nmap goes: **T0 — paranoid** (slowest) · **T1 — sneaky** · **T2 — polite** (gentle) · **T3 — normal** · **T4 — aggressive (default)** · **T5 — insane** (fastest). The slow speeds T0–T2 work again since v0.27.0; before that nmap refused them and the scan showed as "cancelled".
- **Time limit per host** *(minutes; 0 = no limit, default 15)* — a scan works in three rounds, so a slow device never holds up the rest:
  1. **every device gets 3 minutes** (a typical device takes about 25 seconds);
  2. **at the end, the ones that ran out get this time limit**;
  3. **the ones still not done get a quick ports-only look** (no version or OS detection): their open ports are saved and the software versions found earlier are kept. The Scan Log says *"took longer than … for the full look — its ports were updated with a quick look"*.

  Only if even the quick look runs out of time are a device's ports **left as they were**, so a slow device never shows as "all ports closed". With a limit of 3 minutes or less, round 2 is skipped. A schedule uses the limit of the profile it runs.
- **NSE scripts** *(optional)* — nmap script names, for example `snmp-info,http-title,ssl-cert`.

Click **▶ Run scan**. Boltarr switches to the **Scan Log** so you can watch it.

Every option is checked before it reaches nmap. A value nmap wouldn't accept (or that could sneak in extra nmap options) is refused with a message naming the setting.

![Scans → Run with the Standard profile picked, showing the Time limit per host field and the Command preview](images/scans-run.png)

## One scan at a time

Boltarr runs **one scan at a time**, so scans never fight over the network or overwrite each other's results.

- If you start a scan by hand while another one is running, Boltarr tells you: *"A scan is already running — wait for it to finish (or stop it), then try again."*
- A **scheduled** scan that comes due while another scan is running **waits in a queue**. It shows as **waiting** in the Scan Log ("waiting for the scan before it to finish") and starts by itself when the one before it ends. Click **■** on it if you don't want it to run.
- **Probes** of a single host (see below) can run alongside a scan.

![Scan Log with one scan running (progress bar) and a scheduled scan below it marked "waiting"](images/scan-log-running.png)

## Scan profiles

Profiles are saved sets of options. You use them for manual scans, single-host probes and scheduled scans. Built-ins:

| Profile | What it does |
|---|---|
| **Quick** | Discovery only (`-sn`) — fills the host list fast |
| **Standard** | Top 1000 ports + version + OS — a solid default |
| **Full** | All ports + version + OS |

Set the builder up the way you like and click **＋ Save as profile** to create your own (for example "UDP + SNMP" or "top-200 fast"). Custom profiles show as **·custom** in the list, and a **✕** next to the list deletes the selected one. Built-ins can't be changed or deleted. To change a custom profile, save a new one and delete the old one.

## Scan Log

Every scan and probe is listed with:

- **Live progress** while it runs (discovering → scanning %, elapsed timer).
- When it started, how many hosts it found, and **how long it took**.
- A badge for what started it: **scan**, **probe**, or **⏱ schedule name** for scheduled runs.
- Its status:
  - **completed** — all went well.
  - **completed with problems** — the scan finished, but some devices couldn't be scanned (for example they hit the time limit). Open **⚠ N hosts couldn't be scanned** to see which ones and why. Those devices keep the ports they had before.
  - **error** — the scan failed. The reason is shown in red, in **nmap's own words** (for example a bad option or a permission problem).
  - **cancelled** — you stopped it.
  - **skipped** — a scheduled run that didn't happen, with the reason (for example "scan already running" or "no static hosts to scan").
  - **waiting** — queued behind another scan.

Use **■** to stop a running or waiting scan. A running scan can't be deleted — stop it first. Tick rows (or **Select all**) and click **Delete selected** to clear old runs in bulk.

**Old runs are cleaned up by themselves:** Boltarr keeps scan history for **90 days**, and **skipped** runs for **7 days**. This only removes the log entries; your hosts, ports and change history stay.

![Scan Log showing a "completed with problems" run with the ⚠ list opened, and an "error" run with nmap's message in red](images/scan-log-problems.png)

## Probing a single host

> 👁 **View level:** ⟳ Probe is shown from Homelab. At Simple it's hidden, unless you already use it. See **[[View Levels]]**.

Open a host's panel, pick a profile next to **⟳ Probe**, and click it. Boltarr re-scans just that one device — handy to refresh its open ports or pick up a MAC address. A probe always scans ports, so the discovery-only **Quick** profile isn't offered there.

The probe has its own progress bar and **Stop** button, and it shows in the Scan Log like a scan. If the device takes longer than the profile's time limit, the probe stops and nothing is changed.

## What a scan changes (and what it leaves alone)

- **Names you set stay.** If you typed a hostname, vendor or OS yourself (or set it with an AI card), scans don't overwrite it. Boltarr still remembers what the network reports, and shows it on hover. See **[[Hosts]]**.
- **The MAC address** always comes from the scan.
- **Hosts with two addresses** (merged hosts): each address keeps its own ports, so they no longer flip between open and closed on every scan.
- **Port closed** is only recorded for ports the scan actually covered, so a quick scan never "closes" ports that a deeper scan found.

## Next

➡ **[[Scheduled Scans]]** — let Boltarr scan on a schedule. Scan results also feed **[[Change Tracking and Alerts]]**.
