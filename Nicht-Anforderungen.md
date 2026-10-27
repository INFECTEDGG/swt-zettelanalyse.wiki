### NA02 - Keine Benutzerverwaltung und Authentifizierung:
Die Anwendung bietet kein Rechtesystem, kein Login und keine Mehrbenutzer-Rollen. Sie ist für den lokalen Einzelbenutzerbetrieb ausgelegt.

### NA03 - Keine automatische Hintergrund-Synchronisation:
Änderungen im Zettelstore werden nicht automatisch im Hintergrund gepusht. Eine Aktualisierung der Daten erfolgt ausschließlich manuell durch den Benutzer.

### NA04 - Keine eigene Datenbank:
Die Anwendung speichert die Zettel nicht dauerhaft in einer eigenen Datenbank. Alle Daten werden bei jedem Start oder Aktualisieren aus dem Zettelstore geladen und direkt im Arbeitsspeicher verarbeitet.

### NA05 - Keine Text- oder Inhaltsanalyse:
Es werden ausschließlich explizit vergebene Metadaten-Tags ausgewertet. Es findet keine automatische Volltextanalyse oder Extraktion von Schlüsselwörtern aus dem Freitext der Zettel statt.

### NA06 - Mobile Apps:
Die Entwicklung einer eigenständigen Anwendung für Android oder IOS ist nicht vorgesehen. Die Anwendung wird als Webanwendung umgesetzt.

### NA07 - Keine Export-Funktionalitäten:
Das Exportieren von Analyseergebnissen, Tabellen oder Diagrammen in Dateiformate wie PDF, CSV oder PNG ist nicht vorgesehen.

### NA08 - Unvollständige oder beschädigte Zetteldaten
Eine automatische Reparatur beschädigter oder fehlerhafter Zetteldaten wird nicht unterstützt. Nicht auswertbare Zettel werden entsprechend den funktionalen Anforderungen behandelt.

### NA09 - Grenzfall sehr großer Datenmengen
Die Verarbeitung von mehr als 5000 Zetteln ist nicht Bestandteil der zugesicherten Leistungsfähigkeit der Anwendung.

### NA10 - Erweiterte Analysefunktionen
Vorhersagen zukünftiger Schreibaktivitäten, automatische Zielvorgabe, Erinnerungen und Vergleiche zwischen mehreren Zetteln sind nicht Bestandteil der Anwendung.

### NA11 - Auswertung nach Tagen und Wochen
Das Semesterprojekt umfasst nur die Auswertung nach Monaten. Eine Auswertung nach Tagen und Wochen ist nicht Teil des Projekts und kann bei verbleibender Zeit ergänzt werden.