## Beschreibung
Zettelanalyse wird als eine einzige ausführbare Datei ausgeliefert. Für den Betrieb werden außer dieser Datei nur der Zettelstore und ein Webbrowser benötigt. Weitere Programme, Laufzeitumgebungen oder Dateien sind nicht nötig. Die Datei funktioniert unabhängig davon, in welchem Verzeichnis sie liegt.

Unterstützt werden genau folgende Betriebssysteme: Windows 10, Windows 11, Ubunutu 24.04 LTS und macOS 27. Andere Versionen und Betriebssysteme werden nicht getestet; die Lauffähigkeit darauf wird nicht zugesichert.

## Begründung
Die Software soll auf anderen Rechnern in Betrieb genommen werden können, nicht nur auf dem Entwicklungsrechner.

## Prüfung
- Die fertig gebaute Datei wird auf je einen Rechner mit Windows 10, Windows 11, Ubunutu 24.04 LTS und macOS 27 kopiert, auf dem Go nicht installiert ist, und dort gestartet; alle Funktionen arbeiten.
- Die Datei wird aus einem anderen Verzeichnis als dem Entwicklungsverzeichnis gestartet; alle Funktionen arbeiten.

---
← Zurück zur [[Übersicht|Nichtfunktionale Anforderungen]]