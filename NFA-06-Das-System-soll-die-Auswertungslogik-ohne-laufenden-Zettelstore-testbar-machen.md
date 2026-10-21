**Anforderung:** Das System soll so aufgebaut sein, dass die Auswertungslogik ohne laufenden Zettelstore automatisiert getestet werden kann.

## Beschreibung
Ermittlung des Erstellungszeitpunkts, Gruppierung nach Tag, Woche und Monat, Tag-Zählung und Kennzahlen sind unabhängig von der Weboberfläche und vom Zugriff auf den Zettelstore.

## Begründung
Die Auswertung ist der Kern der Anwendung. Fehler darin sollen früh und ohne aufwendigen Testaufbau gefunden werden.

## Prüfung
- `go test` für die Auswertungslogik läuft ohne gestarteten Zettelstore durch.
- Die Testabdeckung der Auswertungslogik liegt bei mindestens 70 Prozent (`go test -cover`).

## Betrifft
FA-02, FA-03, FA-07, FA-09

---
← Zurück zur [[Übersicht|Nichtfunktionale Anforderungen]]