# Glossary

*Every term Boltarr explains with an ⓘ, in one place. Tap the ⓘ after a word in the app to see the same text.*

- **Access port**: A switch port that carries one VLAN only, for a single device such as a PC or a camera.
- **AI model** (Artificial Intelligence): The AI that answers in Chat and Analyze, running on your own computer (like Ollama) or a service (like OpenAI or Anthropic).
- **API key** (Application Programming Interface): A key another app (a dashboard, a script) uses to read Boltarr's data without logging in. It can only read, never change anything.
- **ARP** (Address Resolution Protocol): How devices on the same network find each other's MAC address from an IP address. Boltarr uses it to spot two devices on one address.
- **CIDR** (Classless Inter-Domain Routing): The short way to write a network's range: 192.168.1.0/24 means the 254 addresses from 192.168.1.1 to .254. A smaller number after / means a bigger range.
- **Container**: An app running inside another machine, like Plex in Docker on your NAS. With its own address it shows as its own device.
- **Context size**: How much text the AI model can read at once, counted in tokens (about 4 letters each). Bigger lets it see more of your network but needs more memory.
- **DHCP** (Dynamic Host Configuration Protocol): How your router hands out IP addresses automatically, so each new phone or laptop gets one without you typing anything.
- **DHCP lease** (Dynamic Host Configuration Protocol): How long your router lends an address to a device before it may give it to another one, for example 24 hours. Boltarr uses it to tell a device that left from one that's still there.
- **DHCP pool** (Dynamic Host Configuration Protocol): The range of addresses your router hands out automatically, for example .100 to .199. Devices outside it usually have a fixed address.
- **DNS** (Domain Name System): Turns names like nas.lan or example.com into IP addresses. Your router or a Pi-hole usually does this for your home.
- **Fixed (static) address**: An address that doesn't change: set on the device itself, or reserved for it in your router. Servers and printers usually have one.
- **Gateway**: The device that connects your network to the internet, usually your router.
- **HTTP check**: Boltarr opens the web page, like a browser would, and counts it as up when the page answers correctly.
- **HTTPS / TLS** (Transport Layer Security): The secure, encrypted version of a web connection: the padlock in your browser.
- **IP address**: A device's address on your network, like 192.168.1.20. Your router usually hands it out, and it can change unless it's fixed.
- **MAC address** (Media Access Control): A device's built-in network ID, like a serial number for its network card. Boltarr uses it to recognise a device when its IP address changes.
- **nmap**: The free scanning tool Boltarr uses to find devices and their open ports.
- **ntfy**: A free app and service that shows Boltarr's alerts as notifications on your phone. You subscribe to a topic name, like a private channel.
- **Ping**: A tiny "are you there" message: a device that answers is online. Some devices are set not to answer it.
- **Port**: A numbered door on a device that one app listens on, for example 443 for a secure website or 22 for SSH.
- **Reverse proxy**: A program like Nginx Proxy Manager or Traefik that sits in front of your apps and passes visitors on to them, often to give them a name and HTTPS.
- **Scan**: Boltarr knocks on every address in a range to find devices and their open ports, using a tool called nmap.
- **SSH** (Secure Shell): A safe way to log in to a device from another computer and type commands on it. Common on servers, NAS boxes and Raspberry Pis.
- **SSH key** (Secure Shell): A pair of files that lets you log in over SSH without a password. The public half goes on the device; the private half stays with you.
- **Subnet**: One network and its range of addresses, for example 192.168.1.0/24 = every address from 192.168.1.1 to 192.168.1.254.
- **TCP check**: Boltarr only checks that the port opens, without loading anything. Good for things that aren't websites, like a database.
- **Token**: A long secret code that works like a password between two apps. Anyone who has it can use it, so keep it private.
- **Trunk port**: A cable or switch port that carries several VLANs at once, usually between switches, routers and access points.
- **Uptime**: How much of the time something was working, for example 99.5% over the last 7 days.
- **VLAN** (Virtual LAN): A separate network that shares the same cables and switches, like a guest network kept away from your own devices.
- **VM** (Virtual Machine): A whole computer running inside another one, for example on Proxmox or Unraid.

See also **[[Explanations in Boltarr|Explanations]]** for how the ⓘ works.
