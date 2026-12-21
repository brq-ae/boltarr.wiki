# Search & Export

Boltarr has one search box that finds any host or service, a Search page that lists every match, and an **Export** button that downloads a table as a spreadsheet. This page also covers the table controls (columns, pinning) that help on small screens.

## Global search

The search box sits in the top bar: **Search IP, host, MAC, service…**. Press `/` or `Ctrl+K` (`⌘K` on a Mac) to jump to it from anywhere. On a phone it's the **🔍** button. If `/` gets in your way (voice control, some keyboards), switch it off in **Settings → General → Keyboard**; `Ctrl+K` always works.

It searches as you type and finds:

- **Hosts** by IP, alias IPs, hostname (also the name the network reports), MAC (with or without separators: `aabbcc`, `aa-bb-cc` and `aa:bb:cc` all work), vendor, type, OS, notes and the services on open ports.
- **Services** by name, description, port, URL, host and public name.

Results are grouped into **Hosts**, **Services** and, below Full, **Features**: things your view level hides right now, which open for this visit (see **[[View Levels]]**). Hosts and Services are listed best matches first (an exact IP or name comes before a partial one). Under each result, a grey line says what matched, for example "MAC aa:bb:…", "alias 192.168.1.21", "port 443 https" or "network name …", with the matching part in bold.

- Pick a result (click it, or use the arrow keys and **Enter**) to open its details panel.
- **+N more hosts — show all in Hosts** (or services) opens that page with its filter set to the same text. The Hosts and Services filter boxes use the same matching as the search.
- **Esc** closes the list.

![the top-bar search open with "nas" typed, showing a Hosts group and a Services group](images/search-topbar.png)

## The Search page

The drop-down shows up to 8 results per group. To see **all** of them, click **See all N results on the Search page** at the bottom of the list, or press **Shift+Enter** in the search box.

The Search page lists every matching host (with its type) and service, with no limit. Keep typing in its box to narrow it down. Click a row — or **Tab** to it and press **Enter** — to open its details.

![the Search page with a search for a vendor name listing several hosts and a service](images/search-page.png)

## Export (CSV / JSON)

At Simple and Homelab, Export sits in the **⋯** menu on the toolbar (see **[[View Levels]]**).

Use **⤓ Export ▾** to take your data into a spreadsheet or a script. It's on the **Hosts** list, **Services** and **Hosts → IP History**. Pick:

- **CSV** — for a spreadsheet (Excel, LibreOffice, Google Sheets).
- **JSON** — for scripts.

What you get:

- **The rows you see** — with your search, filters and sort applied. Filter first, then export, to get just the part you need.
- **Every column**, including ones you've hidden in **Columns ▾**. Hosts also get extra columns such as IP type (static/dynamic), Online, Aliases, Source and First seen; open ports include the second address they're on, if any.
- **Dates** as `YYYY-MM-DD HH:MM` in your timezone, so spreadsheets read them as dates. JSON keeps the stored values.
- **Text safe for spreadsheets** — accents and non-Latin letters (for example Arabic) open correctly in Excel. A cell that starts like a spreadsheet formula (`=`, `+`, `-`, `@`) gets a `'` in front, so a device can't sneak a formula into your sheet.

The file is named after the table and the date, for example `boltarr-hosts-2026-11-15.csv`. The export is built in your browser from what's on screen, so nothing extra is sent to the server.

![the ⤓ Export ▾ menu open on the Hosts page, showing CSV and JSON](images/export-menu.png)

## Table columns and small screens

The **Hosts**, **Services**, **Subnets** and **IP History** tables keep one line per cell. A long value ends with "…"; hover over it to see it in full.

- **Columns ▾** — one row per column: tick it to show it, **📌** to pin it, and **−** / **+** to make it narrower or wider (the % shows how wide it is compared with normal). The last column you can see says **fills the rest**: it takes whatever room the others leave, so the table always fills the screen. **Reset widths** at the bottom puts every width back. At Simple some columns start hidden and are listed under **More in Homelab view** (see **[[View Levels]]**). On a phone the menu opens as a panel above the bottom bar. **Esc** closes it.
- **Moving a column line** — with a mouse, drag the thin line after a column's name to make that column wider or narrower. The columns after it slide along and the last column gives or takes the room, so the line follows your mouse, and you can squeeze every column to the left. The last column never gets narrower than its normal width (another column would have to hide). **Double-click** the line to fit the column to its longest value; if that leaves too little room, a column you haven't sized or pinned hides, as on a small screen. With the keyboard, Tab to the line and use **←** / **→** (Shift for bigger steps); **Home** puts the column back to normal, **End** or **Enter** fits the content.
- **Your choices follow you.** Shown and hidden columns, 📌 pins and widths are kept in Boltarr, so every browser and device gets the same tables. A width is kept as "how much wider or narrower than normal", so it fits both a big monitor and a laptop. The first time you open this version, the choices from that browser are copied into Boltarr once.
- **Hiding by itself** — when there's not enough room (for example on a phone), the tables hide their least useful columns first. For Hosts the order is OS → Vendor → Notes → Ports → MAC → Last Seen → Type; for Subnets, DHCP pool → Last scan → CIDR; for IP History, Notes → First seen → Vendor → MAC → Last seen. They come back when there's room again. A column hidden this way is greyed out in **Columns ▾**.
- **📌 Pin** — click the pin next to a column in **Columns ▾** to always show it. With a mouse, a column whose width you set counts as pinned too (on a phone it doesn't, so a width set on a big screen never makes the phone scroll sideways). If the pinned columns don't fit, the table scrolls sideways instead.
- **Sorting** — click a column's name to sort by it (again to reverse). With the keyboard, Tab to the name and press Enter.
- Table headers, and the toolbars on **Topology → Hierarchy**, **Scans → Schedules** and **Activity → Changes**, stay in place while the list scrolls.

![the Columns ▾ menu on a narrower window: one row per column with show, 📌 pin and width; MAC widened to 120% and pinned, several columns hidden for room, Notes filling the rest](images/columns-narrow.png)

## Related

- **[[Hosts]]** — filters, quick edits and the host panel.
- **[[Subnets and IP History]]** — the IP History table.
- **[[Services and Monitoring]]** — the Services table.
