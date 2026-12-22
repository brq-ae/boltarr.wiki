# Device Names & MACs

Why a device shows a name (or doesn't), why some phones have no maker, and why some devices show no MAC at all.

## Where names come from

Boltarr asks your **DNS** for each device's name during every scan, including a quick "find devices" scan: *"who is 192.168.1.20?"* (a **reverse lookup**). Whatever DNS answers becomes the device's name. The background online/offline checks don't ask, so a new name shows after the next scan.

Boltarr doesn't read your router's list of connected devices. So if your router's page shows names but Boltarr doesn't, the DNS that Boltarr asks isn't answering reverse lookups.

### Which DNS does Boltarr ask?

The same DNS as the machine it runs on. With `network_mode: host` (the standard setup), the container uses the host's DNS settings. In a **Proxmox LXC**, it's the container's **DNS** tab, which copies the Proxmox host by default.

**Check it** on the Boltarr machine, using one of your devices' addresses:

```
nslookup 192.168.1.20
```

If that shows a name, Boltarr finds it on the next scan. If it says *can't find* / *NXDOMAIN*, read on.

### 1. The machine asks Google or Cloudflare directly → no names

If the machine's DNS is set to `8.8.8.8`, `1.1.1.1` or similar, the question goes straight to Google. It knows nothing about your home network, so every local address comes back unknown. Your router only passes the question along; it doesn't answer it.

**Fix:** set the machine's DNS to your **router** (e.g. `192.168.1.1`). The router still sends internet lookups on to Google, so nothing else changes.

*(Exception: some routers catch all DNS traffic on port 53 and answer it themselves, so names work even with 8.8.8.8 set. `nslookup` shows what really happens.)*

### 2. The router is the DNS, but still no names

Most home routers answer for their own devices out of the box. Some need it switched on:

- **pfSense 2.8 or newer:** **Services → DNS Resolver → General Settings** → tick **DHCP Registration** (and **Static DHCP** for reserved addresses), then Save.
- **Older pfSense:** if the options above don't bring names, update to 2.8. Older versions with the newer **Kea** DHCP server can't add device names to DNS.
- **OPNsense:** in the DNS settings (**Unbound DNS**), turn on registering DHCP leases and static mappings. The exact menu depends on your version and DHCP server.
- **Other routers:** look for "register DHCP clients in DNS", "local DNS" or "hostname resolution".

**Set a domain** in your router's DHCP settings (e.g. `lan.example.com`). Without one, names may come back as `phone.unknown.home.arpa` or similar.

### 3. Pi-hole or AdGuard Home in between

If your devices use Pi-hole or AdGuard as their DNS, that server needs to pass reverse lookups for your local addresses on to the router:

- **Pi-hole v6:** **Settings → DNS** → switch to **Expert** → **Conditional forwarding**, one line per network:
  `true,192.168.1.0/24,192.168.1.1,lan.example.com`
  (on/off, your network, your router, your local domain).
- **AdGuard Home:** **Settings → DNS settings → Private reverse DNS servers** → enter your router (e.g. `192.168.1.1`) and tick **Use private reverse DNS resolvers**.

Then run `nslookup` again and scan.

## When a name goes stale

Your router hands a name to an **address**, and that address can later go to another device (a camera can end up showing a phone's old name). So after every scan Boltarr asks the router again about every address it saw:

| The router says | What happens |
|---|---|
| The same name | Confirmed. |
| "No such name" | The device panel shows the name in *italics* with **· not confirmed**, and *"Not confirmed by the router since …"* under **Hostname**. |
| Still "no such name" 48 hours later (at least 2 scans) | The name is cleared and kept in the device's history: **Previously seen as: …** |
| The name again | It's back to normal and the clock starts over. |
| A different name | The new one is shown; the old one goes to the history. |
| Nothing (a timeout or an error) | Nothing changes. |

If most named devices lose their names in the same scan, Boltarr takes it as a DNS hiccup and changes nothing. **A name you typed is never touched**: only the name the network reports. The 48 hours is fixed.

## A device that moves address

A phone, tablet or laptop on DHCP gets a new address now and then, and each old address keeps its own row. When rows share a MAC address, Boltarr treats them as **one device**:

- the current address shows **Also seen at …** (tap one to open it);
- each old row says **This device moved to …** and is hidden from **Hosts** and **Home**. Nothing is merged or deleted: pick **↪ Moved (old addresses)** in the Hosts filter, or search the exact address.

Rows are matched by the MAC that answered at each address **last**: an address's older MACs belong to whoever had it before. It only does this for changing (DHCP) addresses, never for two rows that are online at the same time (a clone or a proxy), and never for routers, switches or access points (they can answer for other devices). Boltarr needs to see MAC addresses for this, so it works on the networks Boltarr is directly attached to. An old row stays hidden however long the device itself is away. To get rid of old rows for good, pick **↪ Moved** in the Hosts filter, tick them and delete them: the device's current row keeps its own history.

## When an address changes hands

A router may give an address to another device once the previous device's lease has run out. When a different MAC answers at a changing (DHCP) address:

| When | What Boltarr does |
|---|---|
| Within the lease | **Also answers with another MAC** — as before (two cards at one address is worth knowing). |
| After the lease, a device Boltarr **has seen before** | A quiet note in Activity: *"Address now used by …"* — no alert. The name and notes on that row may now belong to the earlier device. |
| After the lease, a device **never seen before** | A **new device**, with your new-device alert. |

## Short names

Boltarr shows a name the network reports **up to the first dot**: `nas.lan.example.com` shows as **nas**, in the app, on the map and in alerts.

- The full name is kept. It shows on hover, in the device panel (**Network name**), when you edit the name and in Export, and search finds it.
- **Names you set yourself are always shown as you typed them**, dots and all.
- To see full names everywhere: **Settings → General → 🏷️ Device names** → untick **Short names** (shown at the **Full** view level; see **[[View Levels]]**).

## Private (random) MAC addresses

Phones, tablets and some laptops use a **made-up MAC address** for each Wi-Fi network, and may change it from time to time. You'll notice:

- **No maker (vendor).** The maker is looked up from the start of the MAC, and a made-up MAC belongs to no maker.
- **The same phone shows up as a "new device"**, or its MAC changes, after it picks a new random address.

**How to spot one:** the **second character** of the MAC is **2, 6, A or E**: `x2:…`, `x6:…`, `xA:…`, `xE:…` (e.g. `da:4f:…`, `a6:01:…`).

**What helps:**
- **Set a name yourself** on the device (see **[[Hosts]]**). A scan never overwrites it.
- **Turn off the private address for your home network only:**
  - iPhone/iPad: **Settings → Wi-Fi → ⓘ** next to the network → **Private Wi-Fi Address** → **Off** (or **Fixed**).
  - Android: **Wi-Fi → the network → Privacy** → **Use device MAC**.
  - Windows and other laptops: look in the Wi-Fi settings for that network for "random" or "private" hardware addresses, and turn it off.
- **A DHCP reservation** on your router then keeps the device on the same address.

## One device, several MACs

Some machines answer for **one address with two (or more) MACs**. *New in v0.34.0:* Boltarr keeps **every** MAC a device answers with and shows one as **the** MAC:

1. a MAC **you typed** in **Edit** (empty the field to go back to the scanned one);
2. otherwise a **real network card's** MAC beats a made-up one;
3. a tie keeps the one already shown — so it doesn't flip between scans.

The others appear under it in the device panel: *"Also answers as 02:11:22:33:44:55 (made-up MAC — often a virtual interface on the same machine)"*. The maker shown is the main MAC's maker. In the API, `mac` is the main one and `other_macs` lists the rest.

**On a changing (DHCP) address**, only MACs seen within **one lease** of the address's last sighting are listed (the network's **Lease time**, 24 hours when not set — see **[[Subnets and IP History]]**). An older one belonged to whoever had that address before, not to this device. (Fixed addresses list every MAC.)

The first time a device answers with a MAC Boltarr hasn't seen for it, the Changes feed gets **one** line ("Also answers as …"). Answers switching back and forth after that stay quiet.

### My server shows two MACs or the maker "DIY"

**Unraid** with **Settings → Network Settings → Enable bridging = No** creates a virtual interface, **vhost0**, on top of `eth0` so VMs and containers can reach the server. vhost0 carries the server's IP with its **own made-up MAC**, so the server answers with two MACs. That's **normal, not an IP conflict**. Before v0.34.0 Boltarr could show the made-up MAC with the maker "DIY", and switch between the two.

Turning bridging on gives one MAC, but changes how VMs and containers connect — usually not worth it. Docker macvlan, VMs and some network setups behave the same way.

### Possible IP conflict

When **two real network cards answer at the same time** for one address — twice in a row — Boltarr shows **⚠ Possible IP conflict** on the device (and a ⚠ in the Hosts list), naming both MACs. That's usually **two machines on one address**: a cloned VM, or an address typed by hand that the router also hands out. Give one of them another address (outside the DHCP pool, or as a reservation on your router).

If it's really **one machine with two network cards**, click **It's one machine — stop warning**. That only covers those exact MACs: if another one joins, the warning comes back. **Undo** is next to the note.

How Boltarr knows: during its regular online checks it asks each address once with **arp-scan** and listens to **every** answer (a normal scan keeps only the first). This works for networks Boltarr is **directly connected to** (no router in between) and IPv4 only. The Docker image includes arp-scan; running Boltarr without Docker, install `arp-scan` or the check is off (the device panel says so).

**What it can't see:** a device **copying another device's MAC** looks like that device to every check of this kind, Boltarr's included. Boltarr is not an ARP-spoofing detector like arpwatch or Zeek.

## No MAC for devices on other networks (VLANs)

A MAC is only seen for devices on the **same network segment** as Boltarr. Devices behind a router hop, such as another VLAN or subnet, show **no MAC and no maker**. Their alerts have no MAC line either. That's normal: MACs don't travel across routers.

If **no device at all** has a MAC, Boltarr is probably running on Docker's bridge network. See **[[Troubleshooting]]**.
