# CLAUDE.md – VeloRoute_Demo

## Zweck
Demo-Version von **VeloRoute**, einem Fahrradrouten-Planer im Browser (UI auf Deutsch). Statische Single-Page-App als PWA.
Verhältnis zu VeloRoute: gleiche App-Basis (Titel und Manifest heißen „VeloRoute“), das Haupt-Repo liegt separat unter `Hoevercraft/VeloRoute`.

## Struktur
- `index.html` – komplette App (HTML, CSS, JS inline, ~2300 Zeilen)
- `manifest.json` – PWA-Manifest
- `sw.js` – minimaler Service Worker (leerer fetch-Handler, kein Caching)

Kein Build-Schritt, keine Abhängigkeiten im Repo. Externe Dienste (ohne API-Key): Leaflet 1.9.4 via cdnjs, Google Fonts, BRouter (Routing), Nominatim und Photon (Geocoding), Overpass (POIs), OSM/OpenTopoMap (Kacheln). Zustand im `localStorage` (`vr_state`).

## Lokal starten
Statischen Server im Repo-Ordner starten und `index.html` öffnen, z. B. `python3 -m http.server`.

## Veröffentlichung
GitHub Pages vom Branch `main`: https://hoevercraft.github.io/VeloRoute_Demo/ – ein Push auf `main` geht direkt live.

## Konventionen
- Alles bleibt in den drei Dateien; keine Bundler/Frameworks einführen.
- CDN-Bibliotheken mit fester Version einbinden.
- Kein Force-Push.

## Secrets
Secrets (Tokens, API-Keys, Passwörter, `.env`) werden nie committet. Ein globaler gitleaks-pre-commit-Hook blockiert sie. Den Hook nie mit `--no-verify` umgehen; bei einem Fehlalarm den Nutzer fragen.
