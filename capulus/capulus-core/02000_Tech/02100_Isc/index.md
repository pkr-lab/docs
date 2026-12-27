# ISC — Bots für das DLRG-Portal

**Was ist der ISC?** Das ISC ist das Online-Portal der DLRG (`https://dlrg.net`). Es ist in Apps gegliedert, z. B. „Personen“, „Seminar“, „News“ und die Urkunden-App für Abzeichen. Die Ortsgruppe Andernach pflegt dort Mitglieder, Seminare, Abzeichen und Meldungen. Die Mitgliederverwaltung SEWOBE (`https://mv.dlrg.net`) ist ein getrenntes System.

**Wozu die Bots?** Viele Handgriffe im ISC gibt es nicht als Schnittstelle. Die Bots erledigen sie automatisch: Teils steuern sie das Portal wie ein Mensch (RPA mit headless Chromium und Playwright), teils fragt n8n Daten ab und meldet Ergebnisse. Aufgerufen werden sie fast immer von [n8n](../02700_Automatisierung/02701_N8n/index.md). Ein Bot-Dienst hat keinen Ingress und ist nur cluster-intern erreichbar.

---

## Einträge

| Eintrag | Inhalt |
|---|---|
| [02101_IscAbzeichenBot](02101_IscAbzeichenBot/index.md) | ISC-Abzeichen-Bot — donnerstags abgenommene Abzeichen melden |
| [02102_IscAnwesenheitBot](02102_IscAnwesenheitBot/index.md) | ISC-Anwesenheit-Bot — Erinnerung an die Mitgliedschaft, Ausbildungsstunden je Jahr |
| [02103_IscManagerBot](02103_IscManagerBot/index.md) | ISC-Manager-Bot — Person aus SEWOBE ins ISC übertragen (RPA) |
| [02104_IscNewsBot](02104_IscNewsBot/index.md) | ISC-News-Bot — News im DLRG ISC per API anlegen (RPA) |
| [02105_IscRechnungsBot](02105_IscRechnungsBot/index.md) | ISC-Rechnungs-Bot — Rechnungen kommender ISC-Seminare melden oder anlegen (RPA) |
| [02106_IscAuskunftBot](02106_IscAuskunftBot/index.md) | ISC-Auskunft-Bot — Anmeldestand zu Statusfragen aus Zammad nachschlagen (nur lesend) |
| [02107_IscDuplikateBot](02107_IscDuplikateBot/index.md) | ISC-Duplikate-Bot — sichere Duplikate monatlich zusammenführen, andere melden |
| [02108_NachweisErkennung](02108_NachweisErkennung/index.md) | Nachweis-Erkennung — hochgeladene Kursnachweise lesen, Voraussetzungen im ISC abgleichen (Probelauf) und nach Teams melden |
| [02109_GemeinsameBasis](02109_GemeinsameBasis/index.md) | Gemeinsamer Code, Helm-Vorlage, Fehlercodes und Screenshots aller Bots |
