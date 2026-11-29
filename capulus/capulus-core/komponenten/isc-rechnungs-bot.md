# isc-rechnungs-bot

HTTP-API und Kommandozeile, die im DLRG ISC (`https://dlrg.net`, App „Seminar“) für freigegebene Seminare Rechnungen auslöst, Zahlungserinnerungen und Mahnungen verschickt. Steuert headless Chromium mit Playwright. n8n ruft den Dienst auf, im n8n-Pod läuft kein Browser.

Vollständige Doku (Fachregeln, Schutzmechanismen, API, Secrets, Deployment, n8n-Workflow, Troubleshooting, Risiken): [capulus-core/3-apps-workloads/300y0-isc-rechnungs-bot.md](../3-apps-workloads/300y0-isc-rechnungs-bot.md).

## Aufbau

| Pfad | Inhalt |
|---|---|
| `src/basis.ts` | Einzige Stelle, an der Login, Session, Helfer, Logger, Mutex, Auth und Fehlerklassen aus `../isc-news-bot/src` importiert werden |
| `src/domain.ts` | Entscheidungslogik ohne Browser: aus Stand und Datum wird eine Aktion |
| `src/runner.ts` | Lauf-Orchestrierung: lesen, planen, ausführen, nachprüfen, Zahlungsziel zurücksetzen |
| `src/isc/` | ISC-Schritte: Selektoren, Lesen (Liste, Details, Rechnungsliste), Schreiben (Zahlungsziel, Rechnung, Status) |
| `src/freigabe.ts` | Allowlist `SEMINAR_IDS`, geprüft vor jedem Zugriff |
| `src/parse.ts`, `src/datum.ts` | Parser für Tabellen und Datumsfunktionen (Europe/Berlin) |
| `src/server.ts`, `src/main.ts` | HTTP-API (`POST /lauf`) und Start |
| `scripts/lauf.ts` | Lauf von der Kommandozeile (`npm run lauf`), Dry-Run als Standard |
| `test/unit/` | Unit-Tests: Entscheidungslogik, Datum, Parser, Konfiguration, Allowlist, Validierung |
| `test/e2e/` | Playwright-Tests gegen den lokalen Mock-ISC (`test/fixtures/mock-isc.ts`), kein Zugriff auf das echte ISC |
| `templates/` | Helm-Chart: Deployment, Service, ConfigMap, SealedSecret, NetworkPolicies |
| `Dockerfile` | Zweistufig auf `mcr.microsoft.com/playwright`, Build-Kontext `argocd/apps/tech`, läuft als uid 1000 |

## Entwicklung

```bash
npm ci
npx playwright install chromium
npm test
```

`npm test` führt Typecheck, Unit-Tests und Mock-Tests aus. Der Dienst lädt keine Konfiguration aus Dateien, alles kommt aus Umgebungsvariablen (Liste in der Doku). Er kompiliert die Quellen des `isc-news-bot` mit, die CI braucht dafür kein `node_modules` im Ordner des News-Bots.

## Fehlersuche

Betrieb, Meldungen und Fehlerbilder: [isc-rechnungs-bot (App)](../3-apps-workloads/300y0-isc-rechnungs-bot.md#troubleshooting). Lokal: `cd argocd/apps/tech/isc-rechnungs-bot && npm ci && npm test` (siehe [Nutzung](../nutzung.md#lokale-prüfungen-vor-dem-commit)).
