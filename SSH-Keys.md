# SSH Key Management

Boltarr can keep a small list of SSH public keys and which hosts (and users) they should have access to. For any host it then gives you a ready-to-use `authorized_keys` file. It's a record-keeping helper — Boltarr never connects to your hosts and never needs their passwords.

> Only **public** keys are stored — never private keys.

## Store keys

> 👁 **View level:** The SSH Keys page and a device's SSH tab are Advanced only. At Basic and Intermediate they're hidden, unless you already use it. Search for "ssh" to open them at any level. See **[[View Levels]]**.

Open the **SSH Keys** page. Under **Add Public Key**, enter a **Label** (for example "Work laptop") and the **Public Key** (one line, like `ssh-ed25519 AAAA… me@laptop`), then click **Add Key**.

Boltarr checks the key looks right (type, key, optional comment, all on one line) and refuses anything else. Each key in **Registered Public Keys** shows its fingerprint, with buttons to **👁 Show key**, **⎘ Copy key** and **✕ Remove** (on narrow screens they're in the **⋮** menu). Removing a key also removes it from every host it was given to.

![the SSH Keys page with two demo keys registered and the Add Public Key form](images/ssh-keys-page.png)

## Grant access

Open a host's panel and go to its **SSH** tab. Pick a **Key**, enter the **Username** (default `root`), and click **+ Grant Access**. Do this for each key and user. The tab groups the keys by username; **✕** removes one.

Usernames are checked too: letters, digits, `_`, `.` and `-`, starting with a letter or `_`.

## Deploy

For each username in a host's **SSH** tab you get two buttons:

- **Download** — saves an `authorized_keys` file with that user's keys, one per line. Copy it to `~/.ssh/authorized_keys` on the host yourself.
- **Copy deploy cmd** — copies a one-line command to run **on the host** (as root or with `sudo`). It downloads the keys from Boltarr with `curl`, adds them to that user's `~/.ssh/authorized_keys` (creating the folder if needed), removes duplicates and fixes the file's owner and permissions. The host must be able to reach Boltarr for this to work.

> **The command works once, within 10 minutes.** It carries a one-time link for that host and user, so it works even with login on (the host doesn't need a Boltarr login). Run it within 10 minutes; after that, or after it has been used, click **Copy deploy cmd** again. If your browser won't copy it, Boltarr shows the command below the buttons so you can select it. (Before v0.27.1 the command didn't work with login on.)

Deleting a host also removes its SSH key assignments.

![a host's SSH tab with keys granted to the root user and the Copy deploy cmd / Download buttons](images/host-ssh-tab.png)
