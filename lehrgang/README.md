# Bit & Blende – Lehrgang Informatik × Fotografie

Eigenständige Web-App unter `/lehrgang/` (live: https://www.picture-p.ch/lehrgang/).
Nicht Teil der öffentlichen Portfolio-Seite: `noindex` und in `robots.txt` ausgeschlossen.

## Dateien

- `index.html` – die ganze App (Dashboard, Konzept, Lektionen), statisch, ohne Build.
- `manifest.webmanifest`, `icons/` – Installation als App («Zum Home-Bildschirm» / «App installieren»).
- `sw.js` – Service Worker: zuerst Netzwerk, offline aus dem Cache.

## Updates und Fortschritt

- Neue Module: `index.html` ändern und auf `main` pushen. Die App lädt beim nächsten
  Öffnen mit Internet automatisch die neue Version.
- Der Fortschritt (Häkchen, Lernjournal, Selbsteinschätzung) liegt im `localStorage`
  des Geräts unter dem Schlüssel `bit-und-blende-v2`. Updates fassen ihn nicht an.
- **Damit der Fortschritt erhalten bleibt:**
  - Den Speicherschlüssel `LKEY` nie ändern.
  - Aufgaben-IDs entstehen aus Woche und Position (`w1-0`, `w1-1` …). Neue Aufgaben
    nur **hinten an eine Woche anhängen**, bestehende nicht umsortieren oder löschen.
  - Die App immer unter derselben Adresse betreiben (gleiche Domain, gleicher Pfad).
- Unten in der App gibt es «Fortschritt sichern» (JSON-Datei) und «Sicherung laden»,
  z. B. für einen Gerätewechsel.
