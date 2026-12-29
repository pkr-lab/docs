# ISC-Anwesenheit-Bot — Erinnerung an die Mitgliedschaft

Dienstags um 17:00 Uhr und donnerstags um 16:00 Uhr prüft n8n, wie oft die Person hinter einer **DLRG-Manager-ID** in den letzten 180 Tagen im Training anwesend war. Bei genau zwei Anwesenheiten geht eine Erinnerung an die Mitgliedschaft raus, ab drei Anwesenheiten eine rote Warnung. Pro Person kommt eine Mail, spätestens 30 Minuten nach Beginn (dienstags 17:30, donnerstags 16:30 Uhr). Die Mails landen im Teams-Chat News.

> **Cluster:** TECH · Bot: `argocd/apps/tech/isc-anwesenheit-bot/` · Workflow: [`isc-anwesenheit-melden.json`](https://github.com/pkr-lab/capulus-core/blob/main/argocd/apps/tech/n8n/workflows/isc-anwesenheit-melden.json)

---

## Überblick

```
n8n (Di 17:00 und Do 16:00, jeweils Wiederholung nach 10 und 20 Minuten)
  │  POST /anwesenheiten { managerIds, tage: 180 }      Bearer API_TOKEN
  ▼
isc-anwesenheit-bot ──► Chromium ──► dlrg.net: Login, Gliederung 1002011, Training-App
  │  Teilnehmerliste (loadTeilnehmerListe) + Anwesenheiten aller Gruppen (gruppenAnwesenheiten)
  │  JSON: je Manager-ID Person, Mitglied ja/nein, Anzahl Anwesenheiten
  ▼
n8n
  ├─ genau 2 Anwesenheiten, kein Mitglied ─► Mail „Erinnerung an Mitgliedschaft“
  ├─ 3 oder mehr, kein Mitglied            ─► rote Warnung per Mail
  ├─ doppelt vergebene ID                  ─► rote Warnung per Mail, einmal je Tag
  ├─ Mitglied oder unbekannte ID           ─► übersprungen
  └─ Fehler vom Bot                        ─► Mail und ntfy-Topic isc-urkunden, je Fehlercode einmal pro Tag
```

Der Bot öffnet „Trainingsgruppen → alle aktiven Gruppen“, stellt die Ansicht her (siehe unten) und ruft dann im Browser dieselben beiden Funktionen auf wie die Seite (`dlrg_DoPost`). Die Auswertung macht er selbst, die Daten hängen nicht von den gewählten Spalten ab.

## Regeln

| Regel | Umsetzung |
|---|---|
| Zähler | Tage mit Status `A` (anwesend) im Zeitraum heute minus 180 Tage bis heute (Europe/Berlin, beide Tage eingeschlossen). `E` (entschuldigt) und `X` zählen nicht |
| Mehrere Gruppen | Ist eine Person in mehreren Gruppen, zählt jeder Tag nur einmal |
| Person hinter der Nummer | Der Bot sucht bei jedem Lauf, wer die Nummer **gerade** hat. Wechselt die Person, zählt die neue Person |
| Mitglieder | Personen mit `mitglied = true` werden übersprungen |
| Doppelt vergebene Nummer | Der Bot meldet `doppelt`. Der Flow zählt dafür nichts und schickt je Tag eine rote Mail `WARNUNG: Manager-ID <Nr> doppelt vergeben` in den Chat Abzeichen & Schnuppertraining, bis das geklärt ist |
| Unbekannte Nummer | `nicht_gefunden`, der Flow überspringt sie ohne Mail |
| Nicht doppelt melden | Gemerkt wird `Manager-ID:Person:Stufe`. Eine Person bekommt die Erinnerung (2) einmal und die Warnung (ab 3) einmal. Eine andere Person hinter derselben Nummer wird neu gemeldet |

## Inhalt der Meldung

Erinnerung bei genau zwei Anwesenheiten:

```
Erika Beispiel war bereits zweimal anwesend, Erinnerung an Mitgliedschaft
DLRG-Manager-ID: 1002011000001
```

Warnung ab drei Anwesenheiten, in der Mail und in der Teams-Karte rot hinterlegt:

```
WARNUNG
Max Mustermann war bereits 3-mal anwesend, Erinnerung an Mitgliedschaft
DLRG-Manager-ID: 1002011000002
```

| Mail | Betreff |
|---|---|
| Erinnerung | `<Name> war bereits zweimal anwesend` |
| Warnung | `WARNUNG: <Name> war bereits <n>-mal anwesend` |
| Fehler | `[Fehler] ISC-Anwesenheit melden: …` |

## Zammad-Entwurf an die Familie

Mit `zammadAktiv: true` im Node **Konfiguration** legt der Flow für jedes Kind mit vorläufiger Nummer (`1002011000xxx`), das mindestens `infoBei` (2) Mal da war und kein Mitglied ist, ein Ticket in `ticket.emue365.de` an:

| Feld | Wert |
|---|---|
| Titel | `Schnuppertraining: <Name>` |
| Typ | `zammadTyp` (`Information`). Der Ticket-Typ ist in Zammad ein Pflichtfeld, ohne ihn lehnt Zammad das Anlegen mit `422` ab |
| Gruppe | Ausbildung: `zammadGruppenName` für das Ticket, `zammadGruppe` (2) für den Entwurf |
| Bearbeiter | keiner (`owner_id` 1) |
| Kunde | `zammadKunde` (eigene Adresse, nicht die Familie, damit keine automatische Antwort an die Familie geht) |
| Artikel | interne Notiz |
| Entwurf | öffentliche E-Mail als **geteilter Entwurf** an die E-Mail-Adressen aus dem ISC-Kontakt |

Der Text steht im Node **Entwürfe vorbereiten** und ist als Brief aufgebaut: Anrede („Sehr geehrte Eltern von <Name>,“), zwei Absätze mit dem Link zum Schnuppertraining, Gruß von „Daniela Saxer, Team Ausbildung“ und die Signatur der Ortsgruppe. Ist kein Name bekannt, steht „Sehr geehrte Damen und Herren,“. Die interne Notiz im Ticket nennt Name, Manager-ID und Besuche und enthält den Text zur Ansicht. Den Entwurf selbst findet man beim Antworten mit Typ E-Mail (geteilter Entwurf). Die Notiz steht dort, weil das Antwortfeld bei einem Ticket, dessen erster Artikel eine Notiz ist, zunächst auf Notiz steht und den Entwurf nicht zeigt.

Die E-Mail-Adressen liest der Flow in einem eigenen Schritt: **Kinder für Entwurf** → **E-Mail im ISC auslesen** (`POST /emails` am Anwesenheit-Bot) → **Entwürfe vorbereiten**. Der Manager-Bot ist daran nicht beteiligt. Nicht jedes Kind hat eine E-Mail im Kontakt. Dann legt der Flow trotzdem das Ticket an, ohne Entwurf, mit dem Text als interne Notiz zum Ausdrucken oder persönlichen Übergeben, und meldet das im Chat Abzeichen & Schnuppertraining.

Der Flow versendet nichts. Der Entwurf geht erst raus, wenn ihn jemand im Ticket öffnet, prüft und absendet. Danach meldet der Flow im Chat Abzeichen & Schnuppertraining, dass ein Entwurf bereitliegt.

| Fall | Verhalten |
|---|---|
| Keine E-Mail im ISC-Kontakt | Ticket mit dem Text als interner Notiz, kein Entwurf, Meldung im Chat Abzeichen & Schnuppertraining |
| Kontakt nicht lesbar | Kein Ticket, rote Meldung im Chat Abzeichen & Schnuppertraining, höchstens einmal je Person und Tag. Spätere Läufe versuchen es erneut |
| Ticket nicht angelegt | Rote Meldung, der nächste Lauf versucht es erneut |
| Ticket angelegt, Entwurf nicht gespeichert | Rote Meldung mit Ticketnummer, Entwurf von Hand schreiben. Kein zweites Ticket |
| `/emails` schlägt fehl | Eine rote Meldung, der nächste Lauf versucht es erneut |
| Person hat schon ein Ticket | Kein weiteres (gemerkt in `zammadTickets` je Person) |
| `testModus: true` | Kein Ticket |

`zammadAktiv` steht auf `true`; der Bot braucht dafür das Image mit `POST /emails`. Mit `false` legt der Flow keine Tickets an. Das Ticket legt die n8n-Node **Zammad** an (Credential **Zammad ticket.emue365**). Den geteilten Entwurf kann diese Node nicht, er läuft über eine HTTP-Node mit der Credential **Zammad ticket.emue365 API-Token**.

## Ansicht der Teilnehmerliste

Vor dem Lesen prüft und korrigiert der Bot die Ansicht der Seite:

| Schritt | Was der Bot tut |
|---|---|
| Gruppe | Zeigt die Gruppenauswahl etwas anderes als „Alle aktiven Gruppen“, wählt der Bot diesen Eintrag. Gelingt das nicht, endet der Lauf mit `FORM_CHANGED` im Schritt `ansicht` |
| Filter | „Suche zurücksetzen“ leert Suchfeld und Spaltenfilter der Teilnehmertabelle |
| Spalten | Im Menü „Spalten auswählen“ schaltet er **Name**, **Vorname** und **DLRG-Manager-ID** ein, falls sie fehlen. Andere Spalten bleiben, wie sie sind |

Lassen sich Filter oder Spalten nicht einstellen, liest der Bot trotzdem weiter und schreibt eine Warnung ins Log, denn die Daten hängen nicht von der Ansicht ab. Fehlen Tabelle oder Gruppenauswahl, bricht er ab.

Der Bot zählt danach die Zeilen der Tabelle. Weicht die Zahl von der Teilnehmerliste ab, schreibt er eine Warnung ins Log. Die Antwort enthält die Zahl als `gelesen.tabellenzeilen`.

## Manager-IDs

Die IDs stehen im Node **Konfiguration** des Workflows: `managerIdPraefix` (`1002011`), `managerIdVon` und `managerIdBis` bilden den Bereich `1002011000001` bis `1002011000020`. Weitere oder einzelne IDs kommen in `weitereManagerIds` (Liste von Texten mit 13 Ziffern). Eine ID mit anderer Länge lehnt der Bot mit `400` ab.

## Versand

Der Workflow ruft [„Publish: Benachrichtigung“](../../02700_Automatisierung/02701_N8n/index.md#publish-zentrale-meldung-und-morgenbericht) mit `mailRoh` auf, genau wie der [ISC-Abzeichen-Bot](../02101_IscAbzeichenBot/index.md). Der Workflow setzt `teamsChat` = `abzeichen`, Publish schickt die Meldung und die Fehlermeldungen über den Webhook in den Teams-Chat Abzeichen & Schnuppertraining ([Teams-Chats](../../02700_Automatisierung/02701_N8n/index.md#teams-chats)). Beim Rückfall per Mail postet der Power-Automate-Flow **1002011-News-Chat** sie in den News-Chat. Ein Betreff mit `[Abzeichen]` ginge in den [Abzeichen-Chat](../02101_IscAbzeichenBot/index.md#eigener-teams-chat-für-abnahmen).

Der Zeitplan: Trigger `0 0,10,20 16 * * 4`. Läuft der erste Versuch fehl, folgen 16:10 und 16:20 Uhr. Nach einem erfolgreichen Lauf überspringt der Flow die weiteren Versuche des Tages. Läuft der Flow nach 16:30 Uhr an, tut er nichts, damit keine Mail zu spät kommt.

---

## Ausbildungsstunden je Jahr

Am 5. Januar um 08:00 Uhr meldet der Workflow **ISC-Ausbildungsstunden melden** ([`isc-ausbildungsstunden-melden.json`](https://github.com/pkr-lab/capulus-core/blob/main/argocd/apps/tech/n8n/workflows/isc-ausbildungsstunden-melden.json)) die Stunden des Bereichs Ausbildung im Vorjahr. Die Meldung geht über „Publish: Benachrichtigung“ an den Teams-Chat Abzeichen & Schnuppertraining.

| Teil | Regel |
|---|---|
| Training | Ein Tag zählt, wenn mindestens 3 Personen (Teilnehmende und Ausbildende) den Status `A` haben. Das ISC speichert nur das Datum, die Stunden kommen aus dem Wochentag: Dienstag 1, Donnerstag 2. Gemeldet werden Anzahl und Stunden je Wochentag |
| Trainerstunden Training | Je gezähltem Tag die anwesenden Ausbildenden (Status `A`, jede Person einmal je Tag) mal die Stunden des Tages. Wer am Donnerstag nur in einer der beiden Stunden da war, zählt trotzdem mit 2 Stunden |
| Keine Personen | Einträge mit `iPad` oder `Becken` im Namen zählen weder als anwesend noch als Ausbildende |
| Trainerstunden Seminare | Seminarstunden mal `kursTrainer` aus dem Node **Konfiguration**: Erwachsenenschwimmkurs 4, Crashkurs 3, Kraulkurs 3, Prüfungskurs und DRSA 1. Ohne Regel steht „Trainerzahl fehlt“, das Seminar fehlt dann in den Trainerstunden |
| Seminare | Fachbereiche `Ausbildung` und `Rettungsschwimmen`, ohne abgesagte. Erste-Hilfe und Medizin zählen nicht |
| Seminartermine | Die Datumsspalten im Reiter „Anwesenheiten“ des Seminars, nur Termine im abgefragten Jahr bis heute. Kurse aus dem Vorjahr, die ins Jahr hineinreichen, zählen mit ihren Terminen |
| Stunden je Termin | Zuerst `terminStunden` im Node **Konfiguration** (Teil des Titels, z. B. Erwachsenenschwimmkurs 2,5), sonst Uhrzeit „Von“ bis „Bis“ des Seminars |
| Stunden fehlen | Steht „Bis“ auf 00:00 und passt keine Regel, nennt die Meldung die Termine mit „Stunden fehlen“. Sie sind nicht in der Summe. Abhilfe: Regel in `terminStunden` ergänzen oder die Endzeit im Seminar eintragen |

Ein anderes Jahr: `testJahr` im Node **Konfiguration** setzen und **Manuell starten**, danach wieder auf `0`. Trainingsgruppen, die vor dem Lauf deaktiviert werden, fehlen in der Zählung.

Einrichtung: Image mit `POST /ausbildungsstunden` ausrollen, Workflow in n8n mit der Credential **ISC-Anwesenheit-Bot API-Token** veröffentlichen. Der ISC-Benutzer braucht zusätzlich Leserechte in der Seminar-App.

---

## API

| Endpunkt | Bedeutung |
|---|---|
| `POST /anwesenheiten` | Body `{ "managerIds": ["1002011000001", …], "tage": 180, "heute": "JJJJ-MM-TT" }`. Pflicht ist nur `managerIds` (1 bis 500 Einträge, je 13 Ziffern). `tage` (1 bis 730, Standard 180), `heute` (Standard: heute in Berlin) sind optional |
| `POST /ausbildungsstunden` | Body `{ "jahr": 2026, "trainingsstunden": { "2": 1, "4": 2 }, "fachbereiche": ["Ausbildung"], "terminStunden": [{ "titel": "…", "stunden": 2.5 }], "kursTrainer": [{ "titel": "…", "trainer": 4 }], "minAnwesende": 3 }`. Pflicht sind `jahr`, `trainingsstunden` (Wochentag 0 = Sonntag) und `fachbereiche`. Antwort: `training`, `seminare`, `summe` |
| `POST /emails` | Body `{ "personUids": [123] }` (1 bis 50 Personen). Liest die E-Mail-Adressen aus dem Kontakt jeder Person. Antwort: `kontakte` mit `personUid`, `emails`, bei unlesbarem Kontakt `emailFehler: true` |
| `GET /healthz`, `GET /readyz` | ohne Token |

Antwort: `ok`, `von`, `bis`, `tage`, `gelesen` (`personen`, `gruppen`, `tabellenzeilen`), `ergebnisse`, `durationMs`. Je Manager-ID steht in `ergebnisse` einer von drei Fällen:

| `status` | Weitere Felder |
|---|---|
| `gefunden` | `personUid`, `vorname`, `nachname`, `mitglied`, `anwesend`, `letzterBesuch` |
| `doppelt` | `personen` (Anzahl der Personen mit dieser Nummer) |
| `nicht_gefunden` | — |

Fehler: `ok: false`, `errorCode`, `step`, `error`. Ungültige Eingaben ergeben `400`, ein laufender Lauf `429`. Login, Gliederungswechsel und Browser-Start kommen aus der [gemeinsamen Basis](../02109_GemeinsameBasis/index.md).

## Secrets anlegen und versiegeln

Der Chart startet inaktiv (`replicaCount: 0`, `secrets.enabled: false`). `scripts/seal-isc-anwesenheit-bot.sh` fragt `ISC_USERNAME` und `ISC_PASSWORD` ab, erzeugt den `API_TOKEN`, trägt alles in `values.yaml` ein und schaltet den Chart ein. Der ISC-Benutzer braucht in der Gliederung `1002011` Leserechte für die Training-App, für `/emails` auch für die Personen-App. Es kann derselbe Benutzer sein wie beim Abzeichen-Bot.

## Einrichtung

1. Ansible-PR mergen (Namespace `isc-anwesenheit-bot`) und `argocd/bootstrap/projects.yaml` im Hub anwenden (`kubectl diff`, dann `kubectl apply`), siehe [09003_ArgocdUndBootstrap](../../../09000_Hintergruende/09003_ArgocdUndBootstrap.md).
2. capulus-core-PR mergen. `build-images.yml` baut das Image, der Bump-PR setzt `image.tag`. Diesen PR mergen.
3. Secrets versiegeln, per PR mergen.
4. Der Workflow liegt in n8n als **ISC-Anwesenheit melden** (inaktiv). Credential **ISC-Anwesenheit-Bot API-Token** anlegen (Header Auth, `Authorization: Bearer <API_TOKEN>`) und im Node **Anwesenheiten abrufen** auswählen.
5. Probelauf mit `testModus: true` über **Manuell testen** (meldet alle Treffer als `[TEST]`, auch in Teams), dann `testModus: false` und aktivieren. Für einen Zeitraum, der an einem früheren Tag endet, `testDatum: 'JJJJ-MM-TT'` setzen, es wirkt nur im Testmodus. Der Testmodus merkt sich nichts und ignoriert Wochentag und Uhrzeit.

Zeitfenster ändern: Cron-Ausdrücke des Triggers und die Liste `termine` (`wochentag`, `startAb`, `endeBis`) im Node **Konfiguration** gemeinsam anpassen. Schwellen ändern: `infoBei` (2) und `warnAb` (3).

## Datenschutz

Die Meldungen enthalten Namen und Manager-IDs, meist zu Kindern. Der Bot liest die komplette Teilnehmerliste und alle Anwesenheiten der Gruppen, gibt aber nur die Treffer zu den angefragten IDs zurück. Er loggt keine Namen. Über `/emails` liest er zusätzlich die E-Mail-Adressen der betroffenen Personen; sie stehen in der Ausführungshistorie von n8n und im Zammad-Ticket. n8n speichert die Antworten in der Ausführungshistorie, gemerkt werden nur `Manager-ID:Personennummer:Stufe`.

## Grenzen

- Doppelt vergebene Manager-IDs werden vorerst nicht gemeldet.
- Schlägt der Versand fehl, gilt die Person trotzdem schon als gemeldet.
- Wird eine Anwesenheit nach dem Lauf nachgetragen, greift sie erst beim nächsten Termin (Dienstag oder Donnerstag).
- n8n speichert den Stand nur bei Läufen eines aktiven Workflows.
- Die Teilnehmerliste enthält nur Personen, die einer aktiven Trainingsgruppe angehören.
- Ändert der DLRG die Training-App, muss `isc-anwesenheit-bot/src/training.ts` angepasst werden.

## Lokal testen

```bash
cd argocd/apps/tech/isc-anwesenheit-bot
npm ci
npm test
```

Die Tests laufen gegen das Mock-ISC des News-Bots.

## Troubleshooting

| Symptom | Ursache und Lösung |
|---|---|
| ntfy: `FORM_CHANGED` im Schritt `training` | Benutzer ohne Rechte für die Training-App oder Seite geändert |
| ntfy: `FORM_CHANGED` im Schritt `ansicht` | Teilnehmertabelle oder Gruppenauswahl haben sich geändert, `src/training.ts` anpassen |
| Log: „Ansicht der Teilnehmerliste nicht vollständig hergestellt“ | Filter- oder Spaltenknopf hat sich geändert. Die Meldungen laufen weiter, `src/training.ts` bei Gelegenheit anpassen |
| ntfy: `LOGIN_FAILED` | Zugangsdaten neu versiegeln |
| ntfy: `keine Antwort vom ISC-Anwesenheits-Bot` | Pod läuft nicht (`replicaCount`, Secret, Image-Tag) oder Credential falsch |
| Keine Mail, kein Fehler | Person ist Mitglied, hat nicht genau 2 (oder mindestens 3) Anwesenheiten, wurde schon gemeldet oder die Nummer ist unbekannt. Die Antwort des Bots steht in der Ausführung unter **Anwesenheiten abrufen** |
| Anwesenheiten zu niedrig | Nur Status `A` zählt. `E` und `X` zählen nicht |

## Nicht-Mitglieder mit Mitgliedsnummer

`POST /nichtmitglieder` mit Body `{ "praefix": "1002011700" }` liefert aus allen aktiven Trainingsgruppen die Personen, deren DLRG-Manager-ID mit dem Präfix beginnt und die nirgends als Mitglied geführt werden: `gelesen` und `personen` (`personUid`, `vorname`, `nachname`, `managerId`). Der Dienst liest nur. Aufrufer ist der [Jahresabgleich](../02103_IscManagerBot/index.md).

## Jahresende: Endpunkte

Aufrufer ist der Workflow [ISC Jahresende](../02103_IscManagerBot/index.md#workflow-jahresende-mitgliedschaft-prüfen).

| Endpunkt | Bedeutung |
|---|---|
| `POST /jahresende` | Body `{ "monate": 5, "ohnePraefix": "1002011000", "kartei": "Kartei-Leichen" }`, nur lesend. Antwort: `mitglieder`, `abwesend`, `ohneEintrag` (je Person mit `zuordnungen`), `karteiGruppe`, `stichtag`, `datenAb`, `ausreichend` |
| `POST /gruppen/aendern` | Body `{ "aktion": "entfernen" \| "verschieben", "zielGruppenId": 1, "zuordnungen": [{ "personUid": 1, "teilnehmerId": 2, "gruppenId": 3 }], "dryRun": false }`, höchstens 20 Einträge. Ohne `"dryRun": false` wird nichts geändert. Nach jeder Änderung liest der Bot die Liste neu: `erledigt`, `geplant`, `nicht_gefunden` oder `fehlgeschlagen` |

`/gruppen/aendern` ist der einzige schreibende Zugriff dieses Dienstes. Der ISC-Benutzer braucht dafür Schreibrechte in der Training-App.
