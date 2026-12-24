# Troubleshooting & FAQ

## Scanning finds nothing (or no MAC addresses) in Docker

**Cause:** Docker's default **bridge** network. Boltarr gets a private Docker IP behind NAT, so nmap can't ARP your LAN — no discovery, no MACs, degraded liveness.

**Fix:** run with **host networking** (`network_mode: host` + `NET_RAW`/`NET_ADMIN`). See **[[Installation]]**. This is the #1 first-timer issue.

## My router shows device names but Boltarr doesn't

**Cause:** Boltarr gets names by asking DNS (a reverse lookup), not from the router's device list. Usually the Boltarr machine asks Google or Cloudflare directly, or the router / Pi-hole / AdGuard isn't set up to answer for local devices.

**Fix:** on the Boltarr machine, run `nslookup <a device's IP>`. If it finds no name, follow **[[Device Names and MACs]]**. If it does, the name shows after the next scan.

## "permission denied while trying to connect to the Docker…"

The full message is *"permission denied while trying to connect to the docker API at unix:///var/run/docker.sock"* (older Docker: *"…to the Docker daemon socket…"*). Run the command with `sudo` in front, e.g. `sudo docker compose up -d`.

## `docker-default profile could not be loaded` (AppArmor)

**Cause:** you're running Docker inside an **unprivileged LXC** (e.g. Proxmox), which can't load AppArmor profiles into the host kernel.

**Fix:** uncomment in `docker-compose.yml`:
```yaml
    security_opt:
      - apparmor=unconfined
```
It's safe — Proxmox applies its own AppArmor to the whole LXC. Keep `network_mode: host`.

## Something looks broken right after an update

**Cause:** your browser is still using the old page files.

**Fix:** refresh Boltarr once with **Ctrl+Shift+R** (Cmd+Shift+R on Mac). After that a normal reload is enough.

If a **button does nothing** after updating, it may be the strict browser security rule. Check **Settings → Login & Security** for blocked items. As a stop-gap you can set `BOLTARR_ALLOW_INLINE_SCRIPTS=1` in the container's environment and restart — and please [open an issue](https://github.com/brq-ae/boltarr/issues). See **[[Login and Security]]**.

## My script gets "Missing X-Boltarr header" (403)

**Cause:** since v0.26.2, every change through the API (POST / PUT / PATCH / DELETE) must carry the header `X-Boltarr: 1`, even with login off. This blocks forged requests from other websites. The Boltarr page always sends it.

**Fix:** add `-H "X-Boltarr: 1"` (or the same header in your tool) to your script's requests. See **[[Login and Security]]**.

## A service behind a reverse proxy now shows **down**

**Cause:** since v0.27.0, a web (HTTP(S)) check counts a **5xx** reply as **down**. A 502 or 503 from a reverse proxy usually means the proxy is up but the app behind it isn't answering — so this is often a real problem that was hidden before.

**Fix:**
1. Open the service's URL in a browser. If you see a proxy error page, the app behind the proxy really is down.
2. If that reply is **normal** for this service, enter it in the service's **Accepted replies** box, e.g. `200-399,503`. The **hints** link next to the box explains the numbers.

401, 403, 404 and redirects still count as up. See **[[Services and Monitoring]]**.

## A monitored service shows grey "Not set up"

**Cause:** monitoring is on, but there's nothing to check: an **HTTP(S)** check with no **URL**, or a **TCP** check with no **port**.

**Fix:** add the URL or port (or change the **Monitor check** type). It sends no alerts until then.

## A service shows **Paused** or **Maint** and doesn't alert

That's a pause. Someone (or an AI card) slid the **Monitor** switch off and chose **Pause**. Hover over the switch to see the reason and the end time. Slide it back on to resume now, or wait — with an **Until** time it resumes by itself. See [Pause and maintenance](Services-and-Monitoring#pause-and-maintenance).

## A scan says "completed with problems"

**Cause:** some hosts couldn't be scanned in full — usually because one took longer than **Time limit per host** (default 15 minutes, set in **Scans → Run**).

**What it means:** the rest of the scan worked. Open **⚠ N hosts couldn't be scanned** on the scan's row to see which hosts and why. Their ports are **left as they were** — they are not marked as closed.

**Fix:** since v0.46.2 a device that runs out of time gets a longer second try at the end and then a quick ports-only look, so its ports are still updated ("…updated with a quick look" is information, not an error). If a device is skipped even after the quick look, raise **Time limit per host** (0 = no limit), use a lighter profile for it, or check that the host isn't overloaded. See **[[Scanning]]**.

A scan that **failed** completely shows nmap's own error in red on its row.

## A scan is "waiting" (or says "A scan is already running")

**Cause:** Boltarr runs **one scan at a time**, so scans can't overlap.

- A **scheduled** scan that comes up while another one runs is put in a queue. It shows **waiting** (*"waiting for the scan before it to finish"*) and starts by itself when the scan before it finishes. Click **■** to drop it.
- A scan you start **by hand** while another runs is refused with *"A scan is already running — wait for it to finish (or stop it), then try again."*

A running or waiting scan can't be deleted — stop it first. See **[[Scheduled Scans]]**.

## After a Restore, pages show errors

Since v0.20, **Restore** swaps the data in place — no restart is needed. If a page still shows errors right after a restore, reload the browser. If that doesn't help, **restart Boltarr** (`docker restart boltarr`); nothing is lost. Restore refuses to run while a scan is running. See **[[Backup and Restore]]**.

## The public status page won't update / shows the wrong section

- **Not updating at all:** Boltarr pushes on state changes + a heartbeat about every minute. Go to **Settings → Status page** and look at the line under **🌐 Push now**: **Last push failed** shows the reason. Press **Push now** to try again, and check the URL and token match the status app.
- **"Push is LAN-only" / 403:** the **Status app URL** must be the page's **home-network** address (e.g. `http://192.168.1.20:12102`), not your public `https://status.example.com` address. Updates through a reverse proxy, or from a public address, are refused.
- **"Too big (413)":** the status app is an old image with a 512 KB limit. Update the status app image (the new limit is 4 MB).
- **Stale content:** the status app only displays the **last** payload Boltarr sent. If you updated Boltarr, make sure the *running* Boltarr is the new version, then push again.
- **Problems says "Your status page is an older version":** update the status page image (`brqae/boltarr-statuspage`). Until then it shows the old look.
- **A device disappeared after updating to v0.39.0:** updating unticks every device's public tick once, to be safe. Tick it again in **Settings → Status page → 👁 What visitors see**.
- **A router/AP/switch shows under "Devices" not "Network":** the split is by **device type**. Set the device's type to router/gateway/switch/unmanaged-switch/firewall/ap (Edit Host → Device Type), then it lands under **Network**.
- **A public service is missing:** a service shows only when it's public **and** monitored or paused. If monitoring was turned fully **off**, it leaves the page.
- **Two Boltarr instances** both pushing to the same status app will overwrite each other — only one should have the push enabled.

## The status page says "Status unknown"

**Cause:** no update has arrived from Boltarr for longer than the limit (**Show "Status unknown" after**, default 5 minutes). Boltarr normally pushes about every minute, so this means Boltarr is stopped, or it can't reach the status app.

**Fix:** check Boltarr is running, then look at **Last push failed** under **Push now** in **Settings → Status page**. The page goes back to normal with the next successful push. If your Boltarr is often busy or restarts on purpose, raise the minutes.

## Where is the status page's Login button?

Since v0.39.0 the status page has **no login and no admin panel**: it only shows what Boltarr sends. Set everything in **Boltarr → Settings → Status page**. To see private equipment from outside, use Boltarr over a VPN. See **[[Public Status Page]]**.

## Schedules / quiet hours / digest fire at the wrong time

**Cause:** the server clock is usually UTC.

**Fix:** set **Settings → General → 🌍 Timezone** to your zone (e.g. `Europe/London`). All time-of-day logic (schedule times, quiet hours, digest) and all displayed times then use it. Repeating schedules keep their time across daylight-saving changes.

## How should I model containers / VMs in the topology?

Connect a container/VM to the **host it runs on**, using the **virtual link** — not to the switch. So: `NUC → switch` (wired), `container → NUC` (virtual).

Why: a container doesn't have its own cable — it egresses through its host's NIC (and with bridge networking it's behind the host's NAT). Drawing it to its host reflects reality, shows the real failure domain (host down → its containers down), and keeps the graph tidy. Rule of thumb: *physical boxes connect to what they're cabled to; virtual things connect to the machine they run on.*

## I'm not getting ntfy alerts

Check, in order:
1. **Notifications enabled** and the **topic subscribed** in your ntfy app (**Settings → Alerts → 📱 Where alerts go (ntfy) → 📲 Send test**).
2. **The last send result**, under **Send test**. **Last send failed** shows ntfy's own error (wrong server, topic, or token; server unreachable). **N alerts waiting to be sent** means alerts are kept and will go out as one message once ntfy answers.
3. **Quiet hours** — alerts are held during the window and delivered when it ends.
4. **Change-alert scope** — **Settings → Alerts → 🔔 Device & network alerts → Alert for**. If set to **Static hosts only**, only static hosts alert; **unknown**-classified hosts *never* alert. Set a subnet's DHCP range so hosts classify correctly (**[[Subnets and IP History]]**).
5. **Per-host opt-outs** — the host's **Edit** dialog may have **Don't tell me when this device is away** ticked.
6. **Silent schedules** — scans from a **🔕 Silent** schedule send no scan summary (their changes still go into the digest).
7. **Service-down alerts** need the service **monitored** (not paused, not "Not set up"), and only fire after the grace period (**Alert after service down for**). If its host is offline and the host's offline alert was sent, the service alerts are held — you get the one host alert instead.

![the red "Last send failed …" line under Send test in Settings → Alerts → 📱 Where alerts go (ntfy), with an example error](images/troubleshooting-ntfy.png)

## The AI says it "ran out of room"

**Cause:** the model's **context window** — how much text it can read at once — is full. On a big network, Boltarr's notes about your devices plus the conversation can fill a small window.

**Fix (Ollama):**
1. Go to **Settings → AI → Context (tokens)** (default 8192) and raise it, e.g. to 16384.
2. Below the box, Boltarr shows **how much this model can read at most**, and how it's loaded now: the memory it uses and whether it's **all on the GPU**. If part of it runs on the CPU, answers get slow — pick a smaller size, or a smaller model.
3. The new size takes effect with the next question.

For other providers, try a shorter question or another model. Or ask about a smaller part of the network. A reply that got cut off is marked *"reply cut off: the AI ran out of room"*. See **[[AI Assistant]]**.

## Do I need the AI features?

No — AI is fully optional. Leave the provider on **none** and everything else works. (The digest's AI summary and outage **Explain** then just leave out the AI part.)

## Is my data private?

Yes. Everything is stored locally in `data/boltarr.db` + `data/config.yaml`. The only outbound data is what *you* enable: ntfy alerts, the sanitized status-page push (public names only, never IPs), and AI requests to the provider you configure.

---

Still stuck? Open an issue: https://github.com/brq-ae/boltarr/issues
