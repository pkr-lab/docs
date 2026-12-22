# EDV-Kretzer

Statische Website von EDV-Kretzer (<https://www.edv-kretzer.de>). Sie zeigt, was auf dem Capulus-Homelab läuft und wie es gebaut ist: das GitOps-Projekt capulus-core, den Katalog der selbst gehosteten Anwendungen, die iOS-App, Updates mit Live-Status sowie Kontakt, Impressum und Datenschutz.

Repository: [pkr-lab/EDV-Kretzer](https://github.com/pkr-lab/EDV-Kretzer)

## Überblick

Reines HTML, CSS und etwas JavaScript, ohne Build-Schritt und ohne Framework. Die Seite wird per `git pull` auf einem netcup-Webserver ausgeliefert.

| Seite | Inhalt |
|---|---|
| `index.html` | Startseite mit Kurzvorstellung |
| `projekt.html` | Das Projekt capulus-core: Architektur, Komponenten, Hintergründe |
| `capulus.html` | capulus im Überblick: SVG-Architekturdiagramm, Projektkarten mit aktueller Version, neueste Releases |
| `anwendungen.html` | Katalog der Self-Hosted-Dienste, geladen aus `data/apps.json` |
| `mediamtx-drohnenstream.html` | Anleitung: Drohnen-Livestream per MediaMTX zum ELW |
| `app.html` | Die eigene iOS-App fürs Homelab mit Screenshots |
| `updates.html` | Verlauf der letzten zehn Releases aller capulus-Repos aus `data/releases.json` und Live-Status der Dienste |
| `ueber-mich.html`, `kontakt.html` | Vorstellung und Kontaktformular (E-Mail-Bestätigung über ticket-gate, Tickets in Zammad) |
| `sitemap.html`, `sitemap.xml`, `robots.txt` | Seitenübersicht und Hinweise für Suchmaschinen |
| `impressum.html`, `datenschutz.html` | rechtliche Seiten |

## Architektur

```mermaid
flowchart LR
  browser["Browser"] --> html["HTML-Seiten"]
  html --> css["css/style.css, animations.css"]
  html --> js["js/main.js, apps.js, updates.js, capulus.js"]
  js -->|"fetch"| apps["data/apps.json"]
  js -->|"fetch"| upd["data/releases.json, versions.json, projects.json"]
  js -->|"fetch (öffentlich)"| kuma["Uptime-Kuma-Status-Page"]
  push["Push auf main"] --> gha["GitHub Action deploy.yml"]
  gha -->|"SSH: fetch und checkout"| netcup["netcup-Webserver"]
```

| Ordner / Datei | Inhalt |
|---|---|
| `assets/icons`, `assets/images` | Logo, Favicon, SVG-Sprite, Screenshots |
| `css/` | `style.css` (Designsystem mit CSS-Variablen), `animations.css` |
| `js/main.js` | Navigation, Dropdown, Einblend-Animationen, Info-Banner, Status-Hinweis (alle Seiten) |
| `js/apps.js` | rendert den Anwendungskatalog mit Filter und Suche |
| `js/updates.js` | rendert den Changelog und das Status-Widget |
| `data/` | `apps.json`, `releases.json`, `status.json`, `updates.json` (alt) |
| `automation/` | n8n-Workflows: Status-Hinweis schalten, früherer Update-Feed |
| `scripts/build-releases.mjs` | erzeugt `data/releases.json` aus der GitHub-API |
| `.github/workflows/` | `deploy.yml`, `releases.yml`, `status.yml`, `release.yml`, `commitlint.yml`, siehe [Automatisierung](01000_Nutzung/01001_Automatisierung.md) |

## Seiten

- [Installation](00000_Einrichtung/00001_Installation.md)
- [Konfiguration](00000_Einrichtung/00002_Konfiguration.md)
- [Nutzung](01000_Nutzung/01002_Nutzung.md)
- [Komponenten](02000_Entwicklung/02002_Komponenten.md): JavaScript, Status-Banner, Kontaktformular mit E-Mail-Bestätigung, Katalog, Changelog, Status-Widget
- [Automatisierung](01000_Nutzung/01001_Automatisierung.md): Deployment, Release-Verlauf, Status-Hinweis, n8n
- [Debugging und Fehlersuche](02000_Entwicklung/02001_Debugging.md)
- [Releases](03000_Releases/03001_Releases.md)
- [SEO](02000_Entwicklung/02004_Seo.md)
- [Phase 5: Ausbau](02000_Entwicklung/02003_Phase5Ausbau.md)


## Fehlersuche

Fehlerbilder, Logs und Checkliste: [Debugging und Fehlersuche](02000_Entwicklung/02001_Debugging.md). Komponentenweise: [Komponenten](02000_Entwicklung/02002_Komponenten.md#debugging-und-fehlersuche), [Automatisierung](01000_Nutzung/01001_Automatisierung.md#debugging-und-fehlersuche). Zentral: [zentrale Fehlersuche](../capulus/capulus-core/00000_Hardware/00004_TroubleshootingZentral.md).
