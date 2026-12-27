# Neue Visualisierung hinzufügen (3 Schritte)

1. **Seite anlegen.** Kopiere eine bestehende Seite (z. B. `standeskommission-verlauf.html`) in den Ordner `docs/`, gib ihr einen neuen Dateinamen und passe Titel, Text und Grafik an. Der Dateiname sollte danach nicht mehr geändert werden, sonst funktionieren Links und Lesezeichen nicht mehr.
2. **Daten ablegen.** CSV in `docs/data/`.
3. **Eintrag in `docs/data/pages.json` ergänzen:**

```json
{
  "titel": "Grosser Rat: Geschlechterverteilung",
  "thema": "Politik",
  "seite": "grosser-rat.html",
  "beschreibung": "Ein Satz, worum es geht.",
  "aktualisiert": "2027-03"
}
```

Fertig: Themenübersicht (`themen.html`), Brotkrumen und "Weitere Visualisierungen zum Thema …" bauen sich selbst auf.

Regeln für pages.json
- Zwischen den Einträgen steht ein Komma, nach dem letzten nicht.
- `thema` bestimmt die Gruppe. Gleich geschriebene Themen werden zusammengefasst.
- Die Reihenfolge der Einträge bestimmt die Reihenfolge der Themen und der Karten.
- `aktualisiert` im Format `JJJJ-MM` (oder `JJJJ-MM-TT`). Beim Ergänzen neuer Daten anpassen.
- Prüfe die Datei vor dem Hochladen mit einem JSON-Prüfer (z. B. jsonlint.com).

Auf jeder neuen Seite einbauen
- im `<head>` nach `custom.css`:  `<link rel="stylesheet" href="pages.css" />`
- direkt nach `<main>`:           `<nav class="breadcrumb" data-pages="breadcrumb" aria-label="Brotkrumen"></nav>`
- vor `</main>`:                  `<nav class="related" data-pages="related" aria-label="Weitere Visualisierungen"></nav>`
- vor `</body>`:                  `<script src="pages.js" defer></script>`
