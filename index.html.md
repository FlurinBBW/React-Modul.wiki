# index.html Dokumentation

Diese Seite dokumentiert die Struktur und den Inhalt der `index.html` Datei, die als Einstiegspunkt für die React-Anwendung dient. Die Datei enthält die grundlegenden HTML-Elemente und Metadaten, die für die Anwendung erforderlich sind.

## Struktur und Inhalt

### HTML Grundstruktur
Die Datei folgt der Grundstruktur einer HTML-Datei:
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <!-- Kopfbereich der HTML-Datei -->
  </head>
  <body>
    <!-- Körperbereich der HTML-Datei -->
  </body>
</html>
```
- `<!DOCTYPE html>`: Deklariert den Dokumenttyp als HTML5.
- `<html lang="en">`: Definiert die Sprache des Dokuments als Englisch.

### Kopfbereich (`<head>`)
Der Kopfbereich enthält Metadaten, Links zu Ressourcen und den Titel der Seite:
```html
<head>
  <meta charset="utf-8" />
  <link rel="icon" href="%PUBLIC_URL%/favicon.ico" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="theme-color" content="#000000" />
  <meta name="description" content="Web site created using create-react-app" />
  <link rel="apple-touch-icon" href="%PUBLIC_URL%/logo192.png" />
  <link
    href="https://fonts.googleapis.com/css?family=Open+Sans:300,400,600,700"
    rel="stylesheet"
  />
  <title>React App</title>
</head>
```
- `<meta charset="utf-8" />`: Setzt die Zeichencodierung des Dokuments auf UTF-8.
- `<link rel="icon" href="%PUBLIC_URL%/favicon.ico" />`: Verlinkt das Favicon der Website.
- `<meta name="viewport" content="width=device-width, initial-scale=1" />`: Setzt das Viewport-Meta-Tag für responsives Design.
- `<meta name="theme-color" content="#000000" />`: Definiert die Farbe des Browsers auf mobilen Geräten.
- `<meta name="description" content="Web site created using create-react-app" />`: Beschreibt den Inhalt der Website.
- `<link rel="apple-touch-icon" href="%PUBLIC_URL%/logo192.png" />`: Verlinkt das Apple Touch Icon.
- `<link href="https://fonts.googleapis.com/css?family=Open+Sans:300,400,600,700" rel="stylesheet" />`: Verlinkt die Google Fonts für die Schriftart "Open Sans".
- `<title>React App</title>`: Setzt den Titel der Webseite, der im Browser-Tab angezeigt wird.

### Körperbereich (`<body>`)
Der Körperbereich enthält die eigentlichen Inhalte der Seite:
```html
<body>
  <noscript>You need to enable JavaScript to run this app.</noscript>
  <div id="root"></div>
</body>
```
- `<noscript>You need to enable JavaScript to run this app.</noscript>`: Zeigt eine Nachricht an, wenn JavaScript im Browser deaktiviert ist.
- `<div id="root"></div>`: Ein `div`-Element mit der ID `root`, in dem die React-Anwendung gerendert wird.
