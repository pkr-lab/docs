# isc-abzeichen-bot

HTTP-API, die aus der Urkunden-App des DLRG ISC die an einem Tag abgenommenen Abzeichen liest. Steuert headless Chromium mit Playwright. n8n ruft den Dienst auf.

Vollständige Doku: [capulus-core/3-apps-workloads/300z0-isc-abzeichen-bot.md](../3-apps-workloads/300z0-isc-abzeichen-bot.md).

## Aufbau

| Pfad | Inhalt |
|---|---|
| `src/basis.ts` | Importe aus `../isc-news-bot/src` |
| `src/abfrage.ts` | Query-Prüfung und Filter nach Prüfungstag |
| `src/runner.ts`, `src/server.ts`, `src/main.ts` | Lauf, HTTP-API (`GET /abnahmen`), Start |
| `test/` | Unit- und Mock-Tests |
| `templates/` | Helm-Chart |

## Entwicklung

```bash
npm ci
npx playwright install chromium
npm test
```

## Fehlersuche

[isc-abzeichen-bot (App)](../3-apps-workloads/300z0-isc-abzeichen-bot.md#troubleshooting).
