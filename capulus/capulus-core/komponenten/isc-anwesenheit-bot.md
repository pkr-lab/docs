# isc-anwesenheit-bot

HTTP-API, die im Training-Bereich des DLRG ISC zählt, wie oft die Person hinter einer DLRG-Manager-ID in den letzten Tagen anwesend war. Steuert headless Chromium mit Playwright. n8n ruft den Dienst auf.

Vollständige Doku: [capulus-core/3-apps-workloads/300z1-isc-anwesenheit-bot.md](../3-apps-workloads/300z1-isc-anwesenheit-bot.md).

## Aufbau

| Pfad | Inhalt |
|---|---|
| `src/basis.ts` | Importe aus `../isc-news-bot/src` |
| `src/abfrage.ts` | Prüfung des Bodys (Manager-IDs, Zeitraum) |
| `src/training.ts` | Ansicht herstellen (Gruppe, Filter, Spalten), Teilnehmerliste und Anwesenheiten über `dlrg_DoPost` |
| `src/auswertung.ts` | Person hinter der Nummer finden, Tage mit Anwesenheit zählen |
| `src/runner.ts`, `src/server.ts`, `src/main.ts` | Lauf, HTTP-API (`POST /anwesenheiten`), Start |
| `test/` | Unit- und Mock-Tests |
| `templates/` | Helm-Chart |

## Entwicklung

```bash
npm ci
npx playwright install chromium
npm test
```

## Fehlersuche

[isc-anwesenheit-bot (App)](../3-apps-workloads/300z1-isc-anwesenheit-bot.md#troubleshooting).
