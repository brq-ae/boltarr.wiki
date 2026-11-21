# Notifications (ntfy)

Boltarr sends alerts to your phone via [ntfy](https://ntfy.sh) — a simple pub/sub push service (use the public server or self-host).

## Setup

**Settings → Alerts → 📱 Where alerts go (ntfy):**

1. **Enabled** — turn it on.
2. **Server** — `https://ntfy.sh` or your self-hosted URL.
3. **Topic** — a unique, hard-to-guess topic name, e.g. `my-boltarr-alerts` plus some random characters (anyone who knows it can read your alerts on the public server).
4. **Access token** — only if your ntfy server requires a login.
5. **📲 Send test** — sends *"Test notification — your Boltarr alerts are working."* and shows the result next to the button.

Then **subscribe to your topic** in the ntfy mobile/desktop app to receive alerts.

**Changing the server?** A saved token is hidden and is **not** sent to a new server address on its own. Type the token again, or tick **Send my saved ntfy token to this new address**. This stops a typo or a changed address from leaking your token.

![Settings → Alerts → 📱 Where alerts go (ntfy) with example values (server https://ntfy.sh, topic my-boltarr-alerts) and Send test](images/settings-notifications.png)

## Global alert behavior

Also under Notifications:

- **Probe each service every** N seconds — how often monitored services are checked (15–600, default 60). See **[[Services and Monitoring]]**.
- **Alert after service down for** N minutes — grace period before a service-down alert fires (default 5, `0` = immediate). Avoids alerting on brief blips.
- **Suppress service-down alerts when the host is offline** *(on by default)* — if a host goes down and its offline alert was sent, you get that one alert instead of a flood of alerts for every service on it. If the host alert wasn't sent (e.g. the host is outside your alert scope), its services alert as normal.
- **Quiet hours (mute alerts)** from HH:MM to HH:MM — in your local **[[Configuration|timezone]]**; windows can cross midnight (e.g. 23:00 → 06:00). See below.

## Quiet hours

**Scans and monitoring still run during quiet hours — only the *alerts* are held.** Nothing is lost:

- **Service down** — not sent during the window. If the service is still down when quiet hours end, the alert goes out then.
- **Service recovered** (after a down alert you already got) — kept and sent in the summary.
- **Host offline / online** — kept and sent in the summary.
- **Scan summaries** — skipped; those changes still go into the next daily digest.

When quiet hours end, everything kept is sent as **one message**, titled *"While quiet hours were on (N)"*, with the time of each event.

The daily digest is sent at its own time and is not held by quiet hours, so pick a digest time you're happy to be woken by (or one outside the window).

## When ntfy can't be reached

An alert only counts as sent once ntfy accepts it. If ntfy is down or the network is out:

- A **service-down** alert is tried again on the next check round.
- **Recoveries** and **host offline/online** alerts are kept and sent later as one message, titled *"Alerts that couldn't be sent earlier (N)"*.
- The **daily digest** is retried every minute for the rest of the day.

**Settings → Alerts → 📱 Where alerts go (ntfy)** shows the result under **📲 Send test**:

- **Last send OK** *time* — all good.
- **Last send failed** *time*: *the error* — in red, with ntfy's own words (wrong topic, login needed, server unreachable…).
- **N alerts waiting to be sent** — alerts kept for later (quiet hours or failed sends).

Nothing is kept while notifications are turned **off** — there would be nowhere to send it.

## What can notify you

- **Service monitor** — down + recovery (**[[Services and Monitoring]]**).
- **Host liveness** — a host going offline/online (immediate), for hosts in your alert scope (**[[Change Tracking and Alerts]]**).
- **Change alerts** — new hosts, port/MAC/hostname changes, as per-scan summaries (**[[Change Tracking and Alerts]]**).
- **Daily digest** — the last 24 hours of changes, service outages and DHCP warnings, optionally with an AI summary (**[[Change Tracking and Alerts]]**).

You can also set the ntfy server, topic and token with environment variables (`NTFY_ENABLED`, `NTFY_SERVER`, `NTFY_TOPIC`, `NTFY_TOKEN`) — see **[[Configuration]]**.

> **Not getting alerts?** Check Enabled + topic subscribed, the **Last send** line, quiet hours, and the change-alert **scope** (static/dynamic/all). See **[[Troubleshooting]]**.
