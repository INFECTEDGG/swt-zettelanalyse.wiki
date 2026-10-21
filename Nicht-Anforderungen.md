### NA01 - Kein Schreibzugriff auf den Zettelstore:
Es können über die Zettelanalyse keine Zettel erstellt, inhaltlich bearbeitet, umbenannt oder gelöscht werden.

### NA02 - Keine Benutzerverwaltung und Authentifizierung:
Die Anwendung bietet kein Rechtesystem, kein Login und keine Mehrbenutzer-Rollen. Sie ist für den lokalen Einzelbenutzerbetrieb ausgelegt.

### NA03 - Keine automatische Hintergrund-Synchronisation:
Änderungen im Zettelstore werden nicht automatisch im Hintergrund gepusht. Eine Aktualisierung der Daten erfolgt ausschließlich manuell durch den Benutzer.

### NA04 - Keine eigene Datenbank im Backend:
Das Go-Backend speichert keine Zetteldaten in einer eigenen relationalen Datenbank (z. B. SQLite, PostgreSQL). Alle Berechnungen erfolgen dynamisch im Hauptspeicher auf Basis der REST-API-Daten.

### NA05 - Keine Text- oder Inhaltsanalyse:
Es werden ausschließlich explizit vergebene Metadaten-Tags ausgewertet. Es findet keine automatische Volltextanalyse oder Extraktion von Schlüsselwörtern aus dem Freitext der Zettel statt.

### NA06 - Keine Optimierung für mobile Endgeräte / Native Apps:
Die Benutzeroberfläche wird ausschließlich für gängige Desktop-Browser optimiert. Mobile Ansichten oder native Smartphone-Apps sind nicht Bestandteil der Anwendung.

### NA07 - Keine Export-Funktionalitäten:
Das Exportieren von Analyseergebnissen, Tabellen oder Diagrammen in Dateiformate wie PDF, CSV oder PNG ist nicht vorgesehen.

### NA08 - Unvollständige oder beschädigte Zetteldaten
Eine automatische Reparatur beschädigter oder fehlerhafter Zetteldaten wird nicht unterstützt. Nicht auswertbare Zettel werden entsprechend den funktionalen Anforderungen behandelt.

### NA09 - Grenzfall sehr großer Datenmengen
Die Verarbeitung von mehr als 5000 Zetteln ist nicht Bestandteil der zugesicherten Leistungsfähigkeit der Anwendung.

### NA10 - Erweiterte Analysefunktionen
Vorhersagen zukünftiger Schreibaktivitäten, automatische Zielvorgabe, Erinnerungen und Vergleiche zwischen mehreren Zetteln sind nicht Bestandteil der Anwendung.