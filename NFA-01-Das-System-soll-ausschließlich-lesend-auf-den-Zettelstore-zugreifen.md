**Anforderung:** Das System soll ausschließlich lesend auf den Zettelstore zugreifen.

## Beschreibung
Zettelanalyse wertet die Zettel nur aus. Es werden keine Zettel angelegt, geändert oder gelöscht und keine Metadaten (z. B. Tags) gesetzt.

## Begründung
Der Projektauftrag legt „nur lesenden Zugriff“ fest. Die Wissenssammlung des Nutzers darf durch die Auswertung nicht verändert oder beschädigt werden.

## Prüfung
- Zettelanalyse sendet an den Zettelstore nur lesende Anfragen (HTTP GET).
- Anzahl und Inhalt der Zetteldateien im Ordner `zettel` sind vor und nach einer Nutzung identisch.

## Betrifft
FA-01 (Zettel abrufen) und damit alle weiteren Funktionen.

---
← Zurück zur [[Übersicht|Nichtfunktionale Anforderungen]]