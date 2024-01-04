# Spiel-Server-System

# Systemaufbau
- Server (headless start möglich)
- Mitspielende Person (GUI)
- Pi (headless start möglich)
- Zuschauer (Scoreboard, ...)
- Quizmaster

## Server
- Liste aller Mitspielenden (mit Name, Punkte, ggf. Historie, Anschluss Pi (Buzzer), ...)
- Liste aller Zuschauer
- Liste aller Scoreboards
- Socket zu Quizmaster.
- Liste aller Spiele
- Liste aller Fragen + Antworten (richtig / falsche)
- Fragen + Antworten werden in Datei Verwaltet (lesen und schreiben)

## Mitspielende Person (GUI)
- Name
- sieht Frage, Antworten (optional)
- betätigt Buzzer (ggf. über Pi)
- wählt Antwort (optional)

## Pi (headless start möglich)
- hat 6 Buzzer
- hat Socket zum Server

## Zuschauer (Scoreboard, ...)
- Anzeige Scoreboard
- Anzeige Frage
- als Webseite

## Quizmaster
- Name
- wählt Spiel
- startet Runde
- beendet Runde
- vergibt Punkte (ggf. zusätzliche)

