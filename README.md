# Jerry Becker – Energieberatung für Wohngebäude

Quellcode der Website [www.becker-energieberater.de](https://www.becker-energieberater.de).
Die Seite ist ohne Framework aufgebaut (HTML, CSS, JavaScript) und wird über GitHub Pages veröffentlicht.

## Projektstruktur

- `index.html` – One-Page-Website
- `impressum.html`, `datenschutz.html` – Impressum und Datenschutzerklärung
- `style.css` – Layout, Responsive Design und Komponenten
- `script.js` – Navigation, Scroll-Effekte, Pitchdeck-Darstellung und Kontaktformular
- `images/` – Bilder, Logos und die gerenderten Pitchdeck-Seiten (`images/pitchdeck/page-01.webp` bis `page-09.webp`)
- `gebaeudeauswertung-demo.pdf`, `energieauswertung_preview.png` – Beispiel einer Gebäudeauswertung
- `CNAME` – eigene Domain für GitHub Pages

## Lokal ansehen

Im Projektordner ausführen:

```bash
python -m http.server 8000
```

Danach im Browser `http://localhost:8000` öffnen. Alternativ in Visual Studio Code mit der Erweiterung „Live Server“.

## Kontaktformular

Das Formular sendet keine Daten an einen Server. Es öffnet das E-Mail-Programm der Besucherin oder des Besuchers mit einer vorbereiteten Nachricht.

## Pitchdeck aktualisieren

Die Pitchdeck-Seiten werden als Bilder eingebunden. Ändert sich das Pitchdeck, müssen die Dateien in `images/pitchdeck/` neu erzeugt und die Einträge in `index.html` angepasst werden.
