# Roles and Permissions

FLAtlas Server has two kinds of roles that are independent of each other:

* **Administration roles** apply to logins of the web administration. You assign them under [Admin Logins](https://github.com/flathack/FLAtlas-FL-Server/wiki/Admin-Logins).
* **Game roles** apply to player accounts in the game. You assign them under [[Accounts]] → **Game role**.

## Administration roles

Each role may do everything the role above it may, and more.

| Role | May |
| --- | --- |
| **Viewer** | View the server list, [[Overview]], [[Map]], [Players Online](https://github.com/flathack/FLAtlas-FL-Server/wiki/Players-Online), the login message and the game mechanics; read and write team messages; change their own password. |
| **Moderator** | Also view the [Server Log](https://github.com/flathack/FLAtlas-FL-Server/wiki/Server-Log), chat history, anti-cheat reports, [[Accounts]] and [[Characters]]; send messages to players; disconnect players; ban accounts for **at most 30 days**; notes; the moderation commands in the [[Console]]. |
| **Administrator** | Also change accounts and characters, ban permanently, assign game roles, login message and announcements, [[Backups]], [New Players](https://github.com/flathack/FLAtlas-FL-Server/wiki/New-Players), [Game Mechanics](https://github.com/flathack/FLAtlas-FL-Server/wiki/Game-Mechanics), [[Anti-Cheat]] rules, [[Settings]], [Change History](https://github.com/flathack/FLAtlas-FL-Server/wiki/Change-History), teleport players on the map, start, stop and restart servers, check for updates, all commands. Sees the players' IP addresses. |
| **Owner** | Everything: also [Admin Logins](https://github.com/flathack/FLAtlas-FL-Server/wiki/Admin-Logins), create and remove servers, change the game data folder, address and port of the administration, configure and install updates. |

Administration roles apply to all servers on the PC. Only an administrator can change or lift a permanent ban.

## Game roles

| Game role | In the game |
| --- | --- |
| **Regular player** (default) | The commands for all players. |
| **Moderator** | Also the moderation commands such as `/kick`, `/ban`, `/players`, `/playerinfo`. |
| **Administrator** | All commands, plus the original game's admin rights (for example universe chat). Purchase restrictions don't apply to administrators. |

The game role belongs to the account, not to a character, and only applies on the server where you assign it.

Which commands belong to which role is listed under [[Commands]].
