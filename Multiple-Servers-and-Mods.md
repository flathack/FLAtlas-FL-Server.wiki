# Multiple Servers and Mods

One administration looks after any number of game servers on one PC, for example one server with the original game and one with a mod.

## How it works

* `FLAtlasServer.exe` is the **administration**. It starts each game server as its own process with its own data folder and watches over it.
* The game servers have no interface of their own. They only answer the administration on this PC.
* Each server has its **own** accounts, settings, game mechanics, backups, anti-cheat rules and game roles.
* **Shared** are the admin logins and the team messages.
* If a server crashes, the administration restarts it, at most three times in ten minutes.

## Creating a second server

1. Under [[Server]], click **New server** (owner only).
2. Choose an **ID**, for example `mod-test`. It determines the folder `data\instances\mod-test`.
3. Choose a separate **game port**, for example `2303`. Two servers can't share a port.
4. Optionally enter a **game data folder**, see below.
5. Select the new server at the top left and set its name and description under [[Settings]].

Remember the firewall and, if needed, the port forwarding for the new port.

## Running a mod

1. Install the mod into a **separate copy** of the Freelancer installation, for example `D:\Games\Freelancer-Mod`. The copy must contain `EXE\freelancer.ini`, `EXE\resources.dll` and `DATA\UNIVERSE`.
2. Under [[Settings]] → **Game data folder**, enter this folder (owner only).
3. Under **Game version**, enter the mod's version number if it has its own, for example `1.0.1223.11`.
4. **Restart server**.

The server then reads universe, ships, equipment and texts from the mod. The [[Map]], [New Players](https://github.com/flathack/FLAtlas-FL-Server/wiki/New-Players) and the nicknames in commands follow automatically.

### Why the game version?

The game only shows servers in its server list whose version matches its own `Freelancer.exe`. Mods often change this number so players without the mod don't see the server at all. Empty makes the server report the original game's version.

All players need the same game data as the server, so the same version of the mod. With different game data players cannot enter the server, and the game's character dialog shows the start ship from their own files.

## Notes

* Mods with faster ships or different prices often need higher limits under [[Anti-Cheat]]. Leave new rules on **Report only** at first.
* Nicknames for purchase restrictions, the arena base and `/npc spawn` come from the game data of the respective server.
