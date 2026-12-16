# FAQ

Short answers to the questions people ask most. Each one links to the page with the details.

- **General** · [Data](#does-boltarr-send-any-data-out) · [Host networking](#why-does-it-need-host-networking-and-net_raw--net_admin-is-that-safe) · [AI](#do-i-need-the-ai-part) · [Running 24/7](#do-i-need-to-keep-boltarr-running-all-the-time) · [Hardware](#does-it-run-on-a-raspberry-pi-synology-truenas) · [License](#is-it-free-whats-the-license) · [Made with AI](#was-boltarr-made-with-ai) · [Who's behind it](#whos-behind-it-will-it-be-maintained)
- **Map and devices** · [Drawing the map](#does-boltarr-draw-my-network-map-by-itself) · [Two MACs / "DIY"](#why-does-a-device-show-two-macs-or-the-maker-diy) · [Possible IP conflict](#what-does--possible-ip-conflict-mean) · [Phones as new devices](#why-does-my-phone-keep-showing-up-as-a-new-device-or-its-mac-changes) · [No MAC on other VLANs](#why-dont-devices-on-another-vlan-or-subnet-show-a-mac-or-maker) · [MACs on all VLANs](#can-boltarr-see-macs-on-all-my-vlans)
- **Alerts** · [What changed?](#what-does-1-network-change---mean-and-how-do-i-see-what-changed) · [ARP spoofing](#can-boltarr-detect-someone-intercepting-my-traffic-arp-spoofing)
- **Setup and security** · [Login off](#is-it-safe-to-run-with-login-off) · ["Didn't open at"](#boltarr-says-didnt-open-at-) · [Forgot password](#i-forgot-my-password) · [Reverse proxy](#i-use-nginx-proxy-manager-traefik-caddy-or-cloudflare-tunnel-do-i-need-to-set-anything) · [SSH keys](#can-boltarr-log-in-to-my-devices-does-it-hold-my-ssh-keys) · [API](#is-there-an-api) · [First scan slow](#why-is-the-first-scan-slow)

---

## General

### Does Boltarr send any data out?

No. There is no usage tracking and no update check, and the page loads no outside scripts or fonts, so it works fully offline.

Boltarr only connects out to services **you** switch on: ntfy or Telegram for alerts, and an AI provider if you set one up. Self-hosted ntfy and a local Ollama keep everything on your own network. See **[[Notifications]]** and **[[AI Assistant]]**.

### Why does it need host networking and NET_RAW / NET_ADMIN? Is that safe?

nmap needs them to see your network properly: to find devices, read their MAC addresses and ping them. On Docker's default bridge network, Boltarr only sees a private Docker address, so it can't discover devices or read MACs.

What this means: the container shares the host's network and can send raw network packets. It doesn't get access to the host's files beyond its own `./data` folder. Because Boltarr holds your network map, run it on a box you trust and don't expose it to the internet. Turn on the login in **[[Login and Security]]**.

If you only want monitoring and no scanning, the compose file has a commented bridge option. See **[[Installation]]**.

### Do I need the AI part?

No. Everything works without it: scanning, alerts, uptime checks, topology and the status page. AI is off until you set it up.

If you want it, you can run it locally with **Ollama**, so nothing leaves your network. OpenAI-compatible APIs and Anthropic are also supported.

### What does the AI see, and can it change things?

It gets a summary of your network: device names and addresses, status, uptime, recent changes and outages. If you use a cloud provider, that summary is sent to them. Use Ollama if you'd rather it stays home.

The AI can only **suggest** actions, such as setting a note or a name, starting a scan, or pausing a check. Boltarr checks each suggestion, and nothing happens until you click **Do it**. Nothing destructive is possible. See **[[AI Assistant]]**.

### Do I need to keep Boltarr running all the time?

For monitoring, yes. Boltarr checks your devices and services every few minutes and alerts you when something goes down or changes — it can only do that while it runs. A small always-on box is enough: a Raspberry Pi, a NAS, a mini PC or a container on your home server.

### Does it run on a Raspberry Pi, Synology, TrueNAS…?

Yes, on Intel/AMD and **64-bit** ARM (Raspberry Pi 3, 4 and 5 with a 64-bit system, ARM NAS boxes). Step-by-step pages:

[[TrueNAS|Install on TrueNAS]] · [[Synology|Install on Synology]] · [[QNAP|Install on QNAP]] · [[ZimaOS / CasaOS|Install on ZimaOS and CasaOS]] · [[Portainer, Dockge or OpenMediaVault|Install with Portainer Dockge or OpenMediaVault]] · [[Raspberry Pi, Unraid, Proxmox|Installation]]

### Is it free? What's the license?

Yes, free and open source under the **Apache 2.0** license.

### Was Boltarr made with AI?

Yes, heavily. Boltarr is built with an AI coding assistant. I decide what gets built, test it on real networks and hardware, and release it. There's an automated test suite, and every release is checked before it goes out.

If you find something wrong, please **[open an issue](https://github.com/brq-ae/boltarr/issues)**.

### Who's behind it? Will it be maintained?

It's built and maintained by me, under my brand **brq.ae**. I plan to keep maintaining it for the foreseeable future. If that ever changes, I'll announce it here, and to the best of my ability I won't leave the project dead.

---

## Map and devices

### Does Boltarr draw my network map by itself?

Not the connections. Boltarr **finds** your devices and places them on the map; **you** draw which device is connected to which (switch, access point, VLAN), so the map shows your real setup. Boltarr can't see physical cables by scanning — no scanner can behind an ordinary switch. See **[[Topology and VLANs]]**.

### Why does a device show two MACs, or the maker "DIY"?

Some machines answer for one address with two MACs. The common case is **Unraid** with network bridging off: it adds a virtual interface (`vhost0`) with its own made-up MAC. VMs, containers and Docker macvlan can do the same. That's normal, not a problem.

Since v0.34.0 Boltarr shows the **real network card** as the MAC (with its real maker) and lists the other under it as *"Also answers as …"*. See **[[Device Names and MACs]]**.

### What does "⚠ Possible IP conflict" mean?

Two **real** network cards answered for the same address at the same time — usually **two machines on one address**, like a cloned VM, or an address typed by hand that your router also hands out. Things on that address may randomly drop out. Give one of them another address. If it's really one machine with two network cards, click **It's one machine — stop warning**. See **[[Device Names and MACs]]**.

### Why does my phone keep showing up as a new device, or its MAC changes?

Phones and many laptops use a **private (random) Wi-Fi address** per network, and may change it now and then — to Boltarr that looks like a new device. Turn the private address off for your home network only (iPhone: Wi-Fi → ⓘ → Private Wi-Fi Address; Android: the network → Privacy → Use device MAC). See **[[Device Names and MACs]]**.

### Why don't devices on another VLAN or subnet show a MAC or maker?

MAC addresses don't cross routers. Boltarr only sees the MAC of devices on a network it's **directly connected to**; devices behind your router (another VLAN or subnet) show no MAC and no maker. That's normal. See the next question to change it.

### Can Boltarr see MACs on all my VLANs?

Yes, if the machine running Boltarr is **directly connected to each VLAN**: give it (or its VM / container) one network connection per VLAN — on Proxmox, one extra virtual network card per VLAN tag. Make sure that machine doesn't route between the VLANs, and keep login on, because it can now reach all of them, including Guest or IoT networks you may have isolated.

Running Boltarr on the router itself isn't possible on pfSense or OPNsense (they aren't Linux), and isn't a good idea on any router: keep your firewall simple.

---

## Alerts

### What does "1 network change — …" mean, and how do I see what changed?

It's the summary sent after a scan. The title names the scan (e.g. *"1 network change — "Nightly" schedule, static devices in Home LAN"*); each line below is one change, with **before → after** for names and MACs (e.g. *"🏷️ 1 hostname change: 192.168.1.9: pc-typo → pc-office"*). For everything that changed, open **Activity → Changes**, or a device's **Changes** tab. See **[[Change Tracking and Alerts]]**.

### Can Boltarr detect someone intercepting my traffic (ARP spoofing)?

Partly. If your **router's address** starts answering with the network card of another device Boltarr knows, it alerts you — that's what a device pretending to be your router looks like (on by default; set your router's device type to router, gateway or firewall). Boltarr also flags two network cards answering for one address.

It's not a full intrusion detector like arpwatch or Zeek, and a device that **copies another device's MAC** looks like that device to every check of this kind. See **[[Change Tracking and Alerts]]**.

### A warning says "alerts aren't being sent". What do I do?

Press **Check ntfy settings →** (or Telegram) on the warning, fix the server, topic or token, and press **📲 Send test**. The warning clears itself as soon as a real alert goes through. If you don't use that channel, switch it off. The **×** hides the warning for up to an hour. See **[[Problems]]**.

### A service keeps dropping and alerting me. Can I quiet it without losing its history?

Yes (v0.38.0): open the service's **✎ Edit** and tick **🔕 Quiet**. It's still checked and its uptime, Changes and digest line stay; only the instant phone alerts stop. See **[[Services and Monitoring]]**.

### My backup runs every Sunday. Do I have to plan maintenance each week?

No (v0.38.0): in **Services → 🗓 Maintenance → ＋ Plan maintenance**, open **Repeats** and pick *Every week on Sunday*. Skip a week or change one run with **This time only**. See **[[Services and Monitoring]]**.

### Where are the Changes now?

In **Activity → Changes** (since v0.37.0). Activity has two tabs: **Changes** (what happened on your network) and **Problems** (what Boltarr couldn't do for you).

### How do I report a bug?

Open **Activity → Problems**, press **Copy for a bug report** on the problem (or **Copy a report of recent problems**), check the text, **Copy**, then **Open a new issue on GitHub** and paste it. Your addresses and device names are left out unless you choose otherwise. See **[[Problems]]**.

---

## Setup and security

### Is it safe to run with login off?

On a home network you trust, it works — but know what it means: **anything on your network can see and change everything in Boltarr**, including downloading a backup with your saved tokens (ntfy, Telegram, status page, AI key). Boltarr says so in a bar at the top while login is off. Turning on login takes a minute: **Settings → Login & Security**. See **[[Login and Security]]**.

### Boltarr says "didn't open at …"

Since v0.35.0 Boltarr only opens at addresses it knows, to stop other websites from reaching it through your browser. Open it by its **IP address** (that always works), then allow your address in **Settings → Login & Security → 🌐 Addresses**. See **[Addresses Boltarr opens at](Login-and-Security#addresses-boltarr-opens-at)**.

### I forgot my password

Run `docker exec boltarr reset-password` on the machine Boltarr runs on (use your container's name if it isn't `boltarr`). It turns login off; open Boltarr and set a new password in **Settings → Login & Security**. Unraid and non-Docker steps: **[Login and Security](Login-and-Security#forgot-the-password)**.

### I use Nginx Proxy Manager, Traefik, Caddy or Cloudflare Tunnel. Do I need to set anything?

For normal use, no. But Boltarr then sees the **proxy's** address instead of the real device. Add your proxy under **Settings → Login & Security → 🔀 Reverse proxies** and Boltarr sees the real device again — needed for API keys limited to certain addresses, and it makes the wrong-password slowdown count per device. A tunnel or proxy running **on the same machine** as Boltarr shows up as `127.0.0.1`: add that. See **[API Keys](API-Keys#behind-a-reverse-proxy)**.

### Can Boltarr log in to my devices? Does it hold my SSH keys?

No. Boltarr keeps only your **public** SSH keys (never private keys) and which devices should have them. You install them with a command you paste on the device; Boltarr never connects to your devices and never needs their passwords. Even someone who broke into Boltarr would find no way into your devices. See **[[SSH Keys]]**.

### Is there an API?

Yes, a **read-only** one: other apps (dashboard widgets, Home Assistant, your scripts) can read your devices, services, subnets and changes with an API key. Keys can only read, can be limited to the addresses you choose — also behind a reverse proxy (v0.33.0) — and can be revoked at any time. Since v0.34.0 it also lists every MAC a device answers with. See **[[API Keys]]**.

### Does the browser's Back button work? Can I bookmark a page?

Yes (v0.37.0). Each page and its tab is a step: the address ends in e.g. `#activity/problems` or `#settings/alerts`. **Back** and **Forward** move between them, **refresh** keeps you on the same page, and a bookmark opens it directly (after logging in, if needed). Pop-up windows and the device panel aren't steps — **Esc** closes them. With unsaved Settings changes, Back asks first.

### Why is the first scan slow?

The standard scan checks the top 1,000 ports on every device it finds, plus service and OS detection. On a full home network (a /24) that takes a while: about 20 minutes on a Raspberry Pi 3, and less on a faster machine.

To just see who's online, run the **Quick** profile: it skips the port scan. See **[[Scanning]]**.
