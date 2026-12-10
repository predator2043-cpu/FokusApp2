FOCUS TRAINER – Android-PWA

Dateien:
- index.html: App
- manifest.webmanifest: Installationsinformationen
- sw.js: Offline-Cache
- icon.svg: App-Symbol

WICHTIG:
Eine installierbare PWA muss über HTTPS bereitgestellt werden (oder lokal auf localhost).
Die Dateien nicht einfach als lokale HTML-Datei öffnen und eine Installation erwarten.

Einfache Veröffentlichung mit GitHub Pages:
1. Auf github.com ein neues Repository erstellen.
2. Alle vier Dateien aus diesem Ordner hochladen (index.html muss im Hauptordner liegen).
3. In den Repository-Einstellungen unter Pages die Veröffentlichung vom Branch main / root aktivieren.
4. Die erzeugte https://...github.io/...-Adresse auf dem Android-Smartphone in Chrome öffnen.
5. Chrome-Menü (⋮) > „App installieren“ oder „Zum Startbildschirm hinzufügen“.

Daten:
- Trainingshistorie und aktueller Tag werden im lokalen Browser-Speicher (localStorage) gespeichert.
- „Daten exportieren“ lädt die abgeschlossenen Trainingstage als JSON-Datei herunter.
- Browserdaten nicht löschen, wenn die Trainingshistorie erhalten bleiben soll.
- Die Daten werden nicht automatisch zwischen Geräten synchronisiert.

Hinweis:
Der Timer ist ein Browser-Timer. Er aktualisiert sich bei Rückkehr in die App anhand der gespeicherten Endzeit. Ein Ton kann je nach Android-Energiespar- und Browser-Einstellungen eingeschränkt sein.
