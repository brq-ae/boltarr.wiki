# Hosts & Devices

![Boltarr Hosts table](https://github.com/user-attachments/assets/ee027a76-4c23-4b8a-a8c9-e7a52219f4b0)

*Every discovered host with type, MAC/vendor, OS guess, open ports, last seen, a liveness dot and a static/dynamic badge.*


The **Hosts** page lists every device Boltarr has found or you've added. It has two sub-tabs: **List** (this page) and **IP History** (see **[[Subnets and IP History]]**).

The **List** is a sortable, filterable table: IP, Hostname, MAC, Vendor, Type, OS, Ports, Last Seen and Notes, plus a **liveness dot** (green online / red offline / grey unknown) and a **static/dynamic** badge.

- **Filter** — type in **Filter by IP, hostname, service…**. It matches IP, alias IPs, hostname (also the network's name), MAC (with or without `:`), vendor, type, OS, notes and open-port services.
- **IP filter** — **All IPs · Static only · Dynamic only · Unclassified · ⚠ DHCP warnings · 🔕 Alerts off**.
- **Sort** — click a column header.
- **Columns ▾** — show or hide columns, 📌 pin the ones you always want, and set column widths (or drag a column's edge). Your choices follow you to every device. See **[[Search and Export]]**.
- **⤓ Export ▾** — download the rows you see as CSV or JSON. See **[[Search and Export]]**.
- **Subnet chip** — clicking a host count on the **Subnets** page opens this list filtered to that subnet. A **Subnet: …** chip shows above the table; click its **×** to see all hosts again.

Click a row to open the **detail panel** with tabs **Info · Links · Ports · Services · Analysis · SSH · Changes**. The panel remembers the tab you picked when you move from host to host. Its buttons: **Analyze** (AI), **Edit**, **⇌ Merge**, **⟳ Probe** (re-scan this one device, see **[[Scanning]]**) and **Delete**.

## Quick edits in the table

You don't have to open a dialog to fix a detail. Hover over a cell and click the **✎** pen:

- **Hostname, Vendor, OS** — type and press **Enter** (or click away) to save; **Esc** cancels.
- **MAC** — must look like `aa:bb:cc:dd:ee:ff`. An invalid MAC stays open for fixing; an empty box cancels.
- **Type** — pick the device type and the classification (**Auto / Static / Dynamic**).
- **Notes** — click **＋ note** on an empty cell. A note that is a web link (`https://…`) becomes clickable.

An open detail panel for the same host updates straight away.

![a Hosts table row with the ✎ pen open on the Hostname cell](images/hosts-pen-edit.png)

## Names you set stay

Scans used to overwrite names you'd typed. Since v0.27.0, a **hostname, vendor or OS you set** — by hand, or with an AI chat card — **stays**. Scans don't change it.

Boltarr still keeps the name the **network** reports (what the device calls itself):

- A name of yours that differs from the network's has a **dotted underline**. **Hover** over it to see "Network name: …". This works in the Hosts table, the host panel, the map and search.
- On a **phone** (no hover), the host panel shows the network name as a small **grey line** under your name.
- **Edit Host** shows **Network name: …** under the Hostname box, with a **(?)** that explains it.
- **Clear the name** (empty box) to go back to the network's name. The same works for vendor and OS.
- The **MAC address** always comes from the scan.

A name the network reports is shown **short** (`nas`, not `nas.lan.example.com`). Hover shows the full name. Missing names, short names and phones with no maker: see **[[Device Names and MACs]]**.

Names that were already in Boltarr before v0.27.0 count as yours, so nothing changes by itself after the update.

![a hostname with a dotted underline and its "Network name: …" tooltip showing](images/hosts-net-name-tooltip.png)

## Editing a host

**Edit** (in the detail panel) opens **Edit Host**:

- **IP address** — yes, you can change it. It's a full rename: the host keeps its notes, ports, services, SSH access, history and topology links, all moved to the new IP. It's refused if the new IP already belongs to another host, or is another host's alias (use Merge instead).
- **Hostname / Label** — your name for it. Empty = the network's name (shown underneath).
- **Device Type** — split into **Always on** (router, gateway, modem, firewall, switch, simple switch, access point, server, NAS, VM, container, camera, UPS, hub) and **Comes and goes** (PC, workstation, laptop, phone, tablet, TV / media player, game console, printer, smart home, unknown). It decides whether Home lists the device when it's offline (see **[[Home Screen]]**), and sets the node colour on the map and the **Network** group on the status page.
- **MAC Address, Vendor, OS / Firmware, Notes** — typing a MAC adds the `:` separators for you.
- **Port Count**, **Has WiFi**, **DNS Server**, **DHCP Server** — extra facts about the device. **DHCP Server** shows a **DHCP Pool** box to note the range it hands out.
- **Classification** — **Auto (from subnet DHCP range)**, **Force static** or **Force dynamic**.
- **Alert opt-outs** — **Don't alert on MAC change for this device** (for example a phone with a random MAC) and **Don't tell me when this device is away** (no phone alerts when it goes offline or comes back, and it isn't listed on Home; it's still monitored). A device with either one on shows **🔕** next to its status dot in the list (hover it to see which). Its panel says which alerts are off, warns when an outage wouldn't notify you, and has a button to turn each one back on with one click. **Settings → Alerts** tells you how many devices have alerts off, with **Show them**.
- **🛠 In planned maintenance** — while a planned maintenance window that covers the device is running, **🛠** shows next to its status dot (and in the phone's device bar), and its panel says *"In planned maintenance: <title> until <time> — its offline/online alerts are held"*. See **[[Services and Monitoring]]** for planning maintenance.
- **Keyboard** — press **Tab** to reach the device list: it's **one stop** for the whole list (the ticks and ✎ pens are for the mouse). On a device: **↑ ↓** move, **PgUp / PgDn** jump 10, **Home / End** first / last, **Enter** opens it (the cursor goes into the panel; **Tab** moves through its buttons and stays inside it; **Escape** closes it and brings you back to the same row), **Space** ticks it, **Shift+↑↓** ticks while moving (then use **Delete selected**), **Escape** clears the ticks, **F2** or **E** edits the whole row (v0.38.0): **Tab / Shift+Tab** move through the columns you show — name → MAC → maker → type → static/dynamic → OS → notes — without waiting; a changed field shows **•** and the field you're on has a thick outline. **Enter**, or Tab past the last field, saves the row once (**Saved 3 changes · Undo** puts the whole row back); **Escape** puts a field back, and on an unchanged field closes the row. A wrong MAC isn't saved and keeps the row open. A hint line shows these keys while you're in the list.
- **Undo** — after you change a name, maker, OS, MAC, type or note in the list, a message says **Saved** with an **Undo** button.
- **Don't show DHCP warnings for this device** — for example when it has a DHCP reservation. See **[[Subnets and IP History]]**.
- **Show on public status page** + a **Public name** — see **[[Public Status Page]]**.
- **Gateway (Level 1)** — marks the root of your network hierarchy (see **[[Topology and VLANs]]**).

![the Edit Host dialog showing "Network name: …" with the (?) under the Hostname box](images/edit-host-netname.png)

## Analyze (AI)

> 👁 **View level:** At Basic, Analyze and the Analysis tab are hidden until AI is set up (a device with earlier results keeps its tab). See **[[View Levels]]**.

**Analyze** asks your AI model to look at the host: its ports, services and links. The answer is saved in the **Analysis** tab, with earlier runs below it. If the host's type is still **unknown**, Analyze fills it in from the AI's answer. It never changes a type that is already set. See **[[AI Assistant]]**.

## Static vs dynamic

Set a subnet's **DHCP range** on the **Subnets** page. Hosts inside it are **dynamic**, outside it **static**. This scopes change alerts (you usually only care about static devices changing). Hosts outside every subnet, or in a subnet with no DHCP range, are **unknown** (no badge; **Unclassified** in the filter).

A **⚠** next to a host's type means a **DHCP warning** — for example a server on a pool address. Hover for the reason. See **[[Subnets and IP History]]**.

## Devices with two addresses (merge)

> 👁 **View level:** ⇌ Merge is Advanced only. See **[[View Levels]]**.

A machine with two IPs (for example wired and Wi-Fi)? Open one and click **⇌ Merge**. Pick the other one under **Merge into it (delete)**: that entry is deleted and its connections, ports, services and aliases move to the one you keep. It then shows as one host with an extra address:

- In the table, **▶ +1** next to the IP shows the extra addresses, each with its own liveness dot.
- Each address is pinged and scanned on its own, and **keeps its own ports**. The **Ports** tab lists them under **Main address** and **Second address**. In the table, a second address's port badge says which address it's on when you hover it.
- Click **×** on an extra address in the panel to remove it.

## Bulk actions

- **Select all** / tick rows → **Delete selected** removes many hosts at once.
- Hosts you add by hand are tagged **manual** until a scan confirms them (finds a MAC); then they count as scanned.

## Add a host manually

**+ Add Host** for something Boltarr can't scan (or hasn't yet). Useful for documenting devices before a scan, or things outside your subnets. You can leave the IP blank for a device with no IP (for example an unmanaged switch) — it shows on the map as a placeholder.

## Related

- Host up/down and uptime history: **[[Services and Monitoring]]**.
- Draw hosts on the map: **[[Topology and VLANs]]**.
- Find any host fast: **[[Search and Export]]**.
- Why a device has no name, maker or MAC: **[[Device Names and MACs]]**.
