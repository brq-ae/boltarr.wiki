# Notifications (ntfy and Telegram)

Boltarr sends alerts to your phone via [ntfy](https://ntfy.sh) (a simple push service: use the public server or self-host), **[Telegram](#telegram)**, or both. Every alert goes to each one that's on.

## ntfy

**Settings → Alerts → 📱 Where alerts go (ntfy):**

1. **Enabled** — turn it on.
2. **Server** — `https://ntfy.sh` or your self-hosted URL.
3. **Topic** — a long, random topic name, e.g. `boltarr-k3x9q7m2v8`. On the public ntfy.sh server **the topic name is the only secret**: anyone who guesses it can read your alerts, and a name like `boltarr-alerts` is guessed in seconds.
4. **Access token** — only if your ntfy server requires a login.
5. **📲 Send test** — sends *"Test notification — your Boltarr alerts are working."* and shows the result next to the button.

Then **subscribe to your topic** in the ntfy mobile/desktop app to receive alerts.

**Changing the server?** A saved token is hidden and is **not** sent to a new server address on its own. Type the token again, or tick **Send my saved ntfy token to this new address**. This stops a typo or a changed address from leaking your token.

![Settings → Alerts → 📱 Where alerts go (ntfy) with example values (server https://ntfy.sh, topic my-boltarr-alerts) and Send test](images/settings-notifications.png)

## Telegram

The same alerts as ntfy, sent to a Telegram chat by **your own bot**. Boltarr only sends; it never reads your chat (except once, when you press **Find my chat ID**).

**Settings → Alerts → ✈️ Where alerts go (Telegram):**

1. In Telegram, open **@BotFather** → send `/newbot` → give it a name, then a username ending in `bot`. BotFather replies with a **bot token** (looks like `123456789:ABC…`). Copy it.
2. Open your new bot and press **Start** (or send it any message).
3. In Boltarr, paste the token into **Bot token**.
4. Press **🔎 Find my chat ID**. Boltarr fills in the chat ID and says whose chat it found. *"No messages yet"* means step 2 hasn't happened yet: message the bot, then press it again.
5. Press **📲 Send test**. A ✅ test message should arrive in Telegram.
6. Tick **Enabled** and press **Save**.

Alerts look like ntfy's: an emoji and a bold title, then the details.

**Alerts in a group:** add the bot to the group, then press **Find my chat ID** within a day (the group's ID starts with `-`). Everyone in the group sees every alert.

> [!WARNING]
> **Privacy.** Alerts sent to Telegram pass through Telegram's servers and are **not end-to-end encrypted** (Telegram only encrypts "Secret Chats" end to end, and bots can't use them). Telegram can read your alerts and keeps them until you delete them. They contain device names, IP addresses and MACs, what went down and when, and, if those alerts are on, open ports. For alerts that never leave your network, use **self-hosted ntfy**.

**Keep it safe:**

- **The bot token is the key to your bot.** It can't be guessed (Telegram makes it, about 10⁶³ possibilities), but it can leak. Never paste it in a forum post, an issue or a screenshot. Boltarr hides it once saved and keeps it out of its logs and error messages.
- **If it leaks:** in **@BotFather** send `/revoke`, pick your bot, and paste the new token into Boltarr. The old one stops working at once. Someone with your token could send you fake messages that look like Boltarr's, but they can't make Boltarr do anything.
- **Lock-screen previews** show alerts to anyone who sees your phone. Telegram can hide them: *Settings → Notifications and Sounds*.
- **Backups** include the token, like your other settings. Give a backup a password if it leaves your machine.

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

## When an alert can't be sent

An alert counts as sent once **ntfy or Telegram** accepts it. If every channel you use is down, or the network is out:

- A **service-down** alert is tried again on the next check round.
- **Recoveries** and **host offline/online** alerts are kept and sent later as one message, titled *"Alerts that couldn't be sent earlier (N)"*.
- The **daily digest** is retried every minute for the rest of the day.

A channel that failed is skipped for 30 seconds, so a dead server can't slow every alert down; the other channel still sends.

**Settings → Alerts → 📱 Where alerts go (ntfy)** and **✈️ … (Telegram)** each show their own result under **📲 Send test**:

- **Last send OK** *time* — all good.
- **Last send failed** *time*: *the error* — in red, in ntfy's or Telegram's own words (wrong topic, login needed, wrong bot token, chat not found…).
- **N alerts waiting to be sent** — alerts kept for later (quiet hours or failed sends).

Nothing is kept while notifications are turned **off** — there would be nowhere to send it.

When a channel can't send, Boltarr also shows a warning at the top of every page (amber if another channel still works, red if nothing gets through) and lists it in **Activity → Problems**, with a **Check … settings →** button. It clears itself when an alert goes through. See **[[Problems]]**.

## What can notify you

- **Service monitor** — down + recovery (**[[Services and Monitoring]]**).
- **Host liveness** — a host going offline/online (immediate), for hosts in your alert scope (**[[Change Tracking and Alerts]]**).
- **Change alerts** — new hosts, port/MAC/hostname changes, as per-scan summaries (**[[Change Tracking and Alerts]]**).
- **Daily digest** — the last 24 hours of changes, service outages and DHCP warnings, optionally with an AI summary (**[[Change Tracking and Alerts]]**).

You can also set ntfy and Telegram with environment variables (`NTFY_ENABLED`, `NTFY_SERVER`, `NTFY_TOPIC`, `NTFY_TOKEN`, `TELEGRAM_ENABLED`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`) — see **[[Configuration]]**.

> **Not getting alerts?** Check Enabled + topic subscribed (ntfy) or bot started (Telegram), the **Last send** line, quiet hours, and the change-alert **scope** (static/dynamic/all). See **[[Troubleshooting]]**.
