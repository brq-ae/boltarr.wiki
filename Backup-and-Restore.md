# Backup & Restore

Everything Boltarr knows lives in two files in its `data/` folder: the database (`boltarr.db`) and the settings (`config.yaml`). A backup is one zip with both. You can restore it later on the same machine, or on a new one, without restarting Boltarr.

All of it is in **⚙ Settings → Data**:

- **⬇ Backup** — download a backup, with an optional password.
- **📄 Export everything** — all your data as spreadsheets you can open without Boltarr.
- **⬆ Restore** — check a backup, then put it back.
- **↺ Reset all uptime** — start every uptime history fresh.
- **↺ Factory reset** — wipe all network data.

![Settings → Data with the Backup, Restore, Reset all uptime and Factory reset buttons](images/settings-data.png)

---

## Backup

Click **⬇ Backup**. The **⬇ Download backup** window opens.

A backup holds your whole Boltarr: hosts, services, history and settings. That includes your ntfy, Telegram and status page tokens, your AI key and your login. So **Protect with a password** is ticked by default, and we recommend you leave it on.

1. Enter a **Password (8+ characters)** and repeat it.
2. Click **Download**.

You get a file like `boltarr-backup-2026-11-15-protected.zip` (without a password: `boltarr-backup-2026-11-15.zip`).

Good to know:

- **Keep the password safe.** You need it to restore, and it can't be recovered.
- A protected backup is a standard AES-encrypted zip, so 7-Zip or WinRAR can open it too.
- Untick **Protect with a password** and Boltarr warns you: anyone who gets the file can read your tokens and keys. Keep it private.
- Inside the zip: `boltarr.db`, `config.yaml`, and a small `manifest.json` that records when the backup was made and by which Boltarr version.
- **Your data isn't locked in.** `boltarr.db` is a standard SQLite database and `config.yaml` is a plain text settings file, so you can open both without Boltarr: for example with [DB Browser for SQLite](https://sqlitebrowser.org/) and any text editor.

![the "⬇ Download backup" window with "Protect with a password" ticked](images/backup-download.png)

---

## Export everything

**📄 Export everything → Download export** gives you a zip of spreadsheets (CSV) you can open in Excel, Numbers, LibreOffice or any text editor, plus a **README.txt** that says what each file holds:

- devices (with other MACs seen and extra addresses), ports, links, VLANs, subnets;
- services and what they depend on, planned and repeating maintenance;
- scan schedules, scan profiles, the scan log;
- changes, devices' online/offline history, services' up/down history;
- SSH keys and who has access where, status page notices and notes, problems, API keys (names only), reverse proxies;
- your settings.

It uses names and addresses, not Boltarr's internal numbers. Times are in UTC.

**Never in it:** passwords, tokens, keys, the ntfy topic, API key codes, or a login inside a service address (shown as `<hidden>`). AI history and Boltarr's technical logs are left out too. It still holds your network map (addresses, names, notes), so keep it somewhere private.

It's for reading and keeping, **not for restoring**: to move or restore Boltarr, use **⬇ Backup**.

## Restore

A restore **replaces everything** in Boltarr with the backup. So it happens in two steps: first Boltarr checks the file and shows you what's in it, then you confirm.

### 1. Check

Click **⬆ Restore** and pick the backup `.zip`.

- Boltarr uploads and checks it. **Nothing is changed yet.**
- A password-protected backup asks for its **Backup password**. Click **Unlock**.

Then you see what's in it:

- **Backup made**, **Boltarr version**, **Includes settings**, **Password-protected**.
- A **Now / After restore** table with the number of hosts, services, subnets and links, so you can see you picked the right file.
- A note when the versions differ:
  - Made by an **older** Boltarr: it's upgraded automatically while restoring.
  - Made by a **newer** Boltarr: it usually works, but update Boltarr first if you can.

![the "⬆ Restore from backup" window showing the backup facts and the Now / After restore table](images/restore-window.png)

### 2. Restore

Click **Restore now**. With login on, Boltarr first asks for your password again (it can't be undone). A progress screen shows the steps. Background checks pause for a few seconds, the backup is copied in, and the page reloads by itself when it's done. **No restart is needed.**

If notifications are set up, ntfy gets a message: *Boltarr was restored from a backup*, with the backup's date and how many hosts and services it has.

Want to keep what's there now as well? The restore window has a link to **download a backup of the current data** first.

### What's restored

- The database is always restored.
- Settings are restored only if the backup **includes settings** (normal backups do). If it doesn't, your current settings are kept.
- **Your login stays as it is now** (v0.35.0). A restore never brings back an older password, an old login session or a removed login service — and never turns login off. The same goes for your **Reverse proxies** list and your **SSH keys**: a key you removed after the backup (say, for a lost laptop) doesn't come back and isn't put on devices again. Everything else — devices, history, settings, alert and AI tokens — comes from the backup. **API keys** follow the same rule (see **[[API Keys]]**).
- **Restoring onto a Boltarr without a password** (a new machine, a dead SD card): if the backup has a login, the restore check asks for **the login password from that backup** — so you can't end up locked out. Choose **Restore with its login** (you're logged in straight away) or **Restore without its login** (Boltarr then asks you to create a new password). If the backup has SSH keys and this Boltarr has none, the backup's come back.
- **Addresses** you allowed (Settings → Login & Security → Addresses) are kept: today's and the backup's together.

### When a restore is refused

Boltarr checks the backup before it touches anything. In all of these cases **nothing is changed**:

| You see | Why |
|---|---|
| *A scan is running — wait for it to finish (or cancel it), then restore* | A restore can't run during a scan, including a scan waiting in the queue. If a scan is running when you pick the file, **Restore now** is greyed out; try again when the scan is done. |
| *This file is bigger than 500 MB — not a Boltarr backup* | Uploads are capped at 500 MB. Normal backups are a few MB. |
| *This backup unpacks to more than 1 GB — not a Boltarr backup* | The files inside are capped at 1 GB. |
| *This backup can't be upgraded to this Boltarr version: …* | Boltarr first upgrades a throwaway copy of the backup. If that fails, the backup is refused before anything is restored. |
| *Not a valid ZIP file*, *ZIP does not contain boltarr.db*, *Database file is corrupt*, *This doesn't look like a Boltarr database*, *config.yaml in the backup is not valid* | The file isn't a usable Boltarr backup. |
| *Wrong password for this backup* | Try the password again. |
| *This upload has expired — please choose the backup file again* | A checked backup waits up to 30 minutes for you to click **Restore now**. |

---

## Factory reset

In **Settings → Data → ⚠ Danger zone**, **↺ Factory reset** permanently deletes **all network data**: hosts, ports, services, subnets, scans, schedules, change history, uptime history, connections, VLANs and SSH keys. It can't be undone, so take a backup first.

1. Choose **Keep settings** (ticked by default). That keeps your settings: ntfy, status page, timezone, AI and so on. Untick it to reset everything to a fresh install.
2. Type `DELETE` to confirm.
3. Click **↺ Factory reset**. With login on, Boltarr asks for your password again first.

The built-in scan profiles come back on their own. No restart is needed. Like a restore, a factory reset is refused while a scan is running.

![Settings → Data → ⚠ Danger zone with Reset all uptime, and Factory reset with Keep settings and the DELETE box](images/factory-reset.png)

> 👁 **View level:** the Danger zone is Advanced only. Search for "danger" to open it at any level. See **[[View Levels]]**.

---

## From a script

For automatic backups you can call the API directly:

```bash
# Backup without a password (keep this file private: it holds your tokens and keys)
curl -o boltarr-backup.zip http://192.168.1.10:12100/api/backup

# Restore in one step (check + apply)
curl -X POST -H "X-Boltarr: 1" -F "file=@boltarr-backup.zip" http://192.168.1.10:12100/api/restore
```

Changes need the `X-Boltarr: 1` header, and with login on a script must log in first. See **[[Login and Security]]**.

## Copying the files by hand

You can also stop Boltarr and copy the `data/` folder (the `./data` volume in Docker). Copy both `boltarr.db` and `config.yaml`. Treat the copy like a backup without a password: it holds your keys and tokens.
