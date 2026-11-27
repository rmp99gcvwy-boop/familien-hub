# Familien-Morgen

Familien-Dashboard als Web-App fürs iPad (und iPhone): Live-Wetter für Weimar-Niedergrunstedt,
„Heute dran“ (Kita-Spielzeugtag, Kita-Bettwäsche, Schnee schippen), Anziehtipp, Essensplan,
Checkliste, Termine und „Wer bringt, wer holt?“.

## Veröffentlichen mit GitHub Pages

1. Neues Repository anlegen, z. B. `familien-morgen`, und alle Dateien dieses Ordners hochladen
   (auch den versteckten Ordner `.github`).
2. Im Repository: **Settings → Pages → Build and deployment → Source: „GitHub Actions“**.
3. Der Workflow „Auf GitHub Pages veröffentlichen“ läuft bei jedem Push auf `main`.
   Die Adresse steht danach unter Settings → Pages, z. B. `https://<benutzername>.github.io/familien-morgen/`.

## Auf dem iPad installieren

Adresse in Safari öffnen → Teilen → **Zum Home-Bildschirm**. Die App startet dann im Vollbild,
funktioniert auch kurz offline und lädt das Wetter alle 15 Minuten neu.

## Hinweis zum Datenschutz

GitHub Pages ist bei kostenlosen Konten öffentlich, auch wenn die Seite nicht in Suchmaschinen
auftaucht (`noindex`, `robots.txt`). Termine, Namen und Ort stehen im Klartext in `index.html`.

## Daten ändern

Essensplan (`PLAN`, `PREP`), Checkliste (`CHECK`) und Termine (`EVENTS`) stehen oben im Skript in `index.html`.
