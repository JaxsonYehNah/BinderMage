<p align="center">
  <img src="logo.png" width="144" alt="Four fanned BinderMage cards">
</p>
<h1 align="center">BinderMage</h1>
<p align="center"><strong>Card scanner &amp; collection manager</strong><br><em>Every card has its place.</em></p>

<p align="center">
  <a href="https://github.com/JaxsonYehNah/BinderMage/releases/latest/download/BinderMage-Setup.exe"><strong>Download BinderMage for Windows ↗</strong></a>
  &nbsp; · &nbsp; <a href="https://github.com/JaxsonYehNah/BinderMage/releases">Release notes</a>
  &nbsp; · &nbsp; <a href="https://github.com/JaxsonYehNah/BinderMage/issues">Report an issue</a>
</p>

---

Scan a stack of Magic: The Gathering cards, check each printing and see which cards you still need for your decks and sets.

| At the sorting table | At the deck box |
| --- | --- |
| Scan with your webcam and confirm the set, collector number and finish. | See which copies are available and which are already in decks. |
| Organise cards by folder and find where you put a particular printing. | Check Commander brackets, scan for combos and lock a finished deck. |
| Track missing cards, finishes and prices across your collection. | Import and export Archidekt decks or request a review based on your game plan. |

## Get started

1. Run [BinderMage-Setup.exe](https://github.com/JaxsonYehNah/BinderMage/releases/latest/download/BinderMage-Setup.exe) on a 64-bit Windows 10 or 11 PC with internet access. Windows may show an unknown publisher prompt because the installer is unsigned.
2. Choose whether to add a desktop shortcut. Open **BinderMage** from Start or the shortcut and choose a webcam in **Settings → Scanner**.
3. Scan a few cards, confirm their printings and save the batch to a folder.

Your collection, backups and preferences live in your Windows profile. Card images are cached as you browse. You can download the artwork for offline use in **Settings → Storage**.

The **503 KB installer** checks this PC for existing files. A fresh installation downloads about 80 MB with a compatible .NET 8 Desktop runtime or 153 MB with the bundled runtime.

### Where your files live

- **Application** — `%LOCALAPPDATA%\Programs\BinderMage\BinderMage.exe`
- **Collection, backups and artwork** — `%LOCALAPPDATA%\BinderMage`

Setup or the first restart after updating moves the previous default folders automatically. BinderMage retries temporary file locks. If the installation folder stays busy, the app can open in place and try the move on the next launch. If both locations contain libraries, BinderMage preserves both and asks you to review them. Custom library paths stay in place.

Opening BinderMage again restores the existing window. Updates refresh existing shortcuts. If a pinned icon still has the old logo, unpin it and pin **BinderMage** again from Start.

### Optional connections

Sign in under **Settings → Archidekt** to sync decks. For AI reviews, enter your own OpenAI project API key under **Settings → ChatGPT**. Reviews send deck and relevant collection data to OpenAI and may incur API charges.

### Updates

Already using **MTG Card Scanner**? Run the new installer to reuse your existing files, or accept the one-time full update in the old app. Your collection and settings carry over.

BinderMage checks for updates at startup. It reuses matching files and downloads changed files from the signed release. You can also open **Settings → Storage → App updates** and select **Check for updates**. When an update is ready, choose **Install update**, then **Restart now**.

---

<sub>BinderMage is an independent companion app for Magic: The Gathering players. It is unofficial and is not affiliated with or endorsed by Wizards of the Coast. This repository distributes compiled releases. BinderMage source code is proprietary.</sub>
