# Spielmechaniken

Unter **Spielmechaniken** schaltest du zusätzliche Regeln für den gewählten Server einzeln ein und aus. Alle sehen die Seite, ändern dürfen Administratoren. Änderungen gelten nach **Speichern** (ganz unten).

![Seite Spielmechaniken](images/mechanics.png)

## Abschüsse

* **Abschussmeldungen** – wer wen abgeschossen hat, mit dem Anteil am Rumpfschaden der Beteiligten.
* **An alle statt nur ins System** – die Meldung geht an das ganze Universum statt nur an das System.

## Todesstrafe

Ein Abschuss kostet einen Anteil vom Wert von Schiff und Fracht, höchstens das vorhandene Guthaben. In der Arena gilt sie nicht.

* **Nur bei Abschuss durch einen Spieler** – NPC-Abschüsse kosten nichts.
* **Anteil am Schiffswert (%)** – zum Beispiel 10.
* **Davon an den Schützen (%)** – dieser Teil geht an den Spieler, der geschossen hat.

Spieler sehen ihren Wert mit `/value`.

## Kopfgeld und Wetten

* **Kopfgeld** – `/bounty <spieler> <betrag>` setzt Credits auf einen Spieler aus; wer ihn abschießt, bekommt sie. **Mindestkopfgeld** legt den kleinsten Betrag fest. `/bounties` zeigt die höchsten.
* **Duelle und Jeder gegen jeden** – `/duel <spieler> <betrag>` fordert zum Kampf um einen Einsatz, `/acceptduel` nimmt an, `/cancelduel` lehnt ab oder zieht die Forderung zurück. `/ffa <betrag>` startet Jeder gegen jeden im System, `/acceptffa` macht mit. Der Sieger bekommt alle Einsätze; wer sich ausloggt oder das System verlässt, verliert.

Die Seite zeigt laufende Kopfgelder, Duelle und Kämpfe.

## Versorgung

* **Automatischer Einkauf** – mit `/autobuy alle an` kauft der Server beim Andocken Munition, Nanobots und Schildbatterien nach, zum Preis aus `goods.ini`. Jeder Spieler wählt selbst, was (`munition`, `nanobots`, `batterien`, `alle`). Basisabhängige Preise berücksichtigt er nicht.
* **Lager** – `/store <ware> [anzahl]`, `/unstore <ware> [anzahl]` und `/storage` lagern Fracht pro Konto und Basis. **Einheiten pro Konto und Basis** begrenzt die Menge.

## Begegnungen

* **Wegzoll** – `/tax <spieler> <betrag>` verlangt Credits von einem Spieler im selben System, `/pay` zahlt binnen einer Minute.
* **Arena** – `/arena` bringt einen Spieler von einer Basis zur **Arena-Basis** (Kürzel, zum Beispiel `Li01_01_Base`), `/return` wieder zurück. Dort gilt keine Todesstrafe.
* **Garderobe** – `/wardrobe list kopf` zeigt die Köpfe, `/wardrobe kopf <name>` oder `/wardrobe körper <name>` wechselt sie. Der Spieler wird dafür kurz getrennt, weil das Aussehen in der Charakterdatei steht.

## Kaufbeschränkungen

Eine Ware oder ein Schiff verlangt einen Mindestrang und/oder einen Mindestruf bei einer Fraktion.

1. **Kaufbeschränkungen** ankreuzen.
2. **Regel hinzufügen**: Kürzel der Ware oder des Schiffs (zum Beispiel `li_elite` oder `li_gun01_mark03`), Mindestrang (0 = egal), Fraktion (zum Beispiel `li_n_grp`, leer = egal) und Mindestruf von -1 bis 1.
3. **Speichern**.

Der Server lehnt einen verbotenen Kauf ab und schickt dem Spieler seine echten Credits und seine Ausrüstung neu. Nach einem abgelehnten Schiffskauf trennt er ihn kurz, weil das Spiel das neue Schiff schon anzeigt. Spieler mit der Spielrolle Administrator sind ausgenommen. Die Kürzel der Fraktionen listet `/factions`.

## Rennen

Rennen gegen die Uhr auf Strecken, die ein Administrator im Spiel abfliegt:

1. Am Start `/race create <name>`.
2. An jedem Kontrollpunkt `/race point <name>`. Der letzte Punkt ist das Ziel.
3. Optional `/race radius <name> <meter>` – Größe der Kontrollpunkte, Standard 600 m.

Spieler melden sich im All im System der Strecke mit `/race join <name>` an, `/race go` startet einen Countdown von zehn Sekunden. `/race top <name>` und diese Seite zeigen die besten Zeiten; `/race leave` meldet ab. Hier löschst du auch Strecken mit ihren Bestzeiten.

## NPCs

Mit **NPCs spawnen erlauben** dürfen Administratoren im Spiel mit `/npc spawn <schiff> [anzahl] [fraktion]` bis zu zehn KI-Schiffe neben sich setzen, ohne Fraktion als Nomaden. `/npc list` und `/npc clear` zeigen und entfernen sie, ebenso **Alle entfernen** auf dieser Seite. Nach einem Neustart des Servers sind sie weg.
