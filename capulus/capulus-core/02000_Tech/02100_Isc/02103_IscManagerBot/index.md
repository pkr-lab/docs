# ISC-Manager-Bot — Person aus SEWOBE ins ISC übertragen (RPA)

Eigenständiger Dienst, der **eine** Person aus SEWOBE (`https://mv.dlrg.net`, Mitgliederverwaltung) in das DLRG-ISC (`https://dlrg.net`, App „Personen“) überträgt. Er steuert einen headless Chromium über Playwright und baut auf dem [ISC-News-Bot](../02104_IscNewsBot/index.md) auf (gleiche Struktur, gleiches Secret-Muster, gleicher ISC-Login). n8n ist Auftraggeber: Eine Mail oder ein Test-Formular löst den Workflow aus, n8n ruft den Dienst per HTTP auf.

> **Cluster:** TECH · Ordner `argocd/apps/tech/isc-manager-bot/` · kein Ingress, nur cluster-intern unter `http://isc-manager-bot.isc-manager-bot.svc.cluster.local:8080`. `kubectl`-Befehle in diesem Doc gelten für den TECH-Cluster ([Zugriff je Cluster](../../../../capulus-ansible/04000_Betriebssystem/04002_Overview.md#kubectl-zugriff-je-cluster)).

---

## Architektur

```
n8n (Namespace n8n)                                Namespace isc-manager-bot
 ├─ IMAP-Trigger (Ordner NewUebertrag)             ┌──────────────────────────────┐
 ├─ Test-Formular                                  │ isc-manager-bot              │
 └─ Workflow „ISC-Manager: Person aus SEWOBE…“     │ Node.js + Playwright         │
      │  POST /sync  (Bearer-Token)  ────────────▶ │ headless Chromium (uid 1000) │
      │  NetworkPolicy: Ingress nur aus n8n        └───────┬───────────────┬──────┘
      ▼                                                    │ HTTPS 443     │ HTTPS 443
   ntfy-Meldung (Ergebnis / Fehler)                        ▼               ▼
                                                  mv.dlrg.net (SEWOBE)  dlrg.net (ISC)
```

Der Dienst hat keinen Zugang von außen. Die NetworkPolicy erlaubt Eingang nur aus dem Namespace `n8n`, Ausgang nur zu DNS und TCP 443 außerhalb der privaten Netze.

### Ablauf eines Laufs

Jeder Lauf startet mit zwei frischen Browser-Kontexten (ISC und SEWOBE, keine gemeinsamen Cookies), nichts wird zwischengespeichert. Pro Pod läuft immer nur ein Lauf (Mutex), weitere Anfragen warten bis `LOCK_WAIT_MS`, danach `BUSY` (HTTP 429).

| Schritt | Was passiert | Bei Fehler |
|---|---|---|
| 1. ISC-Login | Anmelden wie im News-Bot, „Angemeldet bleiben“ aus | `LOGIN_FAILED`, `LOGIN_UNEXPECTED` |
| 2. Gliederung | Aktive Gliederung prüfen, bei Bedarf auf EDV `1002011` umschalten | `WRONG_GLIEDERUNG` |
| 3. SEWOBE-Login | Benutzer und Passwort, dann zweiter Faktor | `LOGIN_FAILED`, `TOTP_FAILED` |
| 4. SEWOBE-Suche | Suche nach „Vorname Nachname“, exakter Namensvergleich auf „Nachname, Vorname“ | `SEWOBE_NO_MATCH` (kein exakter Treffer), `SEWOBE_AMBIGUOUS` (mehrere aktive Treffer) |
| 5. SEWOBE-Daten | Person öffnen, Felder inklusive Telefon, Mobil, E-Mail und Eintritt (Widget „Mitgliedsdaten“) lesen, Datum von `TT.MM.JJJJ` nach ISO umrechnen | `SEWOBE_DATA_INVALID` (Pflichtfeld fehlt oder ungültig) |
| 6. ISC-Abgleich | Personenliste lesen (im Browser gefiltert), nur nach DLRG-Manager-Id, danach Vorname + Name + Geburtsdatum | `ISC_CONFLICT`, `ISC_AMBIGUOUS` |
| 7. Plan | Vergleich Soll gegen Ist, nur geänderte Felder, leere SEWOBE-Felder überschreiben nichts | `GESCHLECHT_FEHLT`, `LAND_UNBEKANNT` |
| 8. Speichern | Grunddaten, Adresse, Mitgliedschaft (mit Mitgliedsnummer und Eintritt), Kontakte, danach je Schritt Gegenprüfung im ISC. Bei `dryRun` entfällt der Schritt | `SAVE_FAILED`, `SAVE_UNCONFIRMED`, `FORM_INVALID` |
| 9. Abmelden | In beiden Systemen, Kontexte und Browser schließen, auch bei Fehlern | — |

**Zweiter Faktor.** Der Bot erzeugt den 6-stelligen Code selbst aus dem Base32-Secret `SEWOBE_TOTP_SECRET` (Bibliothek `otpauth`, SHA-1, 30 s). Bleiben weniger als 5 Sekunden im Zeitfenster, wartet er auf das nächste. Lehnt SEWOBE den Code ab, versucht er es genau einmal mit dem Code des nächsten Fensters, danach `TOTP_FAILED`. Derselbe Code wird nie zweimal gesendet.

**Abgleich im ISC.**

| Lage | Ergebnis |
|---|---|
| Genau ein Treffer über die Id | aktualisieren, nur geänderte Felder |
| Mehrere Treffer über dieselbe Id | `ISC_AMBIGUOUS`, nichts geändert |
| Kein Id-Treffer, genau ein Treffer über Vorname + Name + Geburtsdatum ohne Id | aktualisieren und Id setzen |
| Kein Id-Treffer, ein Treffer über Namen, dessen Id eine vorläufige Nummer `1002011000xxx` ist | aktualisieren, die vorläufige Nummer wird durch die Nummer aus SEWOBE überschrieben |
| Kein Id-Treffer, ein Treffer über Namen, aber mit **anderer** Id (zum Beispiel `1002011700xxx`) | `ISC_CONFLICT`, nichts geändert |
| Kein Id-Treffer, mehrere Namenstreffer | `ISC_AMBIGUOUS`, nichts geändert |
| Gar kein Treffer | neu anlegen |

Die Id ist die DLRG-Manager-Id, in SEWOBE die 13-stellige Mitgliedsnummer. Namen werden getrimmt, Leerraum zusammengefasst und ohne Groß-/Kleinschreibung verglichen.

**Nacharbeit nach dem Anlegen.** Nach der Neuanlage liest der Bot die Person aus dem ISC zurück und gleicht sie noch einmal mit SEWOBE ab. Was das Formular „Neue Person“ nicht übernommen hat (Id, Mitgliedsnummer und Eintritt der Mitgliedschaft, Kontakte), wird dabei nachgetragen. Findet er die neue Person nicht über die Id, aber über Name und Geburtsdatum, setzt er die Id in dieser Nacharbeit.

**Idempotenz.** Beim Anlegen wird die Id gleich mitgesetzt. Dieselbe Mail ein zweites Mal findet die Person über die Id und endet mit `unchanged`, ohne Schreibzugriff. Gleichzeitige Anfragen laufen nacheinander.

---

## API-Referenz

Alle Endpunkte außer `/healthz` und `/readyz` verlangen `Authorization: Bearer <API_TOKEN>`.

| Methode und Pfad | Zweck |
|---|---|
| `POST /sync` | Eine Person abgleichen (Body siehe unten) |
| `POST /members/new` | Neue Mitgliedsnummern in SEWOBE suchen (siehe [Neue Mitglieder erkennen](#neue-mitglieder-erkennen)) |
| `POST /mitglieder/pruefen` | Mitgliederliste aus HiOrg gegen SEWOBE prüfen, nur lesend (siehe [HiOrg-Mitglieder jährlich prüfen](#workflow-hiorg-mitglieder-jährlich-prüfen)) |
| `GET /healthz` | Lebenszeichen, ohne Browser, ohne Token |
| `GET /readyz` | Bereit, wenn der Chromium-Build vorhanden ist, ohne Token |

### Request `POST /sync`

`Content-Type: application/json`, Body höchstens `MAX_BODY_BYTES` (Standard 64 KiB).

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `vorname` | ja | Höchstens 100 Zeichen |
| `nachname` | ja | Höchstens 100 Zeichen |
| `mitgliedsnummer` | nein | 13 Ziffern. Filtert die SEWOBE-Treffer, damit gleichnamige Personen unterscheidbar sind |
| `dryRun` | nein | `true`: alles außer Speichern |

### Antwort

| Feld | Inhalt |
|---|---|
| `ok` | `true` bei `created`, `updated`, `unchanged`, `skipped` |
| `result` | `created`, `updated`, `unchanged`, `skipped` oder `error` |
| `dryRun` | Wurde nur geprüft |
| `changedFields` | Bei `created` und `updated`: Namen der Felder, nie Werte |
| `diff` | **Nur bei `dryRun`:** Liste aus Feld, alter und neuer Wert |
| `warnings` | `GESCHLECHT_NICHT_GESETZT`, wenn die Anrede in SEWOBE kein Geschlecht liefert. `TELEFON_UNGUELTIG`, `MOBIL_UNGUELTIG`, `EMAIL_UNGUELTIG`, wenn der SEWOBE-Wert nicht übertragbar ist (er wird ausgelassen) |
| `reason` | Bei `skipped` und `error`: Grund im Klartext |
| `errorCode`, `step`, `error`, `details` | Bei `error`: Code, Schritt, Meldung, Feldnamen oder Zähler |
| `durationMs` | Laufzeit |

`changedFields` enthält je nach Fall `vorname`, `nachname`, `geburtsdatum`, `geschlecht`, `dlrgManagerId`, `strasse`, `plz`, `ort`, `land`, `mobil` (auch für die Festnetznummer als Rückfall), `email`, `mitgliedschaft`, `mitgliedschaftsnummer`, `eintritt`.

### Neue Mitglieder erkennen

`POST /members/new` meldet Mitglieder, deren Nummer höher ist als die zuletzt bekannte. Der Bot meldet sich nur bei SEWOBE an (nicht im ISC), sucht nacheinander nach `after + 1`, `after + 2` und so weiter und wertet einen Treffer nur, wenn seine Nummer genau der gesuchten entspricht. Lücken in der Nummernfolge sind erlaubt: Der Bot prüft `window` Nummern ab `after`, und jeder Treffer verlängert das Fenster um `window` ab der gefundenen Nummer (höchstens 60 Suchen je Lauf). Jede Suche wartet höchstens `NUMBER_SEARCH_SETTLE_MS` (Standard 20000, wie bei der Namenssuche) und endet früher, sobald der Treffer mit der gesuchten Nummer erscheint. Ohne neue Mitglieder dauert ein Lauf mit zehn Nummern deshalb rund dreieinhalb Minuten. Das Zeitlimit des Gesamtlaufs ist `MEMBERS_TIMEOUT_MS` (Standard 900000), der n8n-Aufruf wartet 960 s.

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `after` | ja | Zuletzt bekannte Mitgliedsnummer, 13 Ziffern |
| `window` | nein | Wie viele Nummern über `after` hinaus geprüft werden, 1 bis 25, Standard 10 |

| Antwortfeld | Inhalt |
|---|---|
| `ok` | `true`, wenn die Prüfung durchlief (auch ohne Treffer) |
| `found` | Mindestens eine höhere Nummer gefunden |
| `members` | Liste aus `number`, `name` (`Nachname, Vorname` wie in SEWOBE) und `active` |
| `highest` | Höchste gefundene Nummer, ohne Treffer gleich `after` |
| `checked` | Anzahl der Suchen |
| `probes` | Je Suche: `number`, `hits` (Zahl der SEWOBE-Treffer) und `seen` (bis zu drei Treffernummern). Zeigt, ob die Suche Nummern überhaupt findet, ohne Namen |
| `errorCode`, `step`, `error` | Bei Fehler wie bei `/sync` |

Der Bot speichert keinen Stand. Die zuletzt bekannte Nummer hält der n8n-Workflow.

**Annahme.** Das Verfahren setzt voraus, dass die SEWOBE-Suche auch nach der Mitgliedsnummer findet. Das wurde noch nicht gegen das echte SEWOBE geprüft. Zeigt `checked` nur Fehlschläge, obwohl es die Nummer gibt, bleibt `found` dauerhaft `false`: dann ist die Suche nach Nummern in SEWOBE nicht möglich und die Erkennung muss auf eine Liste mit Sortierung umgestellt werden.

### Personen aus einer Liste anlegen

`POST /personen/anlegen` legt neue Personen im ISC an und vergibt dabei die DLRG-Manager-ID. Der Dienst liest einmal die Personenliste des ISC (dieselbe Datenabfrage wie beim Abgleich, alle Personen) und nimmt für jede Person die kleinste Nummer im Bereich `NUMBER_PREFIX` plus `NUMBER_FROM` bis `NUMBER_TO`, die in der Spalte DLRG-Manager-ID noch nicht vorkommt. Standard ist `1002011000001` bis `1002011000020`, dieselben Nummern, die der [ISC-Anwesenheit-Bot](../02102_IscAnwesenheitBot/index.md) abfragt. Jede Nummer kommt nur einmal vor. Mehrere Personen in einem Lauf bekommen fortlaufende Nummern.

```json
{
  "dryRun": true,
  "personen": [
    {
      "vorname": "Erika",
      "nachname": "Musterfrau",
      "geburtsdatum": "2018-05-17",
      "geschlecht": "weiblich",
      "strasse": "Hauptstraße 1",
      "plz": "56626",
      "ort": "Andernach",
      "mobil": "0176 1234567",
      "email": "eltern@example.org"
    }
  ]
}
```

| Feld | Bedeutung |
|---|---|
| `vorname`, `nachname`, `geburtsdatum` | Pflicht, Datum als `JJJJ-MM-TT` |
| `geschlecht` | `männlich`, `weiblich` oder `divers`. Ohne Angabe endet die Person mit `GESCHLECHT_FEHLT`, weil das ISC das Feld verlangt |
| `strasse`, `plz`, `ort`, `land` | Adresse, `land` ist `Deutschland`, wenn nur Straße, PLZ oder Ort stehen |
| `mobil`, `email` | Kontakte |
| `trainingsgruppe` | Name (ohne Beachtung von Groß-/Kleinschreibung) oder ID einer aktiven Trainingsgruppe, zum Beispiel `Gruppe 1 St.1`. Der Bot trägt die Person nach dem Anlegen in dieser Gruppe ein. Ohne Angabe bleibt die Person ohne Gruppe |
| `dryRun` | Standard `true`: der Bot meldet nur die geplante Nummer (`geplant`) und legt nichts an. Mit `false` legt er die Person an (`angelegt`) |
| `austrittBis` | nein | `JJJJ-MM-TT`, nur mit `jahresabgleich`: prüft nur die Mitgliedschaft (Suche in SEWOBE über die Mitgliedsnummer), trägt bei exakt gleichem Namen Austritte bis zu diesem Tag ein, Antwort mit `mitglied` und `austritt` |

Die Liste hat 1 bis 20 Einträge. Antwort: `ok`, `dryRun`, `ergebnisse`, `durationMs`. Je Person steht in `ergebnisse` `vorname`, `nachname` und `status`:

| `status` | Bedeutung |
|---|---|
| `angelegt` | Person ist im ISC angelegt, `nummer` enthält die vergebene Manager-ID, `gruppe` die Trainingsgruppe (falls angegeben) |
| `teilweise` | Person ist angelegt, wurde aber nicht in die Trainingsgruppe eingetragen (`errorCode` `GRUPPE_FEHLGESCHLAGEN`). Die Gruppe muss im ISC von Hand gesetzt werden |
| `geplant` | Nur Dry-Run, die Nummer wäre vergeben worden, die Gruppe ist aufgelöst |
| `vorhanden` | Im ISC gibt es schon eine Person mit gleichem Vor-, Nachnamen und Geburtsdatum. Sie hat schon eine ID (`nummer`) oder es gibt mehrere Treffer: Der Bot ändert nichts |
| `ergaenzt` | Die vorhandene Person hatte keine ID und hat nur die Nummer bekommen (im Testlauf `geplant` mit `vorhanden: true`) |
| `fehler` | Person nicht angelegt, `errorCode` nennt den Grund. Die übrigen Personen werden trotzdem verarbeitet |

Der Bot legt **keine Mitgliedschaft** an, damit die Person nicht als Mitglied gilt und der Anwesenheit-Bot sie weiter zählt. Das Eintragen in die Gruppe läuft in der Training-App (`teilnehmerService`, Aktion `addTeilnehmer`, dieselbe Funktion wie „Teilnehmer hinzufügen“) und wird über die Teilnehmerliste der Gruppe geprüft. Die Gruppe wird vor dem Anlegen aufgelöst: eine unbekannte oder mehrdeutige Gruppe (`GRUPPE_UNBEKANNT`, bei gleichen Namen die ID angeben) legt die Person nicht an und verbraucht keine Nummer. Der ISC-Benutzer braucht dafür Schreibrechte in der Training-App. Ist der Bereich voll, meldet der Bot `KEINE_NUMMER_FREI` je Person. Login- oder Seitenfehler brechen den Lauf mit `ok: false` ab, bereits angelegte Personen stehen dann in `ergebnisse`.

### Fehlercodes und HTTP-Status

| Status | Codes |
|---|---|
| 200 | `created`, `updated`, `unchanged`, `skipped` |
| 400 | `VALIDATION_FAILED` (Anfrage ungültig, Details in `details`) |
| 422 | `GRUPPE_UNBEKANNT` (siehe Personen anlegen), `SEWOBE_NO_MATCH`, `SEWOBE_AMBIGUOUS`, `SEWOBE_DATA_INVALID`, `ISC_CONFLICT`, `ISC_AMBIGUOUS`, `GESCHLECHT_FEHLT`, `LAND_UNBEKANNT`, `KEINE_NUMMER_FREI`, `FORM_INVALID`: fachlich, im ISC wurde nichts verändert (außer `FORM_INVALID` nach einem Teilschritt, dann nur die bereits bestätigten) |
| 429 | `BUSY` |
| 502 | `GRUPPE_FEHLGESCHLAGEN` (nur je Person, Status `teilweise`), `LOGIN_FAILED`, `LOGIN_UNEXPECTED`, `TOTP_FAILED`, `WRONG_GLIEDERUNG`, `FORM_CHANGED` (Selektor fehlt, Seite hat sich geändert), `SAVE_FAILED`, `SAVE_UNCONFIRMED` |
| 504 | `TIMEOUT` |
| 500 | `INTERNAL` |

---

## Feld-Mapping

| SEWOBE | ISC (Person) | Regel |
|---|---|---|
| Vorname | Vorname | |
| Name | Name | |
| Geburtstag (`TT.MM.JJJJ`) | Geburtsdatum (ISO) | Ungültige Daten (zum Beispiel 31.02.) → `SEWOBE_DATA_INVALID`, es wird nichts geraten |
| Anrede „Herr“ | Geschlecht männlich | |
| Anrede „Frau“ | Geschlecht weiblich | |
| Anrede „Divers“ | Geschlecht divers | Nur gesetzt, weil es in SEWOBE gesetzt ist |
| Anrede „Keine Anrede“ oder leer | — | Bestehende Person: Geschlecht bleibt, Warnung `GESCHLECHT_NICHT_GESETZT`. Neue Person: `GESCHLECHT_FEHLT`, es wird nicht angelegt |
| Mitgliedsnummer (13 Ziffern) | DLRG-Manager-Id und Mitgliedsnummer der Mitgliedschaft | Abgleichsschlüssel. Im ISC trägt der Bot sie an beiden Stellen ein |
| Straße | Straße & Nr. | Mehrzeilig wird auf eine Zeile gebracht |
| PLZ, Ort | PLZ, Ort | |
| Land | Land | Auswahl über den Anzeigenamen („Deutschland“), unbekannt → `LAND_UNBEKANNT`, auch im Dry-Run |
| Eintritt (Widget „Mitgliedsdaten“) | Eintritt der Mitgliedschaft | Nur wenn SEWOBE ein gültiges Datum liefert, sonst bleibt der ISC-Wert |
| Telefon 1 | Kontakt „Handy“ (Rückfall) | Nur wenn SEWOBE kein Mobil liefert **und** die Person im ISC noch kein Handy hat. Das ISC verwirft den Typ „Festnetz (privat)“ beim Speichern ohne Fehlermeldung, deshalb kann die Nummer nur als Handy eingetragen werden. Ein vorhandenes Handy ersetzt sie nie |
| Mobil | Kontakt „Handy“ | Muss mindestens eine Ziffer enthalten |
| E-Mail (primär) | Kontakt „E-Mail“ | Muss wie `x@y.z` aussehen. Telefon 2, Fax und die zweite E-Mail werden nicht übertragen |
| — | DLRG-Mitgliedschaft, Gliederung „Ortsgruppe Andernach e.V.“ | Immer. Fehlt sie, wird sie angelegt, sonst werden fehlende Mitgliedsnummer und Eintritt in der vorhandenen ergänzt |

Regeln für alle Felder: Leere SEWOBE-Felder überschreiben nie einen ISC-Wert. Gespeichert wird nur, was sich unterscheidet. Kontakte werden auf den SEWOBE-Stand gebracht: Gibt es im ISC schon einen Eintrag des Typs (Handy, E-Mail), wird er mit dem SEWOBE-Wert überschrieben, sonst wird eine Zeile ergänzt. Ein leeres SEWOBE-Feld löscht nichts. Verglichen wird E-Mail ohne Groß-/Kleinschreibung (`googlemail.com` und `gmail.com` gelten als gleich, das ISC schreibt die Domain beim Speichern um) und Telefon nur nach Ziffern und `+`, die Gruppierung der Leerzeichen zählt nicht, gleiche Nummern werden also nicht neu geschrieben. Weitere ISC-Kontakte desselben Typs und anderer Typen bleiben unberührt. Die Adresse ist die neueste „Private Anschrift“ der Person, sie wird an Ort und Stelle geändert, nicht dupliziert. Gibt es keine, wird eine angelegt, aber nur wenn SEWOBE Adressdaten liefert.

**Nicht aktive Personen.** Nur Personen mit dem Status „aktiv“ werden übertragen. Alle anderen Status (zum Beispiel ausgetreten, passiv, gekündigt) ergeben `skipped` mit Begründung. Die Standardsuche in SEWOBE blendet ausgeschiedene Personen teils aus, dann endet der Lauf mit `SEWOBE_NO_MATCH`.

---

## Dry-Run

Mit `dryRun: true` läuft alles außer Speichern, Anlegen, Kontakten und Mitgliedschaft: beide Logins, Suche, Abgleich, Plan. Die Antwort enthält `diff` mit Feld, altem und neuem Wert. Der Diff steht **nur** in der Antwort, nie in den Logs. Der Dry-Run erkennt auch `LAND_UNBEKANNT` und `GESCHLECHT_FEHLT`.

---

## Datenschutz

| Maßnahme | Umsetzung |
|---|---|
| Keine Personendaten in Logs | Der Logger verwirft Felder mit Namen wie `name`, `geburt`, `strasse`, `plz`, `land`, `uid`, `diff`, `user`, `pass`, `token`, `totp` und ersetzt registrierte Geheimnisse durch `***` |
| Keine Personendaten in Fehlermeldungen | Fehlertexte nennen Schritt und Code, nie Namen, Nummern oder URLs mit Ids. Playwright-Meldungen enthalten Locator-Texte und werden deshalb durch eine feste Meldung ersetzt |
| Keine Screenshots in Antworten | Anders als beim News-Bot wird kein Screenshot mitgeschickt |
| Datensparsame Personenliste | Der ISC liefert alle rund 5000 Personen. Der Bot filtert im Browser auf die Treffer für Id oder Name + Geburtsdatum, nur diese verlassen die Seite |
| Keine Sitzungsspeicherung | Frischer Kontext pro Lauf, Abmeldung in beiden Systemen im `finally` |
| Geheimnisse | Nur Umgebungsvariablen aus dem SealedSecret, TOTP-Secret nie im Klartext im Repo |

---

## Konfiguration

ConfigMap `isc-manager-bot-config` (Werte in `values.yaml` unter `config`):

| Variable | Standard | Bedeutung |
|---|---|---|
| `ISC_BASE_URL` | `https://dlrg.net` | Muss mit `https://` beginnen |
| `SEWOBE_BASE_URL` | `https://mv.dlrg.net` | Muss mit `https://` beginnen |
| `GLIEDERUNG_EDV` | `1002011` | Ziel-Gliederung in beiden Systemen |
| `MITGLIEDSCHAFT_GLIEDERUNG` | `Ortsgruppe Andernach e.V.` | Gliederung der angelegten Mitgliedschaft |
| `STEP_TIMEOUT_MS` | 30000 | Pro Schritt |
| `SEARCH_TIMEOUT_MS` | 90000 | SEWOBE-Suche, sie braucht rund 20 s |
| `SEARCH_SETTLE_MS` | 20000 | Wartezeit nach der Sucheingabe bei der Namenssuche |
| `NUMBER_SEARCH_SETTLE_MS` | 20000 | Längste Wartezeit je Nummernsuche bei `/members/new` |
| `MEMBERS_TIMEOUT_MS` | 900000 | Gesamtlauf von `/members/new` |
| `SAVE_TIMEOUT_MS` | 45000 | Bestätigung beim Speichern |
| `SYNC_TIMEOUT_MS` | 360000 | Gesamtlauf |
| `LOCK_WAIT_MS` | 60000 | Wartezeit auf den Mutex |
| `MAX_BODY_BYTES` | 65536 | Größe des Request-Body |
| `HIORG_BASE_URL` | `https://www.hiorg-server.de` | Muss mit `https://` beginnen |
| `HIORG_OV` | `pela` | Organisationskürzel in HiOrg |
| `PRUEFUNG_TIMEOUT_MS` | 3600000 | Gesamtlauf von `/mitglieder/pruefen` |

Secret `isc-manager-bot-secrets` (nur Umgebung, nie Datei): `ISC_USERNAME`, `ISC_PASSWORD`, `SEWOBE_USERNAME`, `SEWOBE_PASSWORD`, `SEWOBE_TOTP_SECRET`, `API_TOKEN`. Ein fehlender Wert oder ein ungültiges Base32-Secret beendet den Start mit Konfigurationsfehler. `HIORG_USERNAME` und `HIORG_PASSWORD` sind freiwillig und kommen über `scripts/seal-isc-manager-bot-hiorg.sh` dazu.

---

## Secrets anlegen und versiegeln

SealedSecrets sind an Namespace und Name gebunden. Die ISC-Werte des News-Bots lassen sich deshalb nicht kopieren, sie müssen für `isc-manager-bot` neu versiegelt werden. Bis dahin ist `secrets.enabled: false` und `replicaCount: 0`, es läuft kein Pod.

1. **SEWOBE-Benutzer mit 2FA.** Eigener Benutzer mit Lesezugriff auf die Gliederung 1002011. Das Base32-Secret des Authenticators (nicht den 6-stelligen Code) bereithalten.
2. **Versiegeln.** Aus dem Repo-Wurzelverzeichnis im TECH-Kontext:
   ```bash
   export KUBECONFIG=~/.kube/homeserver.yaml
   ISC_USERNAME=… ISC_PASSWORD=… SEWOBE_USERNAME=… SEWOBE_PASSWORD=… SEWOBE_TOTP_SECRET=… scripts/seal-isc-manager-bot.sh
   ```
   Fehlt eine Variable, fragt das Skript sie ohne Echo ab. `API_TOKEN` erzeugt es mit `openssl rand -hex 32`, sofern nicht gesetzt, und gibt ihn einmal aus. Das Skript schreibt die sechs Werte nach `values.yaml`, setzt `secrets.enabled: true` und `replicaCount: 1`.
3. **Committen und pushen.** Danach rollt ArgoCD aus.
4. **Token für n8n.** Den ausgegebenen `API_TOKEN` als Header-Auth-Credential `ISC-Manager-Bot API-Token` in n8n anlegen (Header `Authorization`, Wert `Bearer <Token>`).
5. **Register pflegen.** Die vier Einträge `isc-manager-bot-*` in [`ops/token-register.yaml`](https://github.com/pkr-lab/capulus-core/blob/main/ops/token-register.yaml) tragen nach dem Versiegeln das Ausstellungsdatum (`issued`) ein. `scripts/check-token-register.py` prüft das im CI.

Rotation: Schritte 2 bis 4 wiederholen. Für `API_TOKEN` zuerst die neue Credential in n8n anlegen, dann rollen.

---

## Deployment und Promotion

- Namespace `isc-manager-bot` muss in `argocd_workloads_apps` (`roles/argocd/defaults/main.yml` in capulus-ansible) stehen, danach dort `make render-bootstrap CORE_DIR=<Pfad zu capulus-core>`. Die Dateien unter `argocd/bootstrap/` sind generiert.
- Der Image-Pull-Secret `ghcr-pull` muss im Namespace existieren, wie bei den anderen Apps.
- `build-images.yml` baut `ghcr.io/pkr-lab/isc-manager-bot` bei Änderungen an Dockerfile, `package*.json`, `tsconfig.json`, `src`, `test`, `scripts` und `libs/isc-common` und schreibt `sha-<commit>` nach `image.tag`. Das [Basisimage `playwright-chromium`](../../../07000_CiCd/07006_BuildImages.md#basis-image-playwright-chromium) muss zur npm-Version von `playwright` passen, sonst bricht der Image-Build ab.
- Die CI führt den Job `isc-manager-bot` (Typecheck, Unit- und Mock-Tests) aus, ohne Zugriff auf die echten Systeme.

---

## n8n-Workflow einrichten

Datei: `argocd/apps/tech/n8n/workflows/isc-manager-bot-sync.json` (importieren, `active` ist `false`).

| Node | Aufgabe |
|---|---|
| E-Mail empfangen | IMAP-Trigger, Credential `Netcup Automation`, Ordner `NewUebertrag`, nur ungelesene Mails |
| Formular Test | Formular mit Vorname, Nachname, DLRG-Manager-ID (optional) und „Testlauf (nichts speichern)“, Standard Ja. Geschützt mit Basic-Auth (Credential `MDM Formulare`), Pfad `isc-manager-test` |
| Konfiguration | Bot-URL und ntfy-Thema `isc-manager` |
| Eingaben pruefen | Vereinheitlicht Mail und Formular zu `{ vorname, nachname, mitgliedsnummer?, dryRun }`, prüft die 13 Ziffern |
| ISC-Manager-Bot abgleichen | `POST /sync`, Timeout 420 s, Credential `ISC-Manager-Bot API-Token` |
| Erfolgreich? | Verzweigt nach `ok` |
| ntfy-Nodes | Meldungen über den Sub-Workflow „Publish: Benachrichtigung“, ohne Namen: Quelle, Ergebnis, Feldnamen, Fehlercode und Schritt |

Nach dem Import: Credentials zuordnen (Header-Auth für den Bot, Basic-Auth für das Formular), Workflow aktivieren.

**Mailformat.** Noch nicht festgelegt. Der Mail-Pfad liest vorläufig den Mailtext als JSON mit `vorname`, `nachname` und optional `mitgliedsnummer`, alles andere endet mit einer ntfy-Meldung „Eingabe ungültig“. Sobald das Format steht, wird der Node „Eingaben pruefen“ angepasst.

**Test mit dem Formular.** Formular aufrufen, Name eintragen, „Testlauf“ auf Ja lassen. Das Ergebnis zeigt die ntfy-Meldung. Den `diff` (alte und neue Werte) sieht man in der Ausführung des Nodes „ISC-Manager-Bot abgleichen“ in n8n. Erst mit „Nein“ wird gespeichert.

### Workflow „Neue Mitglieder in SEWOBE melden“

Datei: `argocd/apps/tech/n8n/workflows/isc-manager-bot-neue-mitglieder.json` (ID `iscManagerNeu001`, `active` ist `false`). Läuft täglich um 07:30 und 17:30.

| Node | Aufgabe |
|---|---|
| Formular Test | Formular mit „Letzte bekannte Mitgliedsnummer“ und optional „Fenster (1 bis 25)“, Pfad `isc-manager-neue-mitglieder-test`, Basic-Auth (Credential `MDM Formulare`). Zusätzlich das Feld „Mail an Empfaenger senden“ (Nein/Ja). Läuft als Testlauf: die gemerkte Nummer bleibt unverändert, die ntfy-Meldung erscheint auch ohne Treffer mit Anzahl der geprüften Nummern |
| Konfiguration | Bot-URL, ntfy-Thema `isc-manager`, `fenster` (Standard 10), `startNummer` (nur für den Erststart) sowie `mailAn` (Standard `peter.kretzer@dlrg.org`) und `mailVon` (`n8n@pkr-service.de`) |
| Stand lesen | Liest die zuletzt bekannte Nummer aus den Workflow-Static-Data (`letzteNummer`), sonst `startNummer`. Fehlt beides, geht eine Fehlermeldung per ntfy raus |
| Neue Mitglieder abfragen | `POST /members/new` mit `after` und `window`, Timeout 420 s, Credential `ISC-Manager-Bot API-Token` |
| Ergebnis auswerten | Merkt `highest` als neue `letzteNummer` und baut die Meldung „Nummer Name“ je neuem Mitglied |
| Mail bauen, Mail senden | HTML-Mail im Aufbau der zentralen Meldungs-Mails von „Publish: Benachrichtigung“ (blauer Kopf „Info“, Tabelle aus Name und Mitgliedsnummer, darunter Quelle, Zeit und ntfy-Thema) an `mailAn`. Die zentrale Mail ist für diese Meldung abgeschaltet (`mail = false`), damit niemand sie doppelt bekommt (SMTP-Credential `SMTP Netcup Automations`). Beim Testformular nur bei „Ja“, ohne Treffer als Beispielmail mit „Person Beispiel“ und dem Betreff-Präfix [TEST]. Den Empfänger gibt es nur in diesem Workflow, andere Workflows sind nicht betroffen. Mehrere Empfänger: `mailAn` als kommagetrennte Liste eintragen (`a@dlrg.org, b@dlrg.org`), alle bekommen dieselbe Mail |
| ntfy-Nodes | Meldung „Neues Mitglied in SEWOBE“ bzw. „Mitgliederpruefung fehlgeschlagen“ an das Thema `isc-manager` |

**Erststart.** Im Node „Konfiguration“ `startNummer` auf die aktuell höchste Mitgliedsnummer setzen (13 Ziffern), Workflow aktivieren. Ab dem ersten erfolgreichen Lauf zählt nur noch die gemerkte Nummer, `startNummer` wird ignoriert. Zurücksetzen geht, indem man den Workflow neu einspielt, oder im Node „Ergebnis auswerten“ `store.letzteNummer` einmalig überschreibt.

**Static-Data.** n8n speichert sie nur bei Läufen durch den Trigger. Manuelle Testläufe aus dem Editor merken die Nummer nicht. Ob ein Deploy per PUT ohne `staticData` die gemerkte Nummer behält, ist nicht geprüft: nach dem Einspielen `letzteNummer` kontrollieren und notfalls `startNummer` neu setzen.

**Neue Mitglieder im Abzeichen-Chat.** Die Meldung „Neue Mitglieder“ (Node `Mail fuer Publisher`, `teamsChat` = `abzeichen`) geht nur in den Chat Abzeichen & Schnuppertraining, nicht in die Seminarverwaltung. Fehler der Mitgliederprüfung (Node `ntfy Fehler vorbereiten`) gehen dagegen in den Chat Betrieb & Störungen. Die Abgleich-Ergebnisse der einzelnen Personen bleiben in der Seminarverwaltung.

**Hinweise im Chat ISC Seminarverwaltung, Fehler in Betrieb & Störungen.** Die Meldungen des Workflows tragen `teamsChat` = `seminare`. Fehler (rot) leitet Publish trotzdem nach Betrieb & Störungen ([Teams-Chats](../../02700_Automatisierung/02701_N8n/index.md#teams-chats)). Hat eine Person Hinweise (zum Beispiel `GESCHLECHT_NICHT_GESETZT`, `MOBIL_UNGUELTIG`, `EMAIL_UNGUELTIG`), ist die Meldung des Abgleichs orange mit hoher Priorität und zählt die Personen „mit Hinweisen“. Beim Abgleich einer einzelnen Person (`/sync`) gilt dasselbe.

**Abgleich ins ISC.** Nach der Meldung überträgt der Workflow jedes **aktive** neue Mitglied einzeln per `POST /sync` (Vorname und Nachname aus „Nachname, Vorname“, dazu die Mitgliedsnummer als Filter, Timeout 420 s je Person). Die Personen laufen in einer Schleife („Je Person“, Loop Over Items mit Größe 1) nacheinander durch „Person abgleichen“, denn der Bot bearbeitet nur einen Lauf gleichzeitig und antwortet Wartenden nach `LOCK_WAIT_MS` mit `BUSY`. Die Nodes „Mitglieder aufteilen“, „Je Person“, „Person abgleichen“, „Abgleich auswerten“, „ntfy Abgleich vorbereiten“ und „ntfy Abgleich“ melden das Ergebnis je Person (`angelegt`, `ergaenzt`, `unveraendert`, `uebersprungen` mit den geänderten Feldnamen oder `FEHLER` mit Code und Schritt) über „Publish: Benachrichtigung“ (ntfy, Mattermost, Mail). Bei Fehlern ist die Priorität `high`. Im Testformular läuft der Abgleich als Dry-Run und speichert nichts, die Meldung zeigt die Felder, die ein echter Lauf ändern würde.

Die gemerkte `letzteNummer` wird schon vor dem Abgleich fortgeschrieben. Ein fehlgeschlagener Abgleich wird deshalb nicht automatisch wiederholt, sondern nur gemeldet: Ursache beheben und die Person über das Test-Formular des Sync-Workflows (Testlauf „Nein“) oder die Mail erneut übertragen.

### Workflow „Nummer vergeben (Formular)“

Datei: `argocd/apps/tech/n8n/workflows/isc-nummer-vergeben.json` (importieren, `active` ist `false`).

Vergibt einem Kind über ein Formular die nächste freie DLRG-Manager-ID. Damit zählt der [ISC-Anwesenheit-Bot](../02102_IscAnwesenheitBot/index.md) das Kind, sobald es in einer Trainingsgruppe geführt wird.

| Node | Aufgabe |
|---|---|
| Formular Nummer | Vorname, Nachname, Geburtsdatum als `TT.MM.JJJJ` (Pflicht), Geschlecht, Trainingsgruppe (Name oder ID), E-Mail, Mobil und „Testlauf (nichts speichern)“. Basic-Auth (eigene Credential `DLRG Formulare`), öffentlich unter `https://n8n-tech.pkr-lab.de/form/isc-nummer-vergeben` |
| Konfiguration | `botUrl`, `teamsChat` (`abzeichen`), `mailAn` |
| Anfrage bauen | Baut daraus den Body für `POST /personen/anlegen` mit genau einer Person. Gespeichert wird nur bei Testlauf „Nein“ |
| Personen anlegen | Credential `ISC-Manager-Bot API-Token` |
| Ergebnis auswerten | Eine Meldung je Absenden, auch bei Fehlern: „bekommt Nr. 007“, „war schon im ISC und bekommt Nr. 007“, „Abgebrochen: … hat Nr. 005“ oder „hat keine Nummer bekommen“ mit Code. Testläufe tragen `[TEST]` |
| Mail ueber Publish senden | Chat Abzeichen und Mail |
| Ergebnis anzeigen | Zeigt dieselbe Meldung auf der Formularseite |

Nach dem Import: Credentials zuordnen (Header-Auth für den Bot, Basic-Auth für das Formular), einen Testlauf machen, Workflow aktivieren.

Das Formular ist über den [Cloudflare Tunnel](../../../05000_Netzwerk/05008_CloudflareTunnel.md) aus dem Internet erreichbar, geschützt nur durch den Basic-Auth-Zugang. Er hat deshalb einen eigenen Benutzer mit langem Passwort, getrennt von `MDM Formulare`. Das Passwort steht nur in n8n.

Grenzen:

- Ein Absenden legt ein Kind an.
- Steht eine Person mit gleichem Namen und Geburtsdatum schon ohne Nummer im ISC, bekommt sie nur die Nummer (und bei Angabe die Trainingsgruppe). Andere Daten bleiben, wie sie sind. Das gilt auch für Mitglieder ohne ID.
- Hat die Person schon eine Nummer oder gibt es sie mehrfach ohne Nummer, wird abgebrochen.
- Sind alle Nummern des Bereichs belegt, meldet der Bot `KEINE_NUMMER_FREI`.

### Workflow „Personen aus JSON anlegen“

Datei: `argocd/apps/tech/n8n/workflows/isc-manager-bot-personen-anlegen.json` (ID `iN1yytyFMNvy7bPu`, `active` ist `false`).

| Node | Aufgabe |
|---|---|
| E-Mail empfangen | Lauscht nur auf den IMAP-Ordner `NewPerson` (Credential `Netcup Automation`) und holt ungelesene Mails, deren Absender `peter.kretzer@dlrg.org` ist (IMAP-Suche `FROM`) |
| Konfiguration | Bot-URL, ntfy-Thema `isc-urkunden`, `mailAn`, `erlaubterAbsender` (`peter.kretzer@dlrg.org`), `betreffMarke` (nur noch für den Rückfall per Mail: leer geht in den News-Chat, `[Abzeichen] ` in den Abzeichen-Chat) und `testModus` (Standard `true`, Dry-Run) |
| JSON lesen | Prüft zuerst, dass die Absenderadresse genau `erlaubterAbsender` ist (Groß- und Kleinschreibung egal), sonst endet der Lauf ohne Meldung. Die IMAP-Suche findet auch Adressen, die den Text nur enthalten. Danach nimmt der Node den ersten Anhang mit Endung `.json`. Erlaubt sind eine Liste von Personen oder ein Objekt mit `personen`. Ohne Anhang oder bei ungültigem JSON folgt eine ntfy-Meldung |
| Personen anlegen | `POST /personen/anlegen`, Credential `ISC-Manager-Bot API-Token` |
| Ergebnis auswerten | Eine Meldung je Person: `Erika Musterfrau bekommt Nr. 011, in Gruppe 1 St.1` (im Testmodus `[TEST] … würde Nr. 011 bekommen`, bei `teilweise` rot mit dem Hinweis, dass die Gruppe fehlt), dazu die volle DLRG-Manager-ID. Fehler je Person erscheinen als Meldung, Fehler des Laufs per ntfy |
| Mail ueber Publish senden | [„Publish: Benachrichtigung“](../../02700_Automatisierung/02701_N8n/index.md#publish-zentrale-meldung-und-morgenbericht) mit `mailRoh`, der Power-Automate-Flow **1002011-News-Chat** postet die Meldung |

Einrichten: Ordner `NewPerson` im Postfach anlegen, Workflow importieren, Credentials `ISC-Manager-Bot API-Token` und `Netcup Automation` zuordnen. Erst mit `testModus: true` eine Datei schicken und die Nummern in der Meldung prüfen, dann `testModus` auf `false` setzen und den Workflow aktivieren. Beim ersten echten Lauf im ISC prüfen, ob die Person in der Training-App nicht als Mitglied erscheint.

---

## Workflow „Mitglieder jährlich abgleichen“

Datei: `argocd/apps/tech/n8n/workflows/isc-mitglieder-jahresabgleich.json` (importieren, `active` ist `false`).

Personen mit einer Mitgliedsnummer `1002011700…` sind Mitglieder. Führt die Training-App eine davon als Nicht-Mitglied, legt der Workflow die Mitgliedschaft mit dem Eintrittsdatum aus SEWOBE im ISC an.

| Node | Aufgabe |
|---|---|
| Jährlich 15. Januar 10:00 | Zeitplan, speichert wirklich (`testModus` im Node „Konfiguration“ steht auf `false`) |
| Formular Test | Start von Hand mit „Testlauf (nichts speichern)“, Basic-Auth `MDM Formulare`, Pfad `isc-mitglieder-abgleich` |
| Nicht-Mitglieder abrufen | `POST /nichtmitglieder` beim [ISC-Anwesenheit-Bot](../02102_IscAnwesenheitBot/index.md), alle aktiven Trainingsgruppen |
| Je Person, Person abgleichen | `POST /sync` nacheinander, mit der Nummer als Filter für die SEWOBE-Suche |
| Bericht bauen | Eine Meldung in den Chat Abzeichen und per Mail |

Bei aktiven Personen überträgt `/sync` wie beim täglichen Abgleich auch Name, Geburtsdatum, Adresse und Kontakte aus SEWOBE.

Der Workflow schickt `"jahresabgleich": true` mit (braucht eine `mitgliedsnummer`). Nur damit gilt:

- **Nicht aktiv in SEWOBE** heißt ausgetreten: Der Bot trägt im ISC die Mitgliedschaft mit Nummer, Eintritt und **Austritt** aus SEWOBE ein und ändert sonst nichts. Ohne Austrittsdatum in SEWOBE bleibt die Person unberührt und steht im Bericht.
- **Abweichender Name:** Die Person wird nur über den exakten Vor- und Nachnamen gefunden. Weicht die Schreibweise zwischen Training und SEWOBE ab, ändert der Bot nichts und nennt sie im Bericht mit `SEWOBE_NO_MATCH`.

Einrichten: Zuerst müssen die neuen Images beider Bots laufen. Dann importieren, Credentials zuordnen (`ISC-Anwesenheit-Bot API-Token`, `ISC-Manager-Bot API-Token`, `MDM Formulare`), über das Formular einen Testlauf machen, den Bericht prüfen und danach aktivieren.

## Workflow „Jahresende: Mitgliedschaft prüfen“

Datei: `argocd/apps/tech/n8n/workflows/isc-jahresende.json` (importieren, `active` ist `false`). Läuft jedes Jahr am 30.12. um 10:00 Uhr und lässt sich über das Formular `/form/isc-jahresende` starten (Zugang „MDM Formulare“).

### Ablauf

| Schritt | Was passiert |
|---|---|
| 1. Liste | Alle Personen der aktiven Trainingsgruppen, die laut ISC Mitglied sind. Nummern mit `1002011000…` bleiben außen vor |
| 2. Prüfen | Je Person `POST /sync` mit `jahresabgleich`, `austrittBis` und `dryRun`. SEWOBE wird nur gelesen und über die Mitgliedsnummer durchsucht. Kein Mitglied mehr ist, wer inaktiv ist oder bis 31.12. austritt |
| 3. Austritt | Nur im echten Lauf: derselbe Aufruf ohne `dryRun` für die Ausgetretenen |
| 4. Gruppen | Ausgetretene mit Austritt im ISC werden aus den Gruppen entfernt. Wer 5 Monate nicht da war, wird nach **Kartei-Leichen** verschoben |
| 5. Bericht | Chat Abzeichen und Mail |

### Sicherungen

- **Testlauf:** `testModus: true` im Node **Konfiguration** gilt für den Zeitplan und bleibt so, bis ein Testlauf geprüft wurde. Im Formular wird je Lauf gewählt.
- **Obergrenzen:** Über `maxEntfernen` (30) Austritte oder `maxVerschieben` (120) Abwesende wird der jeweilige Schritt ausgelassen und nur gemeldet.
- **Nummer für den Status:** Ob jemand Mitglied ist, entscheidet der Treffer mit der DLRG-Manager-ID als Mitgliedsnummer, auch bei anderer Schreibweise des Namens. Ohne Treffer zur Nummer wird die Person nur gemeldet (`SEWOBE_NO_MATCH`).
- **Exakte Namen für Änderungen:** Austritt eintragen und aus der Gruppe entfernen nur bei exakt gleichem Vor- und Nachnamen. Sonst steht die Person als „Name weicht in SEWOBE ab“ im Bericht. Inaktive ohne Austrittsdatum bleiben ebenfalls unverändert.
- **5 Monate:** Verschoben wird, wer in den letzten 5 Monaten nie anwesend war, auch wer noch gar nicht erfasst wurde. Das trifft ebenso gerade neu aufgenommene Personen. Ausbildende werden nicht verschoben. Reichen die Anwesenheiten im ISC keine 5 Monate zurück, wird niemand verschoben.
- **Nachholen:** Ein Lauf von Januar bis Juni prüft Austritte bis zum 31.12. des Vorjahres. Die Anwesenheiten reichen dann eventuell nicht zurück.

### Offen

Ob die bisherigen Anwesenheiten beim Entfernen oder Verschieben im ISC erhalten bleiben, ist nicht geprüft. Vor dem ersten echten Lauf an einer Testperson von Hand ausprobieren.

### Einrichtung

1. capulus-core-PR mergen, dann die Image-PRs von ISC-Anwesenheit-Bot und ISC-Manager-Bot.
2. Workflow importieren. Credentials zuordnen: **ISC-Anwesenheit-Bot API-Token**, **ISC-Manager-Bot API-Token**, **MDM Formulare**.
3. Testlauf über das Formular (dauert mehrere Stunden), Bericht prüfen.
4. Erst danach `testModus: false` setzen und aktiv lassen.

---

## Workflow „HiOrg-Mitglieder jährlich prüfen“

Datei: `argocd/apps/tech/n8n/workflows/isc-hiorg-mitglieder-pruefung.json` (`active` ist `false`). Läuft jedes Jahr am 2. Januar um 03:00, zusätzlich per Formular `isc-hiorg-mitglieder`.

### Ablauf

1. Der Workflow ruft `POST /mitglieder/pruefen` auf (ohne Body).
2. Der Bot meldet sich bei HiOrg-Server an (`login.php?ov=pela`) und liest die Mitgliederliste in der Standardansicht des Benutzers.
3. Er meldet sich einmal bei SEWOBE an und sucht jede Person mit Vor- und Nachnamen. Ohne passenden Treffer sucht er ein zweites Mal nur mit dem Nachnamen, weil die Suche mit vollem Namen nicht alle Personen findet.
4. Der Bericht geht über „Publish: Benachrichtigung“ mit `teamsChat` = `news` in den Teams-Chat Automations, dazu per Mail.

Es wird weder in HiOrg noch in SEWOBE etwas geändert, das ISC wird nicht aufgerufen.

### Ergebnis

| Feld | Bedeutung |
|---|---|
| `mitglied` | Anzahl der Personen mit aktivem Treffer in SEWOBE |
| `nichtMehr` | Name gefunden, aber kein Treffer aktiv |
| `abweichend` | Ähnlicher Name in SEWOBE (zweiter Vorname, fehlender Umlaut), von Hand prüfen. Titel in Klammern, Bindestriche und `ue` statt `ü` gelten als gleicher Name |
| `nichtGefunden` | Auch über den Nachnamen kein passender Treffer. Das heißt nicht, dass die Person ausgetreten ist |
| `nichtGeprueft` | Suche bei dieser Person fehlgeschlagen. Nach 3 Fehlern in Folge bricht der Lauf ab |

### Einrichtung

1. Zugangsdaten eines HiOrg-Benutzers ohne zweiten Faktor versiegeln. Das Skript ergänzt `values.yaml`:

   ```bash
   ./scripts/seal-isc-manager-bot-hiorg.sh
   ```

2. PR mergen und warten, bis das neue Image von `isc-manager-bot` ausgerollt ist.
3. Workflow in n8n importieren, Credential **ISC-Manager-Bot API-Token** zuweisen.
4. Einmal über das Formular testen und den Workflow aktivieren.

Ohne Zugangsdaten startet der Bot normal, nur dieser Aufruf antwortet mit `LOGIN_FAILED`.

### Grenzen

- Der Lauf dauert bei rund 100 Personen etwa 30 Minuten (`pruefungTimeoutMs`, Standard 60 Minuten). In dieser Zeit antworten die anderen Aufrufe des Bots mit `BUSY`.
- Welche Personen in der Liste stehen, bestimmt die Gruppenauswahl des HiOrg-Benutzers. Nach dem ersten Lauf die Anzahl mit der eigenen Ansicht vergleichen.

---

## Selektoren anpassen bei Änderungen an ISC oder SEWOBE

Alle Selektoren stehen an zwei Stellen: `src/isc/selectors.ts` und `src/sewobe/selectors.ts`. Ändert sich eine Seite, meldet der Bot `FORM_CHANGED` mit dem fehlenden Element. Login und Gliederungswechsel im ISC kommen aus der [gemeinsamen Basis](../02109_GemeinsameBasis/index.md). Die Mocks in `test/fixtures/mock-isc.ts` und `mock-sewobe.ts` müssen dieselben Selektoren bedienen.

### Lokal testen

```bash
cd argocd/apps/tech/isc-manager-bot
npm ci
npx playwright install chromium
npm test
```

Gegen die echten Systeme (nur Dry-Run, nichts wird gespeichert):

```bash
ISC_USERNAME=… ISC_PASSWORD=… SEWOBE_USERNAME=… SEWOBE_PASSWORD=… SEWOBE_TOTP_SECRET=… \
SMOKE_VORNAME=… SMOKE_NACHNAME=… npm run smoke
```

---

## Troubleshooting

| Symptom | Ursache | Abhilfe |
|---|---|---|
| Pod startet nicht, `CreateContainerConfigError` | SealedSecret fehlt oder nicht entschlüsselt | `kubectl -n isc-manager-bot get sealedsecret,secret`, Namespace und Name beim Versiegeln prüfen |
| Pod beendet sich mit „Konfigurationsfehler“ | Variable fehlt, URL ohne `https://`, TOTP-Secret nicht Base32 | `kubectl -n isc-manager-bot logs deploy/isc-manager-bot` |
| `TOTP_FAILED` | Secret falsch, Uhr des Nodes weicht ab | Secret neu versiegeln, `chronyc tracking` auf dem Node prüfen |
| `LOGIN_FAILED` mit `step: sewobe-login` | Passwort falsch oder Benutzer gesperrt | Anmeldung von Hand prüfen |
| `SEWOBE_NO_MATCH` | Schreibweise weicht ab, Person ist ausgeschieden oder die Suche findet sie nicht | In SEWOBE von Hand suchen, ggf. `mitgliedsnummer` mitschicken |
| `SEWOBE_AMBIGUOUS` | Mehrere aktive Personen gleichen Namens | `mitgliedsnummer` mitschicken |
| `ISC_CONFLICT` | Gleicher Name und Geburtstag im ISC, aber andere DLRG-Manager-Id, die keine vorläufige Nummer `1002011000xxx` ist | Im ISC klären, der Bot ändert nichts. Vorläufige Nummern überschreibt der Bot, echte Nummern `1002011700xxx` nie |
| `ISC_AMBIGUOUS` | Mehrere gleiche Personen im ISC | Dubletten im ISC bereinigen |
| `GESCHLECHT_FEHLT` | Neue Person, Anrede „Keine Anrede“ oder leer | In SEWOBE die Anrede pflegen |
| `LAND_UNBEKANNT` | Land in SEWOBE heißt im ISC anders | Land in SEWOBE prüfen |
| `FORM_CHANGED` | Seite im ISC oder SEWOBE hat sich geändert | Selektor anpassen, siehe oben |
| `SAVE_UNCONFIRMED` | ISC hat nicht bestätigt oder zeigt nach dem Speichern andere Werte (Schritt `isc-save`, `isc-address`, `isc-contacts`, `isc-membership`) | Person im ISC prüfen, Lauf wiederholen (idempotent) |
| Person im ISC ohne Mitgliedsnummer und ohne Eintritt, obwohl sie in SEWOBE steht | Die Person kam über das Anmeldeformular ins ISC (Adresse und Kontakte vorhanden, Mitgliedschaft ohne Nummer), der Bot lief für sie nicht oder scheiterte | Ergebnis des Abgleichs in der ntfy-Meldung prüfen, Person über das Test-Formular des Sync-Workflows übertragen |
| `BUSY` (429) | Anderer Lauf aktiv. Beim Abgleich mehrerer Personen hintereinander meist Folge eines langen oder hängenden Vorgängerlaufs | n8n wiederholt später. Bei vielen `BUSY` in Folge den ersten Fehler der Reihe suchen |
| `/members/new` meldet nie Treffer | SEWOBE-Suche findet keine Nummern oder `startNummer` liegt über allen vergebenen Nummern | Nummer von Hand in SEWOBE suchen, `after` auf eine bekannte Nummer setzen |
| Meldung „Keine Startnummer“ | Erststart ohne `startNummer` und ohne gemerkte Nummer | `startNummer` im Node „Konfiguration“ eintragen |

---

## Risiken

- **RPA gegen zwei Webseiten.** Ändert eines der Systeme seine Oberfläche, bricht der Lauf mit `FORM_CHANGED`. Er speichert dann nichts Halbes, weil nach jedem Schritt zurückgelesen wird.
- **Der Bot lief bisher nur gegen die Mocks.** Die Selektoren und Abläufe stammen aus Beobachtungen im echten ISC und in SEWOBE (Personenliste, Grunddaten speichern, Person neu anlegen, Adresse anlegen und ändern, Suche, Personenseite). Das Absenden von „Neue Mitgliedschaft“ und der komplette Lauf mit echtem TOTP wurden nicht live ausgeführt. Vor dem ersten Produktivlauf zuerst `npm run smoke` (Dry-Run), dann das Test-Formular mit `Testlauf = Ja` und erst danach mit `Nein` an einer Testperson ausprobieren.
- **Der Bot kann Personen im ISC anlegen und ändern.** Der ISC-Account braucht deshalb Personenrechte. Die Rechte so eng wie möglich halten.
- **Zweiter Faktor liegt im Cluster.** Wer `SEWOBE_TOTP_SECRET` und das Passwort hat, hat vollen SEWOBE-Zugang. Das Secret nur als SealedSecret ablegen und im Token-Register führen.
