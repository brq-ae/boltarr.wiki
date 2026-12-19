# Your First Scan

Once Boltarr is running (see **[[Installation]]**), here's how to discover your network in a couple of minutes.

## 1. Open Boltarr

Go to `http://<host-ip>:12100`. The left sidebar has the main pages — **Topology, Services, Hosts, Subnets, Scans, SSH Keys** — and ⚙ **Settings** at the bottom. On a phone, the main pages are in the bar at the bottom of the screen.

**On a brand-new install, a 👋 Welcome window opens first.** It asks three things:

- **Your timezone**, already filled in from your browser. Boltarr uses it for schedule times and every time it shows.
- **How much to show**: Basic, Intermediate or Advanced (see **[[View Levels]]**).
- **Your network**, already filled in from the network Boltarr itself is on, for example `192.168.1.0/24`. The **(?)** next to it explains what it means. Most people can leave it as it is.

Click **Add my network**: Boltarr saves your timezone, adds the network and opens **Home**, where a short checklist shows the next step: press **Find my devices** (you can watch *"found 12 so far"*), then skip to step 3 below. See **[[Home Screen]]**. **Skip** closes the window without adding anything; you can open it again any time from **Settings → General → 👋 Welcome → Show the welcome again**.

Skipped it, or upgraded from an older version? Add your network by hand:

> **Tip:** set your timezone first in **Settings → General → 🌍 Timezone** (for example Europe/London). Boltarr uses it for schedule times and for every time it shows.

## 2. Add a subnet

Open the **⊞ Subnets** page and click **+ Add subnet**. Enter:

- **Name** — for example `Home LAN`
- **CIDR** — your network range, for example `192.168.1.0/24`
- *(optional)* **Description** — for example `Main home network`
- *(optional)* **DHCP range** — for example `192.168.1.100` to `192.168.1.254`. Addresses inside it count as **dynamic**, outside it as **static**. It's worth filling in: it scopes alerts, powers the DHCP warnings and limits **IP History** to your fixed addresses. See **[[Subnets and IP History]]**.

![the Add Subnet dialog filled in with Home LAN, 192.168.1.0/24 and a DHCP range of 192.168.1.100 to 192.168.1.254](images/add-subnet.png)

## 3. Run a scan

The quickest way: on the **Subnets** page, click **▶ Scan** on your subnet's row. It scans with the standard settings (top 1000 ports + service/version + OS detection). The button turns into **■ Stop** with the progress while it runs.

Want to choose the options? Open **Scans → Run**. It's a visual nmap builder:

- **Target** — pick the subnet you just added.
- **Profile** — start with one of the built-ins:
  - **Quick** — discovery only (who's online). Fast, no port scanning.
  - **Standard** — top 1000 ports + service/version + OS detection. A good default.
  - **Full** — all 65,535 ports. Thorough but slow.
- A live **Command preview** shows the exact `nmap` command that will run.

Click **▶ Run scan**. The **Scan Log** sub-tab shows live progress (discovering → scanning %, with an elapsed timer) and how long each run took. Only one scan runs at a time — see **[[Scanning]]**.

> **First time and nothing shows up?** In Docker this almost always means bridge networking — nmap can't reach your LAN. See **[[Installation]]** (host networking) and **[[Troubleshooting]]**. If the scan shows **error**, the red text is nmap's own explanation.

## 4. Read the results

Open the **Hosts** page — every discovered device is listed with its IP, hostname, MAC, vendor, type, OS, open ports and last seen, plus a **liveness dot** (green = online). Click a row to open its detail panel (info, links, ports, services, analysis, SSH, changes).

- The green/red/grey dot is **liveness** — Boltarr keeps pinging each host to see if it's up.
- **static / dynamic** badges come from the DHCP range you set.
- Hover over a cell and click the **✎** pen to fix a name, type, vendor, OS, MAC or note right in the table. Or click a host and use **Edit** for everything else. A name you type stays — later scans won't overwrite it. See **[[Hosts]]**.
- The **🔍** search in the top bar (or press `/`) finds any host or service by IP, name, MAC, vendor and more. See **[[Search and Export]]**.

![the Hosts page right after a first scan, with a few hosts and their liveness dots](images/first-scan-hosts.png)

## 5. Where to go next

- **Visualize it** — the **Topology** page draws your network as a graph; drag nodes, draw connections, color VLANs. Its **Hierarchy** view shows the same network as a tree. (Containers/VMs connect to the *host they run on* via a virtual link — see **[[Topology and VLANs]]**.)
- **Track services** — add the services each host runs, and turn on **uptime monitoring**. See **[[Services and Monitoring]]**.
- **Automate it** — set up **[[Scheduled Scans]]** (Scans → Schedules) so Boltarr keeps itself current, and **change alerts** so you get pinged when something changes.
- **Tune everything** — see **[[Configuration]]**.
