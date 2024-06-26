# db.json Dokumentation

Diese Seite dokumentiert die Struktur und den Inhalt der `db.json` Datei, die als Datenbank für die React-Anwendung dient. Die Datei enthält drei Hauptkategorien: `trips`, `meetings`, und `flights`.

## Inhaltsverzeichnis
- [Trips](#trips)
- [Meetings](#meetings)
- [Flights](#flights)

## Trips
Die `trips` Kategorie enthält eine Liste von Reisen. Jede Reise hat die folgenden Attribute:

- `id`: Eine eindeutige Kennung für die Reise.
- `title`: Der Titel der Reise.
- `description`: Eine Beschreibung der Reise.
- `startTrip`: Ein Array, das das Startdatum und die Startzeit der Reise enthält (Jahr, Monat, Tag, Stunde, Minute).
- `endTrip`: Ein Array, das das Enddatum und die Endzeit der Reise enthält (Jahr, Monat, Tag, Stunde, Minute).

### Beispiel
```json
{
  "id": 1,
  "title": "BT01",
  "description": "San Francisco World Trade Center on new Server/IOT/Client",
  "startTrip": [2021, 2, 13, 0, 0],
  "endTrip": [2021, 2, 15, 16, 56]
}
```

## Meetings
Die `meetings` Kategorie enthält eine Liste von Meetings. Jedes Meeting hat die folgenden Attribute:

- `id`: Eine eindeutige Kennung für das Meeting.
- `title`: Der Titel des Meetings.
- `description`: Eine Beschreibung des Meetings.
- `date`: (Optional) Das Datum des Meetings.

### Beispiel
```json
{
  "id": 3,
  "title": "HandsOn on One Conference",
  "description": "HandsOn on One Conference"
}
```

```json
{
  "title": "test",
  "date": "2007-05-19",
  "description": "test",
  "id": 6
}
```

## Flights
Die `flights` Kategorie enthält eine Liste von Flügen. Jeder Flug hat die folgenden Attribute:

- `id`: Eine eindeutige Kennung für den Flug.
- `date`: Das Datum und die Uhrzeit des Fluges im ISO 8601 Format.
- `startLocation`: Der Startort des Fluges.
- `endLocation`: Der Zielort des Fluges.

### Beispiel
```json
{
  "id": 2,
  "date": "2024-07-15T18:45",
  "startLocation": "New York",
  "endLocation": "Zurich"
}
```
