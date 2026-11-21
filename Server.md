# Server

The **Server** page shows all game servers on this PC. Each server runs as its own process with its own accounts, settings and backups. Admin logins and team messages apply to all servers.

![Server page](images/servers.png)

## The server list

| Column | Meaning |
| --- | --- |
| **Name** | Name of the server, below it the game data folder (only visible to administrators). **selected** marks the server the other pages currently show. |
| **ID** | Short, fixed name under which the server stores its data (`data\instances\<id>`; the first server is called `main` and uses `data`). |
| **Status** | Running, Starting, Stopping, Stopped or Crashed. |
| **Game port** | UDP port players use to reach the server. Each server needs its own. |
| **Game version** | The version the server reports in the game's server list. |
| **Players** | Online and maximum. |
| **Autostart** | Starts the server together with the administration. |

Buttons per server:

* **Open** selects the server; all other pages then show its data. You can also switch servers in the **Server** selection at the top left.
* **Start / Stop / Restart** – administrator or higher. **Stop** disconnects all players at once.
* **Restart** asks first, then warns the players and waits for the grace period set under [[Settings]] → **Restart** (60 seconds by default). The list then shows **restart in … s**. Without players online the server restarts at once.
* While a restart waits, the button becomes **Force restart**: it restarts at once, after a question.
* **Remove** – owner only. The server disappears from the list.

If a server crashes, the administration restarts it, at most three times in ten minutes.

## New server

**New server** (owner only) asks for an ID, a game port and optionally a game data folder. This way you can, for example, run one server with the original game and one with a mod side by side. More in [Multiple Servers and Mods](https://github.com/flathack/FLAtlas-FL-Server/wiki/Multiple-Servers-and-Mods).

## Web administration

Only the owner sets where the administration can be reached:

* **Address** `127.0.0.1` – only on this PC (default and safest).
* **Address** `0.0.0.0` – from the whole LAN. Or the address of one specific network adapter of this PC.
* **Port** – default `8080`.

The values apply after **Restart administration**. This briefly stops all servers and starts them again. The administration uses unencrypted HTTP; only open it in a trusted network, never to the internet.
