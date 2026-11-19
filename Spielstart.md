# Spielstart

**Spielstart** (ab Administrator) legt fest, wie neue Spieler auf dem gewählten Server beginnen.

![Seite Spielstart](images/newplayer.png)

## Willkommensnachricht

Mit **Neue Charaktere begrüßen** bekommt jeder neue Charakter einmal eine private Chatnachricht, sobald er zum ersten Mal auf einer Basis ist (bis 2000 Zeichen).

Platzhalter im Text:

| Platzhalter | Wird zu |
| --- | --- |
| `{name}` | Name des Charakters |
| `{server}` | Name des Servers |
| `{online}` | Zahl der Spieler online |

Beispiel: `Willkommen auf {server}, {name}! Tippe /help für alle Befehle.`

## Startprofil

| Feld | Bedeutung |
| --- | --- |
| **Schiff** | Das Startschiff aus den Spieldaten des Servers. |
| **Ausrüstung** | Ein Ausrüstungssatz (Loadout) passend zum Schiff; Sätze mit `MP_` stehen oben. Wechselst du das Schiff, wählt die Liste neu. |
| **Startbasis** | Wo neue Charaktere beginnen. |
| **Credits** | Startgeld, 0 bis 999.999.999. |

Das Startprofil gilt ab sofort für **neu erstellte** Charaktere; bestehende bleiben unverändert. Der Auswahldialog im Spiel kann trotzdem weiter die Angaben aus den Spieldaten des Spielers zeigen – entscheidend ist, was der Server anlegt.

**Speichern** übernimmt beides.
