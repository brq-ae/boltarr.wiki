# Welcome to the Boltarr Wiki

**Boltarr** is a self-hosted network dashboard for mapping, monitoring, and analyzing your local network. Scan subnets with nmap, see your topology, track devices and services, watch uptime, get change alerts, and (optionally) chat with an AI assistant that knows your live network.

This wiki shows you how to use Boltarr, from install to day-to-day. New here? Follow the path below.

![the Boltarr dashboard (Topology graph with the sidebar and top bar) as a first look](images/home-dashboard.png)

## Start here

1. **[[Installation]]** — get Boltarr running (Docker, Proxmox/LXC, Unraid, or manual).
2. **[[First Scan]]** — add a subnet and discover your network in a few clicks.
3. **[[Login and Security]]** — set a password so only you can change things.
4. **[[Configuration]]** — every setting explained, with a sample `config.yaml`.
5. **[[View Levels]]** — Basic, Intermediate or Advanced: show as little or as much as you like.
6. **[[Troubleshooting]]** — answers to the common "why isn't this working?" questions.
7. **[[FAQ]]** — short answers to common questions: data, permissions, AI, who maintains it.

## Find your way around

- **Start here:** [[Home Screen|Home screen]] — what Boltarr opens on: the answer first, then what needs you
- **Network:** [[Scanning]] · [[Scheduled Scans]] · [[Subnets and IP History]] · [[Hosts]] · [[Device Names and MACs]] · [[Search and Export]] · [[Topology and VLANs]] · [[SSH Keys]]
- **Monitoring & alerts:** [[Services and Monitoring]] · [[Change Tracking and Alerts]] · [[Problems]] · [[Notifications]] · [[Public Status Page]]
- **AI:** [[AI Assistant]] — chat, AI cards you confirm, Analyze, Explain on outages, digest summary
- **Security & data:** [[Login and Security]] · [[Backup and Restore]]

## Good to know before you start

- **Network scanning needs host networking in Docker.** nmap can't discover your LAN from Docker's default *bridge* network. See **[[Installation]]**. This trips up most first-timers.
- **AI is optional.** Boltarr works fully without it. When you use it, the AI only *suggests* changes; nothing happens until you click.
- **Your data stays local.** Everything lives in a small SQLite database and a config file under `data/`. Its pages load nothing from the internet (no outside scripts or fonts), so Boltarr works offline too. Boltarr only contacts the internet for things you set up: alerts, an online AI, the optional internet check.
- **Back it up.** **Settings → Data → ⬇ Backup** makes a password-protected backup. See **[[Backup and Restore]]**.

## Links

- **Project:** https://github.com/brq-ae/boltarr
- **Releases / changelog:** https://github.com/brq-ae/boltarr/releases
- **Report an issue:** https://github.com/brq-ae/boltarr/issues
