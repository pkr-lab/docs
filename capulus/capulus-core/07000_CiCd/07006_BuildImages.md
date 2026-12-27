# Build Workload Images — automatisierte Custom-Image-Builds

[`.github/workflows/build-images.yml`](https://github.com/pkr-lab/capulus-core/blob/main/.github/workflows/build-images.yml)
baut und pusht die selbst gebauten Workload-Images —
[`carplay-api`](https://github.com/pkr-lab/capulus-core/tree/main/argocd/apps/tech/carplay-api), [`ticket-gate`](https://github.com/pkr-lab/capulus-core/tree/main/argocd/apps/tech/ticket-gate), [`isc-news-bot`](https://github.com/pkr-lab/capulus-core/tree/main/argocd/apps/tech/isc-news-bot), [`isc-rechnungs-bot`](https://github.com/pkr-lab/capulus-core/tree/main/argocd/apps/tech/isc-rechnungs-bot), [`isc-abzeichen-bot`](https://github.com/pkr-lab/capulus-core/tree/main/argocd/apps/tech/isc-abzeichen-bot), [`isc-anwesenheit-bot`](https://github.com/pkr-lab/capulus-core/tree/main/argocd/apps/tech/isc-anwesenheit-bot),
[`alert-caller`](https://github.com/pkr-lab/capulus-core/tree/main/argocd/apps/tech/alert-caller) (nur `Dockerfile`, das Skript kommt per ConfigMap) und [`n8n`](https://github.com/pkr-lab/capulus-core/tree/main/argocd/apps/tech/n8n) (dessen `image/Dockerfile`) —
Die ISC-Bots bauen mit der Repo-Wurzel als Kontext und lösen auch bei Änderungen an `libs/isc-common/` aus ([gemeinsame Basis](../02000_Tech/02100_Isc/02109_GemeinsameBasis/index.md)). Alle werden
automatisch nach GHCR, sobald der jeweilige Build-Kontext auf `main`
geändert wird. Vorher musste dafür manuell ein Kaniko-Build in Argo Workflows
angestoßen werden, das bei jeder Code-Änderung leicht vergessen wurde; dieser
Weg ist entfernt.

---

## Was der Workflow tut

| Trigger | Bedingung |
|---|---|
| `push` auf `main` | Pfad-Filter pro App (`Dockerfile`, Source-Verzeichnis, `.dockerignore`) — siehe `on.push.paths` im Workflow. Die Liste wird nur dort gepflegt, `pull_request` übernimmt sie per YAML-Anker |
| `pull_request` gegen `main` | **Probebuild ohne Push**: dieselben Pfad-Filter und dasselbe Gate pro App, aber `push: false` und kein GHCR-Login. Ein kaputtes Dockerfile oder ein Go-Fehler fällt so vor dem Merge auf. Kein Pflicht-Check (siehe [07008_BranchSchutzMain](07008_BranchSchutzMain.md)); die Go-Module prüft zusätzlich der Pflicht-Job `go-check` in [07007_CiLint](07007_CiLint.md). |
| `workflow_dispatch` | Manuell über GitHub → Actions → "Build Workload Images" → "Run workflow", App wählbar (`all` oder einzeln) — für einen Rebuild ohne Datei-Änderung, z. B. um ein neues Base-Image einzufangen |

Ein Matrix-Job pro App:

1. **Gate-Schritt** prüft per `git diff` gegen `github.event.before`, ob
   sich *dieser* App-Pfad im Push tatsächlich geändert hat — der
   `on.push.paths`-Filter oben entscheidet nur, ob der Workflow überhaupt
   läuft, nicht welche der drei Matrix-Apps betroffen ist. Ohne dieses
   Gate würde z. B. eine reine `pacman`-Änderung auch `carplay-api` und
   `n8n` unnötig neu bauen.
2. **Tag** = `sha-<kurzer-commit-sha>` (z. B. `sha-a1b2c3d`) — bewusst pro
   Commit eindeutig statt eines wiederverwendeten Tags wie dem alten
   `v1`/`v2`-Schema.
3. **Build + Push** via `docker/build-push-action` nach
   `ghcr.io/pkr-lab/<app>` (bzw. `n8n-custom` für n8n), Auth über den
   Standard-`GITHUB_TOKEN` (Job-Permission `packages: write`) — kein PAT,
   kein Sealed-Secret nötig, anders als beim Kaniko-Weg.
4. **Job-Summary** listet den gepushten `repository:tag`-String.
5. **Bump-PR:** bei Push auf `main` und `workflow_dispatch` öffnet der Lauf einen PR, der `image.tag` in der
   `values.yaml` der App (`argocd/apps/tech/<app>/values.yaml`) auf den neuen Tag setzt (Branch
   `bump/<app>-image`, Label `image-bump`, Werkzeug [`scripts/bump-image-tag.py`](https://github.com/pkr-lab/capulus-core/blob/main/scripts/bump-image-tag.py):
   ändert nur die eine Zeile, Kommentare bleiben). Es ist ein PR, kein Commit: er läuft durch die Pflicht-Checks
   ([07008_BranchSchutzMain](07008_BranchSchutzMain.md)), der Merge ist der Rollout. Er braucht ein PAT (`PROMOTE_TOKEN`,
   ersatzweise `RENOVATE_TOKEN`), weil PRs mit dem Standard-Token keine CI auslösen; ohne PAT bleibt es beim
   Hinweis im Summary. Steht der Tag schon richtig, passiert nichts; ein offener PR wird aktualisiert.

## Basis-Image playwright-chromium

[`images/playwright-chromium/Dockerfile`](https://github.com/pkr-lab/capulus-core/blob/main/images/playwright-chromium/Dockerfile) ist das gemeinsame Basis-Image für die ISC-Bots: Ubuntu 24.04, Node und nur Chromium (inkl. Headless-Shell und ffmpeg), ohne Firefox und WebKit. Gebaut wird es von [`build-base-images.yml`](https://github.com/pkr-lab/capulus-core/blob/main/.github/workflows/build-base-images.yml).

| Punkt | Wert |
|---|---|
| Image | `ghcr.io/pkr-lab/playwright-chromium:<Playwright-Version>-sha-<commit>` |
| Trigger | Änderungen an `images/playwright-chromium/` oder am Workflow; PR baut ohne Push; manuell per `workflow_dispatch` |
| Versionen | `ARG PLAYWRIGHT_VERSION` muss zur npm-Version von `playwright` in den Bots passen (Renovate-Regex in `renovate.json`) |
| Bump-PR | keiner, den Tag zeigt das Job-Summary |

Alle acht ISC-Bots bauen in beiden `FROM`-Zeilen auf diesem Image, mit Tag und Digest. Am Ende prüft jedes Bot-Dockerfile, ob der Chromium-Build zur npm-Version von `playwright` vorhanden ist, und bricht sonst den Build ab.

Neue Playwright-Version:

1. `ARG PLAYWRIGHT_VERSION` im Basis-Image anheben, nach `main` mergen und Tag samt Digest aus dem Lauf von `build-base-images.yml` nehmen.
2. In den acht Bot-Dockerfiles beide `FROM`-Zeilen und in deren `package.json`/`package-lock.json` die Version von `playwright` gemeinsam anheben.

Testbau vom 2026-12-25: 567 MB komprimiert statt 1002 MB je Bot-Image (gemessen am Basis-Image), alle sieben Bots gebaut, ihre Unit- und E2E-Tests ohne Fehler, Chromium-Start mit schreibgeschütztem Dateisystem als uid 1000 erfolgreich.

---

## Chronik: pacman-Build rot vom 2026-09-03 bis 2026-09-19

Ein Renovate-Merge (`geoip2-golang` v1 → v2) beschädigte am 2026-09-03 pacmans
`go.mod` (die v1-Zeile wurde überschrieben, der Code importiert weiter den v1-Pfad).
Der Push-Build lief drei Minuten später rot (`no required module provides package
github.com/oschwald/geoip2-golang`), aber nach dem Merge und ohne Benachrichtigung;
das laufende Image `v8` war nicht betroffen. Beim nächsten Lauf, der pacman baute
(2026-09-19), fiel es auf. Behoben durch Zurücksetzen auf `geoip2-golang v1.13.0`
und Entfernen der ungenutzten v2-Zeile; der Probebuild auf PRs und der Job `go-check`
verhindern eine Wiederholung. Am selben Tag waren Läufe zusätzlich rot, weil der
Layout-Umzug (`workloads/` → `tech/`) die Pfade im Workflow überholt hatte
(`path "argocd/apps/workloads/pacman" not found` (alter Pfad, heute `argocd/apps/tech/pacman`)), behoben mit dem Umzug selbst.

## Was der Workflow NICHT tut

- **Kein Direkt-Commit.** `image.tag` wird nie auf `main` geschrieben, sondern nur über den
  Bump-PR (oben); der Merge bleibt bei dir.
- **Kein Deploy.** Erst der Merge des Bump-PR lässt ArgoCD den neuen Stand ausrollen,
  siehe [04002_Argocd.md](../04000_Plattform/04002_Argocd.md).
- **Kein Rebuild bei reinen `values.yaml`-Änderungen** — die Pfad-Filter
  greifen nur auf `Dockerfile`/Source-Verzeichnisse, nicht auf
  `values.yaml` selbst (sonst würde der manuelle Tag-Commit aus dem
  vorigen Punkt einen neuen, unnötigen Build auslösen).

---

## Ablauf nach einer Code-Änderung

1. Dockerfile/Source unter `argocd/apps/tech/<app>/` ändern, committen,
   nach `main` pushen.
2. GitHub → Actions → "Build Workload Images" abwarten (baut nur die App(s),
   deren Pfad sich geändert hat), Job-Summary öffnen → gepushten Tag
   kopieren.
3. Den automatisch geöffneten **Bump-PR** prüfen und mergen (er setzt `image.tag` in
   `argocd/apps/tech/<app>/values.yaml`; ohne PAT den Tag von Hand eintragen).
4. ArgoCD synct wie gewohnt (siehe [04002_Argocd.md](../04000_Plattform/04002_Argocd.md)).

## GHCR-Package-Sichtbarkeit

Frisch gepushte GHCR-Packages sind standardmäßig **privat** — ohne
`imagePullSecrets` scheitert der Pod dann mit `ImagePullBackOff`. Gleiche
Falle/Lösung wie früher beim Kaniko-Weg, siehe
[pacman/README.md](../02000_Tech/02a00_Entfernt/02a01_Pacman/00001_Komponente.md#image-bauen).

## Verhältnis zu Kaniko

Das frühere Argo-WorkflowTemplate `kaniko-build-push` ist entfernt (2026-10-18). Für Ad-hoc-Builds anderer Images nutzt man `docker build` und `docker push` lokal oder ergänzt die Matrix in `build-images.yml`.

---

## Fehlersuche

Logs: GitHub → Actions → „Build Workload Images“ → Job `build <app>`. Details zu allen Workflows: [0700b_SkripteUndWorkflowsReferenz](0700b_SkripteUndWorkflowsReferenz.md#workflows).

| Symptom | Ursache | Lösung |
|---|---|---|
| Workflow läuft nach einer Änderung nicht | Pfadfilter: die Änderung liegt außerhalb der gelisteten Pfade | Pfade im Workflow prüfen, sonst manuell starten (`Build Workload Images`, App wählen) |
| Build schlägt bei `go build`/`npm ci` fehl | Quellcode oder Abhängigkeiten | lokal nachstellen ([Nutzung: Lokale Prüfungen](../0b000_Projekt/0b004_Nutzung.md#lokale-prüfungen-vor-dem-commit)) |
| Push nach `ghcr.io/pkr-lab` scheitert (`denied`) | Paketrechte, `GITHUB_TOKEN` ohne `packages: write` | Berechtigungen des Workflows und Paket-Sichtbarkeit prüfen |
| Bump-PR wird nicht erstellt | `RENOVATE_TOKEN` fehlt oder abgelaufen (PRs mit `GITHUB_TOKEN` lösen keine CI aus) | Secret prüfen ([Token-Register](https://github.com/pkr-lab/capulus-core/blob/main/ops/token-register.yaml)) |
| `bump-image-tag.py: erwartet genau ein image.tag` | `values.yaml` hat keinen oder mehrere `image.tag` | Chart anpassen |
| `unveraendert` im Log | Tag stimmt schon (Exit 3) | kein Fehler |
| Pod bleibt auf dem alten Image | Bump-PR nicht gemergt oder ArgoCD noch nicht synchron | PR prüfen, [ArgoCD](../04000_Plattform/04002_Argocd.md#fehlersuche) |
| Pod `ImagePullBackOff` nach dem Bump | Tag existiert nicht (Build noch nicht fertig) oder Image privat | Tag in der Registry prüfen |

Allgemeine Fehlersuche: [zentrale Fehlersuche](../00000_Hardware/00004_TroubleshootingZentral.md).
