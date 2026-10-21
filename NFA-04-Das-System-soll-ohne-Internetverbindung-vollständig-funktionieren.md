**Anforderung:** Das System soll ohne Internetverbindung vollständig funktionieren.

## Beschreibung
Zettelstore und Zettelanalyse laufen lokal. Zettelanalyse lädt keine Bibliotheken, Schriften oder Dienste aus dem Internet nach (z. B. keine Diagramm-Bibliothek über ein CDN).

## Begründung
Der Zettelstore ist ein persönliches, lokales System. Die Auswertung soll auch ohne Netz (z. B. unterwegs) und ohne Abhängigkeit von fremden Diensten funktionieren.

## Prüfung
- Netzwerkverbindung des Rechners trennen.
- Zettelstore und Zettelanalyse starten und alle funktionalen Anforderungen durchklicken; alles wird korrekt angezeigt.

## Betrifft
Alle funktionalen Anforderungen, insbesondere FA-03 (Balkendiagramm).

---
← Zurück zur [[Übersicht|Nichtfunktionale Anforderungen]]