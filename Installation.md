# Installation

## Requirements

* **Windows 10 or later.**
* **An installed Freelancer.** The server copies the few files it needs from your own installation. The package itself contains no game files; you need your own copy of the game.
* **Network:** each server's game port must be reachable in the LAN (default **2302**, UDP). For players from the internet, also a port forwarding on the router.

## Download and extract

1. Download `FLAtlas-Server-v<version>-win-x86.zip` from the [latest release](https://github.com/flathack/FLAtlas-FL-Server/releases/latest).
2. Optionally check the checksum: the `…zip.sha256` file next to it holds the SHA-256 value.
   ```powershell
   Get-FileHash .\FLAtlas-Server-v0.1.0-win-x86.zip -Algorithm SHA256
   ```
3. Extract the ZIP into a folder of your choice, for example `C:\FLAtlas`. The folder needs write access, because the `data` folder is created inside it.

## Connect to the game

Double-click `Spiel verbinden.cmd` ("connect game"). It looks for Freelancer in `C:\Program Files (x86)\Microsoft Games\Freelancer` and copies the files it needs into the program folder. If your game is somewhere else, pass the folder:

```powershell
.\"Spiel verbinden.cmd" "D:\Games\Freelancer"
```

## Start

There are two ways:

| Way | When | How |
| --- | --- | --- |
| **Console window** | To try it out | Double-click `Server starten.cmd` ("start server"). The server runs as long as the window is open. |
| **Windows service** | Permanent operation | Double-click `Dienst installieren.cmd` ("install service") and confirm the Windows prompt. The `FLAtlasServer` service then starts with Windows. `Dienst entfernen.cmd` ("remove service") takes it out again. |

Then open **http://127.0.0.1:8080/** in a browser on the same PC. Continue with [Getting Started](https://github.com/flathack/FLAtlas-FL-Server/wiki/Getting-Started).

## Firewall

On the first start, Windows asks whether `FLAtlasServer.exe` may use the network. Allow access for **private networks**, otherwise players in the LAN won't find the server. The administration itself first listens only on `127.0.0.1` and needs no rule.

## Updating

You install later versions from the administration on the [[Updates]] page. Accounts, settings and backups in the `data` folder are kept.

## Uninstalling

1. If set up: run `Dienst entfernen.cmd`.
2. Back up the `data` folder if you want to keep accounts and settings.
3. Delete the program folder.
