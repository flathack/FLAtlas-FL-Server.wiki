# Troubleshooting

## The server doesn't appear in the game's server list

* **Check the game version.** The game only shows servers with a matching version number. If you play with a mod, [[Settings]] → **Game version** must hold the same number as your `Freelancer.exe`; without a mod, leave the field empty. Then **Restart server**.
* **Connect directly.** In the server list, enter the **LAN address** of the server PC with the port, for example `192.168.0.10:2302`.
* **Not `127.0.0.1`.** The game's network layer only listens on real network adapters. Use the LAN address even on the same PC.
* **Firewall.** `FLAtlasServer.exe` must be allowed in private networks, with the UDP game port.
* **Is the server running?** Under [[Server]] it must say **Running**, and the [Server Log](https://github.com/flathack/FLAtlas-FL-Server/wiki/Server-Log) must contain the line `Server läuft und nimmt Anmeldungen an.`

## Players from the internet can't reach the server

* Set up a **port forwarding** on the router for the game port (UDP, default 2302) to the server PC.
* Players connect to your public IP address or a dynamic DNS name.
* Some internet connections (DS-Lite, CGNAT) don't allow incoming connections. Then only a VPN such as Tailscale or ZeroTier, or a rented server, helps.

## The web administration doesn't open

* Is the server running? With `Server starten.cmd` the window must be open; for the service, check `FLAtlasServer` in `services.msc`.
* Correct address: the default is **http://127.0.0.1:8080/** (http, not https).
* From another PC it only works once [[Server]] → **Web administration** has the address `0.0.0.0` and the administration was restarted. The firewall must allow the port.
* If port 8080 is already used by another program, the administration can't be reached there. Then stop the other program, or change the `webPort` value in `data\manager\settings.json` while the server is stopped.

## "Too many failed attempts"

After several wrong passwords, logging in is blocked for a few minutes. Wait and try again. The owner resets a forgotten password under [Admin Logins](https://github.com/flathack/FLAtlas-FL-Server/wiki/Admin-Logins).

## A server doesn't start or crashes

* The last lines in the [Server Log](https://github.com/flathack/FLAtlas-FL-Server/wiki/Server-Log) usually name the reason.
* Common causes: the game port is already in use (two servers with the same port), or the game data folder is not a complete Freelancer installation.
* The administration restarts a crashed server at most three times in ten minutes. After that it stays **Crashed** until you start it again under [[Server]].

## An action on an account or character doesn't work

"The account is online. Please disconnect the player first." – Most changes to characters only work offline. Disconnect the player under [Players Online](https://github.com/flathack/FLAtlas-FL-Server/wiki/Players-Online) and try again right after.

## The anti-cheat disconnected or banned a player

* Under [[Anti-Cheat]] → **Reports** you see the rule, value and limit.
* If it was a false alarm, set the rule to **Report only** or raise the limit (mods often need higher values), and lift the ban under [[Accounts]].

## A player is stuck or has a broken character

* Under [[Characters]], use **Move** to a base or **Repair**.
* Or use **Reset** to go back to a state before the problem; the current state is saved first.

## The update fails

* The [[Updates]] page names the reason. The previous version keeps running.
* If the checksum is wrong, repeat the download with **Check now** and **Install update**.
* Without internet, or if GitHub is blocked, even the check fails. Then download the ZIP from the release page, stop the server and service, and extract it over the program folder; the `data` folder is kept.

## More questions?

We're happy to help on the [FL Atlas Discord](https://discord.gg/fY9qweRWGn). Please include the server version (under [[About]]), game version, mod, and what the [Server Log](https://github.com/flathack/FLAtlas-FL-Server/wiki/Server-Log) shows.
