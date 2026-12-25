# ISC-Duplikate-Bot — doppelte Personen melden und zusammenführen (RPA)

Eigenständiger Dienst für die App „Personen“ im DLRG-ISC (`https://dlrg.net`, Datenqualität → Duplikate). Er führt am 1. jedes Monats sichere Duplikate selbst zusammen und meldet die übrigen, die du einzeln freigeben kannst. Login, Logger und Fehlerklassen kommen per Import aus dem [ISC-News-Bot](../02104_IscNewsBot/index.md).

> **Cluster:** TECH · Ordner `argocd/apps/tech/isc-duplikate-bot/` · kein Ingress, nur cluster-intern unter `http://isc-duplikate-bot.isc-duplikate-bot.svc.cluster.local:8080`.

---

## Ablauf

| Wann | Wo | Was passiert |
|---|---|---|
| 1. des Monats 06:00 | Workflow „ISC-Duplikate: monatlich zusammenfuehren“ | `POST /automatik`: sichere Paare werden zusammengeführt, das Duplikat gelöscht. Mail mit Ergebnis und den Fällen zum Prüfen |
| manuell gestartet | derselbe Workflow | derselbe Lauf als Testlauf, im ISC ändert sich nichts |
| bei Bedarf | Workflow „ISC-Duplikate: zusammenfuehren“ (Formular) | ein geprüftes Paar erst als Testlauf, dann mit Stand zusammenführen |

Beim ersten Fehler oder `teilweise` bricht die Automatik ab, die übrigen Paare stehen unter „Nicht bearbeitet“. Ein Zusammenführen lässt sich im ISC nicht rückgängig machen.

---

## Einteilung der Treffer

Grundlage ist die ISC-Liste mit den Filtern Geburtstag und Doppelnamen. Gruppiert wird nach dem ersten Namensteil von Nach- und Vorname und dem Geburtsdatum.

| Klasse | Regel |
|---|---|
| Sicher | genau zwei Datensätze, gleicher Name und höchstens eine Anschrift (oder nur ein zusätzlicher Vorname bzw. Bindestrich bei gleicher Anschrift in beiden Datensätzen), echtes Geburtsdatum, ein Datensatz mit Mitgliedschaft in der OG Andernach, keiner in einer anderen Gliederung, in der Vergleichsmaske kein Widerspruch bei Geschlecht, Geburtsdatum, Manager-ID oder Ausweisnummer |
| Prüfen | alle anderen Gruppen, mit Grund |
| Ignoriert | Einträge mit „DLRG“ im Namen und Zeilen ohne passenden zweiten Datensatz |

Die Einteilung ist nur ein Vorschlag. Freigeben kannst du sichere und zu prüfende Paare.

---

## Platzhalter

Platzhalter werden beim Zusammenführen an beiden Datensätzen des Paars gelöscht, nicht übernommen.

| Wert in `values.yaml` | Standard | Trennzeichen |
|---|---|---|
| `config.platzhalterMails` | `peter.kretzer@dlrg.org` | Komma |
| `config.platzhalterAnschriften` | `Augsbergweg 58, 56626 Andernach` | Semikolon |

Wem eine der Mailadressen gehört (alle Teile vor dem `@` stehen im Namen), behält an seinem Datensatz diese Adresse und auch die Anschrift.

Bei der Einteilung zählt eine Platzhalter-Anschrift nicht als abweichende Anschrift. Der Testlauf nennt die Platzhalter unter „Würde gelöscht“, gelöscht wird erst beim echten Lauf. Datensätze ohne Duplikat fasst der Bot nicht an.

---

## API

`Authorization: Bearer <API_TOKEN>`.

`GET /duplikate` liefert `gelesen`, `ignoriert`, `sicher` und `pruefen` (je Gruppe `personen` und `gruende`). Nur lesend.

`POST /automatik` mit `{ "testlauf": false }` (Standard `true`) führt alle sicheren Paare nacheinander zusammen. Antwort: `ergebnisse`, `ausstehend`, `pruefen`, `abgebrochen`.

`POST /zusammenfuehren`:

```json
{ "original": "1234567", "duplikat": "7654321", "testlauf": true }
```

| Feld | Bedeutung |
|---|---|
| `original` | ISC-ID, die bleibt |
| `duplikat` | ISC-ID, die gelöscht wird |
| `testlauf` | Standard `true`. Nur `false` schreibt im ISC |
| `stand` | Pflicht bei `testlauf: false`, kommt aus dem Testlauf |

| `status` | Bedeutung |
|---|---|
| `geplant` | Testlauf, `eintraege` würden übernommen |
| `zusammengefuehrt` | verschoben und Duplikat gelöscht |
| `teilweise` | verschoben, aber nicht gelöscht. `offen` nennt den Rest, bitte im ISC prüfen |
| `abgelehnt` | nichts geändert, `gruende` nennt den Grund |

Abgelehnt wird: kein Treffer mit gleichem Geburtsdatum, Platzhalterdatum `01.01.1900`, Mitgliedschaft in einer anderen Gliederung, widersprüchliche Stammdaten, geänderter Stand seit dem Testlauf.

Die ISC-Liste lädt rund eine Minute, ein echter Lauf dauert einige Minuten.

---

## Schutz vor Fehlern

- Nach der Anmeldung lässt der Dienst nur Lesezugriffe und das Öffnen der Vergleichsmaske durch. Bei einem echten Lauf zusätzlich „Alles nach links/rechts“ und das Löschen, jeweils nur für das freigegebene Paar in der freigegebenen Richtung, sowie das Löschen genau der Platzhalter-Einträge. Alles andere bricht er im Browser ab.
- Gelöscht wird nur, wenn jeder verbliebene Eintrag des Duplikats gleichlautend beim Original steht und das ISC das Löschen selbst anbietet.
- Anschriften, die sich nur in der Schreibweise unterscheiden (Bindestrich, Leerzeichen, „Straße“/„Str.“), gelten als gleich. Anders geschriebene Telefonnummern zählen als offen, dann bleibt es bei `teilweise`.
- „Alles nach links/rechts“ übernimmt auch falsche Kontakte, etwa erfundene Telefonnummern. Die [Platzhalter](#platzhalter) löscht der Bot vorher. Lies im Testlauf die Einträge und räume solche vorher im ISC weg.
- Der Testlauf-Bericht enthält Personendaten. Sie stehen in der Mail und in den Ausführungsdaten von n8n.

---

## Deployment

| Schritt | Aktion |
|---|---|
| 1 | PR in `capulus-ansible` (Namespace `isc-duplikate-bot`) und PR in `capulus-core` mergen, dann die AppProject-Datei `argocd/bootstrap/projects.yaml` anwenden |
| 2 | Image-Bump-PR von `build-images.yml` mergen |
| 3 | [Secrets versiegeln](#secrets-anlegen-und-versiegeln) und per PR mergen |
| 4 | Workflows importieren und Credentials zuweisen |

---

## Secrets anlegen und versiegeln

```bash
scripts/seal-isc-duplikate-bot.sh
```

Das Skript fragt `ISC_USERNAME` und `ISC_PASSWORD` ab, erzeugt den `API_TOKEN`, setzt `secrets.enabled: true` und `replicaCount: 1`.

---

## n8n

| Datei in `argocd/apps/tech/n8n/workflows/` | Credentials |
|---|---|
| `isc-duplikate-pruefen.json` (monatliche Automatik) | ISC-Duplikate-Bot API-Token (Header Auth, `Authorization: Bearer <API_TOKEN>`) |
| `isc-duplikate-zusammenfuehren.json` | ISC-Duplikate-Bot API-Token, MDM Formulare (Basic Auth des Formulars) |

Das Formular liegt unter `https://n8n.prod.homeserver/form/isc-duplikate`. Die Berichte gehen über [Publish](../../02700_Automatisierung/02701_N8n/index.md) nur per Mail.

---

## Fehlersuche

| Symptom | Ursache | Abhilfe |
|---|---|---|
| `FORM_CHANGED` | ISC-Oberfläche geändert | Selektoren in `src/isc/selectors.ts` prüfen |
| `TIMEOUT` | ISC-Liste lädt zu lange | `config.listeTimeoutMs` erhöhen |
| `SAVE_UNCONFIRMED` | ISC hat das Verschieben oder Löschen nicht bestätigt | beide Datensätze im ISC ansehen, dann neuer Testlauf |
| `BUSY` | ein anderer Lauf ist aktiv | später erneut |
