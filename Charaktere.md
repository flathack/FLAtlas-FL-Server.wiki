# Charaktere

**Charaktere** (ab Moderator) listet alle Charaktere aller Konten des gewählten Servers mit Ort, Schiff, Guthaben, Rang, Abschüssen und Missionen. Ändern dürfen nur Administratoren.

![Seite Charaktere](images/characters.png)

Das Suchfeld filtert nach Charaktername und Konto-ID.

**Vor jeder Änderung wird der Charakter gesichert.** Alle Aktionen außer **Guthaben** gehen nur, wenn das Konto offline ist; sonst zuerst unter [[Spieler online|Spieler-online]] trennen.

## Aktionen (ab Administrator)

| Knopf | Wirkung |
| --- | --- |
| **Guthaben** | Setzt die Credits (0 bis 999.999.999). |
| **Versetzen** | Setzt den Charakter auf eine Basis. Beim nächsten Einloggen steht er dort. Hilft auch bei Charakteren, die im All feststecken. |
| **Reparieren** | Setzt den Rumpf des Schiffs auf 100 %. |
| **Zurücksetzen** | Setzt nur diesen Charakter auf einen früheren Stand, siehe [[Konten]]. |
| **Übertragen** | Verschieben, Kopieren oder Umbenennen, siehe unten. |
| **Löschen** | Entfernt den Charakter. Eine Sicherung bleibt im Datenordner. |

## Übertragen

Das Fenster **Charakter übertragen** bietet drei Aktionen:

* **In ein anderes Konto verschieben** – der Charakter wechselt das Konto.
* **In ein Konto kopieren (Original bleibt)** – braucht einen **neuen Namen**, weil jeder Name auf dem Server nur einmal vorkommen darf.
* **Umbenennen** – im selben Konto, mit neuem Namen.

Regeln:

* Beide Konten müssen offline sein; vorher wird der Stand beider Konten gesichert.
* Ein Konto hat höchstens fünf Charaktere.
* Namen haben höchstens 23 Zeichen und keine Zeichen wie `\ / : * ? " < > |`.

Spieler können eigene Charaktere auch selbst zwischen ihren Konten übertragen, mit `/transfercode` und `/takechar` (siehe [[Befehle]]).
