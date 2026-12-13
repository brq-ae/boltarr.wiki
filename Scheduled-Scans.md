# Scheduled Scans

![Boltarr scan schedules](https://github.com/user-attachments/assets/7fb34011-4b63-40d1-bb96-8dc161601153)

*Each schedule shows its target, profile, timing window, last run and a next-run countdown.*


**Scans → Schedules** runs scans for you automatically. Findings flow straight into **[[Change Tracking and Alerts]]**, so a schedule keeps your map current and pings you when something changes.

Create as many schedules as you like — for example a light hourly sweep plus a heavy nightly deep scan. Click **＋ New schedule** to start.

## What a schedule has

> 👁 **View level:** Scans → Schedules is shown from Intermediate. At Basic it's hidden, unless you already use it. See **[[View Levels]]**.

- **Name** — for example "Nightly deep scan". It shows as a **⏱** badge on the runs in the Scan Log.
- **Subnet** — **All subnets** or one specific subnet.
- **Hosts** — which addresses in it:
  - **Whole range — all IPs (finds new devices)** — scans the full CIDR. The *only* choice that discovers brand-new devices.
  - **Static only / Dynamic only / Unknown only (known hosts)** — re-scans just the hosts Boltarr already knows in that class. Faster and targeted, but it won't find new devices. (Static and dynamic come from the subnet's DHCP pool — see **[[Subnets and IP History]]**.)
- **Profile** — any scan profile, built-in or custom (see **[[Scanning]]**). For example nightly = Full, hourly = Quick. The profile also sets the **time limit per host**.
- **When** — one of:
  - **Every N hours** — optionally **Starting at** a clock time. Leave it blank to count from now. With a time, runs line up with the clock: "every 6 hours from 03:00" runs at 03:00, 09:00, 15:00 and 21:00. This works best with hours that divide 24 (2/3/4/6/8/12).
  - **On chosen days** — tick the **Days** and set **At time**, for example Mon–Fri at 02:00.
- **Active window** *(optional)* — "only run between HH:MM and HH:MM". Outside it, a due run is skipped until the window opens again. It works across midnight (for example 22:00–06:00). Great for keeping hourly sweeps to daytime, so nothing light runs during a nightly deep scan. It only affects automatic runs — **Run now** and liveness ignore it.
- **Enabled** — untick to pause the schedule without deleting it.
- **🔕 Silent: record changes, send no alert** — the scan runs and records changes as usual, but sends no ntfy alert. Its changes still show in **Activity → Changes** and in the daily digest. This also applies to **Run now**.

![the New schedule dialog filled in for a nightly Full scan, with an active window and the Silent box visible](images/schedule-new.png)

## Reading a schedule

Each row shows an **enable/disable** switch, the target, profile and timing, the **last run**, and the **next run** (date and time plus a countdown, for example "Nov 16, 03:00 AM · in 6h"). A 🔕 marks a silent schedule. On the right are **▶ Run now**, **✎** (edit) and **✕** (delete).

- **Times use your timezone** from **Settings → General → 🌍 Timezone** — so "03:00" means 3 AM where you are (for example Europe/London). If no timezone is set, Boltarr uses the server's clock.
- A schedule whose window can never contain its run time shows **"never — active window excludes all run times"** instead of running at the wrong time.

## When scans overlap

Boltarr runs **one scan at a time**:

- If a schedule comes due while **another** scan is running, it **waits in a queue** (shown as **waiting** in the Scan Log) and starts by itself as soon as that scan finishes.
- If a scan of the **same subnet** is already running or waiting, the new run is **skipped** and logged in the Scan Log with the reason "scan already running". This stops the same subnet from piling up.
- A static/dynamic/unknown-only schedule with no matching hosts is skipped with "no static hosts to scan" (or dynamic/unknown).

## Clock changes and missed runs

- **Daylight saving:** fixed times keep their local time when the clocks change. A 03:00 scan still runs at 03:00 after the change. If a time doesn't exist that night (the clocks jump past it), the scan runs at the first real minute after it.
- **Missed runs:** Boltarr checks schedules once a minute. If a run was missed (for example Boltarr was restarted at that moment), it's caught up once when Boltarr is back (only the latest missed run, and for **On chosen days** only on the same day). With an active window, a missed run is only caught up while the window is open or within 5 minutes of its time, so a late run never lands outside the window.

## Tips

- Pair a **whole-range Quick** hourly schedule (catch new arrivals cheaply) with a **static-only Full** nightly (deep-scan your servers).
- Overnight scans still run at 3 AM. If you have **quiet hours** set, their *alerts* are held for later — the scan itself always runs. See **[[Notifications]]**.
- Use **🔕 Silent** for noisy scans of guest or IoT networks, and keep their changes for the daily digest.
