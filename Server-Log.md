# Server Log

The **Server log** (moderator or higher) shows what the selected game server reports, newest lines first. It refreshes by itself.

![Server log page](images/log.png)

## What's in it?

* **White lines** are normal messages: start, loaded program parts, logins, created accounts and characters.
* **Yellow lines** are warnings. Many of them come from the original game and are harmless, for example `alloc_equip: … not supported/equippable`.
* **Red lines** are errors. Not every one is serious either: `unable to find dll 'DebugLib.dll'` appears on every start and has no effect.
* `Server läuft und nimmt Anmeldungen an.` ("server is running and accepting logins") means the server is ready. The server writes its own log lines in German.

## What do I need it for?

* When a server doesn't start or crashes, the last lines usually tell you why.
* When asking on Discord, please include the relevant lines.

Who changed what in the administration is not here but in the [Change History](https://github.com/flathack/FLAtlas-FL-Server/wiki/Change-History).
