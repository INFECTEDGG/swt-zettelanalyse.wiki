## Beschreibung
Gemessen wird die Zeit vom Aufruf der Startseite bis zur vollständigen Anzeige der Diagramme.
Dabei gilt folgende Umgebung: Zettelstore, Zettelanalyse und Webbrowser laufen auf demselben Rechner, die Verbindung zwischen ihnen läuft also nicht über ein externes Netzwerk. Der Rechner hat mindestens 4 Prozessorkerne, 8 GB Arbeitsspeicher und eine SSD.

## Begründung
Auch Nutzer mit großem Zettelkasten sollen ihre Auswertung ohne spürbare Wartezeit sehen.

## Prüfung
- Test-Zettelstore mit 5.000 generierten Zetteln anlegen.
- Startseite in der oben beschriebenen Umgebung aufrufen und die Ladezeit in den Entwicklerwerkzeugen des Browsers (Netzwerk-Tab) messen; sie liegt bei höchstens 3 Sekunden.

---
← Zurück zur [[Übersicht|Nichtfunktionale Anforderungen]]