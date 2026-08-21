# Aptario Studio Website v2

Statische Website für `aptario.de`.

## Dateien

- `index.html` – Startseite mit App-Karten und Aptario-Markenprinzipien
- `styles.css` – gemeinsames Design
- `impressum.html` – Impressum
- `privacy/bewerbungstracker.html`
- `privacy/mystuff.html`

## Neue Apps hinzufügen

Die Startseite ist absichtlich erweiterbar aufgebaut.

In `index.html` im Bereich:

```html
<div class="apps-grid">
```

einfach einen vorhandenen Block:

```html
<article class="app-card">
...
</article>
```

kopieren und App-Name, Kategorie, Beschreibung und Links anpassen.

Für jede neue App sollte zusätzlich eine eigene Datenschutzseite unter `privacy/`
angelegt werden, z. B.:

`privacy/neue-app.html`

## Upload zu GitHub

Im Repository `daroat86/aptario-site` die vorhandenen Dateien durch diese Versionen
ersetzen bzw. `impressum.html` neu hinzufügen.

GitHub Pages bleibt weiterhin auf:

- Branch: `main`
- Folder: `/ (root)`
- Custom domain: `aptario.de`
- Enforce HTTPS: aktiviert

## Hinweis Impressum

Aktuell enthalten:

David Ross  
Aptario Studio  
Lindenallee 4  
45127 Essen  
Deutschland  
support@aptario.de

Falls später eine Umsatzsteuer-ID, Handelsregistereintragung oder andere
gesetzlich relevante Angabe hinzukommt, sollte das Impressum entsprechend
ergänzt werden.


## Öffentliche Markenprinzipien

Die Startseite kommuniziert bewusst auf Deutsch:
- Datenschutz
- Transparenz
- Nutzerkontrolle
- keine Werbung
- kein Abonnement

Preis-, Kauf- und Freemium-Details werden auf der öffentlichen Markenwebsite nicht beworben.


## Markenabschnitt

Die Startseite enthält einen Abschnitt „Wofür Aptario steht“ mit den Grundwerten:
- Selbstbestimmung
- Respekt
- Integrität
- Kontrolle

Die frühere Zerlegung des Namens in einzelne Wortbestandteile wird bewusst nicht verwendet.


## App-Karten

Der Bereich „Unsere Apps“ verwendet klar getrennte Karten.
Jede App hat:
- eigenen Kopfbereich
- Kategorie
- App-Name
- Beschreibung
- Datenschutz-/Supportlinks

Neue Apps werden einfach als weitere `article.app-card` innerhalb von `.apps-grid`
eingefügt. Das Raster ordnet sie automatisch in einer sauberen Struktur.


## Markenbedeutung

Der Bereich „Wofür Aptario steht“ wird als eigener visueller Markenblock dargestellt:

- APT = appropriate / practical / fit for purpose
- A = Autonomy
- R = Respect
- I = Integrity
- O = Ownership

Die Darstellung besteht aus einem hervorgehobenen APT-Ursprungsblock und vier
separaten Werte-Karten. Der Abschnitt ist responsiv und ordnet sich auf Mobilgeräten
automatisch untereinander an.
