
## Beschreibung
Ermittlung des Erstellungszeitpunkts, Gruppierung nach Monat sowie das Zählen der Schlagwörter (Tags wie #uni) sind unabhängig von der Weboberfläche und vom Zugriff auf den Zettelstore.

## Begründung
Die Auswertung ist der Kern der Anwendung. Fehler darin sollen früh und ohne aufwendigen Testaufbau gefunden werden.

## Prüfung
- `go test` für die Auswertungslogik läuft ohne gestarteten Zettelstore durch.
- Die Testabdeckung der Auswertungslogik liegt bei mindestens 70 Prozent (`go test -cover`).

---
← Zurück zur [[Übersicht|Nichtfunktionale Anforderungen]]