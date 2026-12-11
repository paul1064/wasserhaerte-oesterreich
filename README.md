# Wasserhärte Österreich (°dH-Atlas)

Statisches Open-Source-Nachschlagewerk zu den offiziell veröffentlichten Trinkwasserhärte-Werten (°dH) österreichischer Gemeinden und Wasserversorger — ein Projekt der **[NOBIS23 Werkstatt](https://nobis23.com/)**.

- **Live-Seite:** <https://paul1064.github.io/wasserhaerte-oesterreich/>
- **Sitemap:** <https://paul1064.github.io/wasserhaerte-oesterreich/sitemap.xml>
- **Datenbasis:** `data/orte/<slug>.json` (nur offizielle Versorger-Angaben mit `quelle` + `abgerufen`)
- **Build:** `python build.py` erzeugt alle Seiten, `robots.txt` und `sitemap.xml` nach `docs/`
