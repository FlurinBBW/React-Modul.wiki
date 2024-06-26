# React-Website-Wiki

## Überblick
Diese Dokumentation beschreibt die Implementierung einer Reiseliste (Triplist) in einer React-Anwendung. Die Reiseliste ermöglicht es Benutzern, ihre geplanten Reisen anzuzeigen und zu verwalten. Sie können Reisen hinzufügen und entfernen und zu anderen Teilen der Website navigieren.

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

- `Triplist.js`: Die Komponente, die die Reiseliste darstellt und verwaltet.
- `Triplist.css`: Enthält das CSS-Styling für die Reiseliste.

## Komponenten
### Triplist-Komponente
Die `Triplist`-Komponente zeigt die Liste der geplanten Reisen an und ermöglicht es dem Benutzer, Reisen aus der Liste zu entfernen.

#### Props
- `triplist`: Ein Array von Reisen, die vom Benutzer hinzugefügt wurden.
- `setTriplist`: Eine Funktion zum Aktualisieren der Reiseliste.

#### Methoden
- `handleRemoveTrip(id)`: Entfernt eine Reise aus der Reiseliste basierend auf der ID.

### JSX-Struktur
Die `Triplist`-Komponente rendert die folgenden Elemente:
- Einen Container `div` mit der Klasse `triplist-container`.
- Eine Überschrift `h1` mit dem Text "Your Triplist".
- Einen Link zur Startseite mit der Klasse `return-home-button`.
- Eine ungeordnete Liste `ul` mit der Klasse `triplist-list`, die die einzelnen Reisen als Listenelemente `li` darstellt.

### Beispielcode
#### JavaScript (Triplist.js)
```javascript
import React from 'react';
import { Link } from 'react-router-dom';
import './Triplist.css';

const Triplist = ({ triplist, setTriplist }) => {
  const handleRemoveTrip = (id) => {
    const updatedTriplist = triplist.filter(trip => trip.id !== id);
    setTriplist(updatedTriplist);
  };

  return (
    <div className="triplist-container">
      <h1>Your Triplist</h1>
      <Link to="/" className="return-home-button">Return to Home</Link>
      <ul className="triplist-list">
        {triplist.map(trip => (
          <li key={trip.id} className="triplist-item">
            <h2>{trip.title}</h2>
            <p>{trip.description}</p>
            <p>Start Date: {trip.startTrip.join('-')}</p>
            <p>End Date: {trip.endTrip.join('-')}</p>
            <button onClick={() => handleRemoveTrip(trip.id)} className="remove-trip-button">Remove</button>
          </li>
        ))}
      </ul>
    </div>
  );
};

export default Triplist;
```

#### CSS (Triplist.css)
```css
.triplist-container {
  padding: 20px;
}

.return-home-button {
  margin: 10px;
  padding: 10px 20px;
  background-color: #007bff;
  color: white;
  border: none;
  cursor: pointer;
}

.return-home-button:hover {
  background-color: #0056b3;
}

.triplist-list {
  list-style-type: none;
  padding: 0;
}

.triplist-item {
  border: 1px solid #ccc;
  margin: 10px 0;
  padding: 10px;
}

.triplist-item h2 {
  margin: 0;
}

.triplist-item p {
  margin: 5px 0;
}

.remove-trip-button {
  margin-top: 10px;
  padding: 5px 10px;
  background-color: #dc3545;
  color: white;
  border: none;
  cursor: pointer;
}

.remove-trip-button:hover {
  background-color: #c82333;
}
```

## Zustandsverwaltung
Der Zustand wird mit dem `useState`-Hook von React verwaltet. Der `triplist`-Zustand enthält die Liste der vom Benutzer hinzugefügten Reisen. Die Funktion `setTriplist` wird verwendet, um diese Liste zu aktualisieren.

## Routing
Die Anwendung verwendet `react-router-dom` zur Navigation. Ein Link wird bereitgestellt, um zur Startseite zurückzukehren:
- `/`: Startseite.

## Stil
Die Anwendung wird mit CSS in der Datei `Triplist.css` gestaltet. Die Klassen definieren das Layout und das Erscheinungsbild der Reiseliste, der Schaltflächen und der Links.

## Projekt ausführen
Um das Projekt lokal auszuführen, verwenden Sie den folgenden Befehl:
```bash
npm start
```
Dies startet den Entwicklungsserver und öffnet die Anwendung in Ihrem Standardbrowser.

