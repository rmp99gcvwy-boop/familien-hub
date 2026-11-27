# Familien-Morgen

Familien-Dashboard als Web-App fürs iPad (und iPhone): Live-Wetter für Weimar-Niedergrunstedt,
„Heute dran“ (Kita-Spielzeugtag, Kita-Bettwäsche, Schnee schippen), Anziehtipp, Essensplan,
Checkliste, Termine und „Wer bringt, wer holt?“.

## Veröffentlichen mit GitHub Pages

1. Neues Repository anlegen, z. B. `familien-morgen`, und alle Dateien dieses Ordners hochladen
   (`index.html`, `manifest.webmanifest`, `sw.js`, `robots.txt`, `README.md` und den Ordner `icons`).
2. Im Repository: **Settings → Pages → Build and deployment → Source: „Deploy from a branch“**,
   Branch **main**, Ordner **/ (root)**, dann **Save**.
3. Nach ein bis zwei Minuten steht die Adresse unter Settings → Pages, z. B.
   `https://<benutzername>.github.io/familien-morgen/`. Jede Änderung an `main` wird automatisch neu veröffentlicht.

## Auf dem iPad installieren

Adresse in Safari öffnen → Teilen → **Zum Home-Bildschirm**. Die App startet dann im Vollbild,
funktioniert auch kurz offline und lädt das Wetter alle 15 Minuten neu.

## Hinweis zum Datenschutz

GitHub Pages ist bei kostenlosen Konten öffentlich, auch wenn die Seite nicht in Suchmaschinen
auftaucht (`noindex`, `robots.txt`). Termine, Namen und Ort stehen im Klartext in `index.html`.

## Daten ändern

Essensplan (`PLAN`, `PREP`), Checkliste (`CHECK`) und Termine (`EVENTS`) stehen oben im Skript in `index.html`.
