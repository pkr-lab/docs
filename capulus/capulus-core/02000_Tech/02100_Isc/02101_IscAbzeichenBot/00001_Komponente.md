# isc-abzeichen-bot

HTTP-API, die aus der Urkunden-App des DLRG ISC die an einem Tag abgenommenen Abzeichen liest. Steuert headless Chromium mit Playwright. n8n ruft den Dienst auf.

Vollständige Doku: [capulus-core/02000_Tech/02100_Isc/02101_IscAbzeichenBot/index.md](index.md).

## Aufbau

| Pfad | Inhalt |
|---|---|
| `src/basis.ts` | Importe aus der [gemeinsamen Basis](../02109_GemeinsameBasis/index.md) |
| `src/abfrage.ts` | Query-Prüfung und Filter nach Prüfungstag |
| `src/runner.ts`, `src/server.ts`, `src/main.ts` | Lauf, HTTP-API (`GET /abnahmen`), Start |
| `test/` | Unit- und Mock-Tests |
| `templates/` | Helm-Chart: ConfigMap und SealedSecret, der Rest kommt aus `libs/isc-chart` |

## Entwicklung

```bash
npm ci
npx playwright install chromium
npm test
```

## Fehlersuche

[isc-abzeichen-bot (App)](index.md#troubleshooting).
