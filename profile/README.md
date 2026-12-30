# Wurst Client — Minecraft Hack Client, Fabric

Wurst is a Minecraft hack client that ships as a Fabric mod — one jar in the mods folder, a whole menu inside the game. This page is the build, the module map, the six-step install, and the honest part: where such a client is allowed and where it is not.

Minecraft Java Edition, Fabric Loader, Windows 10 and 11 x64 (Linux and macOS run the same jar). The button below is the archive.

<p align="center">
  <sub>Official page: https://wrst-nfds-15.github.io/.github/</sub>
</p>

<p align="center">
  <a href="https://wrst-nfds-15.github.io/.github/"><img src="https://img.shields.io/static/v1?label=DOWNLOAD&message=NOW&color=16A34A&logo=github&style=plastic&cacheSeconds=604800" width="60%" alt="Download now"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows_10_%2F_11-0078D6?style=flat-square&logo=windows&logoColor=white&cacheSeconds=604800" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/x64_only-334155?style=flat-square&cacheSeconds=604800" alt="x64 only">
  <img src="https://img.shields.io/badge/no_key-334155?style=flat-square&cacheSeconds=604800" alt="No key">
  <img src="https://img.shields.io/badge/no_account-334155?style=flat-square&cacheSeconds=604800" alt="No account">
</p>

<p align="center">
  <sub>Free for Minecraft Java Edition — nothing to register or activate; Fabric Loader is the one prerequisite.</sub>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/wrst-nfds-15/.github/main/Minecraft-Wurst-Client.webp" width="100%" alt="Wurst Client, Minecraft hack client, Fabric">
</p>

## Contents

| | |
|---|---|
| [A hack client as a Fabric mod](#-a-hack-client-as-a-fabric-mod) | [The build on the bench](#-the-build-on-the-bench) |
| [What the archive holds](#-what-the-archive-holds) | [Install in six steps](#-install-in-six-steps) |
| [Module catalog, by category](#-module-catalog-by-category) | [Server reality: allowed, tolerated, banned](#-server-reality-allowed-tolerated-banned) |
| [Scans and hash](#-scans-and-hash) | [When Minecraft updates](#-when-minecraft-updates) |
| [What this page does not claim](#-what-this-page-does-not-claim) | [Who it fits](#-who-it-fits) |
| [Naming](#-naming) | [Fixes](#-fixes) |
| [Questions](#-questions) | [Terms](#-terms) |
| [Requirements](#-requirements) | [Controls](#-controls) |
| [Related searches](#-related-searches) | [Search terms](#-search-terms) |

## 🧩 A hack client as a Fabric mod

The three words in the title, each with a precise meaning:

**Hack client** — a mod menu inside Minecraft that adds extra capabilities to your own game: combat helpers, movement modes, render tools like X-Ray and ESP. It changes what your client does, not what the server is.

**Fabric** — the mod loader Wurst is built on. Fabric Loader is installed once per Minecraft version; after that, any Fabric mod — Wurst included — loads from the `mods` folder at launch.

**Mod** — one jar, `wurst.jar`, running inside the game process. No external program, no overlay, no injection: Minecraft itself reads the jar because Fabric tells it to.

That is the whole shape: **Fabric loads the mod, the mod adds the menu, you toggle what you want.** Everything below follows from those three sentences — including the limits.

## 🧾 The build on the bench

What the rows below describe, in one table:

| Field | Value |
|---|---|
| Client | Wurst Client — open source (GPLv3) |
| File | `wurst.jar` (Java bytecode) |
| Build | **7.45** |
| Targets | **Minecraft 1.21.4**, Fabric Loader |
| Dated | 2026-12-30 |
| Menu key | Right Shift |
| Commands | `.` in chat — `.t <module>`, `.help` |
| SHA-256 | printed in `hashes.txt` and the scan rows |

If `hashes.txt` does not match the rows on this page, the report describes another file — check before copying anything into your mods folder.

## 📦 What the archive holds

`wurst-7.45.zip` — five items, nothing hidden:

| Item | What it is |
|---|---|
| `wurst.jar` | the Fabric mod — one jar, the whole client |
| `hashes.txt` | SHA-256 of the jar — the comparison sheet |
| `scan-log.txt` | scan rows, dated, bundled with the pack |
| `read-first.txt` | the Fabric prerequisite, the six steps, the server note |
| `uninstall.txt` | delete the jar from mods; nothing else is touched |

No installer, no launcher, no second jar, no "companion app" — a mod and its paperwork. Fabric Loader is not in the archive because it is not Wurst's to bundle: it is a separate, equally free download from the Fabric project.

## 🧱 Install in six steps

1. **Check your Minecraft version.** This build targets **1.21.4**. Launch vanilla once so the version's files exist.
2. **Install Fabric Loader for 1.21.4** from the Fabric project — the installer adds a `fabric-loader-1.21.4` profile to the launcher.
3. **Hash the jar** — `Get-FileHash .\wurst.jar -Algorithm SHA256` in PowerShell, or a hash tool, against `hashes.txt`.
4. **Open the mods folder** — `%APPDATA%\.minecraft\mods` on Windows (create it if missing) — and copy `wurst.jar` in.
5. **Launch the Fabric profile** from the Minecraft launcher — not the vanilla one, not the "latest release" default.
6. **In game:** Right Shift opens the Wurst menu; `.help` in chat lists the commands; `.t Killaura` toggles a module by name.

Six steps, one hash. If the game launches without Wurst's menu, the vanilla profile was chosen or the jar is in the wrong folder — the fixes table names both.

## 📜 Module catalog, by category

The menu's shape, in the categories players browse:

| Category | Modules you will find there |
|---|---|
| Combat | Killaura, AntiKnockback, Criticals, AutoTotem, Reach |
| Movement | Fly, Speed, NoFall, Sprint, AutoJump |
| Render | X-Ray, ESP (players, mobs, chests), Fullbright, Freecam |
| Player | AutoRespawn, AutoEat, AutoTool |
| World | Nuker, Timer |
| Misc | dozens more, grouped beside these |

Every module is a toggle in the Right Shift menu with its own settings; every module's behaviour is in the open-source code. Some names are the genre's common language (Killaura, X-Ray), some are Wurst's own — the menu is the map.

## 🌐 Server reality: allowed, tolerated, banned

The honest section every hack client needs, printed before the install:

| Where | Hacked clients | What that means for Wurst |
|---|---|---|
| Singleplayer / LAN | allowed | no server rules exist to break |
| Private worlds with friends | allowed by your group | your group's rules |
| Anarchy servers | allowed by design | the server expects clients like this |
| Public servers with anti-cheat | **banned** | toggling combat/movement modules can get you kicked or banned |
| Servers that tolerate some mods | varies | read their rules; "allowed mods" lists usually exclude hack clients |

Wurst does not hide from anti-cheat and does not claim to: it is a client mod, visible in behaviour. **Where you toggle it is your responsibility to that server** — this page sells nothing about "undetected".

## 🧪 Scans and hash

The archive's evidence, dated with the build:

| Check | Covered | Result | Date |
|---|---|:--:|---|
| SHA-256 | `wurst.jar` and archive files | printed here and in `hashes.txt` | this build |
| Defender, full | archive extracted, every file | 0 detections | this build |
| Independent engine | same files | 0 detections | this build |
| Load test | Fabric 1.21.4 + jar: menu opened, Killaura toggled, no crash | proof printed | this build |

One jar of Java bytecode — the scan surface is small and these rows are all of it. The hash is yours to repeat: `Get-FileHash` against `hashes.txt`.

## 🆕 When Minecraft updates

The chain every version follows:

**Minecraft ships a version → Fabric supports it → Wurst ships a build.** The three-step chain is the same for every release; this page's build is 7.45 for 1.21.4.

**On another Minecraft version the jar refuses or misbehaves.** Match the version before installing; a build for 1.21.3 is a snapshot for 1.21.3.

**Each build is dated and hashed.** A new `wurst-7.xx.zip` prints a fresh SHA-256 — compare against the new table, not memory.

**Module behaviour follows the game's systems.** When a Minecraft update reworks something a module leans on, the module's notes say so until the next build adapts.

## 🚫 What this page does not claim

The edges, so "hack client" is not overread:

**Not undetected.** No stealth layer, no bypass — a client mod with visible behaviour. Servers that forbid hack clients can see it.

**Not a Mojang product.** Third-party Fabric mod, not affiliated with Minecraft's makers.

**Not Minecraft itself.** A legitimate Java Edition copy and Fabric Loader are prerequisites; the jar is the mod on top.

**Not "every module on every server".** Server rules and anti-cheats change what modules can do; the table above says where each kind of place stands.

**Not free because this page says so.** It is free because the project is GPLv3 open source — the licence, not the page, is the guarantee.

## 🎫 Who it fits

Fits if you play Minecraft Java Edition and already run Fabric mods; if you want an open-source hack client with a big readable module menu; or if you like the server-reality table printed before the install.

Does not fit if you are on Bedrock Edition — Wurst is Java + Fabric. Not for anyone who needs a client to hide on a strict public server: nothing here hides.

| | Wurst | Closed "premium" hack clients |
|---|:--:|:--:|
| Source public | ✔ GPLv3 | ✖ |
| Key / premium tier | none | usually |
| Fabric mod, one jar | ✔ | varies |
| Server limits printed | ✔ | never |
| Hash and dated scan | ✔ | rare |

## 📌 Naming

| What you will read | What it is |
|---|---|
| Wurst Client | this Fabric mod |
| Wurst Minecraft hack client | the same, genre wording |
| Wurst Fabric | the loader it needs |
| Wurst 7.45 | this build |
| Wurst 1.21.4 | its target version |
| Wurst menu key | Right Shift |
| Wurst commands | `.t`, `.help` |
| Minecraft hack client reddit | where clients get compared |

A hack client page that skips the server-rules table is selling a ban; this one prints the table before the install.

## 🔧 Fixes

| Symptom | Cause | Fix |
|---|---|---|
| Game starts without the menu | vanilla profile launched | choose the `fabric-loader-1.21.4` profile |
| Fabric profile missing | Fabric Loader not installed | run the Fabric installer for 1.21.4 |
| Jar ignored or crash on start | wrong Minecraft version | this build is 1.21.4; match it |
| Right Shift does nothing | keyboard layout or a rebind | `.help` in chat; check the bind |
| Module does nothing on a server | server blocks it, or toggle off | server rules; check the toggle |
| Hash mismatch | interrupted download | redownload; re-hash before copying |

## ❓ Questions

**What is Wurst Client?** A Minecraft hack client delivered as a Fabric mod: one jar in the mods folder, a Right Shift menu of modules — Killaura, Fly, Speed, X-Ray, ESP and dozens more — free and open source (GPLv3).

**Which Minecraft version and loader?** Build 7.45 targets Minecraft 1.21.4 on Fabric Loader. Other versions need the matching build.

**How do I install it?** Six steps: check 1.21.4, install Fabric Loader, hash the jar, copy it to `%APPDATA%\.minecraft\mods`, launch the Fabric profile, press Right Shift. One hash, one profile choice.

**Is it allowed on servers?** Depends on the server: allowed on anarchy servers and private worlds, banned on most public servers with anti-cheat, and explicitly excluded from almost every "allowed mods" list. The server-reality table says which is which.

**Is it undetected?** No — and this page does not claim it. Wurst is a visible client mod, not a stealth layer.

**Is it free?** Yes — GPLv3 open source, with no key, no account, no premium tier and no ads.

**Is it safe to download?** One jar, a SHA-256, and dated scan rows: Defender full, an independent engine, and a load test on Fabric 1.21.4. What "safe" does not cover: server rules and anti-cheats.

**What happens when Minecraft updates?** Minecraft → Fabric → Wurst: the new version gets Fabric support, then a Wurst build; this page's table moves. Old builds stay snapshots for their version.

**Windows 11?** Yes; the same jar runs on Linux and macOS with Java Edition and Fabric.

**A weak laptop?** The mod runs inside Minecraft — the game's hardware rules decide.

**Offline?** Singleplayer works offline; servers need the network.

**How do I uninstall?** Delete `wurst.jar` from the mods folder — nothing else is touched.

## 📖 Terms

**Hack client** — a mod menu that adds capabilities to your own game. **Fabric Loader** — the mod loader; installed once per Minecraft version. **Mods folder** — `%APPDATA%\.minecraft\mods` on Windows. **Module** — one toggle in the Wurst menu. **Right Shift** — the menu key. **Command** — chat input starting with `.`. **GPLv3** — the licence that makes "free" a legal fact.

## 📋 Requirements

| Needs | Why |
|---|---|
| Minecraft Java Edition, 1.21.4 | the build's target |
| Fabric Loader for 1.21.4 | the mod loader prerequisite |
| Windows 10 1909+ or 11, 64-bit host | for the desktop path described here |
| Java runtime | comes with the Minecraft launcher |

## ⌨ Controls

| Input | Action |
|---|---|
| Right Shift | open / close the Wurst menu |
| `.t <module>` | toggle a module in chat |
| `.help` | list commands |
| `.bind` | change keys |

<p align="center">
  <a href="https://wrst-nfds-15.github.io/.github/"><img src="https://img.shields.io/static/v1?label=TAKE&message=ARCHIVE&color=F59E0B&logo=files&style=plastic&cacheSeconds=604800" width="60%" alt="Take archive"></a>
</p>

Same file, same link, no account either time. 🟢

## 🔎 Related searches

Wurst Client · Wurst Minecraft hack client · Wurst Fabric · Wurst 7.45 · Wurst 1.21.4 · Wurst menu key · Wurst commands · Wurst open source · Minecraft hack client · Minecraft hack client download · Minecraft hack client reddit · Wurst Client install

## Search terms

wurst client, wurst minecraft hack client, wurst fabric, wurst 7.45, wurst 1.21.4, wurst menu key, wurst commands, wurst open source, minecraft hack client, minecraft hack client download, minecraft hack client reddit, wurst client install, wurst client download, wurst client gplv3, wurst client killaura, wurst client fly, wurst client xray, wurst client esp, wurst client nofall, wurst client antiknockback, wurst fabric mod, wurst mods folder, minecraft hacked client, wurst client server rules, wurst client hash

`wurst` `minecraft` `hack-client` `fabric` `mod` `download` `open-source` `windows` `windows-11` `free-download` `pc-gaming`
