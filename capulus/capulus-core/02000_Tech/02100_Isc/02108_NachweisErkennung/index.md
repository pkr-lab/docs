# Nachweis-Erkennung — hochgeladene Kursnachweise lesen und melden

n8n-Workflow, der Nachweise liest, die Teilnehmende für einen Kurs in SharePoint hochladen, und das Ergebnis in den Teams-Chat Seminarverwaltung meldet. Er prüft **nicht**, ob ein Nachweis echt ist, lässt den [Nachweis-Bot](#nachweis-bot-voraussetzungen-im-isc) die Voraussetzungen im ISC abgleichen. Dieser läuft als **Probelauf** und ändert dort nichts, solange `modus` nicht auf `active` steht.

> **Cluster:** TECH · Workflow `Nachweise: Upload erkennen` in [`nachweise-erkennen.json`](https://github.com/pkr-lab/capulus-core/blob/main/argocd/apps/tech/n8n/workflows/nachweise-erkennen.json) · Modell `gemma3:27b-it-q8_0` auf dem [Ollama-PC](../../02700_Automatisierung/02702_Ollama/index.md).

---

## Ablauf

```
SharePoint (Kursordner) ──▶ Power-Automate-Flow ──▶ Mail ──▶ Postfach, Ordner „Nachweise“
                                                                      │ IMAP
                                                                      ▼
                                              n8n ──▶ Ollama-PC ──▶ Teams „Seminarverwaltung“
```

| Schritt | Was passiert |
|---|---|
| 1. Mail abholen | ungelesene Mails mit „Nachweis“ im Betreff aus dem Ordner `Nachweise`, danach als gelesen markiert |
| 2. Ollama-PC wecken | über die carplay-api, bis zu 300 Sekunden warten |
| 3. Prüfen | nur Absender aus `cfg.absender`, Betreff `Nachweis \| <Seminarnummer> \| <Dateiname>` |
| 4. Lesen | PDF mit Text: Textebene. Gescanntes PDF (erste zwei Seiten), JPG, PNG, HEIC, HEIF, WEBP, TIFF, GIF: Bilderkennung |
| 5. ISC abgleichen | je Person über den Nachweis-Bot |
| 6. Melden | eine Teams-Meldung: zuerst **Bitte selbst prüfen** (Kästchen je Person: Fehlendes, Hinweise, Unterschrift, ISC-Punkte von Hand), dann **Automatisch erkannt**, dann der ISC-Teil |
| 7. Löschen | verarbeitete Mails aus `Nachweise` sofort, alle übrigen nach 7 Tagen (täglich 03:00) |

---

## Was die Meldung enthält

Je Datei: Name, Art, Titel, Ausstellungsdatum, Alter in Monaten und Dateiname. Das Geburtsdatum wird gelesen, aber nicht gemeldet.

Arten: Erste Hilfe, DLRG E-Learning, Schwimm-/Rettungsschwimmabzeichen, Ärztliche Bescheinigung, Selbsterklärung Gesundheit, Einverständnis der Eltern, Sonstiges.

| „bitte prüfen“ | Bedeutung |
|---|---|
| aus einem Bild gelesen | bei jedem Foto und Scan. Das Modell kann Ziffern falsch lesen, ohne es zu merken |
| Nachname steht nicht im Dateinamen | Zuordnung zur Datei nicht bestätigt |
| Name oder Ausstellungsdatum nicht lesbar | im Original nachsehen |
| Datum liegt in der Zukunft | falsch gelesen oder falsches Dokument |
| Art nicht zugeordnet | keine der bekannten Arten |
| Datei konnte nicht umgewandelt werden | beschädigt oder Format unbekannt |
| Dateiformat wird nicht gelesen | z. B. Word oder BMP |
| Erkennung fehlgeschlagen | Modell nicht erreichbar oder Antwort unlesbar |

Bei Mails mit Seminarnummer (der Sammel-Flow sendet nur Crashkurse) steht je Person dabei, ob alle geforderten Arten erkannt wurden oder was fehlt. Das Alter der Ersten Hilfe zählt zum Tag der Meldung, nicht zum Kursbeginn. Ob ein Nachweis echt ist, entscheidet ein Mensch.

---

## Nachweis-Bot (Voraussetzungen im ISC)

Eigener Dienst [`isc-nachweis-bot`](https://github.com/pkr-lab/capulus-core/tree/main/argocd/apps/tech/isc-nachweis-bot) im Cluster. n8n schickt ihm je Person, was erkannt wurde. Er sucht die Anmeldung über Kursnummer und Namen und liest die offenen Voraussetzungen.

| Voraussetzung im ISC | Wird abgehakt, wenn |
|---|---|
| Erste-Hilfe-Kurs | ein Nachweis mit Datum erkannt ist, der zum Kursbeginn höchstens 2 Jahre alt ist |
| Online-Theorie | 11 verschiedene Theorie-Zertifikate erkannt sind |
| Selbsterklärung oder ärztliche Tauglichkeit | eine davon erkannt ist (im Crashkurs setzt das ISC sie schon bei der Anmeldung) |
| Mindestalter | das Geburtsdatum **aus dem ISC** zum Kursbeginn mindestens 14 Jahre ergibt. Unter 12: „NICHT erfüllt“. Mit 12 oder 13: „von Hand prüfen“, weil es nur für Bronze reicht |
| Alles Übrige | nie, steht als „von Hand prüfen“ in der Meldung |

Nicht gewertet werden Dateien, deren Name nicht zur Datei passt oder unvollständig ist, und Daten in der Zukunft.

### Probelauf und aktiv

| `config.modus` in `values.yaml` | Verhalten |
|---|---|
| `dry` (Vorgabe) | meldet „würde markiert“ und „NICHT erkannt“. Schreibzugriffe aufs ISC sind im Browser gesperrt |
| `active` | hakt genau die erkannten Voraussetzungen ab, mit der Bemerkung „Nachweis automatisch erkannt“, **ohne Mail an Teilnehmende**, und prüft danach, ob der Haken sitzt |

Umgestellt wird nur per PR auf `values.yaml`. Eine Anfrage an den Dienst kann den Modus nicht ändern. Der Bot entfernt nie einen Haken und überschreibt keinen Eintrag, der als nicht erfüllt vermerkt ist.

**Vor dem Umstellen:** einige Probeläufe mit dem Original vergleichen. Fotos und Scans werden auch im Modus `active` gewertet, und das Modell kann ein Datum falsch lesen. Die Echtheit prüft niemand.

---

## Einrichtung

### Secrets anlegen und versiegeln

```bash
scripts/seal-isc-nachweis-bot.sh
```

Das Skript fragt ISC-Benutzer und -Passwort ab, erzeugt das API-Token, setzt `secrets.enabled: true` und `replicaCount: 1` und gibt das Token für n8n aus. In n8n dafür ein Credential „Header Auth“ mit dem Namen `ISC-Nachweis-Bot API-Token` anlegen (Header `Authorization`, Wert `Bearer <TOKEN>`) und im Node „Im ISC prüfen“ auswählen.

### Reihenfolge der Inbetriebnahme

1. PR in `capulus-ansible` mergen und die Rolle `argocd` ausrollen (Namespace `isc-nachweis-bot`).
2. PR in `capulus-core` mergen, den danach geöffneten PR mit dem neuen Image-Tag ebenfalls.
3. Secrets versiegeln und per PR einspielen.
4. Workflow in n8n neu importieren.


### Was beim Crashkurs vorliegen muss

Stand: ISC, Seminar 2027-CK01, gelesen am 25.12.2026. Hochzuladen bis 7 Tage vor dem Kurs, Samstag 12 Uhr.

| Nachweis | Anzahl |
|---|---|
| Unterschriebene Selbsterklärung (oder ärztliche Tauglichkeit) | 1 |
| Zertifikate der Online-Theorie | 11 |
| Erste-Hilfe-Nachweis, 9 Einheiten, höchstens 2 Jahre alt, auch bei Bronze | 1 |

Die Zeile zur Selbsterklärung bzw. Tauglichkeit setzt das ISC schon bei der Online-Anmeldung auf erfüllt („Bei der Online-Anmeldung angegeben“). Das sagt nichts über das hochgeladene Blatt, deshalb steht die Unterschrift in der Meldung immer unter **Bitte selbst prüfen**.

#### Die 11 Module der Online-Theorie

Die Erkennung zählt nur diese Module (Liste `module` im Node **Anhänge aufteilen**), jedes einmal, und nennt in Teams die fehlenden beim Namen. Die Namen stammen aus den Zertifikaten von <https://lernen.dlrg.net>, gelesen am 25.12.2026.

- Die DLRG und Ihre Aufgaben
- Atmung und Blutkreislauf
- Gefahren im und am Wasser
- Gefahren im Eis
- Unfälle beim Baden
- Unfälle beim Wassersport
- Unfälle mit dem Auto
- Vermeiden von Umklammerungen
- Rettungsgeräte
- Rechte, Pflichten und Versicherungen
- Basismaßnahmen Erste Hilfe (zählt als Theorie, nicht als Erste-Hilfe-Nachweis)

Bei PDFs mit Text wird der Modulname im Text gesucht (oberhalb von „Folgende Inhalte“), bei Fotos im Titel, den das Modell liest. Benennt die DLRG ein Modul um, gilt es als fehlend, dann die Liste anpassen.

„Basismaßnahmen Erste Hilfe“ gibt es in drei Varianten (AV309). Jede zählt als dieses eine Modul, mehrere zusammen auch nur einmal, es bleibt bei 11:

- Basismaßnahmen Erste Hilfe für Junior Retter (AV309 Modul 1)
- Basismaßnahmen Erste Hilfe für DRSA Bronze (AV309 Modul 1 und 2)
- Basismaßnahmen Erste Hilfe AV309 – DRSA Silber & Gold

Erkannt wird „Basismaßnahmen Erste Hilfe“ oder „AV309“ (Muster `ehModul` im Node **Anhänge aufteilen**), bei Fotos und Scans auch dann, wenn das Modell den Nachweis als Erste-Hilfe-Nachweis einstuft. Welche Variante zum angestrebten Abzeichen passt, wird nicht geprüft.

### Sammel-Flow in Power Automate

Es gibt den Flow als Importpaket `Nachweise-Sammel-Flow.zip` (liegt nicht im Repo). Die Tabellen weiter unten beschreiben den Aufbau für den Nachbau von Hand. Das Paket weicht davon ab: Es durchsucht unter `Upload/` alle Jahresordner ab dem laufenden Jahr und darin alle Ordner mit `-CK` im Namen, ohne feste Liste `Kurse`, läuft stündlich und räumt das Outlook des Flow-Kontos selbst auf.

1. In der SharePoint-Bibliothek „Dokumente“ der Site `andernach.ausbildung` eine Spalte `Versendet` anlegen (Ja/Nein, Vorgabe Nein).
2. <https://make.powerautomate.com> mit `peter.kretzer@dlrg.org` öffnen, **Meine Flows → Importieren → Paket importieren (Legacy)**, die ZIP hochladen.
3. Beim Flow „Aktualisieren“ wählen, wenn es „Nachweise-Sammel-Flow“ schon gibt, sonst „Als neu erstellen“. Für SharePoint und Outlook je eine Verbindung auswählen, importieren.
4. Den Flow bearbeiten, in der Aktion `KeyFile_Token` den Platzhalter `<TOKEN>` durch den Absender-Token ersetzen (steht in der gleichnamigen Aktion der Publish-Flows) und speichern. Solange dort der Platzhalter steht, sendet der Flow nichts.
5. In der Aktion `Mail_an_n8n` den Empfänger prüfen (`n8n@pkr-service.de`), dann den Flow einschalten.

Der Flow hängt an jede Mail eine [`KeyFile.json`](../../02700_Automatisierung/02701_N8n/index.md#mail-anhang-keyfilejson-absender-authentifizierung) mit `ort` = `nachweise`.

Neue Jahre brauchen keine Änderung: Ein neuer Ordner `Upload/<Jahr>` wird beim nächsten Lauf mitgelesen. Ein erneuter Import setzt `KeyFile_Token` auf den Platzhalter zurück und schaltet den Flow aus: Token neu eintragen und den Flow wieder einschalten.

Der Flow sendet, sobald eine Person mindestens **13 Dateien** hochgeladen hat (11 Module, Selbsterklärung, Erste Hilfe) und davon mindestens eine noch nicht versendet ist. Die Dateinamen spielen dabei keine Rolle. Er schickt immer alle Dateien der Person in einer Mail, auch schon versendete, damit n8n nach einem Nachreichen wieder den vollen Satz sieht. Was es ist, erkennt n8n am Inhalt und meldet je Person, was fehlt.

| Was | Aufbau |
|---|---|
| Ordner | `General/Seminarverwaltung/Seminare/Upload/<Jahr>/<Kursnummer> <Kursart>`, z. B. `2027/2027-CK01 Crashkurs`. Der Flow nimmt den Teil vor dem ersten Leerzeichen. 2026 hießen die Ordner noch nach der ISC-Seminarnummer (`2026-0004`) |
| Datei | `Vorname_Nachname_<ursprünglicher Name>`, z. B. `Erika_Muster_IMG_0042.jpeg`. Nach dem Namensteil ist alles erlaubt |

Die Site ist die, in deren Bibliothek „Dokumente“ dieser Pfad liegt. Gesendet werden nur Ordner, deren Nummer in `Kurse` steht, also Crashkurse.

Vorbereitung: In der Bibliothek eine Spalte `Versendet` (Ja/Nein, Standard **Nein**) anlegen.

| Nr. | Aktion | Einstellung |
|---|---|---|
| 1 | Wiederholung | alle 1 Stunde. Parallelität des Auslösers: 1 |
| 2 | Variable initialisieren | `Anhaenge`, Typ Array |
| 3 | SharePoint „Dateien abrufen (nur Eigenschaften)“ | Ordner `General/Seminarverwaltung/Seminare/Upload`, verschachtelte Elemente einschließen, ohne Filter, Paginierung ein |
| 4 | Verfassen `Kurse` | die Liste unter dieser Tabelle |
| 5 | Array filtern `Kursdateien` | Von `value` aus Schritt 3, Bedingung A |
| 6 | Array filtern `Offene`, dann Auswählen `Schluessel` | `Offene`: von Schritt 5, `@not(equals(item()?['Versendet'], true))`. `Schluessel`: von `Offene`, Textmodus, Ausdruck B |
| 7 | Verfassen `Personen` | Ausdruck C |
| 8 | Auf alle anwenden (über Schritt 7) | Parallelität 1 |
| 8.1 | Array filtern `Dateien der Person` | Von: Ausgabe von Schritt 5, Bedingung D |
| 8.3 | Bedingung | `length(body('Dateien_der_Person'))` ≥ `13` |
| 8.4 | Ja: Variable festlegen | `Anhaenge` = `json('[]')` |
| 8.5 | Ja: Auf alle anwenden (über 8.1) | SharePoint „Dateiinhalt abrufen“ mit `{Identifier}`, dann „An Arrayvariable anfügen“, Wert F |
| 8.6 | Ja: Outlook „E-Mail senden (V2)“ | an das Automations-Postfach, Betreff G, Anlagen auf „gesamtes Array“ umschalten: `Anhaenge` |
| 8.7 | Ja: Auf alle anwenden (über 8.1) | SharePoint „Dateieigenschaften aktualisieren“, `ID` der Datei, `Versendet` = Ja |

Liste `Kurse` (Stand ISC 25.12.2026, neue Kurse hier nachtragen):

```json
{ "2027-CK-Uni": true, "2027-CK01": true, "2027-CK02": true, "2027-CK03": true, "2027-CK04": true, "2027-CK05": true, "2027-CK06": true, "2027-CK07": true }
```

Bedingung A (erweiterter Modus):

```text
@and(contains(outputs('Kurse'), first(split(split(item()?['{Path}'], '/')[sub(length(split(item()?['{Path}'], '/')), 2)], ' '))), greater(length(split(item()?['{FilenameWithExtension}'], '_')), 2))
```

Ausdruck B:

```text
concat(first(split(split(item()?['{Path}'], '/')[sub(length(split(item()?['{Path}'], '/')), 2)], ' ')), '|', concat(split(item()?['{FilenameWithExtension}'], '_')[0], ' ', split(item()?['{FilenameWithExtension}'], '_')[1]))
```

Ausdruck C:

```text
union(body('Schluessel'), body('Schluessel'))
```

Bedingung D (erweiterter Modus):

```text
@equals(concat(first(split(split(item()?['{Path}'], '/')[sub(length(split(item()?['{Path}'], '/')), 2)], ' ')), '|', concat(split(item()?['{FilenameWithExtension}'], '_')[0], ' ', split(item()?['{FilenameWithExtension}'], '_')[1])), items('Auf_alle_anwenden'))
```

Wert F (Aktionsnamen an die eigenen anpassen):

```text
{ "Name": "@{items('Auf_alle_anwenden_2')?['{FilenameWithExtension}']}", "ContentBytes": @{body('Dateiinhalt_abrufen')} }
```

Betreff G:

```text
Nachweis | @{first(split(items('Auf_alle_anwenden'), '|'))} | @{last(split(items('Auf_alle_anwenden'), '|'))}
```

Bei „Dateiinhalt abrufen“, „An Arrayvariable anfügen“ und „E-Mail senden“ unter „Einstellungen“ „Sichere Eingaben“ und „Sichere Ausgaben“ einschalten.

Grenzen:

- Gezählt werden nur Dateien. Fasst jemand mehrere Nachweise in einer PDF zusammen, kommt die Person nicht auf 13 und bleibt liegen. Sind 13 Dateien da, aber das Falsche dabei, meldet n8n, was fehlt.
- Alle Dateien einer Person gehen in eine Mail. Die Größengrenze für Anhänge von Outlook und dem Postfach gilt für die Summe, große Fotos können sie sprengen.
- Nachgereichte Dateien gehen von allein raus, zusammen mit allen früheren der Person.
- Personen mit weniger als 13 Dateien bleiben liegen, ohne Meldung.

### Postfach

Ordner `Nachweise` anlegen. Eine eigene Mailregel ist nicht nötig: Der [Mail-Router](../../02700_Automatisierung/02701_N8n/index.md#mail-router-posteingang-verteilen) prüft Absender, `KeyFile.json` und DKIM und verschiebt Mails mit Betreff `Nachweis |` dorthin. Die Erkennung entfernt die `KeyFile.json`, bevor sie Anhänge liest. In den Ordner gehört nichts anderes, der Workflow löscht dort alles, was älter als 7 Tage ist.

### Aufräum-Flow in Power Automate

Im Importpaket ist das ein Zweig des Sammel-Flows. Wer von Hand baut, legt einen zweiten Flow an, der täglich läuft und löscht im Outlook des Flow-Kontos die Mails mit Betreff `Nachweis |`, erst aus „Gesendete Elemente“, dann aus „Gelöschte Elemente“. SharePoint fasst er nicht an.

**In SharePoint wird nichts gelöscht** (entschieden am 25.12.2026). Kein Flow und kein Workflow darf dort Dateien entfernen.

### Workflow

1. Erst das neue n8n-Image ausrollen (`image.tag`-PR nach dem Merge). Es enthält `vips` und `pdftoppm`, ohne sie werden keine Bilder gelesen.
2. `nachweise-erkennen.json` in n8n importieren.
3. In „Anhänge aufteilen“ `cfg.absender` prüfen: Das muss das Konto sein, unter dem der Flow sendet.
4. Credentials prüfen: `Netcup Automation` (IMAP), `carplay-api API Token`.
5. Workflow aktivieren.

---

## Löschen und Datenschutz

Nachweise enthalten Namen, Geburtsdaten und teils Gesundheitsangaben. Die Kopien außerhalb von SharePoint werden spätestens nach 7 Tagen gelöscht. **Die Originale in SharePoint bleiben liegen** (entschieden am 25.12.2026): Dort gilt keine Löschfrist, wer aufräumt, tut das von Hand.

| Ort | Gelöscht | Durch |
|---|---|---|
| Arbeitsdateien im n8n-Pod | direkt nach der Umwandlung | Workflow |
| n8n-Ausführungsdaten | werden nicht gespeichert | Workflow-Einstellungen |
| SharePoint | nie automatisch | niemand |
| Postfach, Ordner `Nachweise` | nach der Verarbeitung, spätestens nach 7 Tagen | Workflow |
| Outlook des Flow-Kontos | nach spätestens 1 Tag | Aufräum-Flow |

**Nicht in unserer Hand**, hier liegen Kopien länger als 7 Tage:

| Ort | Dauer | Abhilfe |
|---|---|---|
| Ausführungsverlauf von Power Automate | 28 Tage (Standard) | ein Admin kann ihn für Lösungs-Flows auf 7 Tage stellen |
| Exchange „Wiederherstellbare Elemente“ | 14 Tage (Standard) | nur ein Admin |
| Sicherungen beim Mailanbieter | nicht geprüft | beim Anbieter klären |

Die Nachweise werden auf eigener Hardware gelesen. Der Absender wird nur anhand der Absenderadresse geprüft, die sich fälschen lässt. Eine untergeschobene Mail erzeugt nur eine Meldung. Die Teams-Meldung mit Namen und Nachweisart bleibt im Chat stehen.

---

## Postfach aufräumen

Workflow `Postfach: Gelesenes aufräumen` in [`postfach-aufraeumen.json`](https://github.com/pkr-lab/capulus-core/blob/main/argocd/apps/tech/n8n/workflows/postfach-aufraeumen.json): verschiebt alle zwei Wochen (Sonntag 04:00) die **gelesenen** Mails aller Ordner des Automations-Postfachs in den Papierkorb.

| Punkt | Verhalten |
|---|---|
| Ausgenommen | Papierkorb, `Nachweise` (löscht die Nachweis-Erkennung endgültig), Entwürfe |
| Ungelesene Mails | bleiben |
| Kein Papierkorb gefunden | Abbruch mit Fehlermeldung, nichts wird verschoben |
| Menge | je Ordner höchstens 1000 Mails pro Lauf |

Vor dem Aktivieren einmal nur bis „Nur Treffer“ ausführen und ansehen, was verschoben würde. Ob der Papierkorb selbst geleert wird, ist Sache des Postfachs.

---

## Troubleshooting

| Symptom | Ursache und Lösung |
|---|---|
| Mail liegt in `Unklar` | Token oder `ort` in der `KeyFile.json` falsch, ntfy (Thema `mail-router`) nennt den Grund |
| Bot prüft, aber nichts in Teams | In **Meldung vorbereiten** muss `mail` auf `true` stehen: Publish sendet nur dann an Teams. Die HTML-Mail an `peter.kretzer@dlrg.org` geht nur raus, wenn der Teams-Webhook scheitert |
| Keine Meldung | Mail nicht im Ordner `Nachweise`, schon gelesen oder Absender ungleich `cfg.absender` |
| Alle Dateien „Erkennung fehlgeschlagen“ | Ollama-PC aus oder Modell fehlt |
| Mail bleibt nach Fehler gelesen liegen | Mail auf ungelesen setzen, sie wird erneut abgeholt. Nach 7 Tagen wird sie gelöscht |
| „Datei konnte nicht umgewandelt werden“ bei jedem Foto | altes n8n-Image ohne `vips` |
| Meldung dauert | je Datei etwa 40 Sekunden, dazu das Wecken des PCs |

---

## Tests

```bash
cd argocd/apps/tech/n8n/ollama-pc
node --test test/nachweis.test.js
```

```bash
cd argocd/apps/tech/isc-nachweis-bot
npm ci && npm test
```

Die Bot-Tests laufen gegen eine nachgebaute ISC-Seite.

Die Tests führen den Code der Workflow-Nodes mit Testdaten aus, ohne n8n, Postfach oder Modell.
