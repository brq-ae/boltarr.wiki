# Explanations in Boltarr (ⓘ)

*Since v0.44.0 Boltarr explains things one way everywhere, so you never need to look elsewhere.*

## Two kinds of text

1. **What you need to use something** is always shown, in small grey text right where you need it: warnings, *"Copy this key now — Boltarr won't show it again"*, ranges like *"0 = alert immediately"*, things that can't be undone, first steps. Warnings have a coloured edge so they never look like ordinary notes.
2. **Background** (how something works, why it's there) sits behind an **ⓘ** right after the label, value or word it explains. Tap or click the ⓘ (or press Enter on it) and the explanation **unfolds right under it**. Tap it again, or press Esc, to fold it away. Only one is open at a time: opening another folds the first. It works the same on a phone and a computer, and nothing ever pops up when you just move the mouse.

At the **Simple** view level, Boltarr shows a one-time tip on Home: *"Tap ⓘ next to anything to see what it means."*

## Words and acronyms

The first time a technical word appears on a page (DHCP, MAC address, VLAN, subnet, token…), an ⓘ after it explains it in one or two plain sentences, starting with what an acronym stands for. That works at every view level, because even people who know a term forget what the letters mean. Busy lists like the Hosts table don't get them, so they stay easy to scan.

All the words are on the **[[Glossary]]** page.

## Names

A device you renamed has an ⓘ after its name. It unfolds what the network calls it, for example *"Network calls it: ds920.lan"*. Devices whose name matches the network's have none.

## Keyboard and screen readers

Since v0.44.0 Boltarr can be used without a mouse and with a screen reader:
- **Tab** once on any page shows **Skip to content**, to jump past the menu.
- Windows take the keyboard inside them, keep it there, and give it back to where you were when they close; **Esc** closes them.
- Every box and button is named for screen readers, page changes are announced, and messages with **Undo** can be undone with **Alt+U**.
- The map is a drawing, so screen readers are pointed to the same devices as a list: the **Hosts** page (or **Hierarchy**).
- With **reduce motion** turned on in your device's settings, Boltarr doesn't animate or pulse anything.

