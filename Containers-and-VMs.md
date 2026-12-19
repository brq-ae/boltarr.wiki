# Containers and VMs: which machine they run on

*Since v0.42.0 Boltarr knows which machine each container or VM runs on. When it goes offline you can see where it lived, and when that machine is offline Boltarr says so once instead of listing everything on it.*

> **Only devices with their own address.** A container that shares its machine's address (Docker's usual "bridge" network) isn't a separate device in Boltarr: it shows as ports and services on that machine. This page is about containers on their own address (macvlan / br0) and about VMs.

## In the device panel

Give the device the type **Container** or **VM** (in its **Edit** window). Its panel then shows, in the **Info** tab next to Device type:

- **Runs on: Unraid →**. Tap the name to open Unraid's panel. At the **Advanced** view level its address shows under the name.
- When Unraid is offline: *"Unraid is offline, so this container is too."*
- **Change** picks another machine.
- **Runs on: ? Which machine is this on?** when it isn't set yet. It opens a list of machines with a search box. Boltarr **never guesses** and nothing is picked for you: one tap on a row sets it. Machines that are likely come first, with a plain fact:
  - *"Plex here checks this address"*: one of that machine's services has this device's address as its **Container IP**;
  - *"runs 6 in this network"*: that machine already runs 6 containers or VMs in this device's network.
  
  Then servers, NAS boxes and VMs, then everything else.
  
  After you pick, a message says *"Runs on docker-host"* for 20 seconds (it glows at first so you notice it), with **Undo**, which puts back exactly what was there before, and **Set more on docker-host…**, which opens that machine's tick list (below) to set many at once.
- After a week offline: *"Offline 9 days. Gone for good?"* **Forget it** deletes the device (with the usual confirm).

The (?) next to **Runs on** explains what a container and a VM are.

On the **machine's** own panel:
- **Running on this machine: 12 containers, 2 VMs →** opens the list. Offline ones come first, each with **Forget**.
- **Add what runs here…** opens a list of every container and VM with tick boxes and a search box, so you can set many at once. One that runs elsewhere says *"now on proxmox"*; ticking it moves it here.

## Rules

- Only a **Container** or a **VM** can run on another machine.
- Any device can be the machine **except a container**. A VM can hold containers too (Docker inside a VM on Proxmox).
- Each container or VM runs on **one** machine.
- Changing a device's type away from Container or VM stops it "running on" anything. The dotted line stays on the map as an ordinary Virtual link.

## On the map

The machine is drawn as a **box** with its containers and VMs inside.

- **Tap the box** (its edge or its title) to fold or unfold it. Folded, only the machine shows, with *"Unraid · 12 containers, 2 VMs ▸"* on top. A machine with **more than 5** starts folded. Your choice is saved in Boltarr, so every browser shows the same map.
- **Unraid is offline:** the box turns grey with a red dashed edge, its title says *offline*, and what's inside is dimmed.
- **Nothing moves on its own.** If a container sits far away on the map, the box starts folded. When you unfold it, Boltarr asks once: **Gather them inside Unraid?** It's an ordinary map move, so **↶ Undo** takes it back. Right-click the box for **Gather them next to it** any time.
- The dotted line between a container and its machine is replaced by the box.
- **Topology → Hierarchy** lists each container and VM under its machine.

### Drawing it yourself

Drawing a **Virtual** link on the map between a container (or VM) and another device sets "Runs on" too: one thing, shown in both places. The container end is always the one that runs *on* the other, whichever way you drew it. Between two VMs (or two containers) Boltarr can't tell which runs on which, so set it in the panel instead.

### Virtual links you drew before v0.42.0

They are **never changed silently**. The first time you open the map, Boltarr lists the ones that join a container or VM to another device: *"Draw these containers and VMs inside their machine?"*. Untick any that mean something else (for example two network cards of one machine) and press **Use the ticked ones**. **Not now** doesn't ask again; right-click the map background → **Containers/VMs from Virtual links…** to see the list later.

## On the Services map

**Services → Topology** shows the chain: **Unraid ─runs on→ plex-container ─ Plex**. When Unraid is offline, its line turns red and a note says *"Unraid is offline, so what runs on it is down too."*

## On Home

When a machine is offline, Home shows **one** line for it: *"Unraid is offline, along with 12 containers and 2 VMs"*, not thirteen. A container that's offline while its machine is up is listed on its own, and its line says *"Runs on Unraid"*. "Runs on: ?" is never a Home problem: setting it is in the panel.

## Good to know

Like every link in Boltarr, "runs on" is tied to the device's **address**. A container recreated with a new address shows up as a new device without a machine; **Forget** the old one and set the new one.
