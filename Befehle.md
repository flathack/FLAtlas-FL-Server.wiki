Spieler schreiben Befehle in den Chat des Spiels. Moderations- und Verwaltungsbefehle gehen auch in der Web-Konsole (siehe [[Konsole]]).

* Namen mit Leerzeichen stehen in Anführungszeichen: `/kick "Max Muster"`.
* `<…>` ist eine Pflichtangabe, `[…]` ist optional, `a|b` heißt: eins davon.
* `/help <befehl>` erklärt einen Befehl direkt im Spiel.
* Welche Befehle ein Spieler im Spiel benutzen darf, hängt von seiner **Spielrolle** ab, die du unter [[Konten]] vergibst (siehe [[Rollen und Rechte|Rollen-und-Rechte]]).
* Die Befehle des Originalspiels bleiben erhalten.
* Befehle der Spielmechaniken wirken nur, wenn die Mechanik unter [[Spielmechaniken]] eingeschaltet ist.

## Für alle Spieler

Diese Befehle darf jeder Spieler im Chat benutzen.

| Befehl | Wirkung | Wo |
| --- | --- | --- |
| `/help [befehl]` | Zeigt die Befehle oder die Hilfe zu einem Befehl. | Spiel und Konsole |
| `/online` | Zeigt, wer gerade online ist. | Spiel und Konsole |
| `/where` | Zeigt deinen aktuellen Standort. | nur im Spiel |
| `/time` | Zeigt die Uhrzeit des Servers. | Spiel und Konsole |
| `/motd` | Zeigt die Servernachricht. | Spiel und Konsole |
| `/pm <spieler> <text>` | Schickt einem Spieler eine private Nachricht. | nur im Spiel |
| `/r <text>` | Antwortet auf die letzte private Nachricht. | nur im Spiel |
| `/ignore <spieler>` | Blendet Chat und Nachrichten eines Spielers für dich aus. | nur im Spiel |
| `/unignore <spieler\|all>` | Hebt das Ignorieren auf. | nur im Spiel |
| `/ignorelist` | Zeigt, wen du ignorierst. | nur im Spiel |
| `/givecash <spieler> <betrag>` | Gibt einem anderen Charakter Credits von deinem Guthaben. | nur im Spiel |
| `/pos` | Zeigt deine Position im All. | nur im Spiel |
| `/value` | Zeigt den Wert von Schiff, Fracht und Guthaben. | nur im Spiel |
| `/roll [höchstwert]` | Würfelt, alle im System sehen das Ergebnis. | nur im Spiel |
| `/coin` | Wirft eine Münze, alle im System sehen das Ergebnis. | nur im Spiel |
| `/droprep` | Tritt aus deiner Fraktion aus, dein Ruf dort wird neutral. | nur im Spiel |
| `/transfercode <code\|off>` | Setzt einen Code, mit dem du diesen Charakter in ein anderes eigenes Konto holst. | nur im Spiel |
| `/takechar <charakter> <code>` | Holt einen Charakter mit seinem Übertragungscode in dieses Konto. | nur im Spiel |
| `/bounty <spieler> <betrag>` | Setzt Kopfgeld auf einen Spieler aus. Wer ihn abschießt, bekommt es. | nur im Spiel |
| `/bounties` | Zeigt die höchsten Kopfgelder. | Spiel und Konsole |
| `/duel <spieler> <betrag>` | Fordert einen Spieler zum Duell um einen Einsatz. | nur im Spiel |
| `/acceptduel` | Nimmt eine Duell-Forderung an. | nur im Spiel |
| `/cancelduel` | Lehnt eine Duell-Forderung ab oder nimmt sie zurück. | nur im Spiel |
| `/ffa <betrag>` | Startet Jeder gegen jeden im System. Wer zuletzt übrig ist, gewinnt alle Einsätze. | nur im Spiel |
| `/acceptffa` | Macht bei Jeder gegen jeden im System mit. | nur im Spiel |
| `/autobuy [munition\|nanobots\|batterien\|alle] [an\|aus]` | Kauft beim Andocken Munition, Nanobots und Schildbatterien nach. | nur im Spiel |
| `/store <ware> [anzahl]` | Lagert Fracht auf dieser Basis ein. | nur im Spiel |
| `/unstore <ware> [anzahl]` | Holt Fracht aus dem Lager dieser Basis. | nur im Spiel |
| `/storage` | Zeigt dein Lager auf dieser Basis. | nur im Spiel |
| `/tax <spieler> <betrag>` | Verlangt Wegzoll von einem Spieler in deinem System. | nur im Spiel |
| `/pay` | Zahlt den verlangten Wegzoll. | nur im Spiel |
| `/arena` | Bringt dich von einer Basis in die Arena. | nur im Spiel |
| `/return` | Bringt dich aus der Arena zurück. | nur im Spiel |
| `/wardrobe <kopf\|körper\|list> <name>` | Wechselt Kopf oder Körper deines Piloten. Du wirst dafür kurz getrennt. | nur im Spiel |
| `/race <list\|top\|join\|go\|leave> [strecke]` | Rennen: Strecken zeigen, anmelden, starten. Administratoren legen Strecken mit create, point, radius und delete an. | nur im Spiel |

## Moderatoren

Für Konten mit der Spielrolle **Moderator** oder **Administrator** und in der Web-Konsole für Zugänge ab der Rolle Moderator.

| Befehl | Wirkung | Wo |
| --- | --- | --- |
| `/players` | Listet alle Spieler mit Konto, Ort und Guthaben. | Spiel und Konsole |
| `/kick <spieler>` | Trennt einen Spieler vom Server. | Spiel und Konsole |
| `/ban <spieler> <minuten> [grund]` | Sperrt das Konto und trennt es. 0 Minuten bedeutet dauerhaft. | Spiel und Konsole |
| `/unban <spieler>` | Hebt die Sperre eines Kontos auf. | Spiel und Konsole |
| `/announce <text>` | Sendet eine Nachricht an alle Spieler. | Spiel und Konsole |
| `/msg <spieler> <text>` | Sendet eine Servernachricht an einen Spieler. | Spiel und Konsole |
| `/playerinfo <spieler>` | Zeigt Ort, Schiff, Rolle und Verbindung eines Spielers, Administratoren auch die IP-Adresse. | Spiel und Konsole |
| `/getrep <spieler> <fraktion>` | Zeigt den Ruf eines Spielers bei einer Fraktion. | Spiel und Konsole |
| `/factions [suche]` | Listet die Fraktionen mit ihren Kürzeln. | Spiel und Konsole |
| `/listcargo <spieler>` | Zeigt die Fracht eines Spielers. | Spiel und Konsole |

## Administratoren

Für Konten mit der Spielrolle **Administrator** und in der Web-Konsole für Zugänge ab der Rolle Administrator.

| Befehl | Wirkung | Wo |
| --- | --- | --- |
| `/npc <spawn\|list\|clear> [schiff] [anzahl] [fraktion]` | Spawnt KI-Schiffe neben dir (Standard: Nomaden), listet oder entfernt sie. | Spiel und Konsole |
| `/setcash <spieler> <betrag>` | Setzt das Guthaben eines Charakters. | Spiel und Konsole |
| `/addcash <spieler> <betrag>` | Ändert das Guthaben um einen Betrag. | Spiel und Konsole |
| `/beam <spieler> <basis>` | Versetzt einen Charakter zu einer Basis. Online-Spieler werden dafür getrennt. | Spiel und Konsole |
| `/setrep <spieler> <fraktion> <wert>` | Setzt den Ruf bei einer Fraktion, -1 feindlich bis 1 freundlich. | Spiel und Konsole |
| `/addcargo <spieler> <ware> [anzahl]` | Gibt einem Spieler Fracht. | Spiel und Konsole |
| `/removecargo <spieler> <ware> [anzahl]` | Nimmt einem Spieler Fracht weg. | Spiel und Konsole |
| `/kill <spieler>` | Zerstört das Schiff eines Spielers im All. | Spiel und Konsole |
| `/chase <spieler>` | Bringt dich zu einem Spieler: auf seine Basis oder neben sein Schiff im selben System. | nur im Spiel |
| `/pull <spieler>` | Holt einen Spieler zu dir: auf deine Basis oder neben dein Schiff im selben System. | nur im Spiel |

## Charaktere selbst übertragen

Spieler holen eigene Charaktere in ein anderes Konto, ohne einen Administrator:

1. Im **alten** Konto mit dem Charakter einloggen und `/transfercode <code>` schreiben. Der Code gilt 24 Stunden; `/transfercode off` löscht ihn.
2. Das alte Konto ausloggen.
3. Im **neuen** Konto `/takechar "<name>" <code>` schreiben.

Nach fünf falschen Codes ist der Code gesperrt.
