## Beschreibung
Gemessen wird die Zeit vom Start von Zettelanalyse bis zur vollständigen Anzeige des Hauptfensters mit dem Säulendiagramm des aktuellen Jahres.
Dabei gilt folgende Umgebung: Zettelstore und Zettelanalyse laufen auf demselben Rechner, die Verbindung zwischen ihnen läuft also nicht über ein externes Netzwerk. Der Rechner hat mindestens 4 Prozessorkerne, 8 GB Arbeitsspeicher und eine SSD.

## Begründung
Auch Nutzer mit großem Zettelkasten sollen ihre Auswertung ohne spürbare Wartezeit sehen.

## Prüfung
- Test-Zettelstore mit 5.000 generierten Zetteln anlegen.
- Zettelanalyse in der oben beschriebenen Umgebung starten. Zettelanalyse schreibt den Zeitpunkt des Programmstarts und den Zeitpunkt, an dem das Säulendiagramm vollständig angezeigt ist, in eine Log-Datei.
- Die Differenz der beiden Zeitpunkte liegt bei höchstens 3 Sekunden.

---
← Zurück zur [[Übersicht|Nichtfunktionale Anforderungen]]