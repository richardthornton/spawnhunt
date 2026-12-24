## v6.0.1

SpawnHunt now officially supports Minecraft 26.4.1. One download covers both 26.4 and 26.4.1, and the hunt pool is unchanged at 1,557 targets. If you already have v6.0.0, it runs on 26.4.1 too - there are no gameplay changes in this update.

### Improved

- **Confirmed support for Minecraft 26.4.1** - checked against the 26.4.1 release: item pool, server commands, and loading into a singleplayer world
- **Clearer requirements** - Fabric API 0.169.4 or newer, using the build that matches your Minecraft version (`+26.4` or `+26.4.1`). In multiplayer, players and the server must be on the same Minecraft version, because 26.4 and 26.4.1 can't join each other.

## v6.0.0

SpawnHunt is now on Minecraft 26.4 "Deep Freeze", and the hunt pool grows from 1,530 to 1,557 targets. Bring a Silk Touch pickaxe for brittle ice, and good luck finding an igloo basement for the flurry disc...

### Added

- Support for Minecraft Java Edition 26.4
- 27 new 26.4 items in the hunt pool: icicles, ice crystals and brittle ice from the Ice Caves, the calcite, packed ice brick and snow brick building sets, chiseled soulshale, the Frostbite's ice balls, and the "flurry" music disc

### Improved

- **Updated requirements** - now needs Fabric Loader 0.20.0+ and Fabric API 0.169.4+26.4. Both are new downloads if you are coming from 26.3.
- Server commands and tab completion moved to the new 26.4 command system, so `/spawnhunt` keeps working for every player on a 26.4 server

## v5.1.0

SpawnHunt now runs on the final Minecraft 26.3 release rather than a snapshot build. The item pool is unchanged at 1,530 targets - every 26.3 item already shipped in v5.0.0 - so this is a compatibility and requirements update.

### Improved

- **Built against the Minecraft 26.3 release** - previously built against the 26.3-snapshot-8 pre-release. Verified end to end on the release: item pool, commands, the title screen and selection screen, world creation, the timer, and win detection.
- **Updated Fabric requirements** - now built against Fabric Loader 0.19.5 and Fabric API 0.160.7+26.3. You will need to update Fabric API if you are on an older 26.3 build.

## v5.0.0

This release brings SpawnHunt to Minecraft 26.3, growing the item pool from 1,409 to 1,530. Alongside the port, the item selection screen's History link is repaired: it has been unclickable since v3.0.0 due to a mouse-button renumbering missed during the 26.1 port.

### Added

- Support for Minecraft 26.3
- 121 new 26.3 items in the hunt pool, taking it from 1,409 to 1,530 targets

### Improved

- The History link is now dimmed and inert on items with no recorded runs, instead of opening an empty "No runs yet" panel

### Fixed
- The History link never responding to left clicks

## v4.0.1

26.2 support is here! Go hunt some sulfur...

### Fixed

- Stopped the SpawnHunt button overlapping the Options/Quit row

## v4.0.0

26.2 support is here! Go hunt some sulfur...

### Added

- SpawnHunt now supports Minecraft Java Edition version 26.2
- All 31 new blocks and items from Chaos Cubed are in the hunt pool, including the cinnabar and sulfur building sets, potent sulfur, sulfur spikes, the sulfur cube bucket, and the new "bounce" music disc

## v3.1.0

This is a quality of life update!

### Fixed

- A hunt started in a singleplayer or LAN world stayed active in the next world opened, with the timer still counting through the main menu
- On a server, a player in creative could take the target straight from the creative inventory and instantly win for everyone; wins now require survival or adventure mode
- Choosing a target and then backing out of world creation left the hunt armed, and its timer would start on whatever world or server you joined next

### Improved

- Smoother item chooser and various bugfixes in how the SpawnHunt is rendered

## v3.0.0

26.1 support is here! Golden Dandelions watch out...

### Added

- SpawnHunt now supports Minecraft Java Edition version 26.1

## v2.2.0

This release adds a new slot machine rolling animation to the single player menu.

### Added

- Slot machine rolling animation in the singleplayer menu

## v2.1.0

This release prevents players from circumventing the hunt by switching game modes during an active singleplayer session.

### Fixed

- Game mode is now locked to Survival during active singleplayer hunts, preventing players from opening to LAN with cheats to switch to Creative mode

## v2.0.0

SpawnHunt now supports multiplayer - run hunts on any Fabric server with full HUD sync for mod clients and action bar fallback for vanilla players.

### Added

- Multiplayer support - server-authoritative hunts managed via /spawnhunt commands (start, stop, restart, status)
- Server-to-client HUD sync - mod clients see the full SpawnHunt HUD (target item, timer) during multiplayer hunts
- Vanilla client compatibility - players without the mod receive target and timer updates via the action bar, plus chat messages for start/stop/win events
- Server-side win detection - inventory scanning and victory announcements are handled by the server

### Improved

- HUD rendering - updated to support both singleplayer and multiplayer state sources seamlessly
- Hunt state cleanup - state resets properly on disconnect for both singleplayer and multiplayer sessions

## v1.3.0

This release redesigns the main menu and HUD for a cleaner look, improves item display names, and fixes several item pool and layout issues.

### Added

- Vertical main menu layout optimised for vertical content creation

### Improved

- HUD redesigned with a minimal, centred timer layout without background panel
- Music discs now display as "Music Disc - {song}" without the artist name
- Selection screen layout refactored with named constants for spacing and scaling
- History panels sized to match title width for a consistent look

### Fixed

- Test Block and Test Instance Block excluded from the item pool