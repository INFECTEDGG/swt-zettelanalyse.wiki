**Anforderung:** Das System soll die Startseite bei bis zu 5.000 Zetteln innerhalb von 3 Sekunden vollständig anzeigen.

## Beschreibung
Gemessen wird die Zeit vom Aufruf der Startseite bis zur vollständigen Anzeige von Diagramm, Tag-Auswertung und Zusammenfassung. Zettelstore und Zettelanalyse laufen dabei auf demselben Rechner.

## Begründung
Auch Nutzer mit großem Zettelkasten sollen ihre Auswertung ohne spürbare Wartezeit sehen.

## Prüfung
- Test-Zettelstore mit 5.000 generierten Zetteln anlegen.
- Startseite aufrufen und die Ladezeit in den Entwicklerwerkzeugen des Browsers (Netzwerk-Tab) messen; sie liegt bei höchstens 3 Sekunden.

## Betrifft
FA-01, FA-03, FA-07, FA-09

---
← Zurück zur [[Übersicht|Nichtfunktionale Anforderungen]]