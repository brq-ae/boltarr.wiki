# Topology & VLANs

## Topology graph

![Boltarr topology graph](https://github.com/user-attachments/assets/3160b436-bf27-490f-8357-4627a36f12c7)

*Solid links are wired (with negotiated speeds), dashed are Wi-Fi, and dotted links are containers pinned to their host.*

The **Topology** page draws your network as an interactive graph. It has two views at the top left: **Graph** (the map) and **Hierarchy** (a tree, see below).

- **⊞ Subnets ▾** — show or hide whole subnets on the map (see **Hiding a subnet** below).
- **Drag** nodes to arrange them. Boltarr saves the layout on its own a moment after you let go, so every browser and device shows the same map. Your zoom and position on the map are kept per browser; a browser seeing the map for the first time shows all of it.
- **↶ Undo** (or **Ctrl+Z**, **⌘Z** on a Mac) puts back your last move, up to 20 moves, including **Arrange selected in grid**.
- New devices that have no saved spot yet are placed next to a device they're linked to, or in a tidy row under the map, instead of piling up in one place.
- **Click** a node to open its host panel. **Hover** a node to see the name the network reports, when it differs from yours.
- **Right-click** a node for **Edit**, **Analyze**, **Select all in "subnet"**, **Arrange selected in grid** and **Delete host**. Right-click the empty map to select a whole subnet, or **Select unassigned hosts** (devices outside all your subnets).
- **Node color** shows the device type (router, server, container, workstation, camera, tv, AP…). Open **Legend** to see the colors.
- **⬡ Analyze Network** asks your AI model to review the whole network. See **[[AI Assistant]]**.

![the Topology toolbar (Graph | Hierarchy, Analyze Network, VLANs, Link, Multi-Link, Undo) above a small demo map](images/topology-toolbar.png)

### Drawing links

- **◎ Link** — tap the first device, then the second. A dialog asks for the details.
- **⊕ Multi-Link** — tap one source device, then several targets, then **Link (N)** to connect them all at once (for example a switch to all its devices).
- Each link has a **Link type** — **Wired — Ethernet**, **Wired — Fiber**, **Wired — DAC**, **Wireless — WiFi** or **Virtual** — and optionally a **Port mode** (**Access** or **Trunk**), a **Speed** (10Mbps to 400Gbps), a **Label** (for example "uplink") and VLANs.
- Click a link on the map to **Edit Link** or **Delete** it. You can also add links from a host's **Links** tab.

On the map, Wi-Fi links are dashed, DAC links long-dashed, virtual links dotted, and trunk links thicker.

### Hiding a subnet

Right on the map, click **⊞ Subnets ▾** in the toolbar: each subnet has a row with its device count; click it to hide its devices from the graph (**⊘**) or show them again (**👁**). **Show all** brings every subnet back. When any subnet is hidden, the button says so, for example **Subnets (2 hidden)**, so you always know why devices are missing. You can do the same on the **Subnets** page with the **👁** in a subnet's **Map** column; both are the same switch, remembered on all your devices. The subnet's **⋮ → Show on map** jumps to the graph with that subnet's devices selected. See **[[Subnets and IP History]]**.

## Hierarchy

> 👁 **View level:** Hierarchy is shown from Intermediate. At Basic it's hidden, unless you already use it. See **[[View Levels]]**.

**Topology → Hierarchy** shows your network as a tree: the gateway at the top, then what's connected below it.

- **Level 1 (L1)** is set by hand: open the gateway's **Edit** dialog and tick **Gateway (Level 1)**.
- **L2 and below** are worked out from your links. Each row shows the link type (and port mode) to its parent.
- Devices with no path to a gateway are listed under **Unassigned — no path from gateway**.
- **Link** / **Multi** on a row jump to the graph to draw a link from that device.
- **↻ Recalculate** rebuilds the tree; **⎙ Print / PDF** prints it.

![Topology → Hierarchy with a gateway at L1, a switch at L2 and a few devices under it](images/topology-hierarchy.png)

## Modeling containers & VMs

Connect a container/VM to the **host it runs on**, using the **Virtual** link — *not* to the switch.

So: `NUC → switch` (wired cable), and `container → NUC` (virtual link).

Since v0.42.0 that link means **"runs on"**: the host is drawn as a box with its containers and VMs inside, and their panel says where they run. See **[[Containers and VMs]]**.

**Why:** a container has no cable of its own — it goes out through its host's network card (and on bridge networking it sits behind the host's NAT). Drawing it to its host matches reality, shows what fails together (host down → its containers down, which lines up with the host↔service correlation in **[[Services and Monitoring]]**), and keeps the graph tidy.

> **Rule of thumb:** physical boxes connect to what they're *cabled* to; virtual things connect to the machine they *run on*, via the virtual link.

## VLANs

> 👁 **View level:** ◈ VLANs and ⊕ Multi-Link are Advanced only. At Basic and Intermediate they're hidden, unless you already use it. See **[[View Levels]]**.

Click **◈ VLANs** to open the **VLAN Manager**. Define each VLAN once — **Tag (1–4094)**, **Name** and **Color** — then add it to links. Set a link's **Port mode** to **Access** (one VLAN) or **Trunk** (several VLANs) to pick its VLANs. The graph colors links by VLAN, so you can see at a glance which segments carry which VLANs. A trunk draws one line per VLAN, with a white line for the native (untagged) VLAN; tick **Tagged only** to leave the white line out.

## Services topology

> 👁 **View level:** Services → Topology is shown from Intermediate. At Basic it's hidden, unless you already use it. See **[[View Levels]]**.

The **Services** page also has a **Topology** view — a graph of services and the hosts they run on, including dependencies you've defined (for example "app depends on database"). See **[[Services and Monitoring]]**.
