# Getting Started

## 1. Create the owner login

The very first time you open **http://127.0.0.1:8080/**, the administration asks for a user name and password for the **owner**. The owner may do everything, including creating more logins. This only works from the server PC itself.

Afterwards you log in on this page:

![Login](images/login.png)

After several wrong passwords, the administration blocks further attempts for a few minutes.

## 2. Check the server

Under [[Server]] you find the first server, `main`. It runs as soon as the administration runs. Under [[Settings]] you give it a name, a description and, if you like, a password. Player count, game port, game version and game data apply after the server restarts.

## 3. Connect from the game

1. Start Freelancer and choose **Multiplayer**.
2. The server appears in the list when game and server are in the same LAN.
3. If it doesn't, enter the **LAN address of the server PC** and the game port, for example `192.168.0.10:2302`.

`127.0.0.1` does not work, not even on the same PC: the game's network layer only listens on real network adapters.

All players need the same game data as their server, so with a mod also the same mod installation.

## 4. Set up the team

* Under [Admin Logins](https://github.com/flathack/FLAtlas-FL-Server/wiki/Admin-Logins) you create logins for helpers, as viewer, moderator or administrator.
* Under [[Accounts]] you give player accounts a **game role**, so they can use moderation or admin commands in the game.

What each role may do is explained in [Roles and Permissions](https://github.com/flathack/FLAtlas-FL-Server/wiki/Roles-and-Permissions).

## 5. Shape your server

* [New Players](https://github.com/flathack/FLAtlas-FL-Server/wiki/New-Players): welcome message, start ship, start base and start credits.
* [[Messages]]: message shown at login and repeating announcements.
* [Game Mechanics](https://github.com/flathack/FLAtlas-FL-Server/wiki/Game-Mechanics): bounties, duels, storage, arena, races and more.
* [[Backups]]: the daily backup is already switched on.

## 6. Manage from the LAN (optional)

At first the administration can only be reached on the server PC. Under [[Server]] → **Web administration** set the address to `0.0.0.0` to reach it from the whole LAN. It uses unencrypted HTTP; never expose it to the internet.
