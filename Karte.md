# Karte

Die **Karte** zeigt das Universum des Servers und alle Spieler, die gerade online sind. Sie liest Systeme, Basen und Sprungverbindungen aus den Spieldaten des Servers, also auch aus einem Mod.

## Universum

![Universumskarte](images/map.png)

* Jeder Punkt ist ein System, die Linien sind Sprungverbindungen.
* Spieler erscheinen als blaue Markierung mit Namen an ihrem System.
* **Ein Klick auf ein System** öffnet seine Systemkarte.
* Rechts steht die Liste **Online**: **Zeigen** öffnet das System des Spielers, **Versetzen** schickt ihn zu einer Basis.

## Systemkarte

![Systemkarte](images/map-system.png)

Die Systemkarte zeigt Planeten, Stationen, Sprungtore und -löcher und die Spieler im System, von oben gesehen.

## Spieler teleportieren

Administratoren ziehen einen Spieler mit der Maus:

* **Auf ein System** der Universumskarte: Die Verwaltung fragt, auf welcher Basis dieses Systems er landen soll.
* **Auf eine Basis** der Systemkarte: Er landet sofort dort.
* **Auf eine freie Stelle** der Systemkarte: Das geht nur, wenn der Spieler in genau diesem System im All ist. Liegt die Stelle zu nah an einem Planeten oder einer Station, lehnt der Server ab, weil das Schiff dort zerstört würde.

Vor jedem Teleport fragt die Verwaltung nach. Der Knopf **Versetzen** in der Liste **Online** wählt die Zielbasis aus allen Basen des Universums. Startet oder landet der Spieler gerade, kurz warten und noch einmal versuchen. Jeder Teleport steht im [[Änderungsverlauf]].
