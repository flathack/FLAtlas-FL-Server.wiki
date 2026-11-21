# Game Mechanics

Under **Game mechanics** you switch additional rules for the selected server on and off one by one. Everyone can see the page; administrators may change it. Changes apply after **Save** (at the very bottom).

![Game mechanics page](images/mechanics.png)

## Kills

* **Kill messages** – who shot down whom, with the share of hull damage of everyone involved.
* **To everyone instead of only the system** – the message goes to the whole universe instead of only the system.

## Death penalty

Being shot down costs a share of the value of ship and cargo, at most the credits the player has. It doesn't apply in the arena.

* **Only when shot down by a player** – NPC kills cost nothing.
* **Share of the ship value (%)** – for example 10.
* **Of that, to the shooter (%)** – this part goes to the player who fired.

Players see their value with `/value`.

## Bounties and betting

* **Bounty** – `/bounty <player> <amount>` puts credits on a player; whoever shoots them down gets them. **Minimum bounty** sets the smallest amount. `/bounties` shows the highest.
* **Duels and free-for-all** – `/duel <player> <amount>` challenges someone to a fight for a stake, `/acceptduel` accepts, `/cancelduel` declines or withdraws the challenge. `/ffa <amount>` starts a free-for-all in the system, `/acceptffa` joins. The winner gets all stakes; whoever logs out or leaves the system loses. If the server stops or restarts during a duel or a free-for-all, everybody gets their stake back.
* **Payouts that cannot be made right away** – winnings, rewards and refunds that do not fit under the credit limit of 999,999,999 or reach no one are kept and paid when the character is online next. The [Change History](https://github.com/flathack/FLAtlas-FL-Server/wiki/Change-History) shows them as **Payout pending**, **Payout made up** or **Payout lost**.

The page shows active bounties, duels and fights.

## Supplies

* **Automatic purchase** – with `/autobuy all on` the server buys ammo, nanobots and shield batteries on docking, at the price from `goods.ini`. Each player picks what (`ammo`, `nanobots`, `batteries`, `all`). Base-specific prices are not taken into account.
* **Storage** – `/store <item> [amount]`, `/unstore <item> [amount]` and `/storage` store cargo per account and base. **Units per account and base** limits the amount.

## Encounters

* **Toll** – `/tax <player> <amount>` demands credits from a player in the same system, `/pay` pays within one minute.
* **Arena** – `/arena` takes a player from a base to the **Arena base** (nickname, for example `Li01_01_Base`), `/return` takes them back. There is no death penalty there.
* **Wardrobe** – `/wardrobe list head` shows the heads, `/wardrobe head <name>` or `/wardrobe body <name>` changes them. The player is disconnected for a moment, because the appearance is stored in the character file.

## Purchase restrictions

A good or ship requires a minimum rank and/or a minimum reputation with a faction.

1. Tick **Purchase restrictions**.
2. **Add rule**: nickname of the good or ship (for example `li_elite` or `li_gun01_mark03`), minimum rank (0 = any), faction (for example `li_n_grp`, empty = any) and minimum reputation from -1 to 1.
3. **Save**.

The server refuses a forbidden purchase and sends the player their real credits and equipment again. After a refused ship purchase it disconnects them briefly, because the game already shows the new ship. Players with the game role Administrator are exempt. `/factions` lists the faction nicknames.

## Races

Races against the clock on tracks an administrator flies in the game:

1. At the start, `/race create <name>`.
2. At each checkpoint, `/race point <name>`. The last point is the finish.
3. Optionally `/race radius <name> <meters>` – size of the checkpoints, default 600 m.

Players join in space in the track's system with `/race join <name>`, `/race go` starts a ten-second countdown. `/race top <name>` and this page show the best times; `/race leave` leaves the race. Here you can also delete tracks with their best times.

## NPCs

With **Allow spawning NPCs**, administrators can place up to ten AI ships next to themselves in the game with `/npc spawn <ship> [count] [faction]`, as Nomads without a faction. `/npc list` and `/npc clear` show and remove them, as does **Remove all** on this page. They are gone after a server restart.
