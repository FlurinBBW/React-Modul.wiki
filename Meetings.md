# React-Website-Wiki

## Überblick
Diese Dokumentation beschreibt die Implementierung einer Meeting-Verwaltungsseite in einer React-Anwendung. Die Seite ermöglicht es Benutzern, Meetings anzuzeigen, hinzuzufügen, zu bearbeiten und zu löschen. Sie können auch zur Startseite der Website navigieren.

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

- `Meetings.js`: Die Komponente, die die Meetings darstellt und verwaltet.
- `Meetings.css`: Enthält das CSS-Styling für die Meetings-Seite.

## Komponenten
### Meetings-Komponente
Die `Meetings`-Komponente zeigt die Liste der Meetings an und ermöglicht es dem Benutzer, Meetings hinzuzufügen, zu bearbeiten und zu löschen.

#### State
- `meetings`: Ein Array von Meetings, die vom Benutzer hinzugefügt wurden.
- `showModal`: Ein boolescher Wert, der anzeigt, ob das Modal angezeigt wird.
- `isEditing`: Ein boolescher Wert, der anzeigt, ob ein Meeting bearbeitet wird.
- `currentMeetingId`: Die ID des aktuellen Meetings, das bearbeitet wird.
- `newMeeting`: Ein Objekt, das die Details des neuen oder zu bearbeitenden Meetings enthält.

#### Methoden
- `fetchMeetings()`: Lädt die Meetings von der API.
- `handleInputChange(e)`: Handhabt die Eingabeänderungen im Formular.
- `handleAddMeeting()`: Fügt ein neues Meeting hinzu oder aktualisiert ein bestehendes Meeting.
- `createMeeting(meeting)`: Erstellt ein neues Meeting in der API.
- `updateMeeting(id, meeting)`: Aktualisiert ein bestehendes Meeting in der API.
- `handleEditMeeting(id)`: Setzt die Komponente in den Bearbeitungsmodus für ein bestehendes Meeting.
- `handleDeleteMeeting(id)`: Löscht ein Meeting aus der API.

### JSX-Struktur
Die `Meetings`-Komponente rendert die folgenden Elemente:
- Einen Container `div` mit der Klasse `meetings-container`.
- Eine Überschrift `h1` mit dem Text "Meetings Management".
- Eine Schaltfläche zum Hinzufügen eines neuen Meetings.
- Ein Link zur Startseite mit der Klasse `return-home-button`.
- Eine ungeordnete Liste `ul` mit der Klasse `meetings-list`, die die einzelnen Meetings als Listenelemente `li` darstellt.
- Ein Modal zur Eingabe oder Bearbeitung von Meeting-Details.

### Beispielcode
#### JavaScript (Meetings.js)
Beispiel für die Methode `fetchMeetings`:
```javascript
const fetchMeetings = async () => {
  try {
    const response = await fetch(API_URL);
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    const data = await response.json();
    setMeetings(data);
  } catch (error) {
    console.error('Error fetching meetings:', error);
  }
};
```

Beispiel für das Rendering eines Meetings:
```javascript
<ul className="meetings-list">
  {meetings.map((meeting) => (
    <li key={meeting.id} className="meeting-item">
      <h2>{meeting.title}</h2>
      <p>{meeting.date}</p>
      <p>{meeting.description}</p>
      <button className="edit-meeting-button" onClick={() => handleEditMeeting(meeting.id)}>
        Edit
      </button>
      <button className="delete-meeting-button" onClick={() => handleDeleteMeeting(meeting.id)}>
        Delete
      </button>
    </li>
  ))}
</ul>
```

#### CSS (Meetings.css)
Beispiel für das Styling des Containers und der Schaltflächen:
```css
.meetings-container {
  padding: 20px;
  font-family: 'Open Sans', sans-serif;
}

.add-meeting-button {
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
}

.add-meeting-button:hover {
  background-color: #218838; /* Darker green */
}
```

Beispiel für das Styling der Modal-Komponente:
```css
.modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal-content {
  background-color: #fff;
  padding: 20px;
  border-radius: 5px;
  width: 400px;
  max-width: 90%;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.modal-content h2 {
  margin-top: 0;
}

.modal-content label {
  display: block;
  margin-bottom: 10px;
}

.modal-content input,
.modal-content textarea {
  width: calc(100% - 20px);
  padding: 10px;
  margin-bottom: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 14px;
}
```

## Zustandsverwaltung
Der Zustand wird mit dem `useState`-Hook von React verwaltet. Der `meetings`-Zustand enthält die Liste der vom Benutzer hinzugefügten Meetings. Die Funktion `setMeetings` wird verwendet, um diese Liste zu aktualisieren.

## Routing
Die Anwendung verwendet `react-router-dom` zur Navigation. Ein Link wird bereitgestellt, um zur Startseite zurückzukehren:
- `/`: Startseite.

## Stil
Die Anwendung wird mit CSS in der Datei `Meetings.css` gestaltet. Die Klassen definieren das Layout und das Erscheinungsbild der Meetings-Seite, der Schaltflächen und der Modal-Komponente.

## Projekt ausführen
Um das Projekt lokal auszuführen, verwenden Sie den folgenden Befehl:
```bash
npm start
```
Dies startet den Entwicklungsserver und öffnet die Anwendung in Ihrem Standardbrowser.
