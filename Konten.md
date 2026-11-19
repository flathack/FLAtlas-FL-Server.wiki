# Konten

**Konten** (ab Moderator) zeigt alle Spielerkonten des gewählten Servers. Ein Konto entsteht, wenn sich ein Spieler zum ersten Mal anmeldet; es hängt an der Konto-ID seines Spiels. Ein Konto hat bis zu fünf Charaktere.

![Seite Konten](images/accounts.png)

Das Suchfeld filtert nach Konto-ID und Charakternamen.

## Status

* **online / offline**
* **gesperrt** oder **gesperrt bis …**, darunter der Grund
* **Spiel-Admin** oder **Moderator**, wenn das Konto eine Spielrolle hat

## Aktionen

| Knopf | Wer | Wirkung |
| --- | --- | --- |
| **Notiz** | ab Moderator | Ein freier Text zum Konto (bis 2000 Zeichen), etwa „verwarnt wegen Spawn-Camping“. Nur in der Verwaltung sichtbar. |
| **Trennen** | ab Moderator | Wirft den Spieler vom Server, wenn er online ist. |
| **Sperren / Entsperren** | ab Moderator | Sperre mit Dauer und Grund. Moderatoren sperren höchstens 30 Tage; dauerhafte Sperren setzt und hebt nur ein Administrator auf. |
| **Zurücksetzen** | ab Administrator | Setzt **alle Charaktere** des Kontos auf einen früheren Stand. Siehe unten. |
| **Spielrolle** | ab Administrator | **Normaler Spieler**, **Moderator** oder **Administrator** im Spiel. Siehe [[Rollen und Rechte|Rollen-und-Rechte]]. |
| **Löschen** | ab Administrator | Entfernt das Konto mit allen Charakteren endgültig. Nur offline. |

## Auf einen früheren Stand zurücksetzen

Der Server legt bei jedem Ausloggen eine Kopie des Kontos ab, dazu kommen die [[Backups]] und Sicherungen vor jeder Änderung. **Zurücksetzen** zeigt diese Stände mit Zeit und Art:

* Nach dem Ausloggen
* Backup / Tägliches Backup
* Vor einem Zurücksetzen / Vor Wiederherstellung

Wähle einen Stand und bestätige. Charaktere, die es damals noch nicht gab, werden entfernt. Der aktuelle Stand wird vorher gesichert, das Zurücksetzen lässt sich also wieder rückgängig machen. Das Konto muss offline sein.

Einen einzelnen Charakter setzt du unter [[Charaktere]] zurück.
