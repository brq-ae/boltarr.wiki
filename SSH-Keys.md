# SSH Key Management

Boltarr keeps a list of your SSH public keys and which hosts (and users) should have them. A command you paste on the host installs them, and tells Boltarr what it did and which other keys it found there. Boltarr never connects to your hosts and never needs their passwords: even if someone broke into Boltarr, it holds no way into your devices.

> Only **public** keys are stored — never private keys.

## Store keys

> 👁 **View level:** The SSH Keys page and a device's SSH tab are Advanced only. At Basic and Intermediate they're hidden, unless you already use it. Search for "ssh" to open them at any level. See **[[View Levels]]**.

Open the **SSH Keys** page. Under **Add Public Key**, enter a **Label** (for example "Work laptop") and the **Public Key** (one line, like `ssh-ed25519 AAAA… me@laptop`), then click **Add Key**.

Boltarr checks it's a real public key (type, key, optional comment, all on one line, and the key really is of that type) and refuses anything else. Each key in **Registered Public Keys** shows its fingerprint, with buttons to **👁 Show key**, **⎘ Copy key** and **✕ Remove** (on narrow screens they're in the **⋮** menu). Removing a key also removes it from every host it was given to.

![the SSH Keys page with two demo keys registered and the Add Public Key form](images/ssh-keys-page.png)

## Grant access

Open a host's panel and go to its **SSH** tab. Pick a **Key**, enter the **Username** (default `root`), and click **+ Grant Access**. Do this for each key and user. The tab groups the keys by username; **✕** removes one.

Usernames are checked too: letters, digits, `_`, `.` and `-`, starting with a letter or `_`.

## Deploy

For each username in a host's **SSH** tab you get two buttons:

- **Copy deploy cmd** — copies a command to run **on the host** (as root or with `sudo`). The host must be able to reach Boltarr, and needs `curl`.
- **Download** — saves an `authorized_keys` file with only Boltarr's keys for that user, to copy over yourself. Boltarr doesn't record this as installed.

> **The command works once, within 10 minutes.** It carries a one-time link for that host and user, so it works even with login on (the host doesn't need a Boltarr login). After 10 minutes, or once it has been used, click **Copy deploy cmd** again. If your browser won't copy it, Boltarr shows the command below the buttons so you can select it.

### What the command does

- **Installs** the keys you gave that user, each line marked as Boltarr's.
- **Removes** keys you took away in Boltarr, and keys you marked **Remove from device** (see below). It only ever removes lines Boltarr wrote, or a key you asked it to remove; keys you added by hand stay.
- **Leaves every other line exactly as it was**, in the same order.
- **Reports back** to Boltarr: which keys are now there, what it removed, and the other keys it found.
- **Prints the result**, for example `Boltarr: 2 key(s) from Boltarr are now in /root/.ssh/authorized_keys.`

Before you run it, the tab says what this run will install and remove. If it will remove a key, make sure you can still log in another way (another key or a password).

**It's built not to lock you out:**
- If the download is cut off, or the link has expired, it changes nothing and says why.
- It never leaves a user with no keys at all.
- It writes the new file next to the old one and swaps it in only when it's complete, with the right permissions.
- It keeps the old file as `authorized_keys.boltarr-bak` and prints the one command to put it back.
- If `authorized_keys` is a link to another file, it only adds keys there, never removes.

> **What's sent to Boltarr:** for each other key in the file, only its type, the key itself (public keys aren't secret) and its name, plus whether the line has extra settings. Extra settings themselves (like `from=`, `command=` or `environment=`, which can hold addresses or passwords) and the file never leave the host.

### Installed or out of date

Each user in the **SSH** tab shows what the command last reported:

| The tab says | What it means |
|---|---|
| ✓ Keys installed *date* (*N* keys) | The keys match what you set in Boltarr. |
| ⚠ Out of date | You added or took away a key since (the names are listed), or marked one to remove. Run the deploy command again. |
| Sent *date*, not confirmed | The host downloaded the keys but didn't report back. Run the command again. |
| No install recorded yet | The command hasn't been run since this feature arrived. |

It shows what Boltarr last put there, not a live check: Boltarr never logs in to look. If someone changes the file on the host by hand, run the command again to update it. After you copy the command, the tab updates on its own when the host reports back.

### Other keys on the host

Under each user, **Also on this device, not from Boltarr** lists the other keys the host reported, with the date of that report. They're what the host said, not checked by Boltarr. For each one:

- **I know this one** — moves it into a folded list, so the list only shows keys you haven't looked at.
- **Remove from device** — the next run of the deploy command removes every line with that key. **Undo** cancels it until then. The tab then shows it was removed, or why it couldn't be.
- **Add to Boltarr…** — adds it to your key list, after asking. Only do this if you know whose key it is. It isn't given to any host until you choose. (Not offered for keys with extra settings or a certificate authority.)

If a found key is already in your Boltarr list, the tab says so and offers **Assign here**. A key used on several hosts shows **Also on** with their names.

The **SSH Keys** page lists **Keys found on devices, not in Boltarr**, one row per key with the hosts it's on. That's the quick way to check whether an old phone's or laptop's key is still anywhere on your network.

> Boltarr only looks after `~/.ssh/authorized_keys`. If a host's SSH is set up to also read keys from another file (like `authorized_keys2` or a system-wide file), keys there aren't seen or removed.

Deleting a host also removes its SSH key assignments and what it reported.

![a demo host's SSH tab: the root user's keys installed, and three other keys the host reported, with I know this one / Remove from device / Add to Boltarr](images/host-ssh-tab.png)
