# Anti-Cheat

Freelancer vertraut seinen Spielern bei Geld, Fracht und Position. Der Anti-Cheat von FLAtlas Server prüft, was Spieler an den Server melden, und reagiert nach deinen Regeln. Meldungen sehen Moderatoren, die Regeln ändern Administratoren.

![Seite Anti-Cheat](images/anticheat.png)

## Meldungen

Die letzten 100 Verstöße: Zeit, Charakter, Konto, Regel, gemessener **Wert**, eingestellte **Grenze** und die **Folge**. Im Bild hat ein Testspieler absichtlich eine unmögliche Geschwindigkeit gemeldet.

## Regeln

| Regel | Prüft |
| --- | --- |
| **Unmögliche Geschwindigkeit oder Teleport** | Bewegung schneller als die Höchstgeschwindigkeit. |
| **Ungültige Position oder Lage** | Positionen außerhalb des Systems oder unmögliche Werte. |
| **Steuert fremdes Schiff** | Meldungen für ein Schiff, das nicht dem Spieler gehört. |
| **Zu großer Geldzuwachs** | Mehr Credits auf einmal als die Grenze. |
| **Ungültiger Schiffszustand** | Unmögliche Werte für Rumpf und Ausrüstung. |
| **Ungültige Ware oder Menge** | Unbekannte Waren oder zu große Mengen. |
| **Unbekannter Schiffstyp** | Ein Schiff, das es in den Spieldaten nicht gibt. |
| **Zu viele Anfragen** | Mehr Anfragen pro Sekunde als die Grenze. |
| **Zu viele Schüsse** | Mehr Schüsse pro Sekunde als die Grenze. |
| **Chat-Flut** | Mehr Chatnachrichten in 10 Sekunden als die Grenze. |
| **Entwickler-Pakete** | Debug-Befehle, die normale Spiele nie senden. |

Für jede Regel wählst du eine **Reaktion**:

| Reaktion | Wirkung |
| --- | --- |
| **Aus** | Die Regel prüft nichts. |
| **Nur melden** | Eintrag in den Meldungen, sonst nichts. |
| **Anfrage verwerfen** | Der Server ignoriert die verdächtige Anfrage. |
| **Trennen** | Verwirft die Anfrage. Erreicht ein Spieler mit dieser Regel die eingestellte Zahl an Verstößen pro Minute, wird er getrennt. |
| **Sperren** | Wie Trennen, dazu eine Sperre für die eingestellte Dauer. |

Ein kurzer Schwall von Anfragen zählt höchstens als ein Verstoß pro Sekunde, damit ein einzelner Moment niemanden trennt.

**Empfehlung:** Beginne mit **Nur melden**. Verschärfe eine Regel erst, wenn du in den Meldungen siehst, dass sie keine ehrlichen Spieler trifft. Mods mit schnelleren Schiffen oder höheren Preisen brauchen oft höhere Grenzwerte.

## Grenzwerte

| Feld | Standard |
| --- | --- |
| Höchstgeschwindigkeit (m/s) | 3000 (Handelsrouten fliegen 2500 m/s) |
| Größter Geldzuwachs je Anfrage | 2.000.000 |
| Größte Menge je Anfrage | 5000 |
| Anfragen je Sekunde | 500 |
| Schüsse je Sekunde | 60 |
| Chat-Nachrichten je 10 Sekunden | 20 |
| Verstöße pro Minute bis Trennen oder Sperren | 3 |
| Sperrdauer in Stunden | 24 |

**Speichern** übernimmt Regeln und Grenzwerte sofort.
