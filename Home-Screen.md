# Home screen

![Boltarr's Home: "Prowlarr is down" at the top, then Needs attention, new devices, recent changes, number boxes, least reliable services and what's coming up](images/home-screen.png)

*Since v0.41.0 Boltarr opens on **Home**: the answer first ("is everything OK?"), then what needs you.*

## What's on it

Top to bottom, always in the same order:

1. **The answer**, in one sentence:
   - *All good: 23 devices home, 12 services up*;
   - *Plex is down (12m)*, or *3 things need your attention*;
   - *Your internet is down since 14:02 (12m). Your devices at home are fine.* (only with the [internet check](#internet-check) on).
2. **Needs attention:**
   - monitored **services that are down**;
   - **devices that should always be on and are offline** (see [Which devices count](#which-devices-count));
   - devices that should always be on and **haven't been seen for a while**: *"old-kodi hasn't been seen for 75 days — Server is a type that should always be on"*;
   - **Login is off**, when you haven't set a password (see [Login](#login-is-off)).

   When a machine is offline, its containers and VMs are on the same line: *"Unraid is offline, along with 12 containers and 2 VMs"* (see **[[Containers and VMs]]**).

   Your PC or phone going offline is daily life, so it's never listed here. "A while" is **Settings → Monitoring → IP History → Stale after** (30 days by default).
3. **New on your network**, in the last 24 hours, with the maker (*"Samsung device"*). **Name it** opens the device's Edit window; once named, it's no longer "new". A device using a **private Wi-Fi address** (most phones) says so, because it may show up as new again.
4. **Recent changes**, in the last 24 hours and in plain words: *"NAS was offline for 4m"*, *"Plex went down"*, *"A new device joined"*. **+N more in Activity** opens the full list.
5. **Number boxes**: devices home, services up, networks. Each opens its page.
6. **Least reliable**: the 3 services with the lowest uptime over the last 7 days, only those under 100%. The block disappears when everything is perfect.
7. **Coming up**: the next scheduled scans and planned maintenance.
8. **Open the map**: your network map, one click away.

Tap any row to open that service or device. The only button on a row is **Name it**: Home is for looking, and you act in the panel it opens.

> 👁 **View level:** Basic shows 1–3 and the map link. Intermediate and Advanced add 4–7. Advanced also shows addresses next to names. See **[[View Levels]]**.

Home refreshes by itself once a minute while it's on screen. It asks Boltarr for one small summary, and when nothing changed Boltarr answers "nothing new".

## Favourites

*Since v0.43.0.* Pick the devices you want to see at a glance, even when everything is fine. Open a device and tap **☆ Favourite** next to its name: it turns **★ Favourite** and the device gets a tile on Home. Tap it again to remove it. Favourites are saved in Boltarr, so every browser and phone shows the same ones, and they're kept in backups. A favourite stays a favourite when its address changes or when it's merged with another device.

**Where:** in Home's right column, under the number boxes and above **Least reliable** (at the Basic view level, first in the right column). On a phone the same block comes just above Least reliable.

**Each tile** shows a dot (its shape changes with the state, so it doesn't rely on colour), the name, and one fact:

| Tile says | When |
|---|---|
| **Online · up 12 days** | It's online, and has been since then (*up 30+ days* past Boltarr's 31 days of history) |
| **Offline for 25 min** | It's offline |
| **Away for 3 h** (grey) | It's offline and you set *Don't tell me when this device is away* (phones, laptops) |
| **In maintenance** (🛠) | Planned maintenance covers it right now |
| **Not checked yet** | Boltarr hasn't checked it yet |

At **Advanced**, its address shows under the name. Online favourites come first, then the rest, by name. Tap a tile to open the device. With more than 8, Home shows the first 8 and **Show all N**.

This board is only "which of my favourites are online". Problems still go to **Needs attention**, so an offline favourite that should always be on is listed there too.

## Which devices count

Since v0.41.1 the **device type** decides (set it in the device's **Edit** window). The type list is split into two groups, and a hint under it says which one you picked:

| Always on: listed on Home when offline | Comes and goes: offline is normal |
|---|---|
| Router, Gateway, Modem (internet box), Firewall, Switch, Switch (simple, no settings), Access point, Server, NAS, VM, Container, Camera (wired, always on), UPS (battery backup), Hub (smart-home bridge) | PC, Workstation, Laptop, Phone, Tablet, TV / media player, Game console, Printer, Smart home (plugs, bulbs, sensors), Unknown |

- **Unknown** counts as *always on* only when it has a fixed address (outside your DHCP range, or marked static). If some devices have no type, Home says *"N devices have no type… Give them a type"*, which opens Hosts filtered to them.
- **Alerts don't change:** if your PC's or phone's online/offline alerts are on, you still get them, for example on Telegram. The type only decides what Home calls a problem.
- A NUC or Raspberry Pi that runs things 24/7: set it to **Server**. A battery doorbell: **Smart home**.

## "Don't tell me when this device is away"

A printer you only use now and then isn't a problem when it's switched off. Tap its line on Home, and in its panel press **Don't tell me when this device is away**. Boltarr then:
- sends no phone alerts when it goes offline or comes back;
- doesn't list it on Home.

It stays like that until you switch it back: the device gets a **🔕** in Hosts, and its panel has **Tell me again**. It's the same switch as in the device's Edit window, renamed so it says what it does.

## Start somewhere else

**Settings → General → Start page** chooses the page Boltarr opens on **in this browser**: Home, Map, Services, Hosts or Activity. Your phone can start on Home while your computer starts on Services. A bookmark to a page (for example `…/#topology` on a wall display) always opens that page.

## Internet check

**Settings → Monitoring → 🌐 Internet check** answers *"is it the internet, or my stuff?"*. It's **off until you turn it on**.

- **Check every:** 1 minute, 5 minutes, 15 minutes or 1 hour.
- **Public addresses to try:** up to 3. The default is `1.1.1.1, 9.9.9.9` (Cloudflare and Quad9). Only public IP addresses are accepted:
  - not names, so a DNS or Pi-hole problem can't fool it;
  - not home addresses, which can't tell you anything about the internet.
- Boltarr briefly opens a connection to them and closes it again. **Nothing about your network is sent.**
- It says **down** only when **all** the addresses fail **3 checks in a row**, so one provider having a bad moment isn't an outage.

When the internet is down, Home says so at the top. **Activity → Changes** keeps a row: *"The internet was down 14m (02:10–02:24)"*. It never pauses or holds your alerts. Phone alerts sent through ntfy.sh or Telegram simply wait until the internet is back.

## Login is off

While no password is set:
- a small **🔓 Login off** marker sits in the top bar on every page (on a phone, just 🔓). Tap it for what it means and **Set a password**. It stays until a password is set.
- Home's **Needs attention** starts with *"Login is off — any device on your Wi-Fi, including a kid's laptop, can see and change everything"*, with **Set a password** and **Not now** (hides that row for 30 days in this browser).

On a brand-new install it's a step in the checklist instead. See **[[Login and Security]]**.

## A brand-new install

Until Boltarr has found your first devices, Home is a short checklist, one step at a time:

1. **Add your network** (usually done in the welcome window).
2. **Find my devices**, with live progress (*"Scanning… found 12 so far"*). If a scan finds nothing, the hint points to the Docker network fix.
3. **Protect Boltarr with a password** (optional).
4. **Keep an eye on something important** (optional).
5. **Send a message to my phone when something breaks** (optional).
6. **Tell me when the internet is down** (optional).

You can skip the optional steps. Your skips are remembered in that browser. Steps you haven't done show later in a small **Finish setting up** box on Home, until they're done or skipped.

## Notices at the top of the page

Warnings such as *"ntfy alerts aren't being sent"* now sit **inside** the page, under the top bar, and push it down instead of floating over it. Windows and the phone's device panel always cover them, never the other way round. Only one shows at a time, most serious first; the others fold into **1 more notice ▾**. A notice that turns up while you're tapping waits until you change page or stop for 2 seconds, so nothing jumps under your finger.
