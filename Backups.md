# Backups

**Backups** (ab Administrator) sichert alle Konten des gewählten Servers und stellt sie wieder her.

![Seite Backups](images/backups.png)

## Gespeicherte Backups

Jede Zeile ist ein Backup mit Zeit, Art, wer es angelegt hat und wie viele Konten und Charaktere es enthält.

| Art | Entsteht |
| --- | --- |
| **Manuell** | Mit **Jetzt sichern**. Bleibt, bis du es löschst. |
| **Täglich** | Einmal am Tag automatisch. Ältere löscht der Server selbst. |
| **Vor Wiederherstellung** | Automatisch, bevor ein Backup zurückgespielt wird. |

Knöpfe:

* **Öffnen** zeigt den Inhalt: jedes Konto mit seinen Charakteren.
  * **Ganzes Konto wiederherstellen** setzt alle Charaktere des Kontos auf den Stand des Backups. Charaktere, die es damals noch nicht gab, werden entfernt.
  * **Wiederherstellen** neben einem Charakter setzt nur diesen zurück.
  * Ist das Konto online, steht dort „online, zuerst trennen“; gibt es das Konto nicht mehr, lässt es sich nicht wiederherstellen.
* **Herunterladen** lädt das Backup als ZIP, zum Aufbewahren auf einem anderen Datenträger.
* **Löschen** entfernt das Backup endgültig.

## Tägliches Backup

* **Einmal am Tag alle Konten sichern** – standardmäßig an.
* **Wie viele tägliche Backups aufbewahren** – 1 bis 365, Standard 14.

Vor jeder Wiederherstellung sichert der Server den aktuellen Stand. Zusätzlich gibt es die Stände nach jedem Ausloggen, die du unter [[Konten]] und [[Charaktere]] mit **Zurücksetzen** nutzt.

Die Backups liegen im Datenordner des Servers. Was du außerdem sichern solltest, steht unter [[Daten und Sicherheit|Daten-und-Sicherheit]].
