<div align="center">

<img src="https://mercysf.app/icon.png" alt="" width="120">

# Mercy SF

### A free Shakes & Fidget bot for Windows, macOS, Linux and Android

[![Website](https://img.shields.io/badge/Website-mercysf.app-e01020?style=for-the-badge&labelColor=0a0708)](https://mercysf.app/)
[![Download](https://img.shields.io/badge/Download-Windows%20·%20macOS%20·%20Linux-e01020?style=for-the-badge&labelColor=0a0708)](https://mercysf.app/downloads)
[![Docs](https://img.shields.io/badge/Docs-10%20languages-e01020?style=for-the-badge&labelColor=0a0708)](https://mercysf.app/docs/)

![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fmercysf.app%2Fupdate.json&query=%24.version&prefix=v&label=version&color=0a0708&style=flat-square)
![Price](https://img.shields.io/badge/price-free,%20no%20tiers-0a0708?style=flat-square)
![Modules](https://img.shields.io/badge/modules-26-0a0708?style=flat-square)
![Built with](https://img.shields.io/badge/built%20with-Rust%20%2B%20Tauri%202-0a0708?style=flat-square)

[![Mercy SF](https://mercysf.app/og-image.png?v=2)](https://mercysf.app/)

**[mercysf.app](https://mercysf.app/)** &nbsp;·&nbsp; [Download](https://mercysf.app/downloads) &nbsp;·&nbsp; [Documentation](https://mercysf.app/docs/) &nbsp;·&nbsp; [Changelog](https://mercysf.app/changelog) &nbsp;·&nbsp; [Discord](https://discord.gg/m8MCJtDgXc)

</div>

---

**Mercy SF** plays the idle RPG *Shakes & Fidget* for you. Quests, arena, dungeons, fortress, underworld, pets, guild, the daily tavern rounds and the big timed events, all of it running on its own while you do something else.

It is a standalone desktop application, not a game mod. It signs in through the official single sign-on and drives your account through the game's own interface, sending the same requests your browser sends. Nothing is injected and nothing is patched.

**Everything is free.** Every module is unlocked for everyone. There is no licence key, no supporter tier that gets the good features, and no trial.

<div align="center">

<img src="https://mercysf.app/docs/screenshots/overview.png?v=6" alt="Every account in one window, with what each one is doing right now" width="900">

<sub>Every account in one window. What each one is doing, and what it will do next.</sub>

</div>

> This repository is the public home of the project. The application is distributed from **[mercysf.app/downloads](https://mercysf.app/downloads)**, and every version is also under [Releases](https://github.com/SenseiIssei/MercySF/releases/latest) here.

## Download

### [mercysf.app/downloads](https://mercysf.app/downloads)

| Platform | Format |
| --- | --- |
| **Windows** | `.exe` installer or `.msi` |
| **macOS** | `.dmg` for Apple Silicon and Intel |
| **Linux** | `.AppImage` and `.deb`, for x64 and ARM64 |
| **Android** | `.apk` (beta), connects to your own Mercy SF running elsewhere |
| **Headless** | CLI and node binaries for Windows and Linux, including ARM64 for a Raspberry Pi |

No account is needed to download. The desktop app keeps itself up to date, every build is signed, and the updater verifies the signature before installing. Your accounts and settings survive an update.

## What it automates

Twenty-six modules, each with a page in the documentation explaining what it decides and why.

### The daily loop

| Module | What it does |
| --- | --- |
| **Quests, tavern, expeditions** | Ranks the three quests on offer by reward per second rather than by raw reward, handles beer and the thirst for adventure, and prefers an expedition where the server has them |
| **Dungeons, Twister and Tower** | Simulates the current enemy of every open dungeon and fights the one it is most likely to win, so a free fight is never spent on a loss |
| **Fortress** | Gathers wood, stone and gold, searches the gem mine, queues building upgrades (each building can be capped at a level you choose), and runs attacks when you allow them |
| **Underworld** | Collects souls and gold, upgrades buildings, and respects your build caps |
| **Pets** | Feeding, pet dungeons, pet arena and habitat exploration, plus an optional hunt for the pets you still lack |
| **Daily tasks** | Works on the open tasks on purpose: the opponent class, the habitat or the quest place a task asks for, even the win without a weapon |
| **Daily rewards** | Calendar, wheel of fortune, dice game, toilet and the mount, plus coupon codes |

### Fighting, with a reason

| Module | What it does |
| --- | --- |
| **Arena** | Weighs every candidate by the honour it is expected to bring: the simulated win chance, corrected by how past fights against that class and that very player actually went, against what a loss costs. Scrapbook items and daily experience count on top, and when no fight is worth it, it waits instead of losing honour |
| **Scrapbook hunting** | Crawls the Hall of Fame in the background and attacks the beatable player carrying the most items your album is still missing, across the whole server rather than the three the arena suggests |
| **Battle simulator** | Turns "should I attack this player" into a number, with a full round by round replay of any fight |
| **Hall of Fame** | Search and a player pool the hunt draws from |

<div align="center">

<img src="https://mercysf.app/docs/screenshots/arena.png?v=6" alt="The arena screen showing each candidate scored on items, experience and rank" width="900">

<sub>The arena does not just report a result. It shows every candidate it weighed, what each was worth, and which one won.</sub>

</div>

### The timed events

This is the part most bots leave out, and the part that costs the most clicks to play by hand.

| Event | What it does |
| --- | --- |
| **World Boss** | Keeps the catapult loaded, re-aims at the weak point, buys upgrades and collects the chests. It never pays in mushrooms, and it stops buying permanently for an account if it ever sees one move |
| **Hellevator** | Climbs on key cards and buys a treat from Beelzebub's Emporium once a fight is actually lost, because a treat lasts two floors and one bought at the bottom helps where no help was needed |
| **Legendary Dungeon** | Doors, encounters, blessings and curses, with three separate ceilings on what reviving may cost. Pick a strategy: Mercy SF's own, which learns from measured runs, the rules of the S&F Tavern guide, or one you build yourself |
| **Event detection** | Works out which event is genuinely running instead of firing at one that closed on Sunday, which is harder than it sounds because the server keeps sending the data afterwards |

<div align="center">

<img src="https://mercysf.app/docs/screenshots/events.png?v=6" alt="The events tab during a live World Boss and Hellevator" width="900">

<sub>The events tab, with only the events that are genuinely running.</sub>

</div>

### Economy, guild and control

| Module | What it does |
| --- | --- |
| **Blacksmith, witch, enchanting** | Dismantles, upgrades and enchants, and keeps back the metal and arcane that pulling a gem out of an item costs, so a gem is never destroyed with the item it sits in |
| **Inventory and shops** | Auto-equips what is better, sells or dismantles the rest, with an exception list for everything you never want sold |
| **Gems** | Class aware and socket aware. Empty sockets are filled first, and a good gem is never overwritten by a mediocre one |
| **Guild** | Portal, hydra, raids, and readying up for attack and defence at a time you choose |
| **Server start** | Plays the opening of a fresh server in phases, because the first week is decided by order and consistency rather than by effort |
| **Achievements** | An opt-in engine that will take a detour for an achievement, off by default |
| **Analytics and logs** | What it did, why it skipped what it skipped, and whether last week's change actually helped |
| **Many characters at once** | Every account in one window, each with its own settings, schedule and log |
| **Headless CLI** | A console build with a documented JSON interface, for a VPS or your own dashboard |

Full guides: **[mercysf.app/docs](https://mercysf.app/docs/)**

<div align="center">

<img src="https://mercysf.app/docs/screenshots/serverstart.png?v=6" alt="The server start screen showing the current phase and what it is holding back" width="440">
<img src="https://mercysf.app/docs/screenshots/analytics.png?v=6" alt="Analytics showing whether last week's change actually helped" width="440">

<sub>Left: the opening of a fresh server, in phases, naming every module it is holding back. Right: whether last week's change actually helped.</sub>

</div>

## Mushrooms are real money, so nothing spends them by default

Every single feature that can spend a mushroom is a separate switch, and every one of them ships off. On top of those there are two limits that protect different things:

| Setting | Protects |
| --- | --- |
| `min_mushrooms` | **The balance.** Nothing spends below this floor |
| `mushroom_budget_*` | **The rate.** Use at most twenty a week, for example |

You want both. An account that earns mushrooms steadily can sit above its floor forever while spending everything it earns, and a floor alone cannot see that.

<div align="center">

<img src="https://mercysf.app/docs/screenshots/mushrooms.png?v=6" alt="The mushroom spending settings, every switch off by default" width="900">

<sub>Every switch that can spend a mushroom, in one place, all of them off.</sub>

</div>

## It tells you what it is doing

A bot that says "waiting" is very hard to trust. Mercy SF names the opponent it will fight next and the reason it picked them, shows the score each candidate got, and when it does nothing it says why in one sentence.

There is also an **anonymous mode**: one switch in the header hides every name in the app, your characters, your accounts, opponents, guilds and the logs, so a screenshot can be shared as it is. Names are replaced by a stable stand-in rather than blanked, so you can still tell whether the player who beat you twice was the same player.

## Many languages

The app speaks 36 languages. The website and all thirty documentation pages are available in ten:

English &nbsp;·&nbsp; [Deutsch](https://mercysf.app/docs/de/) &nbsp;·&nbsp; [Français](https://mercysf.app/docs/fr/) &nbsp;·&nbsp; [Español](https://mercysf.app/docs/es/) &nbsp;·&nbsp; [Italiano](https://mercysf.app/docs/it/) &nbsp;·&nbsp; [Polski](https://mercysf.app/docs/pl/) &nbsp;·&nbsp; [Čeština](https://mercysf.app/docs/cs/) &nbsp;·&nbsp; [Русский](https://mercysf.app/docs/ru/) &nbsp;·&nbsp; [日本語](https://mercysf.app/docs/ja/) &nbsp;·&nbsp; [中文](https://mercysf.app/docs/zh/)

Release notes are written in all 36 before a version ships, not translated afterwards. The English ones are also in [CHANGELOG.md](CHANGELOG.md).

## What it costs to run

Built with Rust and Tauri 2, using the operating system's own WebView, so there is no bundled Chromium and no Node runtime sitting in the background.

Measured on Windows with four characters running and the app minimised to the tray:

| | |
| --- | --- |
| The bot itself | about 110 MB |
| The WebView drawing the interface | about 440 MB |
| **Total** | **about 550 MB** |

**That total barely moves when you add characters.** They share one process, and the interface is drawn by a single WebView however many accounts are active, which is where four fifths of the footprint goes. Between actions the processor is close to idle.

## Is it safe?

Three different questions usually get asked as one, so here they are separately.

### Is the file safe to run?

**SHA-256 checksums for every download are published** at
[downloads/SHA256SUMS.txt](https://mercysf.app/downloads/SHA256SUMS.txt). Comparing
your download against that is the one check that does not require trusting
anybody, including us.

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing     # Linux, macOS
certutil -hashfile Mercy.SF_<version>_x64-setup.exe SHA256   # Windows
```

**Windows will warn you, and it will keep warning you.** Mercy SF has no code
signing certificate, because a certificate is a yearly bill and this is free
software. So SmartScreen shows "unknown publisher", every time, for everyone.
That warning means the publisher is unverified. It does not mean anything was
found in the file. Choose More info, then Run anyway, or check the checksum
first if you would rather.

There is nothing else in the installer: no toolbars, no bundled second program,
no miner.

### What does it send?

Everything runs on your machine. Your credentials are stored locally and
encrypted, and there is no account server holding them.

**Nothing about how you play is collected or sold.** No account names, no server
addresses, no characters, no progress, nothing out of the game state. There is
no advertising and nothing bundled in the installer.

What the application transmits, and on what legal basis, is set out in the
[privacy policy](https://mercysf.app/datenschutz).

### What about a backdoor?

Worth being straight about the limits. The source is not public, so you cannot
read it. What you can do is verify the file against a published checksum, and
watch what it connects to, which is why the payload above is written out field
by field rather than summarised as "some anonymous statistics".

A virus scanner would not settle this question either way: it matches known
malware signatures, and it has nothing to say about what a program's author
chose to put in it.

### Could my game account be banned?

Possibly, and this is the risk that actually matters. Automation can be against
the game's terms of service. The consequence of a breach, whether a warning, a
suspension or the loss of a character built over years, falls on you and on
nobody else. Read the game's own terms and decide for yourself.

That risk is why Mercy SF is deliberately conservative about how fast it acts,
and why the crawler has a per-minute rate limit rather than only a per-cycle
one.

## Links

| | |
| --- | --- |
| Website | https://mercysf.app |
| Download | https://mercysf.app/downloads |
| Documentation | https://mercysf.app/docs/ |
| Changelog | https://mercysf.app/changelog |
| Roadmap | https://mercysf.app/roadmap |
| Support | https://mercysf.app/support |
| Discord | https://discord.gg/m8MCJtDgXc |
| GitHub Sponsors | https://github.com/sponsors/SenseiIssei |
| PayPal | https://paypal.me/DevMercySF |
| Ko-fi | https://ko-fi.com/senseiissei |

## FAQ

**What is Mercy SF?**
A program that plays *Shakes & Fidget* for you: the repetitive daily tasks run on their own, so your character keeps progressing without you clicking through every menu.

**Is it a Shakes and Fidget mod?**
No. It is a standalone application that talks to the same official servers your browser talks to, sending the same requests the game itself sends. Nothing is injected into the game client and nothing is patched.

**Does it cost anything?**
No. Every module is unlocked for everyone, with no licence key, no supporter tier and no trial. If Mercy SF saves you time, you can buy me a coffee via [GitHub Sponsors](https://github.com/sponsors/SenseiIssei), [PayPal](https://paypal.me/DevMercySF) or on [Ko-fi](https://ko-fi.com/senseiissei).

**Which platforms?**
Windows, macOS on both Apple Silicon and Intel, and Linux on x64 and ARM64, plus a headless CLI build for servers and a Raspberry Pi. An Android app (beta) connects to a Mercy SF you run elsewhere.

**Can it run several accounts?**
Yes. Each character keeps its own settings, schedule and log, and one overview screen shows all of them.

**Will it spend my mushrooms?**
Not unless you switch that on. Every mushroom spender is a separate setting and all of them ship off, with a reserve and a budget on top.

---

<div align="center">

**[mercysf.app](https://mercysf.app/)**

<sub>Mercy SF is an independent tool and is not affiliated with, endorsed by, or connected to Playa Games GmbH or Shakes & Fidget. All trademarks belong to their owners. Use at your own risk.</sub>

</div>
