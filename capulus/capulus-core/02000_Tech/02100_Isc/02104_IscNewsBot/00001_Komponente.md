# isc-news-bot

HTTP-API, die News inkl. Bildern im DLRG ISC (`https://dlrg.net`, App „News“) anlegt. Steuert headless Chromium mit Playwright. n8n ruft den Dienst auf, im n8n-Pod läuft kein Browser.

Vollständige Doku (Ablauf, API, Secrets, Deployment, n8n-Workflow, Troubleshooting, Risiken): [capulus-core/02000_Tech/02100_Isc/02104_IscNewsBot/index.md](index.md).

## Aufbau

| Pfad | Inhalt |
|---|---|
| `src/` | Dienst: HTTP-API (`server.ts`), Lauf-Orchestrierung (`runner.ts`), ISC-Schritte (`isc/`), Validierung |
| `src/isc/selectors.ts` | Selektoren und URLs der News-App, Login und Gliederung aus der [gemeinsamen Basis](../02109_GemeinsameBasis/index.md) |
| `test/unit/` | Unit-Tests: Validierung, Kategorien, Datum, Timeout, Mutex, Auth, Logger |
| `test/e2e/` | Playwright-Tests gegen den lokalen Mock-ISC (`libs/isc-common/test/mock-isc.ts`), kein Zugriff auf das echte ISC |
| `scripts/smoke.ts` | Dry-Run gegen das echte ISC mit lokalen Zugangsdaten (`npm run smoke`) |
| `templates/` | Helm-Chart: ConfigMap und SealedSecret, der Rest kommt aus `libs/isc-chart` |
| `Dockerfile` | Zweistufig auf [`playwright-chromium`](../../../07000_CiCd/07006_BuildImages.md#basis-image-playwright-chromium), läuft als uid 1000 |

## Entwicklung

```bash
npm ci
npx playwright install chromium
npm test
```

`npm test` führt Typecheck, Unit-Tests und Mock-Tests aus. Der Dienst lädt keine Konfiguration aus Dateien, alles kommt aus Umgebungsvariablen (Liste in der Doku).


## Fehlersuche

Betrieb, Meldungen und Fehlerbilder: [isc-news-bot (App)](index.md#troubleshooting), [ISC-Abzeichen-Bot](../02101_IscAbzeichenBot/index.md#troubleshooting). Lokal: `cd argocd/apps/tech/isc-news-bot && npm ci && npm test` (siehe [Nutzung](../../../0b000_Projekt/0b004_Nutzung.md#lokale-prüfungen-vor-dem-commit)).
