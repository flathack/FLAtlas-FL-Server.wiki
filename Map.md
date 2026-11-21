# Map

The **Map** shows the server's universe and every player who is online. It reads systems, bases and jump connections from the server's game data, so it also works with a mod.

## Universe

![Universe map](images/map.png)

* Every dot is a system, the lines are jump connections.
* Players appear as a blue marker with their name at their system.
* **Clicking a system** opens its system map.
* On the right is the **Online** list: **Show** opens the player's system, **Move** sends them to a base.

## System map

![System map](images/map-system.png)

The system map shows planets, stations, jump gates and jump holes and the players in the system, seen from above. **To the universe** goes back.

## Teleporting players

Administrators drag a player with the mouse:

* **Onto a system** on the universe map: the administration asks which base in that system they should land on.
* **Onto a base** on the system map: they land there right away.
* **Onto a free spot** on the system map: this only works if the player is in space in exactly this system. If the spot is too close to a planet or station, the server refuses, because the ship would be destroyed there.

The administration asks for confirmation before every teleport. The **Move** button in the **Online** list picks the target base from all bases in the universe. If the player is just launching or docking, wait a moment and try again. Every teleport is recorded in the [Change History](https://github.com/flathack/FLAtlas-FL-Server/wiki/Change-History).
