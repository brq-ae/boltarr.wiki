# Configuration

![Settings → General with the Timezone and View level cards](images/settings-overview.png)

*Settings is a page with tabs along the top, like the other pages.*

Almost everything is set from **⚙ Settings** (bottom of the side menu). Boltarr stores it in **`data/config.yaml`**. In Docker, environment variables can override the file. That's handy for AI setup.

- **Where things live:** the database is `data/boltarr.db`, the settings are `data/config.yaml`. Keep the `./data` volume.
- **Precedence:** environment variables **override** `config.yaml` when they are set.
- **Saving:** change anything and a bar appears at the bottom: **You have unsaved changes**, with **Undo** and **Save**. Save keeps you on the page. Everything is saved together, all or nothing: if one value is refused, nothing is saved and you see why. Leave Settings with unsaved changes and Boltarr asks first.
- **Saved straight away (no Save):** the view level, and the buttons on the Data tab (backup, restore, resets).

## The Settings tabs

| Tab | Cards | More |
|---|---|---|
| **General** | 🌍 Timezone, 👁 View level, 🚪 Start page (which page this browser opens on), 👋 Welcome (show the welcome window again) | below, **[[View Levels]]**, **[[Home Screen]]**, **[[First Scan]]** |
| **Alerts** | 📱 Where alerts go (ntfy), ✈️ Where alerts go (Telegram), ◈ Service alerts (alert after N minutes down, hold when the host is offline), 🔔 Device & network alerts (what alerts, scan summary, daily digest), 🌙 Quiet hours | **[[Notifications]]**, **[[Change Tracking and Alerts]]** |
| **Monitoring** | 🌐 Internet check (off by default; how often; public addresses), ◈ Service checks (how often), 📡 Device up/down (liveness), 🔔 Changes history (what's recorded), 🕓 IP History | **[[Home Screen]]**, **[[Services and Monitoring]]**, **[[Subnets and IP History]]** |
| **Status page** | 🌐 Public status page (push URL, token, "Status unknown" time), 🎨 Look, 📣 Notices, 👁 What visitors see | **[[Public Status Page]]** |
| **AI** | 🤖 AI server (provider, model, timeouts, Context, Test AI), 🗂 AI history | **[[AI Assistant]]** |
| **Login & Security** | 🔒 Login (and the login service in front), 🛡 Allowed dashboards, 🛡 Strict mode | **[[Login and Security]]** |
| **Data** | ⬇ Backup, ⬆ Restore, ⚠ Danger zone (reset all uptime, factory reset) | **[[Backup and Restore]]** |

At **Basic** and **Intermediate**, some cards and fields are hidden or sit in a **More options** fold (for example IP History, Allowed dashboards, Strict mode and the Danger zone are Advanced only). Pick **Advanced** to see them all, or search for them. See **[[View Levels]]**.

### Timezone

**Settings → General → 🌍 Timezone** takes an IANA name like `Europe/London` or `UTC`. It drives schedule times, quiet hours, the daily digest, and how every time is shown (scan lists, schedules, the chat). Left empty, Boltarr uses the server's own clock, which is UTC in most containers. Then the AI also says its times are UTC.

---

## Sample `config.yaml`

You normally don't edit this by hand: the UI writes it. Here is the structure with the main options and their defaults, using example values:

```yaml
# General
general:
  timezone: "Europe/London"    # IANA name, e.g. "UTC". Empty = the server's clock.

# AI assistant (optional — leave provider: none to turn it off)
llm:
  provider: none               # none | ollama | openai | anthropic
  base_url: ""                 # ollama: http://192.168.1.50:11434 · openai-compatible: https://api.openai.com/v1
  api_key: ""                  # openai-compatible / anthropic only
  model: ""                    # e.g. llama3.1:8b
  timeout: 120                 # seconds, normal requests
  long_timeout: 600            # seconds, long jobs (Analyze Network)
  num_ctx: 8192                # Ollama only: context window in tokens. 0 = Ollama's default.

# AI history (saved AI results and the AI actions record)
ai_history:
  enabled: true
  keep_per_item: 10            # newest N per host / outage / network / digest
  keep_days: 90                # 0 = no time limit

# Notifications via ntfy (https://ntfy.sh or self-hosted)
notifications:
  enabled: false
  server: "https://ntfy.sh"    # your ntfy server
  topic: "pick-a-long-random-topic"
  token: ""                    # optional access token, if your ntfy needs a login

# Telegram alerts: the same alerts, sent by your own bot (see Notifications)
telegram:
  enabled: false
  token: ""                    # bot token from @BotFather (keep it secret)
  chat_id: ""                  # your chat with the bot (Settings → Find my chat ID)

# Service monitor + alert timing
monitoring:
  check_seconds: 60            # probe each monitored service every N seconds (15–600)
  alert_after_minutes: 5       # how long a service must be down before an alert (0 = immediately)
  quiet_enabled: false         # hold alerts during a window (local time)
  quiet_start: "22:00"
  quiet_end: "07:00"
  suppress_when_host_down: true  # host offline: one host alert instead of one per service

# Public status page push (one-way, over your LAN)
statuspage:
  enabled: false
  url: "http://192.168.1.20:12102"   # the separate status app
  token: ""                           # shared secret (also set in the status app's .env)
  stale_minutes: 5                    # page shows "Status unknown" after N minutes without an update

# Internet check (off by default): briefly connects to these PUBLIC addresses — nothing is sent
internet_check:
  enabled: false
  interval_minutes: 1          # 1, 5, 15 or 60
  targets: "1.1.1.1, 9.9.9.9"  # up to 3, public IP addresses only (no names)

# Host liveness (the ping tier)
liveness:
  enabled: true
  interval_minutes: 3          # how often to sweep
  offline_after: 3             # missed sweeps in a row before a host is "offline"

# IP History (Hosts → IP History)
ip_history:
  stale_days: 30               # unseen this long = stale (probably free)
  gone_days: 60                # unseen this long = gone (safe to reuse)

# Change tracking — what each scan records to the Changes feed
change_tracking:
  enabled: true
  host_new: true
  port_opened: true
  port_closed: true
  mac_changed: true
  hostname_changed: true
  host_offline: true
  host_online: true
  retention_days: 90           # how long to keep change history

# Change alerts — which recorded changes send an alert (ntfy / Telegram)
change_alerts:
  enabled: true
  scope: static                # static | dynamic | all  (unknown-classified hosts never alert)
  host_new: true
  port_opened: true
  port_closed: false
  mac_changed: false
  hostname_changed: false
  host_offline: true
  host_online: true
  include_mac: false           # attach the device MAC to alerts
  include_aliases: true        # alias IPs going offline/online alert too
  on_scan: true                # summary after each scan
  digest_enabled: true         # daily digest
  digest_time: "08:00"
  digest_services: true        # list monitored-service outages in the digest
  digest_ai: false             # short AI summary at the top of the digest
  digest_ai_model: ""          # "" = the default model from Settings → AI

# Login (off until a password is set — use Settings → Login & Security, not this file)
auth:
  enabled: false
  username: admin
  session_days: 30
  trust_proxy: false           # trust a login service in front (Authelia/Authentik)
  proxy_header: Remote-User
  trusted_proxies: ""          # the login service's IP(s), comma-separated
  # password_hash and secret are written by Boltarr. Don't copy them between installs by hand.

# Browser security
security:
  frame_origins: ""            # dashboards allowed to show Boltarr in a frame, e.g. "https://homarr.example"
```

> ⚠️ `config.yaml` holds your tokens, API keys and login. Treat it (and any backup) as private.

---

## Environment variables (Docker)

Set these in the `environment:` block of your compose file to override `config.yaml`. Most useful for AI, so you don't have to type keys into the UI.

| Variable | Example | Notes |
|---|---|---|
| `LLM_PROVIDER` | `ollama` | `none` \| `ollama` \| `openai` \| `anthropic` |
| `LLM_BASE_URL` | `http://192.168.1.50:11434` | for Ollama / OpenAI-compatible |
| `LLM_API_KEY` | — | OpenAI-compatible / Anthropic |
| `LLM_MODEL` | `llama3.1:8b` | default model |
| `LLM_TIMEOUT` / `LLM_LONG_TIMEOUT` | `120` / `600` | seconds |
| `LLM_NUM_CTX` | `8192` | Ollama context window (tokens) |
| `NTFY_ENABLED` | `true` | |
| `NTFY_SERVER` / `NTFY_TOPIC` / `NTFY_TOKEN` | `https://ntfy.sh` / your topic / — | notifications |
| `TELEGRAM_ENABLED` | `true` | |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | from @BotFather / `123456789` | Telegram alerts |
| `MONITOR_CHECK_SECONDS` | `60` | service probe interval (15–600) |
| `MONITOR_ALERT_MINUTES` | `5` | service-down grace |
| `MONITOR_QUIET_ENABLED` / `MONITOR_QUIET_START` / `MONITOR_QUIET_END` | `true` / `22:00` / `07:00` | quiet hours |
| `STATUSPAGE_ENABLED` / `STATUSPAGE_URL` / `STATUSPAGE_TOKEN` | `true` / `http://192.168.1.20:12102` / — | status page push |
| `BOLTARR_ALLOW_INLINE_SCRIPTS` | `1` | switches strict browser security off — only if a button stops working (see **[[Login and Security]]**) |
| `BOLTARR_DATA_DIR` | `/app/data` | where the database and `config.yaml` live |
| `PORT` | `12100` | the port Boltarr listens on (Docker image) |

A setting that comes from an environment variable wins over what you save in the UI.

Example:

```yaml
    environment:
      LLM_PROVIDER: ollama
      LLM_BASE_URL: http://192.168.1.50:11434
      LLM_MODEL: llama3.1:8b
      LLM_NUM_CTX: 8192
```

---

## Backup, restore & factory reset

All in **Settings → Data**: a backup (optionally password-protected), a restore that shows what's in the backup before it replaces anything and needs no restart, and a factory reset. See **[[Backup and Restore]]**.
