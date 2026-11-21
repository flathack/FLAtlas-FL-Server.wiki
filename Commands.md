Players type commands into the game's chat. Moderation and administration commands also work in the web console (see [[Console]]).

* Names with spaces go in quotes: `/kick "John Doe"`.
* `<…>` is required, `[…]` is optional, `a|b` means one of them.
* `/help <command>` explains a command right in the game.
* Which commands a player may use in the game depends on the **game role** you give the account under [[Accounts]] (see [Roles and Permissions](https://github.com/flathack/FLAtlas-FL-Server/wiki/Roles-and-Permissions)).
* The original game's commands keep working.
* Commands of the game mechanics only work when the mechanic is switched on under [Game Mechanics](https://github.com/flathack/FLAtlas-FL-Server/wiki/Game-Mechanics).
* The game always answers in English. In the web [[Console]] the answers follow the language of the administration. The German command words of earlier versions still work, for example `/wardrobe kopf` for `/wardrobe head`.

## For all players

Every player may use these commands in the chat.

| Command | Effect | Where |
| --- | --- | --- |
| `/help [command]` | Shows the commands or help for one command. | game and console |
| `/online` | Shows who is online. | game and console |
| `/where` | Shows where you are. | game only |
| `/time` | Shows the server's time. | game and console |
| `/motd` | Shows the server message. | game and console |
| `/pm <player> <text>` | Sends a private message to a player. | game only |
| `/r <text>` | Replies to the last private message. | game only |
| `/ignore <player>` | Hides chat and messages of a player from you. | game only |
| `/unignore <player\|all>` | Stops ignoring a player. | game only |
| `/ignorelist` | Shows whom you ignore. | game only |
| `/givecash <player> <amount>` | Gives another character credits from your own. | game only |
| `/pos` | Shows your position in space. | game only |
| `/value` | Shows the value of ship, cargo and credits. | game only |
| `/roll [maximum]` | Rolls a die, everyone in the system sees the result. | game only |
| `/coin` | Tosses a coin, everyone in the system sees the result. | game only |
| `/droprep` | Leaves your faction, your reputation there becomes neutral. | game only |
| `/transfercode <code\|off>` | Sets a code to take this character into another account of yours. | game only |
| `/takechar <character> <code>` | Takes a character into this account with its transfer code. | game only |
| `/bounty <player> <amount>` | Puts a bounty on a player. Whoever shoots him down gets it. | game only |
| `/bounties` | Shows the highest bounties. | game and console |
| `/duel <player> <amount>` | Challenges a player to a duel for a stake. | game only |
| `/acceptduel` | Accepts a duel challenge. | game only |
| `/cancelduel` | Declines or withdraws a duel challenge. | game only |
| `/ffa <amount>` | Starts a free-for-all in the system. The last one left wins all stakes. | game only |
| `/acceptffa` | Joins the free-for-all in the system. | game only |
| `/autobuy [ammo\|nanobots\|batteries\|all] [on\|off]` | Buys ammo, nanobots and shield batteries on docking. | game only |
| `/store <good> [count]` | Stores cargo on this base. | game only |
| `/unstore <good> [count]` | Takes cargo out of storage on this base. | game only |
| `/storage` | Shows your storage on this base. | game only |
| `/tax <player> <amount>` | Demands a toll from a player in your system. | game only |
| `/pay` | Pays the toll demanded from you. | game only |
| `/arena` | Takes you from a base to the arena. | game only |
| `/return` | Takes you back from the arena. | game only |
| `/wardrobe <head\|body\|list> <name>` | Changes your pilot's head or body. You are disconnected for a moment. | game only |
| `/race <list\|top\|join\|go\|leave> [track]` | Races: list tracks, join, start. Administrators set up tracks with create, point, radius and delete. | game only |

## Moderators

For accounts with the game role **Moderator** or **Administrator**, and in the web console for logins with the role Moderator or higher.

| Command | Effect | Where |
| --- | --- | --- |
| `/players` | Lists all players with account, location and credits. | game and console |
| `/kick <player>` | Disconnects a player from the server. | game and console |
| `/ban <player> <minutes> [reason]` | Bans the account and disconnects it. 0 minutes means permanent. | game and console |
| `/unban <player>` | Lifts the ban of an account. | game and console |
| `/announce <text>` | Sends a message to all players. | game and console |
| `/msg <player> <text>` | Sends a server message to one player. | game and console |
| `/playerinfo <player>` | Shows location, ship, role and connection of a player, administrators also the IP address. | game and console |
| `/getrep <player> <faction>` | Shows a player's reputation with a faction. | game and console |
| `/factions [search]` | Lists the factions with their short names. | game and console |
| `/listcargo <player>` | Shows a player's cargo. | game and console |

## Administrators

For accounts with the game role **Administrator**, and in the web console for logins with the role Administrator or higher.

| Command | Effect | Where |
| --- | --- | --- |
| `/npc <spawn\|list\|clear> [ship] [count] [faction]` | Spawns AI ships next to you (default: Nomads), lists or removes them. | game and console |
| `/setcash <player> <amount>` | Sets the credits of a character. | game and console |
| `/addcash <player> <amount>` | Changes the credits by an amount. | game and console |
| `/beam <player> <base>` | Moves a character to a base. Players online are disconnected for this. | game and console |
| `/setrep <player> <faction> <value>` | Sets the reputation with a faction, -1 hostile to 1 friendly. | game and console |
| `/addcargo <player> <good> [count]` | Gives a player cargo. | game and console |
| `/removecargo <player> <good> [count]` | Takes cargo away from a player. | game and console |
| `/kill <player>` | Destroys a player's ship in space. | game and console |
| `/chase <player>` | Takes you to a player: onto his base or next to his ship in the same system. | game only |
| `/pull <player>` | Brings a player to you: onto your base or next to your ship in the same system. | game only |

## Moving characters yourself

Players move their own characters to another account without an administrator:

1. Log in with the character on the **old** account and type `/transfercode <code>`. The code is valid for 24 hours; `/transfercode off` deletes it.
2. Log out of the old account.
3. On the **new** account, type `/takechar "<name>" <code>`.

After five wrong codes the code is locked.
