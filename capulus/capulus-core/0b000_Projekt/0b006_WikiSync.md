# Wiki-Sync (wiki-docs-sync)

Der Wiki-Sync spiegelt dieses Docs-Repo (`pkr-lab/docs`) nach Wiki.js im PROD-Cluster. Er läuft als CronJob alle 15 Minuten. Der Code liegt im Repo [capulus-wiki-sync](https://github.com/pkr-lab/capulus-wiki-sync), das Helm-Chart in [capulus-core](https://github.com/pkr-lab/capulus-core/tree/main/argocd/apps/prod/wiki-docs-sync).

---

## Überblick

```mermaid
flowchart LR
  docs["pkr-lab/docs (GitHub)"] -->|"1 Aufruf: Tarball"| job["CronJob wiki-docs-sync<br/>Image ghcr.io/pkr-lab/capulus-wiki-sync"]
  job -->|"REST-API, interner Service"| wiki["Wiki.js 3 (wikijs-Namespace)"]
  sec1["SealedSecret github-api-token"] -.-> job
  sec2["SealedSecret wiki-docs-sync-wikijs-token"] -.-> job
  renovate["Renovate"] -->|"Image-Tag"| chart["Chart wiki-docs-sync (capulus-core)"]
  release["Release capulus-wiki-sync vX.Y.Z"] -->|"baut Image"| job
```

| Frage | Antwort |
|---|---|
| Quelle | GitHub-Repo `pkr-lab/docs`, Branch `main`, geladen als Tarball über die GitHub-API (ein API-Aufruf pro Lauf) |
| Ziel | Wiki.js 3 im Namespace `wikijs` (REST-API unter `/_api`), Locale `en`, Pfad-Präfix `docs` |
| Auslöser | CronJob `*/15 * * * *` (Zeitzone Europe/Berlin), `concurrencyPolicy: Forbid` |
| Authentifizierung | GitHub-Token aus dem SealedSecret `github-api-token` (optional, hebt das Rate-Limit), Wiki.js-API-Key aus `wiki-docs-sync-wikijs-token` |
| Zustand | keiner im Cluster; GitHub ist bei jedem Lauf die einzige Quelle der Wahrheit |

---

## Was der Sync mit den Seiten macht

- **Seitenbaum:** Jede `*.md`-Datei wird zu einer Wiki-Seite, deren Pfad der Ordnerstruktur folgt: `capulus-core/02000_Tech/02800_Geraete/02802_CarplayApi/index.md` wird zu `/en/docs/capulus-core/02000_Tech/02004_CarplayApi`. Seitennamen sind damit über den Pfad eindeutig, ohne Präfixe wie `capulus-core--installation`.
- **Startseiten:** Eine `index.md` ersetzt ihren Ordner (`capulus-core/index.md` → `/en/docs/capulus-core`), die `README.md` im Repo-Root wird die Startseite `/en/docs`.
- **Übersichtsseiten:** Für jeden Ordner ohne `index.md` erzeugt der Sync eine Seite mit Links auf Unterordner und Seiten. Diese Seiten ersetzen die `_Sidebar.md` und `Home.md` des GitHub-Wikis. In Wiki.js unter Administration → Navigation den Modus „Site Tree“ wählen, dann zeigt die Seitenleiste denselben Baum.
- **Titel:** erste `# `-Überschrift; bei Dateinamen mit fünfstelliger Hex-ID (`a0000-…`) wird die ID vorangestellt (`04001_UbuntuServerInstall - Ubuntu-Server-Installation`).
- **Links:** Relative Links werden auf Wiki-Pfade umgeschrieben (`/en/docs/…`, Anker bleiben erhalten). Bilder und Dateien, die nicht im Wiki liegen, zeigen auf `raw.githubusercontent.com` bzw. `github.com/…/blob/main/…`. Links in Code-Blöcken und Inline-Code bleiben unverändert.
- **Beschreibung:** Jede Seite trägt „Quelle: pkr-lab/docs/<Pfad>“, damit man im Wiki sieht, wo man sie ändert. Änderungen im Wiki werden beim nächsten Lauf überschrieben.
- **Ausgeschlossen:** `.github/**`, `scripts/**`, `CLAUDE.md`, `LICENSE`, `CHANGELOG.md` und `capulus/capulus-core/0c000_Archiv/**` (Variable `EXCLUDE`).

---

## Idempotenz und Löschen

- Der Sync liest jede vorhandene Seite und schreibt sie nur, wenn Inhalt, Titel oder Beschreibung abweichen. Ein Lauf ohne Änderung im Repo ändert nichts und erzeugt keine neuen Wiki.js-Versionen.
- Seiten unter dem Präfix, zu denen es keine Quelle mehr gibt, werden gelöscht. Das gilt für **alle** Seiten unter `docs/`, auch wenn jemand sie im Wiki von Hand angelegt hat.
- Schutz: Liefert die Quelle weniger als `MIN_PAGES` (20) Seiten oder schlägt das Laden fehl, bricht der Lauf ab und ändert nichts, ebenso bei einem defekten Archiv. Gleichnamige Zielpfade zweier Quelldateien führen ebenfalls zum Abbruch.
- Schlägt eine Seite fehl, laufen die übrigen weiter; der Job endet dann mit Exit-Code 1 und erscheint als fehlgeschlagen.

---

## Rendern und Wiederholungen

- **Render-Budget:** Wiki.js 3 rendert Seiten in einer Warteschlange und begrenzt die Zahl der Aufträge. Ein Lauf reiht höchstens `RENDER_BATCH` (8) Render-Aufträge ein. Geänderte Seiten über dem Budget werden zurückgestellt (`zurückgestellt=N` im Log) und im nächsten Lauf geschrieben, neue Seiten werden immer angelegt.
- **Nachrendern:** Seiten ohne gerenderten Inhalt werden erneut eingereiht, solange Budget frei ist.
- **HTTP 429:** gilt als Render-Limit, nicht als Fehler. Der Lauf reiht nichts mehr ein und meldet `[WARN] Render-Limit erreicht`; die Seite folgt im nächsten Lauf.
- **Wiederholungen:** GET, PATCH und DELETE werden bei HTTP 5xx, Verbindungsfehlern, Abbrüchen und ungültiger Antwort bis zu zweimal wiederholt (2 s und 4 s Pause), POST nie; der nächste Lauf holt das nach. HTTP 4xx (außer 429) wird nicht wiederholt.
- **Site-ID:** Ohne `WIKIJS_SITE_ID` ermittelt der Sync die Site über `/_api/bootstrap`.

---

## Konfiguration

Alle Werte stehen in `argocd/apps/prod/wiki-docs-sync/values.yaml` und kommen als Umgebungsvariablen im Container an.

| Wert in `values.yaml` | Variable | Standard | Bedeutung |
|---|---|---|---|
| `image.repository`, `image.tag` | – | `ghcr.io/pkr-lab/capulus-wiki-sync`, `vX.Y.Z` | Image; der Tag wird von Renovate angehoben |
| `github.owner`, `repo`, `branch` | `GITHUB_OWNER`, `GITHUB_REPO`, `GITHUB_BRANCH` | `pkr-lab`, `docs`, `main` | Quelle |
| `github.exclude` | `EXCLUDE` | siehe oben | Glob-Muster (kommagetrennt) |
| `github.tokenSecretName`, `tokenSecretKey` | `GITHUB_TOKEN` | `github-api-token`, `token` | GitHub-Token; leer = anonym |
| `wikijs.url` | `WIKIJS_API_URL` | `http://wikijs.wikijs.svc.cluster.local` | interner Service, nicht die öffentliche URL |
| `wikijs.locale` | `WIKIJS_LOCALE` | `en` | Locale; gehört **nicht** in den Pfad, Wiki.js setzt es selbst davor |
| `wikijs.pathPrefix` | `WIKIJS_PATH_PREFIX` | `docs` | Wurzel der gespiegelten Seiten |
| `wikijs.legacyPrefixes` | `WIKIJS_LEGACY_PREFIXES` | leer | Zusätzliche Präfixe zum Aufräumen; gelöscht werden nur Seiten ohne aktuelle Quelle (siehe Umstellung) |
| `wikijs.dryRun` | `DRY_RUN` | `false` | `true` = nur protokollieren, nichts ändern; vor größeren Änderungen an Quelle oder Präfix einschalten |
| `wikijs.minPages` | `MIN_PAGES` | `20` | Mindestzahl an Seiten, sonst Abbruch |
| `wikijs.tokenSecretName`, `tokenSecretKey` | `WIKIJS_API_TOKEN` | `wiki-docs-sync-wikijs-token`, `token` | Wiki.js-API-Key |
| – | `WIKIJS_SITE_ID` | leer | Site-ID in Wiki.js 3; leer = über `/_api/bootstrap` ermitteln |
| – | `RENDER_BATCH` | `8` | Render-Aufträge pro Lauf, mindestens 1 |

Ungültige Zahlen in `MIN_PAGES` oder `RENDER_BATCH` und fehlende Pflichtvariablen (`WIKIJS_API_URL`, `WIKIJS_API_TOKEN`) beenden den Container mit Exit-Code 2.

Der GitHub-Token braucht für das öffentliche Docs-Repo nur Lesezugriff auf öffentliche Repos. Wird das Docs-Repo privat, braucht er Leserecht auf `pkr-lab/docs`.

---

## Releases und Image

`capulus-wiki-sync` wird mit semantic-release versioniert (zentraler Workflow, [github-workflows](../../../github-workflows/index.md)). Jedes Release baut das Image `ghcr.io/pkr-lab/capulus-wiki-sync:vX.Y.Z` auf `python:3.15-slim`; es enthält nur das Paket `wikisync/` und nutzt nur die Standardbibliothek. Renovate öffnet in capulus-core einen PR, der `image.tag` anhebt (Regel in `renovate.json`). Das Image enthält keine Zugangsdaten und kann öffentlich sein, dann braucht der Namespace kein Pull-Secret (`imagePullSecrets` in den Values).

---

## Entwicklung und CI

| Prüfung | Befehl | Inhalt |
|---|---|---|
| `unittest` | `python3 -m unittest discover -s . -t .` | Tests für Konfiguration, Quelle, Rendern, Abgleich und den REST-Client (`tests/test_wikijs.py`, mit gemocktem `urlopen`, ohne Netz) |
| `ruff und mypy` | `python3 -m pip install -r requirements-dev.txt && ruff check . && mypy` | Regeln in `pyproject.toml` (ruff `E`, `F`, `I`, `UP`, `B`; `mypy --strict` für `wikisync/`) |
| `docker build` | `docker build -t capulus-wiki-sync:ci . && docker run --rm capulus-wiki-sync:ci` | Aufruf ohne Konfiguration muss mit Exit-Code 2 enden |
| gitleaks | – | Secret-Scan der Historie |

- Die CI testet mit derselben Python-Version wie das Image (3.15). Bei einem Versionswechsel `python-version` in `ci.yml` und das Basis-Image im `Dockerfile` gemeinsam anheben.
- `requirements-dev.txt` pinnt ruff und mypy. Renovate reicht deren Updates als `ci(deps):` ein, damit sie kein Release des Images auslösen.
- Der Abgleich spricht den Client über das Protocol `WikiApi` an. `tests/helpers.py` enthält mit `FakeClient` eine Wiki.js-Attrappe im Speicher, mit der die Tests den ganzen Lauf prüfen.
- Lokaler Hook: `git config core.hooksPath .githooks` (Kopie des zentralen `commit-msg`-Hooks).

---

## Umstellung vom alten Sync (durchgeführt am 2026-10-18)

Der alte Sync las `capulus-core/docs` (eine Ebene tief) und schrieb nach `Github/capulus-core/docs/…` samt Seite `Github/capulus-core/ReadMe`. Die Umstellung lief so, und derselbe Ablauf eignet sich für einen Wechsel des Präfixes:

1. Image `capulus-wiki-sync` veröffentlichen, Paket öffentlich stellen.
2. Chart mit `dryRun: true` mergen. Das Log des ersten Jobs zeigte `neu=274 gelöscht=0 Fehler=0`.
3. `dryRun: false` setzen. Der erste echte Lauf legte alle 274 Seiten an, der zweite meldete `unverändert=274`.
4. Einmalig `wikijs.legacyPrefixes: ["Github/capulus-core"]` setzen: Der nächste Lauf löschte die 145 alten Seiten, danach wurde der Wert wieder geleert.
5. `docs/` und die Komponenten-READMEs aus capulus-core entfernen.

Das Log eines Laufs liest man ohne Zugriff auf den PROD-Cluster über den ArgoCD-Hub: `argocd app logs prod-wiki-docs-sync --core --kind Job --name wiki-docs-sync-<Minuten seit Epoche des Slots>`. Offen bleibt in Wiki.js die Navigation: Administration → Navigation → „Site Tree“.

Die URLs der Seiten haben sich geändert. Verweise auf alte Wiki-Seiten müssen angepasst werden.

---

## Fehlersuche

| Symptom | Ursache und Abhilfe |
|---|---|
| Job endet mit `Quelle nicht verwendbar` | GitHub nicht erreichbar oder Rate-Limit; Token im Secret `github-api-token` prüfen |
| `Nur N Seiten, mindestens 20 erwartet` | Quelle leer oder Branch falsch; nichts wurde geändert |
| `zurückgestellt=N` bleibt über mehrere Läufe hoch | Mehr Änderungen als `RENDER_BATCH` pro Lauf; abwarten oder `RENDER_BATCH` erhöhen |
| `Site-ID nicht ermittelbar, WIKIJS_SITE_ID setzen` | `/_api/bootstrap` liefert keine Site; die ID in Wiki.js nachsehen und als `WIKIJS_SITE_ID` setzen |
| `HTTP 403 … error code 1010` | `wikijs.url` zeigt auf die öffentliche Cloudflare-URL; den internen Service verwenden |
| `API Key invalid` oder `API disabled` im Wechsel | Wiki.js läuft mit mehr als einem Pod; `maxReplicas` bleibt 1 (siehe [09005_HelmChartsProd](../09000_Hintergruende/09005_HelmChartsProd.md#wikijs-und-wiki-docs-sync)) |
| Verweise auf Überschriften im Wiki führen ins Leere | Wiki.js bildet Anker anders als GitHub (z. B. bei Umlauten); der Sync lässt Anker unverändert |
| Mermaid-Diagramme erscheinen als Code | In Wiki.js unter Administration → Rendering → Markdown „Mermaid“ aktivieren |
| Bilder fehlen | Das Docs-Repo ist privat; Bilder werden über `raw.githubusercontent.com` geladen und brauchen ein öffentliches Repo |
