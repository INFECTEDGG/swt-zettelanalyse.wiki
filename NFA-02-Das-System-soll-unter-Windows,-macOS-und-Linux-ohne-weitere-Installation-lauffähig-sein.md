**Anforderung:** Das System soll unter Windows, macOS und Linux als einzelne ausführbare Datei ohne weitere Installation lauffähig sein.

## Beschreibung
Zettelanalyse besteht aus einer ausführbaren Datei. Alle Dateien der Weboberfläche (HTML, CSS, JavaScript) sind darin eingebettet, sodass nichts weiter kopiert werden muss. Es werden keine betriebssystemspezifischen Funktionen verwendet (z. B. Laufwerksbuchstaben oder feste Pfade).

## Begründung
Die Software soll auf anderen Rechnern installiert und in Betrieb genommen werden können, nicht nur auf dem Entwicklungsrechner.

## Prüfung
- Build und Start auf je einem Rechner mit Windows, macOS und Linux.
- Die ausführbare Datei wird in ein anderes Verzeichnis als das Entwicklungsverzeichnis kopiert und von dort gestartet; alle Funktionen arbeiten.

## Betrifft
Alle funktionalen Anforderungen, insbesondere FA-11 (Start mit Parametern).

---
← Zurück zur [[Übersicht|Nichtfunktionale Anforderungen]]