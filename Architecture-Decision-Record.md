# ADR-01: Innere Softwarearchitektur der Zettelanalyse
  
**Datum:** 28.10.2026  
**Projekt:** Zettelanalyse  
**Entscheidung:** Drei-Schichten-Architektur mit gemeinsamem Datenmodell und schnittstellenbasiertem Datenzugriff

---

## 1. Situation

Im Rahmen des Softwaretechnik-Projekts wird eine Anwendung zur statistischen Auswertung von Zetteln einer lokalen Zettelstore-Instanz entwickelt.

Die Anwendung soll unter anderem die Anzahl erstellter Zettel pro Monat ermitteln, den aktivsten Monat bestimmen, die häufigsten Tags auswerten und die Zettel eines ausgewählten Monats anzeigen. Zusätzlich soll der Benutzer zwischen Jahren wechseln, die Zettelstore-Adresse konfigurieren und die Auswertungen aktualisieren können.

Die Zettelanalyse wird als **native Desktop-Anwendung in Go** entwickelt. Die grafische Benutzeroberfläche wird mit der Bibliothek **Tk 9.0 (`modernc.org/tk9.0`)** umgesetzt. Ein Webbrowser sowie HTML, CSS und JavaScript werden für die Benutzeroberfläche nicht benötigt.

Die Anwendung kommuniziert über die HTTP-API mit einer lokal betriebenen Zettelstore-Instanz. Der Zugriff erfolgt ausschließlich lesend. Die Zettel werden weiterhin durch Zettelstore verwaltet und gespeichert.

Für die Implementierung müssen mehrere unterschiedliche Aufgabenbereiche berücksichtigt werden:

- **Benutzeroberfläche:** Darstellung der Statistiken und Diagramme sowie Verarbeitung von Benutzereingaben.
- **Anwendungslogik:** Berechnung der Monatsstatistiken, Bestimmung des aktivsten Monats, Auswertung der Tags und Filterung der Zettel.
- **Datenzugriff:** Kommunikation mit der Zettelstore-API und Umwandlung der empfangenen Daten in anwendungseigene Datenstrukturen.
- **Datenmodelle:** Einheitliche Repräsentation der Zettel und der berechneten Auswertungsergebnisse.

Diese Aufgabenbereiche unterscheiden sich hinsichtlich ihrer Abhängigkeiten und Testbarkeit.

Während die Kommunikation mit einer realen Zettelstore-Instanz einen entsprechenden Dienst voraussetzt, sollen die statistischen Berechnungen auch unabhängig davon automatisiert getestet werden können.

Außerdem soll die Anwendung für die festgelegten Zielbetriebssysteme als plattformspezifische ausführbare Datei bereitgestellt werden.

Zu Beginn der Implementierung muss deshalb entschieden werden, wie die Software intern strukturiert wird, damit Verantwortlichkeiten klar getrennt, Komponenten unabhängig getestet und mehrere Teile der Anwendung parallel entwickelt werden können.

---

## 2. Bewertungskriterien

Die möglichen Softwarearchitekturen werden anhand folgender Kriterien bewertet.

### K1 – Testbarkeit

Die statistischen Berechnungen müssen ohne laufende Zettelstore-Instanz automatisiert getestet werden können.

Insbesondere die Berechnung der Monatsstatistiken, die Bestimmung des aktivsten Monats und die Auswertung der Tags sollen mit vorbereiteten Testdaten überprüfbar sein.

Die Architektur soll deshalb eine Trennung zwischen fachlicher Berechnung und externer Datenbeschaffung ermöglichen.

### K2 – Trennung von Verantwortlichkeiten

Die grafische Benutzeroberfläche, die Anwendungslogik und die Kommunikation mit Zettelstore sollen klar voneinander getrennt werden.

Änderungen an der Darstellung eines Diagramms sollen keine Änderungen an der Statistikberechnung erfordern.

Ebenso sollen Änderungen an der Zettelstore-Kommunikation möglichst keine Auswirkungen auf die grafische Benutzeroberfläche haben.

### K3 – Änderbarkeit und Wartbarkeit

Die Architektur soll Änderungen an einzelnen Komponenten ermöglichen, ohne dass große Teile der Anwendung angepasst werden müssen.

Dies betrifft insbesondere:

- Änderungen an der Zettelstore-API.
- Änderungen an der Darstellung der Statistiken.
- Erweiterungen bestehender Auswertungsfunktionen.
- Änderungen an der verwendeten GUI-Bibliothek.

Externe Bibliotheken sollen möglichst auf die Komponenten begrenzt bleiben, in denen sie tatsächlich benötigt werden.

### K4 – Verständlichkeit und Implementierungsaufwand

Die Architektur muss innerhalb des vorgegebenen Projektzeitraums von der Projektgruppe umgesetzt werden können.

Die Anzahl der Schichten, Packages und Schnittstellen soll deshalb in einem angemessenen Verhältnis zum Funktionsumfang stehen.

Eine Architektur mit vielen zusätzlichen Abstraktionen ist nur dann sinnvoll, wenn diese einen erkennbaren Nutzen für die Anforderungen der Zettelanalyse bieten.

### K5 – Unterstützung paralleler Entwicklung

Die Architektur soll es ermöglichen, dass mehrere Teammitglieder gleichzeitig an unterschiedlichen Bereichen der Anwendung arbeiten können.

Insbesondere die Entwicklung der grafischen Benutzeroberfläche, der statistischen Berechnungen und des Zettelstore-Clients soll weitgehend unabhängig voneinander erfolgen können.

Dafür müssen die Schnittstellen zwischen den Komponenten frühzeitig festgelegt werden.

### K6 – Plattformübergreifende Bereitstellung

Die Anwendung soll aus einer gemeinsamen Go-Codebasis für die vorgesehenen Betriebssysteme kompiliert werden können.

Die Architektur soll deshalb betriebssystemspezifische Abhängigkeiten auf möglichst wenige Komponenten begrenzen.

Insbesondere die statistischen Berechnungen und Datenmodelle sollen keine Abhängigkeiten von der grafischen Laufzeitumgebung besitzen.

Die tatsächliche Unterstützung der Zielplattformen muss durch entsprechende Builds und Laufzeittests nachgewiesen werden.

---

## 3. Alternativen

Für die innere Softwarearchitektur wurden fünf Alternativen betrachtet.

### 3.1 Zwei-Schichten-Architektur

Die Anwendung wird in zwei Schichten unterteilt.

Die erste Schicht enthält die grafische Benutzeroberfläche. Die zweite Schicht übernimmt sämtliche übrigen Aufgaben, einschließlich der statistischen Berechnungen und der Zettelstore-Kommunikation.

Die Benutzeroberfläche ruft Funktionen der zweiten Schicht auf und stellt deren Ergebnisse dar.

Diese Architektur ist für kleinere Anwendungen mit überschaubarer Geschäftslogik grundsätzlich geeignet.

Allerdings werden die fachlichen Berechnungen und die externe HTTP-Kommunikation nicht strukturell voneinander getrennt.

Dadurch besteht die Gefahr, dass Änderungen am Zettelstore-Client Auswirkungen auf die statistischen Berechnungen haben.

### 3.2 Model-View-Controller (MVC)

Bei der MVC-Architektur wird die Anwendung in die Komponenten Model, View und Controller unterteilt.

Das Model enthält die Daten und die fachliche Logik. Die View ist für die Darstellung verantwortlich. Der Controller verarbeitet Benutzereingaben und steuert die Anwendungsabläufe.

Für die Zettelanalyse könnte die View beispielsweise das Tk-Fenster und die Diagramme enthalten. Der Controller würde auf die Auswahl eines Monats reagieren und die erforderlichen Auswertungen anstoßen.

MVC eignet sich grundsätzlich für Anwendungen mit interaktiven grafischen Benutzeroberflächen.

Die Architektur legt jedoch nicht automatisch fest, wie die externe Zettelstore-Kommunikation von der statistischen Berechnung getrennt wird.

Hierfür wären zusätzliche Schnittstellen oder Komponenten erforderlich.

### 3.3 Pipes & Filters

Bei Pipes & Filters wird die Verarbeitung in eine Folge unabhängiger Verarbeitungsschritte aufgeteilt.

Für die Zettelanalyse könnte eine solche Verarbeitungskette beispielsweise aus folgenden Schritten bestehen:

1. Zetteldaten abrufen.
2. Ungültige Datensätze herausfiltern.
3. Zettel nach Monaten gruppieren.
4. Monatsstatistiken berechnen.
5. Tag-Häufigkeiten bestimmen.
6. Ergebnisse für die Darstellung bereitstellen.

Jeder Verarbeitungsschritt erhält Daten, verarbeitet diese und gibt das Ergebnis an den nächsten Schritt weiter.

Dieses Muster eignet sich besonders für klar definierte Datenverarbeitungsprozesse.

Die Zettelanalyse besitzt jedoch zusätzlich eine interaktive Benutzeroberfläche, über die unterschiedliche Anwendungsfälle ausgelöst werden.

Nicht jede Benutzeraktion benötigt dieselben Verarbeitungsschritte. Beispielsweise unterscheidet sich die Anzeige der Monatsdetails von einer vollständigen Aktualisierung der Statistiken.

Pipes & Filters kann deshalb einzelne Berechnungsabläufe strukturieren, bildet jedoch nicht allein die gesamte Anwendungsarchitektur ab.

### 3.4 Drei-Schichten-Architektur

Die Anwendung wird in drei funktional getrennte Schichten gegliedert:

1. **Präsentationsschicht:** Grafische Benutzeroberfläche und Benutzerinteraktion.
2. **Anwendungsschicht:** Fachliche Berechnungen und Steuerung der Anwendungsfälle.
3. **Datenzugriffsschicht:** Kommunikation mit der Zettelstore-API.

Ergänzend wird ein gemeinsames Package für Datenmodelle verwendet.

Die Präsentationsschicht ruft die Anwendungsschicht auf. Die Anwendungsschicht erhält Zetteldaten über eine definierte Schnittstelle.

Die konkrete Implementierung dieser Schnittstelle befindet sich in der Datenzugriffsschicht.

Dadurch muss die Anwendungsschicht den Zettelstore-Client nicht direkt importieren.

Die Komponenten werden beim Start der Anwendung miteinander verbunden.

Diese Architektur ermöglicht eine Trennung zwischen grafischer Oberfläche, statistischer Berechnung und externer Datenbeschaffung.

### 3.5 Hexagonale Architektur (Ports & Adapters)

Die hexagonale Architektur stellt die fachliche Anwendungslogik in den Mittelpunkt.

Der Anwendungskern kommuniziert ausschließlich über definierte Schnittstellen, sogenannte Ports, mit seiner Umgebung.

Konkrete Adapter verbinden diese Schnittstellen mit externen Systemen.

Für die Zettelanalyse wären beispielsweise folgende Adapter möglich:

- Ein GUI-Adapter für die Tk-Oberfläche.
- Ein Zettelstore-Adapter für den HTTP-Datenzugriff.
- Ein Testadapter, der vorbereitete Zetteldaten bereitstellt.

Die Anwendungslogik wäre dadurch weitgehend unabhängig von der verwendeten Benutzeroberfläche und der konkreten Datenquelle.

Diese Architektur bietet eine hohe Flexibilität, erfordert jedoch eine konsequente Definition der Ports, Adapter und Abhängigkeitsrichtungen.

Für den begrenzten Funktionsumfang der Zettelanalyse könnte der zusätzliche konzeptionelle Aufwand größer sein als der praktische Nutzen.

---

## 4. Bewertung

### 4.1 Zwei-Schichten-Architektur

**Vorteile:**

- Geringer initialer Entwurfsaufwand.
- Wenige Packages und Schnittstellen erforderlich.
- Schnelle Umsetzung bei einfachen Anwendungsfällen.
- Wenig zusätzlicher Code für die Kommunikation zwischen Komponenten.

**Nachteile:**

- Statistische Berechnungen und HTTP-Kommunikation liegen in derselben Schicht.
- Änderungen an der Zettelstore-API können fachliche Funktionen beeinflussen.
- Die unabhängige Testbarkeit der Berechnungen ist nicht durch die Architektur sichergestellt.
- Die parallele Entwicklung von Datenzugriff und Berechnungslogik wird erschwert.

**Bewertung:**

Die Zwei-Schichten-Architektur erfüllt das Kriterium des geringen Implementierungsaufwands gut.

Für die Anforderungen an Testbarkeit, Änderbarkeit und parallele Entwicklung ist sie jedoch weniger geeignet.

Insbesondere die fehlende strukturelle Trennung zwischen fachlicher Berechnung und externem Datenzugriff spricht gegen diese Alternative.

### 4.2 Model-View-Controller

**Vorteile:**

- Geeignet für interaktive Desktop-Anwendungen.
- Klare Unterscheidung zwischen Darstellung, Benutzerinteraktion und Datenmodell.
- Änderungen an der Benutzeroberfläche können von fachlichen Funktionen getrennt werden.
- Benutzeraktionen lassen sich über Controller gezielt verarbeiten.

**Nachteile:**

- Die Trennung zwischen Statistikberechnung und Zettelstore-Kommunikation ist nicht automatisch vorgegeben.
- Die Verantwortlichkeiten zwischen Controller und Anwendungslogik müssen zusätzlich definiert werden.
- Bei einer kleinen Anwendung können zusätzliche Controller-Strukturen den Implementierungsaufwand erhöhen.

**Bewertung:**

MVC ist aufgrund der grafischen Benutzeroberfläche eine geeignete Alternative.

Allerdings liegt der Schwerpunkt der Zettelanalyse nicht ausschließlich auf der Benutzerinteraktion, sondern auch auf der unabhängigen Verarbeitung externer Daten.

Für die erforderliche Trennung von Datenzugriff und statistischer Berechnung wären zusätzliche Architekturregeln notwendig.

Die Drei-Schichten-Architektur bildet diese Trennung unmittelbarer ab.

### 4.3 Pipes & Filters

**Vorteile:**

- Einzelne Verarbeitungsschritte können unabhängig getestet werden.
- Datenverarbeitungsabläufe lassen sich nachvollziehbar strukturieren.
- Zusätzliche Berechnungsschritte können in bestehende Abläufe integriert werden.
- Die Verarbeitung von Zetteldaten kann in kleine Funktionen aufgeteilt werden.

**Nachteile:**

- Interaktive Benutzeraktionen lassen sich nicht vollständig als lineare Verarbeitungskette darstellen.
- Unterschiedliche Anwendungsfälle benötigen unterschiedliche Verarbeitungsschritte.
- Die Trennung zwischen GUI und Zettelstore-Kommunikation wird durch das Muster allein nicht ausreichend beschrieben.
- Eine ausschließlich pipelineorientierte Architektur würde zusätzliche Steuerungslogik erfordern.

**Bewertung:**

Pipes & Filters eignet sich für einzelne Berechnungsabläufe der Zettelanalyse.

Als alleiniger Architekturstil ist es jedoch weniger geeignet, da die Anwendung neben der Datenverarbeitung auch eine interaktive Desktop-Oberfläche bereitstellt.

Das Muster kann innerhalb der Anwendungsschicht ergänzend verwendet werden.

### 4.4 Drei-Schichten-Architektur

**Vorteile:**

- Klare Trennung zwischen GUI, Anwendungslogik und Datenzugriff.
- Statistische Berechnungen können unabhängig von Zettelstore getestet werden.
- Änderungen an der Zettelstore-API bleiben weitgehend auf die Datenzugriffsschicht begrenzt.
- Änderungen an der Tk-Oberfläche betreffen hauptsächlich die Präsentationsschicht.
- Unterschiedliche Teammitglieder können parallel an den einzelnen Schichten arbeiten.
- Die Anzahl der Schichten bleibt für den Projektumfang überschaubar.
- Die Architektur lässt sich direkt auf Go-Packages abbilden.

**Nachteile:**

- Die Schnittstellen zwischen den Schichten müssen frühzeitig definiert werden.
- Gegenüber einer Zwei-Schichten-Architektur entsteht zusätzlicher Strukturierungsaufwand.
- Die Komponenten müssen beim Programmstart miteinander verbunden werden.
- Neben Unit-Tests sind Integrationstests für das Zusammenspiel der Schichten notwendig.

**Bewertung:**

Die Drei-Schichten-Architektur erfüllt die wesentlichen Anforderungen der Zettelanalyse.

Insbesondere die Trennung der Statistikberechnung vom Datenzugriff ermöglicht die geforderte Testbarkeit ohne laufenden Zettelstore.

Durch die klare Zuordnung der Verantwortlichkeiten wird außerdem die parallele Entwicklung unterstützt.

Der zusätzliche Implementierungsaufwand bleibt im Verhältnis zum Funktionsumfang angemessen.

### 4.5 Hexagonale Architektur

**Vorteile:**

- Hohe Unabhängigkeit der Anwendungslogik von externen Technologien.
- Externe Komponenten können über Adapter ausgetauscht werden.
- Sehr gute Voraussetzungen für automatisierte Tests.
- Änderungen an der GUI oder der Datenquelle können weitgehend isoliert werden.
- Geeignet für Anwendungen mit mehreren unterschiedlichen Ein- und Ausgabesystemen.

**Nachteile:**

- Höherer konzeptioneller Aufwand für die Definition von Ports und Adaptern.
- Zusätzliche Abstraktionen und Schnittstellen erforderlich.
- Erhöhter Abstimmungsaufwand innerhalb der Projektgruppe.
- Bei nur einer GUI und einer Datenquelle ist ein Teil der Flexibilität zunächst nicht erforderlich.

**Bewertung:**

Die hexagonale Architektur erfüllt die Kriterien Testbarkeit und Änderbarkeit besonders gut.

Für die Zettelanalyse sind jedoch zunächst nur eine native Benutzeroberfläche und eine externe Datenquelle vorgesehen.

Eine vollständige hexagonale Architektur würde deshalb zusätzliche Komplexität verursachen, ohne dass alle ihre Vorteile im Projekt genutzt werden.

Das zentrale Prinzip des schnittstellenbasierten Datenzugriffs wird stattdessen in die Drei-Schichten-Architektur übernommen.

---

## 5. Entscheidung

Für die Zettelanalyse wird eine **modulare Drei-Schichten-Architektur mit gemeinsamem Datenmodell und schnittstellenbasiertem Datenzugriff** eingesetzt.

Die Anwendung wird als modularer Monolith implementiert. Sämtliche internen Komponenten werden gemeinsam in eine native Go-Anwendung kompiliert.

Die Entscheidung basiert auf folgenden Überlegungen:

Die Zwei-Schichten-Architektur wird nicht gewählt, da sie keine ausreichende strukturelle Trennung zwischen statistischer Berechnung und externer HTTP-Kommunikation vorsieht.

MVC ist für die grafische Benutzeroberfläche grundsätzlich geeignet. Allerdings beschreibt es die erforderliche Trennung zwischen Anwendungslogik und Zettelstore-Zugriff nicht ausreichend.

Pipes & Filters eignet sich für einzelne Verarbeitungsschritte, aber nicht als vollständige Architektur einer interaktiven Desktop-Anwendung.

Die hexagonale Architektur bietet eine hohe Testbarkeit und Austauschbarkeit der externen Komponenten. Da für die Zettelanalyse nur eine GUI-Technologie und eine Datenquelle vorgesehen sind, wird der zusätzliche Abstraktionsaufwand jedoch als nicht notwendig bewertet.

Die Drei-Schichten-Architektur bietet dagegen einen geeigneten Kompromiss zwischen Testbarkeit, Wartbarkeit, Verständlichkeit und Implementierungsaufwand.

### 5.1 Festgelegte Schichten und Packages

Die Anwendung wird in folgende Go-Packages gegliedert.

| Package | Aufgabe |
|---|---|
| `main` | Initialisierung und Verbindung der Komponenten |
| `gui` | Grafische Benutzeroberfläche mit Tk 9.0 |
| `application` | Statistische Berechnungen und Anwendungsfälle |
| `data` | Kommunikation mit der Zettelstore-API |
| `model` | Gemeinsam verwendete Datenstrukturen |

Die drei Verarbeitungsschichten sind `gui`, `application` und `data`.

Das Package `model` stellt gemeinsame Datenstrukturen bereit und bildet keine zusätzliche Verarbeitungsschicht.

### 5.2 Präsentationsschicht – `gui`

Die Präsentationsschicht ist für die gesamte Benutzerinteraktion verantwortlich.

Sie enthält unter anderem:

- Hauptfenster und Bedienelemente.
- Eingabe der Zettelstore-Adresse.
- Auswahl des Auswertungsjahres.
- Darstellung des Monatsdiagramms.
- Anzeige der Zettel und Tag-Häufigkeiten.
- Aktualisierung der angezeigten Ergebnisse.
- Darstellung von Fehlermeldungen.

Die GUI verwendet die Bibliothek `modernc.org/tk9.0`.

Sie führt keine fachlichen Statistikberechnungen durch und kommuniziert nicht direkt mit der Zettelstore-API.

### 5.3 Anwendungsschicht – `application`

Die Anwendungsschicht enthält die fachliche Logik der Zettelanalyse.

Zu ihren Aufgaben gehören:

- Berechnung der Anzahl erstellter Zettel pro Monat.
- Bestimmung des aktivsten Monats.
- Berechnung und Sortierung der Tag-Häufigkeiten.
- Filterung der Zettel nach Jahr und Monat.
- Behandlung ungültiger oder unvollständiger Zetteldaten gemäß den Anforderungen.
- Steuerung der fachlichen Anwendungsabläufe.

Die Anwendungsschicht verwendet keine Tk-Bibliothek und führt keine eigenen HTTP-Anfragen an Zettelstore aus.

### 5.4 Datenzugriffsschicht – `data`

Die Datenzugriffsschicht kapselt die Kommunikation mit der Zettelstore-API.

Sie übernimmt:

- Aufbau der HTTP-Verbindung.
- Abruf der benötigten Zetteldaten.
- Umwandlung der API-Daten in anwendungseigene Datenstrukturen.
- Behandlung und Weitergabe von Kommunikationsfehlern.

Die Datenzugriffsschicht führt ausschließlich lesende API-Operationen aus.

Sie enthält keine fachlichen Statistikberechnungen und keine GUI-Elemente.

### 5.5 Gemeinsame Datenmodelle – `model`

Das Package `model` enthält die Datenstrukturen, die von mehreren Komponenten verwendet werden.

Dazu gehören insbesondere:

- `Zettel`
- `Uebersicht`
- `JahrMonat`
- `TagAnzahl`

Die Datenmodelle enthalten keine HTTP-Kommunikation und keine Abhängigkeiten von Tk.

### 5.6 Schnittstelle `ZettelQuelle`

Die Anwendungsschicht definiert das Go-Interface `ZettelQuelle`.

Dieses stellt die für die Auswertung benötigten Zetteldaten bereit.

Die Datenzugriffsschicht enthält mit `ZettelstoreClient` eine konkrete Implementierung dieses Interfaces.

Da Go Interfaces implizit implementiert, muss `data` das Package `application` hierfür nicht importieren.

Beim Start der Anwendung erstellt `main` den Zettelstore-Client und übergibt ihn an den Anwendungsdienst.

In automatisierten Tests kann stattdessen eine Testimplementierung verwendet werden, die vorbereitete Zetteldaten zurückliefert.

Damit ist die statistische Auswertung ohne laufenden Zettelstore testbar.

### 5.7 Abhängigkeitsregeln

Für die Packages werden folgende Abhängigkeiten festgelegt:

| Package | Erlaubte projektinterne Imports |
|---|---|
| `main` | `gui`, `application`, `data`, `model` |
| `gui` | `application`, `model` |
| `application` | `model` |
| `data` | `model` |
| `model` | Keine anderen Projektpackages |

Zusätzlich darf `gui` die Tk-Bibliothek verwenden.

Die Datenzugriffsschicht darf die für den Zettelstore-Zugriff benötigten HTTP- beziehungsweise Clientbibliotheken verwenden.

Direkte Imports von `data` in `gui` oder `application` sind nicht vorgesehen.

### 5.8 Bereitstellung

Die Anwendung wird aus einer gemeinsamen Go-Codebasis für die vorgesehenen Zielplattformen kompiliert.

Die Erstellung der plattformspezifischen Binärdateien kann über ein Build-Skript automatisiert werden.

Die Dateien werden im Verzeichnis `dist/` bereitgestellt.

Die plattformspezifischen Builds enthalten dieselbe fachliche Anwendungslogik.

Die Unterstützung der jeweiligen Betriebssysteme sowie mögliche Voraussetzungen der Tk-Laufzeitumgebung werden durch entsprechende Tests überprüft.

---

## 6. Konsequenzen

### 6.1 Positive Konsequenzen

**Klare Trennung der Verantwortlichkeiten**

Die grafische Benutzeroberfläche, die statistische Berechnung und die Kommunikation mit Zettelstore werden in getrennten Packages implementiert.

Dadurch ist nachvollziehbar, welcher Teil der Anwendung für welche Aufgabe verantwortlich ist.

**Verbesserte Testbarkeit**

Die statistischen Berechnungen können mit vorbereiteten Zetteldaten automatisiert getestet werden.

Eine laufende Zettelstore-Instanz ist für diese Tests nicht erforderlich.

**Lokalisierbarkeit von Änderungen**

Änderungen an der Zettelstore-API können überwiegend im Package `data` umgesetzt werden.

Änderungen an der grafischen Benutzeroberfläche betreffen hauptsächlich `gui`.

Die fachlichen Berechnungen bleiben davon weitgehend unabhängig.

**Unterstützung paralleler Entwicklung**

Die Projektgruppe kann die GUI, die statistischen Berechnungen und den Zettelstore-Client parallel entwickeln.

Voraussetzung dafür ist, dass die gemeinsamen Datenmodelle und Schnittstellen frühzeitig abgestimmt werden.

**Begrenzung externer Abhängigkeiten**

Die Tk-Bibliothek wird auf die Präsentationsschicht begrenzt.

Die Kommunikation mit Zettelstore wird in der Datenzugriffsschicht gekapselt.

Dadurch werden technische Abhängigkeiten nicht unnötig über die gesamte Anwendung verteilt.

**Einheitliche Datenstrukturen**

Die gemeinsam verwendeten Datenmodelle werden zentral definiert.

Dies verhindert unterschiedliche Repräsentationen derselben fachlichen Informationen in den einzelnen Packages.

**Plattformübergreifende Codebasis**

Die Anwendung verwendet eine gemeinsame Go-Codebasis.

Die fachlichen Berechnungen und Datenmodelle sind unabhängig vom Zielbetriebssystem implementiert.

### 6.2 Negative Konsequenzen

**Erhöhter initialer Entwurfsaufwand**

Die Packages, Verantwortlichkeiten und Schnittstellen müssen vor der Implementierung festgelegt werden.

Dies verursacht gegenüber einer weniger strukturierten Anwendung zusätzlichen Aufwand.

**Zusätzliche Schnittstellen**

Die Verwendung des Interfaces `ZettelQuelle` erfordert eine bewusste Definition der benötigten Operationen und Datenstrukturen.

Änderungen an dieser Schnittstelle können Anpassungen in mehreren Packages erforderlich machen.

**Zusätzlicher Integrationsaufwand**

Neben den Unit-Tests müssen Integrationstests sicherstellen, dass GUI, Anwendungslogik und Datenzugriff korrekt zusammenarbeiten.

**Abstimmungsbedarf bei gemeinsamen Datenmodellen**

Änderungen an zentralen Datenstrukturen können mehrere Packages betreffen.

Solche Änderungen müssen innerhalb der Projektgruppe abgestimmt werden.

**Abhängigkeit von der Tk-Bibliothek**

Die grafische Benutzeroberfläche ist von der verwendeten Tk-Implementierung abhängig.

Plattformspezifische Einschränkungen oder zusätzliche Laufzeitvoraussetzungen können den Build- und Testaufwand erhöhen.

**Abhängigkeit von der Zettelstore-API**

Die Zettelanalyse benötigt für den produktiven Datenabruf eine erreichbare Zettelstore-Instanz.

Änderungen an der API können Anpassungen am Zettelstore-Client erforderlich machen.

Die Architektur begrenzt die Auswirkungen solcher Änderungen, beseitigt die externe Abhängigkeit jedoch nicht vollständig.

**Mögliche Blockierung der Benutzeroberfläche**

HTTP-Anfragen und umfangreiche Berechnungen dürfen die Bedienbarkeit der Desktop-Oberfläche nicht unnötig beeinträchtigen.

Deshalb muss bei der Implementierung sichergestellt werden, dass länger dauernde Verarbeitungsschritte die GUI nicht blockieren und GUI-Aktualisierungen entsprechend den Vorgaben der Tk-Bibliothek erfolgen.

---