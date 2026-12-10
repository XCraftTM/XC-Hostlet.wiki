# Managing a server

A server's screen has a bar at the bottom (at the side on wide screens). Which areas appear there,
and in which order, is set under **Settings > Customize the bottom bar**. Everything else is in the
menu at the top right.

## Console

Everything the server prints, and a line to type commands. The row above it shows CPU, memory and
uptime; tap it for cards with live graphs. When the output contains a known problem (port in use,
out of memory, wrong Java, a plugin that cannot load), the app says so in plain words above the
console and offers the place to fix it.

## Players

Everyone the server knows, with what they are (operator, whitelisted, banned), when they were last
seen and how long they played.

- Tap a player for their page: health, hunger and level, a live-synced game mode menu, position,
  inventory with the game's item pictures, statistics, and actions (message, heal, teleport, kick,
  ban and more).
- Hold a player to choose several, then whitelist, promote, kick or ban them in one step.
- The megaphone sends a chat message, a title or an action-bar line to everyone.

Most of this also works while the server is stopped: the app then writes to the server's files. Live telemetry and actions are supported automatically on Paper-family servers (including Folia and Canvas) as well as **Fabric**, **NeoForge**, and **Forge** via bundled helper mods.

## Content & Config Editor

Plugins, mods and datapacks. **Installed** shows what the server has, with updates when Modrinth
has a newer build, and a **Config** shortcut that opens an expressive bottom sheet of that plugin's or mod's config files grouped by subfolder. **Search** finds new ones; the list only offers what fits the server's software and Minecraft version.

Opening any `.yml`, `.yaml`, `.toml`, `.json`, `.properties`, `.cfg`, `.ini`, or **HOCON `.conf`** (BlueMap, Sponge, LuckPerms) file launches the **Visual / Raw** editor with live option search, pre-save syntax validation, and one-tap **Restore previous** backups.

## Files

Browse, upload, export, rename, and edit any file in the server directory. Use the search bar at the top of the current folder to search recursively by **File name**, **Content (key / value)**, or **Both** — tapping a content match opens the file directly in the Visual Editor filtered to your search term.

## Worlds

Several worlds per server: choose which one is played, create new ones, import a world from a zip
(a single-player save works), export one, or delete it. **Generate the world ahead** builds the terrain around
the spawn ahead of time, so players do not wait for new chunks.

## Backups

A backup holds the worlds, plugins, mods and settings. Create one by hand, or let the app do it on
a schedule (see Automation). Backups can also be copied to a folder of your choice, for example an
SD card or a cloud app's folder.

The app makes a backup on its own before it changes a server's software or version.

## Game & Software Tuning

- **Server list:** Pick a 64×64 `server-icon.png` from your gallery with live preview, and style the MOTD with a 2×8 Minecraft color grid and Bold / Italic / Reset buttons.
- **Phone performance:** Switch between **Cool & battery**, **Balanced**, and **Maximum** profiles to tune view distance, simulation distance, and mob spawn/activation caps.
- **Rules & World:** Adjust difficulty, game mode, player slots, PvP, flight, hardcore, live/offline **World rules** (`level.dat` gamerules), spawn protection, Nether/mob toggles, and Resource Pack URL (with automatic SHA-1 hashing).
- **Software tuning:** Dedicated one-tap panels for **Leaf** (`config/leaf-global.yml`), **Purpur** (`purpur.yml`), **Paper-family** (`config/paper-world-defaults.yml`), and **Pumpkin** (`pumpkin.toml`).
- **All server settings:** Categorized `server.properties` editor (`Gameplay`, `World`, `Access`, `Performance`, `Advanced`) with plain-language labels and per-key reset.

## Automation

| Setting | What it does |
|---|---|
| Restart after a crash | Starts the server again, at most three times in ten minutes. |
| Start when the phone starts | Starts this server after the phone was switched on. |
| Update automatically | Fetches the newest server build for the current Minecraft version before every start. |
| Sleep when empty | Saves and stops the server when nobody is online. It stays in the server list; the first player who joins wakes it and joins again a moment later. |
| Notify when a player joins | One notification per join. |
| Scheduled tasks | Quick templates and a full-width editor for **Restart**, **Stop**, **Backup** (with configurable retention), **Save**, **Announcement**, or **multi-line Console commands** — scheduled by time & weekdays or custom minute intervals, with configurable player warning countdowns, skip-when-empty, tap-to-edit, and **Run now**. |

## Server Network (Proxies)

Connect Paper-family, **Fabric / Quilt** (via automatic **FabricProxy-Lite**), and **Pumpkin** backends behind **Velocity / Velocity-CTD**, or Paper / Spigot / Hybrid backends behind **BungeeCord / Waterfall** by dragging servers onto a proxy in **Server network**. Both Velocity (`velocity.toml`) and BungeeCord/Waterfall (`config.yml`) can be configured directly in the proxy's **Game** tab.

## Stats

CPU, memory, network, players, temperature and battery over time: the last hour up to a year. The
arrows move the window, the calendar jumps to a day and time. Touch a chart to read its values.

## Changing software or version

Menu > **Change software or version**. Choose another software (a Paper server can become Purpur,
or Fabric), another Minecraft version, or both, and whether the data stays or the server starts
over. A backup is made first.

Two things to know: newer versions convert the world, and going back afterwards usually does not
work; and a different kind of server (plugins versus mods) cannot use the other kind's add-ons.

## Moving to another phone

Menu > **Send to another phone** packs the whole server into one file and opens the share menu. On the other phone,
**New server > Import** takes it in.
