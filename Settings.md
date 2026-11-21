# Settings

**Settings** (administrator or higher) sets how the selected server appears and behaves in the game.

![Settings page](images/settings.png)

## Server

| Field | Meaning |
| --- | --- |
| **Server name** | Name in the game's server list (up to 32 characters). |
| **Description** | Text in the server list (up to 128 characters). |
| **Server password** | Players need it to join (up to 16 characters). Leaving it empty changes nothing; to remove it, tick **Remove server password**. |
| **Maximum players** | 1 to 128. |
| **Game port** | The server's UDP port, default 2302. Each server on the PC needs its own. |
| **Language of command answers in the game** | German or English for the answers to chat commands. |
| **Game version** | The version number the server reports in the server list. Empty = original game. See below. |
| **Game data folder** | A Freelancer installation (with `EXE` and `DATA`) from which the server reads universe, ships, equipment and texts. Empty = the installation the server was set up with. Only the owner may change it. |
| **Players may damage each other** | Player combat (PvP) on or off. |
| **Allow new players** | Off: only accounts that already exist may join. |

Player count, player combat, new players, game port, game version and game data only apply after **Restart server**. This disconnects all players. Name, description, password and language apply right after saving.

### Game version and mods

The game only shows servers in its server list whose version number matches its own `Freelancer.exe`. Many mods change this number, for example to `1.0.1223.11`. If you enter the mod's number here, only players with the mod will find the server. More in [Multiple Servers and Mods](https://github.com/flathack/FLAtlas-FL-Server/wiki/Multiple-Servers-and-Mods).

### Game data folder

The folder must contain `EXE\freelancer.ini`, `EXE\resources.dll` and `DATA\UNIVERSE`, otherwise the administration refuses it. All players need the same game data as the server.

## Connection

| Field | Meaning |
| --- | --- |
| **Disconnect above ping (ms, 0 = never)** | Disconnects players whose ping is too high. |
| **Disconnect above packet loss (%, 0 = never)** | Disconnects players with too much packet loss. |

The server only disconnects a player when the **average stays above the limit for a whole minute**, never because of a single spike. This applies right away. You see each player's current values under [Players Online](https://github.com/flathack/FLAtlas-FL-Server/wiki/Players-Online).

## Not on this page

* Address and port of the **web administration**: under [[Server]].
* Your own **language of the administration**: at the bottom left of the menu.
* Start ship and start credits: under [New Players](https://github.com/flathack/FLAtlas-FL-Server/wiki/New-Players).
