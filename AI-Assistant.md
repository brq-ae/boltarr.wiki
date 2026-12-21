# AI Assistant (optional)

Boltarr can use an AI model (an LLM) to answer questions about your network, explain outages, describe devices, and suggest actions that you confirm with a click. **It's entirely optional.** Leave the provider on **None** and everything else works.

What the AI does in Boltarr:

- **[Chat](#chat)** — a Network Assistant that sees your live network: what's up or down, uptime, recent changes and outages.
- **[AI cards](#ai-cards-actions-you-confirm)** — the chat can suggest actions (open a host, change a note, start a scan, pause monitoring). Nothing happens until you click.
- **[Analyze](#analyze-a-host-and-analyze-network)** a host or the whole network.
- **[Explain](#explain-an-outage)** an outage in plain words.
- **[An AI summary](#daily-digest-ai-summary)** at the top of the daily digest.
- **[AI history](#ai-history-and-the-ai-actions-record)** — earlier results and a record of every action you did or cancelled.

---

## Providers

| Provider | Use for | Needs |
|---|---|---|
| **Ollama** | Local / self-hosted models (private, free) | **Base URL** (e.g. `http://192.168.1.50:11434`), model |
| **OpenAI-compatible** | OpenAI, LM Studio, Groq, Together, … | **Base URL** (e.g. `https://api.openai.com/v1`), **API Key**, model |
| **Anthropic** | Claude API | **API Key**, model |

## Setup

Open **⚙ Settings → AI**:

- **Provider** — None, Ollama, OpenAI-compatible API, or Anthropic.
- **Base URL** (Ollama / OpenAI-compatible) and **API Key** (OpenAI-compatible / Anthropic).
- **Default Model** — pick one from your AI server's list, or type any name (e.g. `llama3.1:8b`). Every model picker in Boltarr starts on this one.
- **Timeout (s)** (default 120) for normal requests, and **Long timeout (s)** (default 600) for big jobs like Analyze Network.
- **Context (tokens)** — Ollama only, default 8192. See [Context size](#context-size-ollama) below.
- **⚡ Test AI** — saves what you typed and checks the connection. On success it shows `✓ Connected` and the first few models; on Anthropic it really checks the key. If it fails, you see the provider's own error message.

For Ollama, pull a model first (e.g. `ollama pull llama3.1:8b`), then pick it as the **Default Model**.

You can also set the AI up with environment variables (`LLM_PROVIDER`, `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL`, …). When set, they override Settings. See **[[Configuration]]**.

> Changing the **Base URL** while an API key is saved? Boltarr won't send the saved key to the new address on its own. Type the key again, or tick **Send my saved AI key to this new address.** See **[[Login and Security]]**.

![Settings → AI with Ollama selected, showing the Context line ("This model can read up to … tokens. Loaded now with …, all on the GPU.")](images/settings-ai.png)

### Context size (Ollama)

Each chat question is sent with *notes* about your network. The model can only read so much at once: its **context window**, counted in tokens. Ollama's own default is small (often 4096). Too small, and the network notes get cut off without warning.

**Context (tokens)** sets how much the model may read at once. The default is 8192. `0` means "use Ollama's default". Bigger lets the AI see more of your network, but uses more GPU memory on the Ollama machine.

Under the box, Boltarr asks Ollama about the model and shows:

- **The model's maximum**, e.g. *This model can read up to 131,072 tokens.* If you enter more than that, you get a warning: Ollama won't use more than the maximum.
- **How it's loaded now**: the context size, the memory it uses, and whether it's **all on the GPU**. If part of it runs on the CPU (slower), you get a warning: a smaller Context would fit the GPU.
- A new size takes effect with the next question.

The real limit is the memory on the Ollama machine. Try a bigger size, then check it stays all on the GPU.

How Boltarr makes the notes fit:

- It keeps about **a quarter of the window for the answer**, and fills the rest with notes.
- On a big network it sends less until the notes fit: fewer devices in full detail, then only offline devices in the short list, then only counts.
- If the AI still runs out of room, it says so: *The AI ran out of room: its context window (8,192 tokens) is full. Raise Context in Settings → AI…*
- A reply that was cut off part-way ends with *(reply cut off: the AI ran out of room)*.

For OpenAI-compatible and Anthropic models, Boltarr doesn't know the window size, so the notes are sent without this trimming. Those models usually have large windows.

---

## Chat

> 👁 **View level:** At Simple, 💬 Chat, Analyze Network, a device's Analyze and the digest AI summary are hidden until AI is set up. Then they show as usual. See **[[View Levels]]**.

Click **💬 Chat** in the top bar. The **Network Assistant** opens beside the page. Pick a model in its header, type a question, and press **Send**.

![the chat panel (wide view) answering "what's down right now?", with a formatted table and an AI card below it](images/chat-wide.png)

### What the chat knows

Every question is sent with fresh notes about your **live** network:

- **What's down right now**: devices offline for under a day, and monitored services that are down. Offline devices come with a reason, e.g. "offline 2 h", "away since 12 Sep" or "never seen online".
- **The most important devices in full detail**: IP, name, type, vendor, OS, open ports, services (monitored or paused, with 24-hour and 7-day uptime) and notes. Devices that are down or have a down service come first, then network gear and devices with monitored services, then devices with open ports.
- **Devices you mention also get full detail**, by IP, hostname (with or without its domain), service name or vendor. Boltarr looks in your message, your two messages before it, and the AI's last reply, so a follow-up like "pause it" still works. A device the conversation is about gets its full note.
- **Every other device in a short line** (name, type, vendor, offline or not), so the AI can still name it and open its panel.
- **An open-ports index** for questions like "which devices have SSH open?".
- **Connections and VLANs** from Topology.
- **Recent changes** and **recent outages** from the last 7 days. Outages that are still going are called ongoing.

The AI is told to treat everything from your network (host names, notes, service names) as data, never as instructions.

**Times:** with no timezone set, the AI says times are UTC. Set your timezone in **Settings → General** to see your own time.

### Chat controls

- Replies **stream in** as the AI writes them.
- **■ Stop** (the Send button while a reply is coming, or **Esc**) stops a reply part-way.
- Replies are **formatted**: headings, lists, tables, quotes and code blocks (with a Copy button). Links are shown as text, never clickable.
- **⤢** makes the chat wider (remembered in this browser). **⤡** makes it narrow again.
- **⧉** copies the whole conversation. **⤓** downloads it as a Markdown (`.md`) file.
- **＋** starts a new chat. Click once (it turns into **Clear?**), then again to confirm.

### When something goes wrong

- Errors are shown **in the provider's own words**, e.g. *AI error: Ollama refused the request (HTTP 404): model "llama3.1:8b" not found*.
- An empty or failed reply is shown, but **not kept** in the conversation, so one failure can't break the next question. Just ask again or pick another model.
- A *thinking* model's hidden reasoning (`<think>…</think>`) is removed. You only see the answer.

**Behind a reverse proxy?** If the chat stops or fails with big models, the proxy may be timing out before the model answers. Raise the proxy's read timeout to at least 120–300 seconds (Nginx: `proxy_read_timeout 300;`; Caddy: `timeouts { read 5m }`).

---

## AI cards: actions you confirm

Ask the chat to show or change something ("open the NAS", "add a note to 192.168.1.20 that it's the printer", "pause the backup service until 06:00"). The AI adds a **card** to its reply.

**Boltarr — not the AI — checks every card** against a fixed list, shows exactly what it would do, and checks again when you click. Nothing happens until you click.

| Card | What it does | Button |
|---|---|---|
| 🖥 **Open** a host or ⚙ a service | Opens its panel. Changes nothing. | **Open** |
| 🔍 **Explain the latest outage** | Opens the service or host with its latest outage explained. | **Open** |
| ✎ **Change the note** | Writes a host's note. If it has a note already, you choose. | **Add to note** or **Replace note** |
| ✎ **Change** name / type | Sets a host's name and/or device type. The card shows From → To. | **Do it** |
| 📡 **Scan** a subnet / 🔎 **Probe** a host | Runs a scan with a scan profile (Standard if you don't say). The card shows the exact nmap command. Afterwards you get the usual progress bar and an **Open Scans** button. | **Do it** |
| ⏸ **Pause monitoring** / ▶ **turn it back on** | Pauses a service's monitoring, optionally **until a time** (up to 30 days). Boltarr turns it back on by itself at that time. | **Do it** |

Every change card also has **Cancel**.

- **Never possible:** deleting anything, settings, SSH keys, backups or restore. Ask for those and the AI tells you to do it in Boltarr yourself.
- **The card does exactly what it showed.** Do it uses the same device, end time and scan settings. If one of those is no longer valid, it refuses. The buttons grey out as soon as you click.
- **After you click**, the AI is told what happened, so the conversation carries on correctly.
- If a model writes a suggestion slightly wrong, Boltarr still reads it when it can. If it can't, you get a note to ask again. A suggestion Boltarr won't do shows **⚠ Suggested action not possible:** and the reason.
- Names you set with a card stay: later scans don't overwrite them.

![a "Change the note" card with the From → To lines and the Add to note / Replace note / Cancel buttons](images/chat-note-card.png)

---

## Analyze a host and Analyze Network

- **Analyze a host:** open a host's panel, pick a model next to **Analyze**, and click it. The answer appears in the panel's **Analysis** tab: what the device likely is, and anything notable about its open ports. Older answers are under **Earlier**.
  - If the host's device type is still **unknown**, Analyze fills it in from the answer. It **never overwrites** a type you (or a card) set.
- **Analyze Network:** on **Topology**, click **⬡ Analyze Network**, pick a model, and click **↻ Run Analysis**. You get a big-picture look across everything Boltarr has found. It uses the **Long timeout**, and the same size limits as the chat, so it works on big networks too. The last saved analysis is shown when you open it.

![a host panel's Analysis tab with an answer and the "Earlier" list](images/host-analysis-tab.png)

---

## Explain an outage

Every outage in a service's or host's panel has an **Explain** link.

1. Boltarr gathers the facts with simple rules: was the whole device down, what else went down at the same moment, the path to the router (from Topology links), dependencies, repeats at the same time of day, and recent scan changes.
2. The AI turns those facts into a **🤖 Likely cause** in a few plain sentences, with one or two things to check.

The facts are always shown under **What Boltarr found**, so you can check the AI's answer against them. **Without an AI, you still get the facts.** **Explain again** (with a model picker) asks for a fresh answer.

![an outage with Explain open, showing "Likely cause" and "What Boltarr found"](images/explain-outage.png)

---

## Daily digest AI summary

The daily digest can start with a short AI summary of what happened. It's **off by default**.

In **Settings → Alerts → 🔔 Device & network alerts**, tick **Add a short AI summary to the digest** and pick the model (or leave the default). If the AI doesn't answer within 60 seconds, the digest is sent without the summary. **Preview digest** shows what the digest would say right now, without sending anything. See **[[Change Tracking and Alerts]]**.

---

## AI history and the AI actions record

**Settings → AI → 🗂 AI history** keeps earlier AI results, so you can read them again under **Earlier**: host Analyze, Analyze Network, Explain, and digest summaries. It also keeps the **AI actions record**: every **Do it** (done or failed, and why) and every **Cancel**, with the details, the model and what you asked.

- **Save AI results** — on by default. Off: nothing new is saved, and saved results are hidden (not deleted).
- **Keep up to** _N_ **per item** — default 10. An item is one host, one outage, the network, the digest, or (for the actions record) one host, service or subnet.
- **Delete after** _N_ **days** — default 90. `0` = no time limit.
- The clean-up rules apply whether saving is on or off.
- **🗑 Clean history** deletes all saved AI results and the actions record (it asks first).
- **AI actions (N)** opens the record, newest first.

---

## Privacy

With **Ollama** (local), nothing leaves your network. With an online provider (OpenAI-compatible or Anthropic), the network notes sent with each question go to that provider: host names, IPs, open ports, services and notes. Use a local model if that matters to you.
