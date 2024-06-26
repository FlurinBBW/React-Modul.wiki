# Veröffentlichung der React-Anwendung auf GitHub Pages

Diese Anleitung beschreibt die Schritte zur Veröffentlichung Ihrer React-Anwendung auf GitHub Pages. GitHub Pages bietet eine einfache Möglichkeit, statische Webseiten direkt aus einem GitHub-Repository zu hosten.

## Inhaltsverzeichnis
- [Voraussetzungen](#voraussetzungen)
- [Schritt 1: Repository erstellen](#schritt-1-repository-erstellen)
- [Schritt 2: React-Anwendung konfigurieren](#schritt-2-react-anwendung-konfigurieren)
- [Schritt 3: Anwendung erstellen](#schritt-3-anwendung-erstellen)
- [Schritt 4: Branch für GitHub Pages erstellen](#schritt-4-branch-für-github-pages-erstellen)
- [Schritt 5: Veröffentlichung auf GitHub Pages](#schritt-5-veröffentlichung-auf-github-pages)
- [Schritt 6: Überprüfen der veröffentlichten Seite](#schritt-6-überprüfen-der-veröffentlichten-seite)

## Voraussetzungen
- Ein GitHub-Konto.
- Git und Node.js sind auf Ihrem Rechner installiert.

## Schritt 1: Repository erstellen
1. Melden Sie sich bei Ihrem GitHub-Konto an.
2. Erstellen Sie ein neues Repository für Ihre React-Anwendung:
   - Klicken Sie auf das "+" Symbol in der oberen rechten Ecke und wählen Sie "New repository".
   - Geben Sie einen Namen für Ihr Repository ein, z.B. `my-react-app`.
   - Wählen Sie die Option "Public" und klicken Sie auf "Create repository".

## Schritt 2: React-Anwendung konfigurieren
1. Öffnen Sie Ihre React-Anwendung im Code-Editor.
2. Fügen Sie in der Datei `package.json` das folgende Feld hinzu:
   ```json
   "homepage": "https://<username>.github.io/<repository-name>"
   ```
   Ersetzen Sie `<username>` durch Ihren GitHub-Benutzernamen und `<repository-name>` durch den Namen Ihres Repositorys.

## Schritt 3: Anwendung erstellen
1. Öffnen Sie das Terminal und navigieren Sie in das Verzeichnis Ihrer React-Anwendung.
2. Führen Sie den Befehl `npm run build` aus, um die Produktionsversion Ihrer Anwendung zu erstellen. Dies erstellt ein neues Verzeichnis namens `build`.

## Schritt 4: Branch für GitHub Pages erstellen
1. Führen Sie die folgenden Befehle im Terminal aus, um den Inhalt des `build`-Verzeichnisses auf einen neuen Branch namens `gh-pages` zu verschieben:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/<username>/<repository-name>.git
   git push -u origin main
   npm install --save gh-pages
   ```

2. Bearbeiten Sie die Datei `package.json`, um die folgenden Scripts hinzuzufügen:
   ```json
   "scripts": {
     "predeploy": "npm run build",
     "deploy": "gh-pages -d build"
   }
   ```

## Schritt 5: Veröffentlichung auf GitHub Pages
1. Führen Sie den Befehl `npm run deploy` aus. Dieser Befehl erstellt die Produktionsversion Ihrer Anwendung und veröffentlicht sie auf dem `gh-pages` Branch.

## Schritt 6: Überprüfen der veröffentlichten Seite
1. Gehen Sie zu Ihrem Repository auf GitHub.
2. Klicken Sie auf "Settings".
3. Scrollen Sie nach unten zu "GitHub Pages".
4. Wählen Sie unter "Source" den Branch `gh-pages` aus.
5. Ihre Webseite ist jetzt unter `https://<username>.github.io/<repository-name>` verfügbar.
