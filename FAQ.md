# FAQ

Short answers to the questions people ask most. Each one links to the page with the details.

## Does Boltarr send any data out?

No. There is no usage tracking and no update check, and the page loads no outside scripts or fonts, so it works fully offline.

Boltarr only connects out to services **you** switch on: ntfy or Telegram for alerts, and an AI provider if you set one up. Self-hosted ntfy and a local Ollama keep everything on your own network. See **[[Notifications]]** and **[[AI Assistant]]**.

## Why does it need host networking and NET_RAW / NET_ADMIN? Is that safe?

nmap needs them to see your network properly: to find devices, read their MAC addresses and ping them. On Docker's default bridge network, Boltarr only sees a private Docker address, so it can't discover devices or read MACs.

What this means: the container shares the host's network and can send raw network packets. It doesn't get access to the host's files beyond its own `./data` folder. Because Boltarr holds your network map, run it on a box you trust and don't expose it to the internet. Turn on the login in **[[Login and Security]]**.

If you only want monitoring and no scanning, the compose file has a commented bridge option. See **[[Installation]]**.

## Do I need the AI part?

No. Everything works without it: scanning, alerts, uptime checks, topology and the status page. AI is off until you set it up.

If you want it, you can run it locally with **Ollama**, so nothing leaves your network. OpenAI-compatible APIs and Anthropic are also supported.

## What does the AI see, and can it change things?

It gets a summary of your network: device names and addresses, status, uptime, recent changes and outages. If you use a cloud provider, that summary is sent to them. Use Ollama if you'd rather it stays home.

The AI can only **suggest** actions, such as setting a note or a name, starting a scan, or pausing a check. Boltarr checks each suggestion, and nothing happens until you click **Do it**. Nothing destructive is possible. See **[[AI Assistant]]**.

## Why is the first scan slow?

The standard scan checks the top 1,000 ports on every device it finds, plus service and OS detection. On a full home network (a /24) that takes a while: about 20 minutes on a Raspberry Pi 3, and less on a faster machine.

To just see who's online, run the **Quick** profile: it skips the port scan. See **[[Scanning]]**.

## Does it run on a Raspberry Pi, Synology, TrueNAS…?

Yes, on Intel/AMD and **64-bit** ARM (Raspberry Pi 3, 4 and 5 with a 64-bit system, ARM NAS boxes). Step-by-step pages:

[[TrueNAS|Install on TrueNAS]] · [[Synology|Install on Synology]] · [[QNAP|Install on QNAP]] · [[ZimaOS / CasaOS|Install on ZimaOS and CasaOS]] · [[Portainer, Dockge or OpenMediaVault|Install with Portainer Dockge or OpenMediaVault]] · [[Raspberry Pi, Unraid, Proxmox|Installation]]

## Is it free? What's the license?

Yes, free and open source under the **Apache 2.0** license.

## Was Boltarr made with AI?

Yes, heavily. Boltarr is built with an AI coding assistant. I decide what gets built, test it on real networks and hardware, and release it. There's an automated test suite, and every release is checked before it goes out.

If you find something wrong, please **[open an issue](https://github.com/brq-ae/boltarr/issues)**.

## Is there an API?

Yes, a **read-only** one (v0.32.0): other apps can read your devices, services, subnets and changes with an API key. Keys can only read, can be limited to the addresses you choose (also behind a reverse proxy), and can be revoked at any time. See [API Keys](API-Keys).

## Is it safe to run with login off?

On a home network you trust, it works — but know what it means: **anything on your network can see and change everything in Boltarr**, including downloading a backup with your saved tokens (ntfy, Telegram, status page, AI key). Boltarr says so in a bar at the top while login is off. Turning on login takes a minute: **Settings → Login & Security**. See [Login and Security](Login-and-Security).

## Who's behind it? Will it be maintained?

It's built and maintained by me, under my brand **brq.ae**. I plan to keep maintaining it for the foreseeable future. If that ever changes, I'll announce it here, and to the best of my ability I won't leave the project dead.
