# ISC-Abzeichen-Bot — donnerstags und dienstags abgenommene Abzeichen melden

Donnerstags von 17:00 bis 19:10 Uhr und dienstags von 18:30 bis 19:45 Uhr fragt n8n alle 5 Minuten, welche Abzeichen **am selben Tag abgenommen** wurden (Feld „Prüfung am“ in der Urkunden-App des DLRG-ISC). Jede Abnahme wird einmal gemeldet, wurde bis zum Ende des Fensters (Do 19:10, Di 19:45 Uhr) nichts abgenommen, folgt eine Meldung darüber. Eine Zusammenfassung der Abnahmen gibt es nicht. Der Flow ersetzt den früheren Workflow „ISC-Urkunden melden“.

> **Cluster:** TECH · Bot: `argocd/apps/tech/isc-abzeichen-bot/` · Workflow: [`isc-abzeichen-melden.json`](https://github.com/pkr-lab/capulus-core/blob/main/argocd/apps/tech/n8n/workflows/isc-abzeichen-melden.json)

---

## Überblick

```
n8n (Do 17:00–19:10, Di 18:30–19:45, alle 5 min)
  │  GET /abnahmen?datum=JJJJ-MM-TT          Bearer API_TOKEN
  ▼
isc-abzeichen-bot ──► Chromium ──► dlrg.net: Login, Gliederung 1002011, Urkunden-App
  │  JSON: Urkunden mit Prüfung am = datum, nur PO 111, 121, 122, 123, 141
  ▼
n8n
  ├─ neue Abnahmen   ─► je Abzeichen eine Mail über „Publish: Benachrichtigung“
  ├─ Letzter Lauf    ─► (Do 19:10, Di 19:45) ohne Abnahmen: „keine Abzeichen abgenommen“
  ├─ nichts Neues    ─► Ende
  └─ Fehler vom Bot  ─► ntfy-Topic isc-urkunden und Teams, je Fehlercode einmal pro Abend und im letzten Lauf
                        (Timeout erst beim zweiten Lauf in Folge)
```

Gemeldet werden Seepferdchen (111), Deutsches Schwimmabzeichen Bronze, Silber, Gold (121 bis 123) und Juniorretter (141). Rettungsschwimmabzeichen (151 bis 153) und Schnorcheltauchen (161) nur dienstags: Der Workflow hängt dann `&ausbildungen=151,152,153,161` an (Node `Konfiguration`, Feld `fenster`, je Wochentag `ausbildungen`), donnerstags gilt die Standardauswahl. Andere Auswahl: `&ausbildungen=111,121,151` an die URL im Node **Abnahmen abrufen** hängen.

## Inhalt der Meldung

```
Name: Erika Beispiel
Geburtsdatum: 03.04.2019
Abzeichen: Frühschwimmer (Seepferdchen)
Registriernummer: 1002011/111/041/26
Ausbilder/Prüfer: Prüferin Muster
Prüfernummer: 10/181/99/01
Prüfung am: 17.12.2026
Ausstellungsdatum: 17.12.2026
Fällig: 5,00 €
Geschlecht: weiblich
Straße: Musterweg 1
PLZ / Ort: 56626 Andernach
Land: DE
Status: aktiv, bestätigt
Lehrgang von / bis: - / -
Lehrgang PLZ / Ort: 56626 Andernach
Bemerkungen: -
```

Die Zeile **Fällig** nennt die Gebühr für das Abzeichen: 5,00 €, bei Juniorretter 8,50 €, bei Rettungsschwimmabzeichen (151 bis 153) 4,00 € und bei Schnorcheltauchen (161) 5,00 €. Die Beträge stehen als `preis`, `preisJuniorretter` und `preiseJePo` (je PO-Nummer) im Node **Konfiguration**. Gilt eine PO-Nummer in `preiseJePo`, hat sie Vorrang, sonst erkennt der Flow Juniorretter am Abzeichen-Namen.

Die Kartendaten liest der Bot je Abnahme mit der Aktion `ladeUrkunde`. Schlägt das für eine Karte fehl, kommt die Abnahme ohne diese Felder mit dem Hinweis „Details konnten nicht gelesen werden“. Prüfungskarten, Dokumente und Historie liefert der Bot, sie stehen aber weder in der Mail noch in der Teams-Karte.

Die Urkunden-App kennt kein eigenes Feld „Ausbilder“. Der Prüfer wird dort aus der Liste der Ausbilder gewählt und ist die gemeldete Person.

## Versand

Der Workflow ruft [„Publish: Benachrichtigung“](../../02700_Automatisierung/02701_N8n/index.md#publish-zentrale-meldung-und-morgenbericht) mit `mailRoh` auf und wartet darauf. Die Mail geht an `mailAn` (`peter.kretzer@dlrg.org`), Mattermost und ntfy sind aus. Schlägt der Versand fehl, endet der Lauf mit Fehler und der Fehler-Handler meldet per ntfy.

Die Meldungen gehen nacheinander raus (Node **Mails nacheinander**). Erst nach erfolgreichem Versand merkt sich **Als gemeldet merken** die UID. Scheitert eine Meldung, bricht der Lauf dort ab: Diese und alle folgenden Abnahmen versucht der nächste Lauf erneut, bereits versendete nicht. Solange der Versand gestört ist, meldet der Fehler-Handler jeden Lauf.

## Timeouts

Ein einzelner `TIMEOUT` vom Bot (etwa weil das ISC kurz langsam ist) wird nicht gemeldet. Erst wenn der nächste Lauf wieder in einen Timeout läuft, geht die Fehlermeldung raus. Im letzten Lauf des Abends wird sofort gemeldet. Alle anderen Fehlercodes werden sofort gemeldet.

Der Power-Automate-Flow **1002011-News-Chat** postet Mails an diese Adresse in den Teams-Gruppenchat News. Der Workflow gibt eine eigene `teamsKarte` mit: Die Karte je Abnahme enthält alle Felder der Mail, also auch Geburtsdatum und Anschrift. Lehnt Teams die Karte ab, postet der Flow nur den Betreff. Ab etwa 26 KB kürzt Publish die Karte.

### Eigener Teams-Chat für Abnahmen

Der Workflow setzt `teamsChat` = `abzeichen`. Publish schickt die Karte über den Webhook in den Chat Abzeichen & Schnuppertraining, siehe [Teams-Chats](../../02700_Automatisierung/02701_N8n/index.md#teams-chats). Der Betreff-Weg unten gilt nur noch für den Rückfall per Mail.

Mails zu Abnahmen (eine je Abnahme) beginnen im Betreff mit `[Abzeichen]`. Fehlermeldungen und die Meldung „keine Abzeichen abgenommen“ haben die Marke nicht und bleiben im Chat News. Die Trennung passiert im Power-Automate-Flow **1002011-News-Chat**: Die Aktion **Chat_Abzeichen** enthält die ID des neuen Chats (`19:…@thread.v2`), alle Teams-Aktionen wählen den Chat nach dem Betreff. Solange dort keine ID steht, die mit `19:` beginnt, landet alles im Chat News.

| Mail | Betreff |
|---|---|
| Abnahme | `[Abzeichen] <Name>: <Abzeichen> abgenommen am <Datum>` |
| nichts abgenommen | `Am <Datum> wurden keine Abzeichen abgenommen` |

---

## API

| Endpunkt | Bedeutung |
|---|---|
| `GET /abnahmen` | Abnahmen eines Tages. Parameter `datum` (Standard: heute, Europe/Berlin), `ausbildungen` (PO-Nummern) |
| `GET /healthz`, `GET /readyz` | ohne Token |

Antwort: `ok`, `datum`, `poNummern`, `gelesen`, `abnahmen` (`uid`, `name`, `geburtsdatum`, `abzeichen`, `poNr`, `registriernummer`, `prueferName`, `prueferNummer`, `pruefungAm`, `ausgestelltAm`, `details` mit Anschrift, Status, Lehrgang, Bemerkung, Prüfungskarten, Dokumentnamen und Historie oder `null`), `durationMs`. Fehler: `ok: false`, `errorCode`, `step`, `error`. Ungültige Parameter ergeben `400`.

Login, Gliederungswechsel, Auslesen und Filter kommen aus der [gemeinsamen Basis](../02109_GemeinsameBasis/index.md).

## Secrets anlegen und versiegeln

Der Chart startet inaktiv (`replicaCount: 0`, `secrets.enabled: false`). `scripts/seal-isc-abzeichen-bot.sh` fragt `ISC_USERNAME` und `ISC_PASSWORD` ab, erzeugt den `API_TOKEN`, trägt alles in `values.yaml` ein und schaltet den Chart ein. Der ISC-Benutzer braucht in der Gliederung `1002011` Leserechte für die Urkunden-App.

## Einrichtung

1. Ansible-PR mergen (Namespace `isc-abzeichen-bot`) und `argocd/bootstrap/projects.yaml` im Hub anwenden (`kubectl diff`, dann `kubectl apply`), siehe [09003_ArgocdUndBootstrap](../../../09000_Hintergruende/09003_ArgocdUndBootstrap.md).
2. capulus-core-PR mergen. `build-images.yml` baut das Image, der Bump-PR setzt `image.tag`. Diesen PR mergen.
3. Secrets versiegeln, per PR mergen.
4. Der Workflow liegt in n8n als **ISC-Abzeichen melden** (ID `XZ8NkKXEOVCu0BgV`). Credential **ISC-Abzeichen-Bot API-Token** anlegen (Header Auth, `Authorization: Bearer <API_TOKEN>`) und im Node **Abnahmen abrufen** auswählen.
5. Probelauf mit `testModus: true` über **Manuell testen** (meldet die Abnahmen von heute als `[TEST]`, auch in Teams), dann `testModus: false` und aktivieren. Für einen Lauf mit einem früheren Tag zusätzlich `testDatum: 'JJJJ-MM-TT'` setzen, es wirkt nur im Testmodus. Der Testmodus meldet jedes Mal alle Abnahmen des Tages und merkt sich nichts.

Zeitfenster ändern: Trigger (`0 */5 17-18 * * 4`, `0 0,5,10 19 * * 4`) und `startAb`, `abschlussAb`, `endeBis` im Node **Konfiguration** gemeinsam anpassen.

## Datenschutz

Die Meldungen enthalten Namen, Geburtsdaten, Anschriften, meist zu Kindern. `mailAn` nur auf interne Adressen setzen. Alle Mitglieder des Teams-Chats News sehen sämtliche Angaben je Abnahme. Der Bot loggt keine Namen. n8n speichert die Antworten in der Ausführungshistorie, die gemerkten UIDs stehen ohne Namen in den Static Data.

## Grenzen

- Eine Abnahme, die erst nach dem letzten Lauf (Do 19:10, Di 19:45 Uhr) im ISC eingetragen wird, wird nicht gemeldet, auch nicht am Folgetag.
- Schlägt der Versand im letzten Lauf fehl, gibt es keinen weiteren Versuch. Die Abnahme muss dann aus dem ISC nachgetragen werden.
- „Versendet“ heißt: „Publish: Benachrichtigung“ hat die Meldung ohne Fehler abgegeben. Ob Teams sie anzeigt, prüft der Workflow nicht.
- n8n speichert den Stand nur bei Läufen eines aktiven Workflows.
- Ändert der DLRG die Urkunden-App, muss `libs/isc-common/src/isc/urkunden.ts` angepasst werden.

## Lokal testen

```bash
cd argocd/apps/tech/isc-abzeichen-bot
npm ci
npm test
```

Die Tests laufen gegen das Mock-ISC des News-Bots.

## Troubleshooting

| Symptom | Ursache und Lösung |
|---|---|
| ntfy: `FORM_CHANGED` im Schritt `urkunden` | Benutzer ohne Rechte für die Urkunden-App oder Seite geändert |
| ntfy: `LOGIN_FAILED` | Zugangsdaten neu versiegeln |
| ntfy: `keine Antwort vom ISC-Abzeichen-Bot` | Pod läuft nicht (`replicaCount`, Secret, Image-Tag) oder Credential falsch |
| Keine Mail, kein Fehler | `mailAn` im Node **Konfiguration** und Ausführung von „Publish: Benachrichtigung“ prüfen |
| Abnahme fehlt | „Prüfung am“ ist nicht heute, Abzeichen nicht in der Auswahl oder erst nach dem letzten Lauf eingetragen |
