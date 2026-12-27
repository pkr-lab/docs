# ISC — gemeinsame Basis der Bots

Alle acht ISC-Bots teilen sich Code und Helm-Vorlage. Ein Bot enthält nur noch seine Fachlogik, seine Konfiguration und seine `values.yaml`.

---

## Aufbau

| Pfad in capulus-core | Inhalt |
|---|---|
| `libs/isc-common/src/` | HTTP-Server und Start, Browser-Ablauf, Anmeldung, Grundkonfiguration, Fehler, Logger |
| `libs/isc-common/src/isc/` | Selektoren und Lesefunktionen, die mehrere Bots brauchen |
| `libs/isc-common/test/` | Mock-ISC und Test-Helfer |
| `libs/isc-chart/` | Helm-Library: Deployment, Service, ServiceAccount, NetworkPolicies, Namen und Labels |
| `argocd/apps/tech/isc-<name>-bot/src/basis.ts` | Einzige Importstelle für die gemeinsame Basis |

Die Basis liegt außerhalb von `argocd/apps/`, weil ArgoCD jeden Ordner dort als eigene App ausrollt. Kein Bot importiert aus einem anderen Bot.

---

## Wo wird eine ISC-Änderung nachgezogen?

| Geändert hat sich | Datei |
|---|---|
| Login, Gliederungswechsel, Logout | `libs/isc-common/src/isc/selectors.ts`, `session.ts` |
| Seminarliste, Teilnehmerliste, Teilnehmerseite, Kontaktzeilen | `libs/isc-common/src/isc/selectors.ts`, `seiten.ts`, `seminar.ts` |
| Urkunden-App | `libs/isc-common/src/isc/urkunden.ts` |
| Aufruf über `dlrg_DoPost` | `libs/isc-common/src/isc/seiten.ts` |
| Seiten, die nur ein Bot nutzt | `src/isc/` des Bots |

Danach den Mock in `libs/isc-common/test/mock-isc.ts` angleichen und die Tests aller Bots laufen lassen. Die Tests laufen gegen den Mock: Eine Änderung am echten ISC fällt erst im Betrieb auf.

---

## Fehlermeldungen

Scheitert ein Lauf, antwortet jeder Bot mit `ok: false`, `errorCode`, `step`, `error` und dem passenden HTTP-Status. n8n braucht dafür `neverError` am HTTP-Knoten, sonst geht der Body verloren.

| `errorCode` | Bedeutung |
|---|---|
| `FORM_CHANGED` | Erwartetes Element fehlt, ISC-Oberfläche geändert oder Berechtigung fehlt |
| `TIMEOUT` | Ein Schritt oder der ganze Lauf hat zu lange gedauert |
| `LOGIN_FAILED`, `LOGIN_UNEXPECTED`, `WRONG_GLIEDERUNG` | Anmeldung oder Gliederungswechsel |
| `BUSY` | Ein anderer Lauf desselben Bots ist aktiv |
| `INTERNAL` | Unerwarteter Fehler, Details nur im Log |

Teilfehler stehen in der Antwort beim betroffenen Eintrag:

| Bot | Feld |
|---|---|
| Abzeichen | `abnahmen[].detailsFehler` |
| Anwesenheit | `kontakte[].emailFehler`, `kontakte[].errorCode` |
| Auskunft | `fehler[]` mit `seminarId`, `step`, `errorCode` |
| Nachweis | `ergebnisse[].errorCode`, `step`; `ok: false`, wenn keine Anmeldung geprüft werden konnte |
| Rechnungs | `grund` am Seminar nennt den Schritt |

---

## Screenshots bei Fehlern

`config.screenshotBeiFehler` in der `values.yaml` (`SCREENSHOT_BEI_FEHLER`), Standard `"false"`. Eingeschaltet hängt an der Fehlerantwort `screenshotBase64`.

- Eingabefelder, Auswahllisten, Tabelleninhalte und Editoren werden geschwärzt. Namen in Überschriften oder freiem Text bleiben sichtbar.
- Nur zur Fehlersuche einschalten und danach wieder aus: n8n speichert die Antwort in den Ausführungsdaten.
- Der News-Bot liefert beim Anlegen einer News immer einen ungeschwärzten Screenshot, weil dort nur News-Inhalte zu sehen sind.
- n8n leitet nur den Screenshot des News-Bots weiter.

---

## Bauen und Testen

```bash
cd argocd/apps/tech/isc-<name>-bot && npm ci && npm test
```

- Jeder Bot übersetzt die Basis mit (`rootDir: "../../../.."`), die Ausgabe liegt unter `dist/argocd/apps/tech/isc-<name>-bot/`.
- Docker-Kontext ist die Repo-Wurzel, `Dockerfile.dockerignore` ist eine Allowlist:

```bash
docker build -f argocd/apps/tech/isc-<name>-bot/Dockerfile .
```

- Helm: Vor `helm template` oder `helm lint` einmal `helm dependency build argocd/apps/tech/isc-<name>-bot`. `charts/` und `Chart.lock` sind nicht eingecheckt, ArgoCD baut sie selbst.
- Ändert sich `libs/isc-common/`, testet die CI alle Bots und `build-images.yml` baut alle Images neu.

---

## Neuer ISC-Bot

1. Ordner `argocd/apps/tech/isc-<name>-bot/` mit `package.json`, `tsconfig.json`, `Dockerfile` und `Dockerfile.dockerignore` nach dem Muster eines vorhandenen Bots.
2. `src/basis.ts`, `src/config.ts` (auf `basisConfig` aufbauen), `src/runner.ts` (`imBrowser`, `anmelden`), `src/server.ts` (`createBotServer`), `src/main.ts` (`starteBot`).
3. Chart mit Abhängigkeit `isc-chart`, `templates/bot.yaml`, `configmap.yaml` und `sealedsecret.yaml`.
4. Matrix und Pfade in `build-images.yml` ergänzen.
