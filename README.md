# Q.U.A.D.R.A. Remote Monitor V0.2 TEST
Read-only PWA, ausschließlich simulierte Daten. Keine Serververbindung, keine Tokens, keine Steuerbefehle. Original-Logo unverändert als logo.png; App-Icons aus dessen Symbolausschnitt.

## Lokal testen
Im entpackten Ordner `python3 -m http.server 8080` starten und http://localhost:8080 öffnen. Für iPhone HTTPS verwenden.

## GitHub Pages
Vorher V0.1 sichern (Commit/Tag). Alle Dateien dieses Ordners in das bisherige Veröffentlichungsverzeichnis hochladen, gleichnamige Dateien ersetzen. Keine Dateien mit Suffix „ 2“ hochladen. GitHub Pages Deployment abwarten. Safari öffnen, Teilen > Zum Home-Bildschirm. Bei altem Icon vorhandene Home-Bildschirm-Verknüpfung entfernen und neu hinzufügen. Service Worker aktualisiert den Demo-Cache.

## Grenzen
Keine Live-Daten, keine Dropbox-Authentifizierung, keine Push-Meldungen. Historie und Jobs sind Beispiele. Keine Änderungen am MediaServer. Sichere Live-Anbindung separat über authentifizierten Nur-Lese-Endpunkt oder privaten Dropbox-Transport. Kein iPhone-Gerätetest durchgeführt.
