# isc-rechnungs-bot

HTTP-API und Kommandozeile, die im DLRG ISC (`https://dlrg.net`, App „Seminar“) offene Rechnungen kommender Seminare meldet (`dry`) oder anlegt (`active`). Steuert headless Chromium mit Playwright. n8n ruft den Dienst auf, im n8n-Pod läuft kein Browser.

Vollständige Doku (Fachregeln, Schutzmechanismen, API, Secrets, Deployment, n8n-Workflow, Troubleshooting, Risiken): [capulus-core/02000_Tech/02100_Isc/02105_IscRechnungsBot/index.md](index.md).

## Aufbau

| Pfad | Inhalt |
|---|---|
| `src/basis.ts` | Einzige Stelle, an der Login, Session, Helfer, Logger, Mutex, Auth und Fehlerklassen aus `../isc-news-bot/src` importiert werden |
| `src/domain.ts` | Entscheidungslogik ohne Browser: aus Stand und Datum wird eine Aktion |
| `src/runner.ts` | Lauf über alle Seminare im Zeitfenster |
| `src/seminare.ts` | Auswahl der Seminare (14 bis 400 Tage) |
| `src/nurlesen.ts` | Sperre aller schreibenden Browser-Anfragen im Modus `dry` |
| `src/isc/` | Selektoren, Lesen (Seminarliste, Teilnehmer, Gebühr) und Schreiben (Zahlungsziel, Rechnung, Status) |
| `src/parse.ts`, `src/datum.ts` | Parser und Datumsfunktionen (Europe/Berlin) |
| `src/server.ts`, `src/main.ts` | HTTP-API (`POST /lauf`) und Start |
| `scripts/lauf.ts` | Lauf von der Kommandozeile (`npm run lauf`), Dry-Run als Standard |
| `test/unit/` | Unit-Tests: Entscheidungslogik, Zeitfenster, Datum, Parser, Konfiguration, Validierung |
| `test/e2e/` | Playwright-Tests gegen den lokalen Mock-ISC (`test/fixtures/mock-isc.ts`), kein Zugriff auf das echte ISC |
| `templates/` | Helm-Chart: Deployment, Service, ConfigMap, SealedSecret, NetworkPolicies |
| `Dockerfile` | Zweistufig auf [`playwright-chromium`](../../../07000_CiCd/07006_BuildImages.md#basis-image-playwright-chromium), Build-Kontext `argocd/apps/tech`, läuft als uid 1000 |

## Entwicklung

```bash
npm ci
npx playwright install chromium
npm test
```

`npm test` führt Typecheck, Unit-Tests und Mock-Tests aus. Der Dienst lädt keine Konfiguration aus Dateien, alles kommt aus Umgebungsvariablen (Liste in der Doku). Er kompiliert die Quellen des `isc-news-bot` mit, die CI braucht dafür kein `node_modules` im Ordner des News-Bots.

## Fehlersuche

Betrieb, Meldungen und Fehlerbilder: [isc-rechnungs-bot (App)](index.md#troubleshooting). Lokal: `cd argocd/apps/tech/isc-rechnungs-bot && npm ci && npm test` (siehe [Nutzung](../../../0b000_Projekt/0b004_Nutzung.md#lokale-prüfungen-vor-dem-commit)).
