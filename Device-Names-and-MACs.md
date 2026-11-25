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

## Short names

Boltarr shows a name the network reports **up to the first dot**: `nas.lan.example.com` shows as **nas**, in the app, on the map and in alerts.

- The full name is kept. It shows on hover, in the device panel (**Network name**), when you edit the name and in Export, and search finds it.
- **Names you set yourself are always shown as you typed them**, dots and all.
- To see full names everywhere: **Settings → General → 🏷️ Device names** → untick **Short names** (shown at the **Advanced** view level; see **[[View Levels]]**).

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

## No MAC for devices on other networks (VLANs)

A MAC is only seen for devices on the **same network segment** as Boltarr. Devices behind a router hop, such as another VLAN or subnet, show **no MAC and no maker**. Their alerts have no MAC line either. That's normal: MACs don't travel across routers.

If **no device at all** has a MAC, Boltarr is probably running on Docker's bridge network. See **[[Troubleshooting]]**.
