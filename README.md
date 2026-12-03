# Projekt-Showcase – Amel Bajric

Auswahl von Hochschulprojekten (B.Sc. Angewandte Informatik, Hochschule RheinMain) und eigenen Projekten.  
Da die Quellcode-Repositories überwiegend privat liegen, gibt dieses Repository einen visuellen und fachlichen Überblick.

- **Web:** [amelogius.me](https://amelogius.me) · [Daylude Produktseite](https://amelogius.me/apps/daylude)
- **LinkedIn:** [linkedin.com/in/amel-b-891450293](https://linkedin.com/in/amel-b-891450293)

---

## Hochschulprojekte (Hochschule RheinMain)

### 1. Kaboom – 2D-Multiplayer-Browserspiel (5er-Team, 15 ECTS)
**Stack:** TypeScript, Node.js, Socket.IO, Phaser, Vitest, Playwright, GitHub Actions, Docker

Webbasierter Echtzeit-Multiplayer im Stil von Bomberman mit Runden- und Karten-Drafting-Mechanik auf Basis einer serverautoritären Client-Server-Architektur.  
*(Hinweis: Die Live-Instanz des Hochschulprojekts ist nach Semesterende nicht mehr online.)*

**Mein Schwerpunkt & Beitrag im Team:**
- Spielregeln, Kollisionsberechnung, Runden-/Matchverwaltung sowie 15 datengetriebene Upgrade-Fähigkeiten
- Client-Side Prediction & Server-Abgleich im Frontend
- **Testautomatisierung & CI/CD:** Aufbau der Test-Suite (59 Vitest-Tests, 42 Playwright-E2E-Tests) und automatisierte Workflows mit GitHub Actions

<table>
  <tr>
    <td><img src="images/kaboom-gameplay.png" alt="Kaboom-Arena mit Hindernissen und Rundenanzeige" width="420" /></td>
    <td><img src="images/kaboom-card-draft.png" alt="Kaboom-Auswahl aus drei Upgrade-Karten nach der Runde" width="420" /></td>
  </tr>
</table>

*Arena und Kartenauswahl aus einem lokalen Match mit fiktiven Spielernamen.*

---

### 2. Digitale Bildverarbeitung – Routenplanung und Szenenanalyse (Modulnote: 1,0)

**Stack** · Python, OpenCV, NumPy

Das Abschlussprojekt leitet aus einer Stadtkarte die Route zwischen Start und Ziel ab und wertet anschließend 44 Bilder aus fünf Verkehrsszenen aus. Für jedes Bild exportiert es die Sollgeschwindigkeit und Fahrtrichtung als JSON.

- **Karte** · Straßennetz segmentieren, mit Dijkstra den kürzesten Weg bestimmen und Kreuzungen aus seitlichen Einmündungen ableiten. Die Fahrbahnbreite liefert einen Hinweis auf das Tempolimit.
- **Szenen** · Ampelfarben per HSV-Maske erkennen, Haltelinien mit Canny und Hough finden und Schilder über SIFT-Merkmale zuordnen. Die zeitliche Auswertung von Bildfolgen erfasst Fahrzeuge im geplanten Fahrkorridor.
- **Entscheidung** · Routenmanöver, Ampelzustand, Vorfahrt und erkannte Fahrzeuge zu einer Fahranweisung pro Bild zusammenführen. Annotierte Debug-Bilder machen die Entscheidung nachvollziehbar.

<img src="images/dbv-route.png" alt="Automatisch erkannte Route mit Start, Ziel und fünf nummerierten Kreuzungen auf der Aufgabenkarte" width="680" />

*Berechnete Route auf der bereitgestellten Aufgabenkarte. Die Legende zeigt die fünf Manöver und das aus der Fahrbahnbreite abgeleitete Tempo.*

Die begleitenden Übungen umfassen Kontrastkorrektur per Histogrammausgleich, Histogrammspreizung und Gamma-Korrektur sowie Ampelzustandserkennung über Referenzbilddifferenz und Histogrammschwellen.

<img src="images/dbv-contrast-comparison.png" alt="Vergleich der Kontrastkorrektur vor und nach der Verarbeitung" width="680" />

---

## Eigene Projekte & Webseiten

*Hinweis zur Entstehung: Die folgenden privaten Anwendungen und Prototypen wurden für den Eigenbedarf konzipiert und teilweise **KI-gestützt** (mit Claude Code und Codex) umgesetzt. Mein Fokus lag dabei auf Idee, klaren Anforderungen, Funktionstests und Versionierung mit Git.*

### 3. amelogius.me – Chirp & Web-Präsenz
**Live:** [https://amelogius.me](https://amelogius.me) · **Stack:** TypeScript, React, Next.js

Chirp verbindet einen Microblog mit einem Rezeptbereich. Der Feed zeigt öffentliche Beiträge oder Beiträge von gefolgten Konten. Im **Küchentisch** teilen Mitglieder Rezepte mit Zutaten, Zubereitungsschritten und Tipps. Die Website enthält auch Dayludes Produkt- und Supportseiten.

<img src="images/chirp-feed.webp" alt="Chirp-Feed mit fiktiven Beiträgen, Suchfeld und Trendthemen" width="680" />

<img src="images/chirp-recipes.webp" alt="Chirp-Küchentisch mit einem Beispielrezept, Zutatenliste und Zubereitungsschritten" width="680" />

*Lokale Aufnahmen mit fiktiven Konten, Beiträgen und Rezepten.*

---

### 4. Daylude – Event-Manager für iOS & macOS
**Produktseite:** [amelogius.me/apps/daylude](https://amelogius.me/apps/daylude) · **Plattform:** iOS, iPadOS, macOS

Daylude zählt Tage bis zu einem Ereignis oder die Zeit seit einem vergangenen Datum. Dazu kommen eine Kalenderansicht, Widgets und optionale iCloud-Synchronisation.

<table>
  <tr>
    <td><img src="images/daylude-ios.png" alt="Daylude mit fiktiven Countdowns und verschiedenen Fortschrittsanzeigen" width="270" /></td>
    <td><img src="images/daylude-new-event.png" alt="Daylude-Menü zum Anlegen oder Importieren eines Ereignisses" width="270" /></td>
  </tr>
</table>

*Vorschau aus dem Entwicklungsstand mit Beispieldaten. Das neue Menü bündelt Countdown, Zeit seit einem Ereignis sowie Importe aus Kalender, Erinnerungen und Geburtstagen.*

---

### 5. MacStat – Systemmonitor für macOS
**Plattform:** macOS (Menüleiste)

Nativer Menüleisten-Monitor für Apple Silicon mit CPU-, GPU-, Speicher-, Akku- und Leistungswerten. Verlaufsdiagramme zeigen Änderungen über Zeit. Die direkt vertriebene Version ergänzt Hardware-Diagnose, Sensorübersicht und Lüftersteuerung für unterstützte Modelle.

<table>
  <tr>
    <td><img src="images/macstat-overview.png" alt="MacStat-Übersicht mit Live-Messwerten für Auslastung, Speicher, Akku und Leistung" width="270" /></td>
    <td><img src="images/macstat-diagnostics.png" alt="MacStat-Diagnose mit Sensor-, Akku- und Speicherprüfungen" width="270" /></td>
  </tr>
</table>

<img src="images/macstat-history.png" alt="MacStat-Verlauf für CPU- und GPU-Auslastung sowie CPU-Temperatur" width="680" />

*Alle Messwerte und Diagnoseergebnisse sind Beispieldaten.*

---

### 6. WRallyC – 3D-Rallye-Prototyp
**Plattform:** Desktop (Godot 4, Python-Datenpipeline)

Privater 3D-Simulation-Prototyp mit eigener Strecken-Pipeline (u. a. auf Basis amtlicher Geodaten aus dem Raum Wiesbaden) und verschiedenen Streckenprofilen.

<table>
  <tr>
    <td><img src="images/wrallyc-city.png" alt="WRallyC Stadtstrecke" width="420" /></td>
    <td><img src="images/wrallyc-forest.png" alt="WRallyC Waldstrecke" width="420" /></td>
  </tr>
</table>
