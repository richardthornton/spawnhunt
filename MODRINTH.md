# SpawnHunt

**SpawnHunt** is a Fabric mod that turns Minecraft into a scavenger hunt. You're given a random survival-obtainable item — go and find it. Play solo in a fresh world, or run a shared hunt for everyone on your server.

🌐 **[spawnhunt.com](https://spawnhunt.com)** · 💬 **[Discord](https://discord.gg/nU4Bv64)** · 📺 **[YouTube](https://youtube.com/@richardthornton)**

---

> ## 🎬 Streaming your runs? Get featured.
>
> Clipped a lucky first-chunk find, a brutal target, or a run that fell apart at the last second? **Clip it on Twitch and share it with [@richardthornton on X](https://x.com/richardthornton)** — the best ones get featured on the [SpawnHunt website](https://spawnhunt.com).
>
> [![Share your clip on X](https://img.shields.io/badge/Share%20your%20clip-%40richardthornton-000000?logo=x&logoColor=white)](https://x.com/richardthornton)

---

## Now on Minecraft 26.4 "Deep Freeze"

SpawnHunt is built against the **26.4 release** and also runs on **26.4.1** with the same download. The hunt pool has grown from 1,530 to **1,557 targets**. All 27 new survival-obtainable 26.4 items are in: icicles, ice crystals and brittle ice from the new Ice Caves, the calcite, packed ice brick and snow brick building sets, chiseled soulshale, the Frostbite's ice balls, and the "flurry" music disc.

Bring a Silk Touch pickaxe for `brittle_ice`, the same as regular ice. And `music_disc_flurry` comes only from igloo basement chests, which is a long run if you can't find an igloo with a basement.

## How It Works

### Singleplayer

1. Click **SpawnHunt** on the title screen
2. You're shown a random target item — **Reroll** for a new one, or pick from the full **List**
3. Choose whether to play **Hardcore** (on by default), hit **Start**, and a new world is created for you
4. Find and collect the target item
5. Your time is tracked, and your best runs and recent history are saved per item

### Multiplayer

1. Install SpawnHunt on your Fabric server (players don't need the mod installed)
2. An OP runs `/spawnhunt start random` or `/spawnhunt start <item>`
3. Everyone on the server hunts the same item
4. Players with the mod see the full HUD; players without see action bar and chat messages
5. The moment someone collects the item, the hunt ends and the result is announced

## Features

- **1,557 target items** — every survival-obtainable item in the game, randomly selected each run, including everything new in 26.4
- **Singleplayer** — built-in timer with pause awareness, saved run history and best times per item, Hardcore mode
- **Multiplayer** — server commands, automatic inventory scanning, works with vanilla clients
- **Zero setup** — one click to start a singleplayer hunt, one command to start a multiplayer one. No config files.

## Requirements

- Minecraft Java Edition **26.4** or **26.4.1**
- [Fabric Loader](https://fabricmc.net/) **0.20.0+** (built and tested against 0.20.1)
- [Fabric API](https://modrinth.com/mod/fabric-api) **0.169.4** or newer, in the build for your Minecraft version (`+26.4` or `+26.4.1`)
- Java **25+**

Fabric API is a separate download — if you're upgrading from 26.3, update Fabric Loader and Fabric API too, or SpawnHunt will refuse to load.

## Minecraft Version Support

| Minecraft | SpawnHunt |
|-----------|-----------|
| 26.4, 26.4.1 | 6.x |
| 26.3 | 5.x |
| 26.2 | 4.x |
| 26.1 | 3.x |
| 1.21.11 | 2.x |

Older versions stay available on the Versions tab; they're no longer updated.

## Installation

### Client (singleplayer + multiplayer HUD)

1. Install Fabric Loader and Fabric API for your Minecraft version (26.4 or 26.4.1)
2. Drop the `spawnhunt` jar into your `mods` folder
3. Launch the game — the **SpawnHunt** button appears on the title screen

### Server (multiplayer)

1. Install Fabric Loader and Fabric API on your server — players must be on the same Minecraft version as the server, since 26.4 and 26.4.1 can't join each other
2. Drop the `spawnhunt` jar into the server's `mods` folder
3. Start the server — `/spawnhunt` commands are available to OPs

Players **do not** need the mod installed to join in. They'll see the hunt via action bar messages and chat. Players with the mod get the full HUD.

## Commands

| Command | Permission | Description |
|---------|-----------|-------------|
| `/spawnhunt start random` | OP | Start a hunt with a random item |
| `/spawnhunt start <item>` | OP | Start a hunt with a specific item (tab-completable) |
| `/spawnhunt stop` | OP | Cancel the current hunt |
| `/spawnhunt restart [item]` | OP | Stop and start a new hunt |
| `/spawnhunt status` | Everyone | Show current hunt info |

## Screenshots

![The SpawnHunt menu](https://spawnhunt.com/images/sh1-menu.png)
![Picking a target from the item list](https://spawnhunt.com/images/sh2-list.png)
![The in-game HUD during a hunt](https://spawnhunt.com/images/sh3-progress.png)
![The win state](https://spawnhunt.com/images/sh4-win.png)

## Community & Support

[![Website](https://img.shields.io/badge/Website-spawnhunt.com-00BFFF?logo=firefox&logoColor=white)](https://spawnhunt.com)
[![Discord](https://img.shields.io/badge/Discord-Join%20Server-5865F2?logo=discord&logoColor=white)](https://discord.gg/nU4Bv64)
[![YouTube](https://img.shields.io/badge/YouTube-%40richardthornton-FF0000?logo=youtube&logoColor=white)](https://youtube.com/@richardthornton)
[![Twitch](https://img.shields.io/badge/Twitch-%40richardthornton-9146FF?logo=twitch&logoColor=white)](https://twitch.tv/richardthornton)
[![X](https://img.shields.io/badge/X-%40richardthornton-000000?logo=x&logoColor=white)](https://x.com/richardthornton)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/richardthornton)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/richardthornton)

SpawnHunt is free and open source — [source on GitHub](https://github.com/richardthornton/spawnhunt), MIT licensed.
