# Data and Security

## Where is what?

Everything that changes lives in the `data` folder next to the program:

| Folder | Contents |
| --- | --- |
| `data\manager` | Admin logins, server list, team messages, change history of the administration, update settings |
| `data\Accts\MultiPlayer` | Accounts and characters of the first server `main` |
| `data\service` | Settings, bans, start profile, logs of the server `main` |
| `data\backups` | Backups of the server `main` |
| `data\instances\<id>` | The same for every further server |

## Backing up

* For a complete backup, copy the **whole `data` folder**, ideally while the server or service is stopped.
* The administration's [[Backups]] back up the accounts. Use **Download** to keep important backups on another drive.
* The server also keeps a copy of the account at every logout, for **Reset** under [[Accounts]] and [[Characters]].

The `data` folder contains player accounts and the hashes of the admin passwords. Don't share it.

## Security of the administration

* At first the administration only listens on `127.0.0.1`, i.e. only on the server PC.
* It uses **unencrypted HTTP**. Only open it in a trusted network (address `0.0.0.0` under [[Server]]) and **never to the internet**. For access from elsewhere, use a VPN.
* The first login (owner) can only be created directly on the server PC.
* After several wrong passwords, logging in is blocked for a few minutes.
* Passwords are only stored as a PBKDF2 hash.
* Hand out roles sparingly, see [Roles and Permissions](https://github.com/flathack/FLAtlas-FL-Server/wiki/Roles-and-Permissions).

## Privacy

* Only administrators see players' IP addresses.
* The update check only asks the public GitHub API and sends no data about your server.
