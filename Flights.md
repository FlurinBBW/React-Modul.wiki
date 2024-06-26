# React-Website-Wiki

## Überblick
Diese Dokumentation beschreibt die Implementierung einer Flug-Verwaltungsseite in einer React-Anwendung. Die Seite ermöglicht es Benutzern, Flüge anzuzeigen, hinzuzufügen, zu bearbeiten und zu löschen. Sie können auch zur Startseite der Website navigieren.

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

- `Flights.js`: Die Komponente, die die Flüge darstellt und verwaltet.
- `Flights.css`: Enthält das CSS-Styling für die Flüge-Seite.

## Komponenten
### Flights-Komponente
Die `Flights`-Komponente zeigt die Liste der Flüge an und ermöglicht es dem Benutzer, Flüge hinzuzufügen, zu bearbeiten und zu löschen.

#### State
- `flights`: Ein Array von Flügen, die vom Benutzer hinzugefügt wurden.
- `showModal`: Ein boolescher Wert, der anzeigt, ob das Modal angezeigt wird.
- `isEditing`: Ein boolescher Wert, der anzeigt, ob ein Flug bearbeitet wird.
- `currentFlightId`: Die ID des aktuellen Fluges, der bearbeitet wird.
- `newFlight`: Ein Objekt, das die Details des neuen oder zu bearbeitenden Fluges enthält.

#### Methoden
- `fetchFlights()`: Lädt die Flüge von der API.
- `handleInputChange(e)`: Handhabt die Eingabeänderungen im Formular.
- `handleAddFlight()`: Fügt einen neuen Flug hinzu oder aktualisiert einen bestehenden Flug.
- `createFlight(flight)`: Erstellt einen neuen Flug in der API.
- `updateFlight(id, flight)`: Aktualisiert einen bestehenden Flug in der API.
- `handleEditFlight(id)`: Setzt die Komponente in den Bearbeitungsmodus für einen bestehenden Flug.
- `handleDeleteFlight(id)`: Löscht einen Flug aus der API.

### JSX-Struktur
Die `Flights`-Komponente rendert die folgenden Elemente:
- Einen Container `div` mit der Klasse `flights-container`.
- Eine Überschrift `h1` mit dem Text "Flights Management".
- Eine Schaltfläche zum Hinzufügen eines neuen Fluges.
- Ein Link zur Startseite mit der Klasse `return-home-button`.
- Eine ungeordnete Liste `ul` mit der Klasse `flights-list`, die die einzelnen Flüge als Listenelemente `li` darstellt.
- Ein Modal zur Eingabe oder Bearbeitung von Flug-Details.

### Beispielcode
#### JavaScript (Flights.js)
Beispiel für die Methode `fetchFlights`:
```javascript
const fetchFlights = async () => {
  try {
    const response = await fetch(API_URL);
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    const data = await response.json();
    setFlights(data);
  } catch (error) {
    console.error('Error fetching flights:', error);
  }
};
```

Beispiel für das Rendering eines Fluges:
```javascript
<ul className="flights-list">
  {flights.map((flight) => (
    <li key={flight.id} className="flight-item">
      <h2>Flight on {flight.date}</h2>
      <p>From: {flight.startLocation}</p>
      <p>To: {flight.endLocation}</p>
      <button className="edit-button" onClick={() => handleEditFlight(flight.id)}>
        Edit
      </button>
      <button className="delete-button" onClick={() => handleDeleteFlight(flight.id)}>
        Delete
      </button>
    </li>
  ))}
</ul>
```

#### CSS (Flights.css)
Beispiel für das Styling des Containers und der Schaltflächen:
```css
.flights-container {
  padding: 20px;
}

.add-button,
.return-home-button {
  display: inline-block;
  padding: 10px 20px;
  margin: 20px 10px 20px 0;
  background-color: #28a745; /* Green color */
  color: #fff;
  text-align: center;
  text-decoration: none;
  border-radius: 5px;
  font-size: 16px;
  font-weight: 600;
  transition: background-color 0.3s;
  cursor: pointer;
  border-color: transparent;
}

.add-button:hover,
.return-home-button:hover {
  background-color: #218838;
}
```

Beispiel für das Styling der Modal-Komponente:
```css
.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal-content {
  background-color: white;
  padding: 20px;
  border-radius: 5px;
}

.modal-content label {
  display: block;
  margin: 10px 0;
}

.modal-content input,
.modal-content textarea {
  width: 100%;
  padding: 5px;
}
```

## Zustandsverwaltung
Der Zustand wird mit dem `useState`-Hook von React verwaltet. Der `flights`-Zustand enthält die Liste der vom Benutzer hinzugefügten Flüge. Die Funktion `setFlights` wird verwendet, um diese Liste zu aktualisieren.

## Routing
Die Anwendung verwendet `react-router-dom` zur Navigation. Ein Link wird bereitgestellt, um zur Startseite zurückzukehren:
- `/`: Startseite.

## Stil
Die Anwendung wird mit CSS in der Datei `Flights.css` gestaltet. Die Klassen definieren das Layout und das Erscheinungsbild der Flüge-Seite, der Schaltflächen und der Modal-Komponente.

## Projekt ausführen
Um das Projekt lokal auszuführen, verwenden Sie den folgenden Befehl:
```bash
npm start
```
Dies startet den Entwicklungsserver und öffnet die Anwendung in Ihrem Standardbrowser.
