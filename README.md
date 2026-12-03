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
- **Testautomatisierung & CI/CD:** Aufbau der Test-Suite (55 Vitest Unit-Tests, 42 Playwright E2E-Tests) und automatisierte Workflows mit GitHub Actions

<table>
  <tr>
    <td><img src="images/kaboom-title.png" alt="Kaboom Startbildschirm" width="420" /></td>
    <td><img src="images/kaboom-gameplay.png" alt="Kaboom Gameplay" width="420" /></td>
  </tr>
</table>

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

Eigene Full-Stack-Webanwendung (Microblogging / Nutzer-Feeds) sowie begleitende Webseiten für eigene App-Projekte.

<img src="images/amelogius-me.png" alt="amelogius.me – Chirp" width="680" />

---

### 4. Daylude – Event-Manager für iOS & macOS
**Produktseite:** [amelogius.me/apps/daylude](https://amelogius.me/apps/daylude) · **Plattform:** iOS, iPadOS, macOS

Lokale Event- und Countdown-App mit Kalender-Ansicht, Widgets und optionaler iCloud-Synchronisation ohne Tracking.

<table>
  <tr>
    <td><img src="images/daylude-mac.webp" alt="Daylude macOS" width="520" /></td>
    <td><img src="images/daylude-ios.png" alt="Daylude iOS" width="220" /></td>
  </tr>
</table>

---

### 5. MacStat – Systemmonitor für macOS
**Plattform:** macOS (Menüleiste)

Schlanker Systemmonitor für Apple Silicon mit Live-Übersicht zu CPU-, GPU-, Speicher-, Akku- und Leistungswerten direkt in der Menüleiste.

<img src="images/macstat-overview.png" alt="MacStat Menüleisten-Übersicht" width="300" />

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
