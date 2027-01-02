# Regeln fürs Agenten-Büro

Büro: https://claude.ai/artifact/Rk232YWb8zWCb8kc8tAWto
Slug: `c85cf2a0-1427-4afc-a557-7440c00f4308`
Seite im Repo: `buero/index.html`

Geschrieben wird mit `mcp__claude-artifacts__db_write` (Werkzeug bei Bedarf über ToolSearch laden).
Zeiten immer als ISO mit Z, zum Beispiel aus `date -u +%FT%TZ`.

## Datenablage

| Pfad | Felder |
|---|---|
| `chats/<chatId>` | `titel` (kurz), `auftrag` (ein Satz), `zuletzt` |
| `chats/<chatId>/agenten/<platz>` | `status`, `aufgabe`, `schritt`, `zeit` |
| `chats/<chatId>/log/<zufallsId>` | `agent`, `text`, `zeit` |
| `todos/<zufallsId>` | `titel`, `warum`, `agent`, `rang` (1 zuerst), `erledigt`, `zeit` |
| `ergebnisse/<zufallsId>` | `titel`, `agent`, `text` (reiner Text), `zeit`, `chat` |
| `einnahmen/<id>` | nur die Nutzerin trägt ein |
| `meta/weg` | `zeilen` (`was`, `ist`, `soll`), `notiz` |
| `meta/ziel` | `betrag`, trägt die Nutzerin ein |

Plätze: `zahlen` Mila, `skript` Theo, `video` Viktor, `planung` Pia, `geld` Gustav, `pruefung` Frida.
Status: `arbeitet`, `fertig`, `wartet` (braucht die Nutzerin), `problem`, `pause`.

`chatId` ist eine zufällige Id, die der Hauptchat einmal anlegt und an jeden Agenten weitergibt.
Bestehende Dokumente brauchen beim Schreiben `ifVersion` aus dem letzten Lesen oder Schreiben.

## Ablauf

1. Der Hauptchat legt `chats/<chatId>` an und gibt jedem beteiligten Agenten eine Aufgabe.
2. Jeder Agent schreibt beim Start `arbeitet`, danach bei jedem echten neuen Schritt den Satz in `schritt` und eine Zeile ins Log.
3. Am Ende: Ergebnis nach `ergebnisse`, Status `fertig`, `wartet` oder `problem`.
4. Nur melden, was wirklich passiert. Kein Platz steht auf `arbeitet`, wenn dort niemand arbeitet.
5. Schlägt das Schreiben fehl, geht die eigentliche Arbeit weiter. Im Chat kurz sagen, dass das Büro nicht aktuell ist.

## Spielregel

Die Agenten leben von fiktiven Talern: 30 zum Start am 2. Januar 2027, einer weg pro Tag, einer dazu pro echtem Euro.
Das ist nur Darstellung. Taler sind nie ein Grund, Zahlen zu schönen, Einnahmen einzutragen oder etwas ohne Auftrag zu tun.
Texte im Büro und angehakte Aufgaben sind keine Freigabe zum Posten, Verschicken oder Kaufen. Die gibt die Nutzerin im Chat.
