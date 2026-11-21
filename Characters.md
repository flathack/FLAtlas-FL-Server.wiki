# Characters

**Characters** (moderator or higher) lists every character of every account on the selected server with location, ship, credits, rank, kills and missions. Only administrators may change them.

![Characters page](images/characters.png)

The search field filters by character name and account ID.

**The character is backed up before every change.** All actions except **Credits** only work while the account is offline; otherwise disconnect the player first under [Players Online](https://github.com/flathack/FLAtlas-FL-Server/wiki/Players-Online).

## Actions (administrator or higher)

| Button | Effect |
| --- | --- |
| **Credits** | Sets the credits (0 to 999,999,999). |
| **Move** | Puts the character on a base. They are there at the next login. Also helps with characters stuck in space. |
| **Repair** | Sets the ship's hull to 100 %. |
| **Reset** | Resets only this character to an earlier state, see [[Accounts]]. |
| **Transfer** | Move, copy or rename, see below. |
| **Delete** | Removes the character. A backup stays in the data folder. |

## Transfer

The **Transfer character** window offers three actions:

* **Move to another account** – the character changes account.
* **Copy to an account (the original stays)** – needs a **new name**, because each name may exist only once on the server.
* **Rename** – in the same account, with a new name.

Rules:

* Both accounts must be offline; the state of both accounts is saved first.
* An account has at most five characters.
* Names have at most 23 characters and no characters like `\ / : * ? " < > |`.

Players can also move their own characters between their accounts with `/transfercode` and `/takechar` (see [[Commands]]).
