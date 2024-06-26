# React-Website-Wiki

## Überblick
Dieses React-Projekt ist eine Reiseverwaltungsanwendung, die Benutzern hilft, ihre Reisen, Meetings und Flüge zu verwalten. Die Hauptseite zeigt eine Liste von Reisen mit Optionen, diese zu einer personalisierten Reiseliste hinzuzufügen. Benutzer können zu verschiedenen Bereichen der Website navigieren, um ihre Meetings und Flüge zu verwalten und ihre Reiseliste anzusehen.

## Inhaltsverzeichnis
- [Erste Schritte](#erste-schritte)
- [Projektstruktur](#projektstruktur)
- [Komponenten](#komponenten)
- [Zustandsverwaltung](#zustandsverwaltung)
- [Routing](#routing)
- [Stil](#stil)
- [Projekt ausführen](#projekt-ausführen)

## Erste Schritte
Um mit dem Projekt zu beginnen, klonen Sie das Repository und installieren Sie die notwendigen Abhängigkeiten.

### Voraussetzungen
- Node.js
- npm

### Installation
1. Klonen Sie das Repository:
   ```bash
   git clone https://github.com/yourusername/your-repo-name.git
   ```
2. Navigieren Sie in das Projektverzeichnis:
   ```bash
   cd your-repo-name
   ```
3. Installieren Sie die Abhängigkeiten:
   ```bash
   npm install
   ```

## Projektstruktur
Das Projekt ist in mehrere Hauptkomponenten und Dateien organisiert:

- `App.js`: Die Hauptkomponente, die den Header, Footer und Hauptinhalt einschließlich der Liste der Reisen rendert.
- `Header.js`: Enthält die Header-Komponente.
- `Footer.js`: Enthält die Footer-Komponente.
- `App.css`: Enthält das CSS-Styling für die Anwendung.
- `tripsData`: Ein Array von Reiseobjekten, die jeweils eine ID, Titel, Beschreibung, Start- und Enddatum enthalten.

## Komponenten
### App-Komponente
Die `App`-Komponente ist der Haupteinstiegspunkt der Anwendung. Sie verwaltet den Zustand der Reiseliste und rendert die Reisen, Header- und Footer-Komponenten.

#### Props
- `triplist`: Ein Array von Reisen, die vom Benutzer hinzugefügt wurden.
- `setTriplist`: Eine Funktion zum Aktualisieren der Reiseliste.

#### Zustand
- Die `App`-Komponente verwendet den Zustand, um die Liste der vom Benutzer hinzugefügten Reisen zu verwalten.

#### Methoden
- `handleAddToTriplist(trip)`: Fügt eine Reise zur Reiseliste hinzu, wenn sie noch nicht vorhanden ist.

### Reise-Rendering
Die Methode `renderTrip(t)` gibt das JSX zum Rendern jeder Reise zurück, einschließlich eines Bildes, Titels, Startdatums, einer Beschreibung und einer Schaltfläche zum Hinzufügen der Reise zur Reiseliste.

### Navigationslinks
Es werden drei Links zur Navigation zu verschiedenen Seiten bereitgestellt:
- Manage Meetings
- Manage Flights
- View Triplist

## Zustandsverwaltung
Der Zustand wird mit dem `useState`-Hook von React verwaltet. Der `triplist`-Zustand enthält die Liste der vom Benutzer hinzugefügten Reisen. Die Funktion `setTriplist` wird verwendet, um diese Liste zu aktualisieren.

## Routing
Die Anwendung verwendet `react-router-dom` zur Navigation. Links werden bereitgestellt, um zu verschiedenen Seiten zu navigieren:
- `/meetings`: Seite zur Verwaltung von Meetings.
- `/flights`: Seite zur Verwaltung von Flügen.
- `/triplist`: Seite zur Ansicht der Reiseliste.

## Stil
Die Anwendung wird mit CSS in der Datei `App.css` gestaltet. Jede Reise wird mit einer Klasse `product` gestaltet, und Schaltflächen werden mit den Klassen `addToTripList`, `meetings-button`, `flights-button` und `view-triplist-button` gestaltet.

## Projekt ausführen
Um das Projekt lokal auszuführen, verwenden Sie den folgenden Befehl:
```bash
npm start
```
Dies startet den Entwicklungsserver und öffnet die Anwendung in Ihrem Standardbrowser.

## Mitwirken
Wenn Sie zum Projekt beitragen möchten, forken Sie bitte das Repository und erstellen Sie einen Pull-Request mit Ihren Änderungen.

## Lizenz
Dieses Projekt ist unter der MIT-Lizenz lizenziert.

---

Diese Wiki bietet einen Überblick über das Projekt, Anweisungen für den Einstieg, Details zur Struktur und den Komponenten sowie Richtlinien zum Ausführen des Projekts.