# maisonbaer.ch

Website von Maison Baer, einem privaten Dinner Club in Zürich. Gebaut mit Jekyll auf GitHub Pages, zweisprachig:

- Englisch: `/`, `/history.html`, `/membership.html`, `/legal.html`
- Deutsch: `/de/`, `/de/history.html`, `/de/membership.html`, `/de/legal.html`

## Inhalte bearbeiten

Alle Texte und Bilder werden in [Pages CMS](https://app.pagescms.org) bearbeitet (Login mit GitHub, Repo `hxbaer/maisonbaer`).

- Texte liegen je Sprache in `_data/en/` und `_data/de/`.
- Bilder gelten für beide Sprachen und liegen in `_data/images.yml` (Dateien in `img/`).
- Menü und Footer: `_data/en/site.yml` und `_data/de/site.yml`.

## Aufbau

- Die Seiten im Hauptordner und in `de/` sind nur kurze Hüllen. Sie legen Sprache und Adresse fest und laden die Vorlage aus `_includes/page-*.html`.
- `_includes/head.html` enthält Schriften, Farben und gemeinsames CSS, `header.html` und `footer.html` Kopf- und Fusszeile.
- Schriften: Cormorant Garamond und Inter Tight, selbst gehostet in `fonts/`.
- Farben: Flaschengrün `#0F211B` / `#173129`, Champagner `#D9C6A5`, Elfenbein `#F4EFE6`.
- Anfragen laufen über FormSubmit an membership@maisonbaer.ch.
- Fotos: Unsplash.
