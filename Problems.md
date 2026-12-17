# Problems — what Boltarr couldn't do

**Activity → Problems** lists the things Boltarr tried to do for you and couldn't, so you don't have to dig through the Docker log. *(v0.37.0)*

Examples: an alert that couldn't be sent (ntfy or Telegram), the public status page that isn't being updated, an online check of a subnet that failed, a scan that failed or finished with problems, the AI not answering, a restore that failed, or a part of a page that didn't load.

> Network facts — a device going offline, a service going down — are **not** problems. They're in **Activity → Changes** (see **[[Change Tracking and Alerts]]**).

## Reading the list

Problems are in two groups:

- **Needs attention**
  - **⚠ Still failing · last tried 3 min ago** — something Boltarr keeps retrying (alert sending, the status page, online checks, scans).
  - **Happened 3× · clears after a quiet day** — a one-time kind (an AI error, a page that didn't load).
- **Fixed recently**
  - **✓ Fixed itself** *time* — it worked again.
  - **○ Not seen since** *time* — it stopped happening (a quiet day for one-time kinds, a quiet week for anything).
  - **○ No longer applies** — you switched that channel off, or removed that subnet or schedule.

Repeats don't add rows: a problem shows how many times it happened, first and last time. Fixed ones are kept for 30 days.

## Take me there

Each open problem has a button to where you can fix it, for example **Check ntfy settings →** (opens **Settings → Alerts** at the ntfy card), **Check status page settings**, **Check AI settings**, **Open this subnet**, **Open this scan in the Scan log** (it opens that run with its list of devices that couldn’t be scanned). Press the browser's **Back** button to return to the list.

## Hide

**Hide until it happens again** takes a problem off the list (an **Undo** shows for a few seconds). If it happens again, it comes back.

**Alert-sending problems can't be hidden** (ⓘ *Why can't I hide this?*): they may mean your phone won't hear about outages, and "happens again" would only come with the next alert, maybe days later. They clear themselves as soon as an alert goes through. To make one go away, fix the settings, or switch that channel off in **Settings → Alerts** if you don't use it.

## The warning at the top

While alerts can't be sent, a line shows at the top of every page:

- **Amber** — *"⚠ ntfy alerts aren't being sent — Telegram still works."* (one channel fails, another still works)
- **Red** — *"⚠ Alerts aren't being sent — your phone won't hear about outages until this is fixed."* (nothing gets through)

It has **Check … settings →**, **See Problems**, and **×**. On a phone you can also **swipe it right or flick it up**: the same as ×. The × hides it for this visit; it comes back as soon as anything changes (amber turns red, another channel fails, or it was fixed and broke again), after an hour if it's still failing, or when you reload. The count on **Activity** stays meanwhile.

**📲 Send test** in Settings never changes Problems — a test with settings you haven't saved yet can't raise or clear the warning.

## Copy for a bug report

**Copy for a bug report** (on a problem, or **Copy a report of recent problems**) shows the text first, and you can edit it. It has Boltarr's version, the platform, your browser and the problem(s) with times — and, for failures seen in the browser, the last few messages that popped up just before.

- Your **addresses, MACs and device names are replaced** (IP-1, MAC-1, host-1…), including short IPv6 addresses (`fe80::…`, `2001:db8::5`) and Cisco-style MACs (`0011.2233.4455`), unless you tick **Include my real addresses and device names**.
- Tokens, passwords and your ntfy topic are always removed.
- Nothing is sent anywhere. After **Copy**, **Open a new issue on GitHub** opens a new issue with a short title — paste the text in yourself.

## Good to know

- The count on **Activity** (side menu and phone bar) is the number of open problems you can act on. Failures seen only in your browser are listed but not counted.
- The list and the warning refresh once a minute while the Boltarr tab is visible.
- Problems describe this install: a restore keeps today's problems, not the backup's.
- Each problem is also still written to the Docker log, as before.
