# Nachweis-Erkennung — hochgeladene Kursnachweise lesen und melden

n8n-Workflow, der Nachweise liest, die Teilnehmende für einen Kurs in SharePoint hochladen, und das Ergebnis in den Teams-Chat Seminarverwaltung meldet. Er prüft **nicht**, ob ein Nachweis echt ist, gleicht **noch nicht** mit dem ISC ab und ändert dort nichts.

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
| 5. Melden | eine Teams-Meldung, nach Seminarnummer gruppiert |
| 6. Löschen | verarbeitete Mails aus `Nachweise` sofort, alle übrigen nach 7 Tagen (täglich 03:00) |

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

Bei Mails mit Seminarnummer (der Sammel-Flow sendet nur Crashkurse) steht je Person dabei, ob alle geforderten Arten erkannt wurden oder was fehlt. Das Alter der Ersten Hilfe zählt zum Tag der Meldung, nicht zum Kursbeginn. Ob ein Nachweis für den Kurs **ausreicht**, entscheidet ein Mensch.

---

## Einrichtung

### Was beim Crashkurs vorliegen muss

Stand: ISC, Seminar 2027-CK01, gelesen am 25.12.2026. Hochzuladen bis 7 Tage vor dem Kurs, Samstag 12 Uhr.

| Nachweis | Anzahl |
|---|---|
| Unterschriebene Selbsterklärung (oder ärztliche Tauglichkeit) | 1 |
| Zertifikate der Online-Theorie | 11 |
| Erste-Hilfe-Nachweis, 9 Einheiten, höchstens 2 Jahre alt, auch bei Bronze | 1 |

### Sammel-Flow in Power Automate

Der Flow sendet die Dateien einer Person erst, wenn mindestens 11 Zertifikate, eine Selbsterklärung und eine weitere Datei (Erste Hilfe) da sind, alle in einer Mail. Er urteilt nur nach Dateinamen. Ob es die richtigen sind, prüft n8n und meldet je Person, was fehlt.

| Was | Aufbau |
|---|---|
| Ordner | `General/Seminarverwaltung/Seminare/Upload/<Jahr>/<Kursnummer> <Kursart>`, z. B. `2027/2027-CK01 Crashkurs`. Der Flow nimmt den Teil vor dem ersten Leerzeichen. 2026 hießen die Ordner noch nach der ISC-Seminarnummer (`2026-0004`) |
| Datei | `Vorname_Nachname_<ursprünglicher Name>`, z. B. `Erika_Muster_Zertifikat (1).pdf` |

Die Site ist die, in deren Bibliothek „Dokumente“ dieser Pfad liegt. Gesendet werden nur Ordner, deren Nummer in `Kurstermine` steht, also Crashkurse.

Vorbereitung: In der Bibliothek eine Spalte `Versendet` (Ja/Nein, Standard **Nein**) anlegen.

| Nr. | Aktion | Einstellung |
|---|---|---|
| 1 | Wiederholung | alle 1 Stunde. Parallelität des Auslösers: 1 |
| 2 | Variable initialisieren | `Anhaenge`, Typ Array |
| 3 | SharePoint „Dateien abrufen (nur Eigenschaften)“ | Ordner `General/Seminarverwaltung/Seminare/Upload`, verschachtelte Elemente einschließen, Filter `Versendet eq 0`, Paginierung ein |
| 4 | Verfassen `Kurstermine` | die Tabelle aus dem Abschnitt „Aufräum-Flow“ |
| 5 | Array filtern `Kursdateien` | Von `value` aus Schritt 3, Bedingung A |
| 6 | Auswählen `Schluessel` | Von: Ausgabe von Schritt 5, Textmodus, Ausdruck B |
| 7 | Verfassen `Personen` | Ausdruck C |
| 8 | Auf alle anwenden (über Schritt 7) | Parallelität 1 |
| 8.1 | Array filtern `Dateien der Person` | Von: Ausgabe von Schritt 5, Bedingung D |
| 8.2 | Array filtern `Zertifikate`, `Erklaerungen`, `Sonstige` | jeweils von Schritt 8.1, Bedingungen E |
| 8.3 | Bedingung (alle drei mit UND) | `length(body('Zertifikate'))` ≥ `11`, `length(body('Erklaerungen'))` ≥ `1`, `length(body('Sonstige'))` ≥ `1` (Erste Hilfe) |
| 8.4 | Ja: Variable festlegen | `Anhaenge` = `json('[]')` |
| 8.5 | Ja: Auf alle anwenden (über 8.1) | SharePoint „Dateiinhalt abrufen“ mit `{Identifier}`, dann „An Arrayvariable anfügen“, Wert F |
| 8.6 | Ja: Outlook „E-Mail senden (V2)“ | an das Automations-Postfach, Betreff G, Anlagen auf „gesamtes Array“ umschalten: `Anhaenge` |
| 8.7 | Ja: Auf alle anwenden (über 8.1) | SharePoint „Dateieigenschaften aktualisieren“, `ID` der Datei, `Versendet` = Ja |

Bedingung A (erweiterter Modus):

```text
@and(contains(outputs('Kurstermine'), first(split(split(item()?['{Path}'], '/')[sub(length(split(item()?['{Path}'], '/')), 2)], ' '))), greater(length(split(item()?['{FilenameWithExtension}'], '_')), 2))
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

Bedingungen E, in der Reihenfolge `Zertifikate`, `Erklaerungen`, `Sonstige`:

```text
@contains(toLower(item()?['{FilenameWithExtension}']), 'zertifikat')
```

```text
@or(contains(toLower(item()?['{FilenameWithExtension}']), 'selbsterkl'), contains(toLower(item()?['{FilenameWithExtension}']), 'ärztlich'))
```

```text
@and(not(contains(toLower(item()?['{FilenameWithExtension}']), 'zertifikat')), not(contains(toLower(item()?['{FilenameWithExtension}']), 'selbsterkl')), not(contains(toLower(item()?['{FilenameWithExtension}']), 'ärztlich')))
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

- Ein Zertifikat ohne „Zertifikat“ im Namen zählt nicht mit. Ein Erste-Hilfe-Nachweis, der „Zertifikat“ heißt, zählt als Theorie. In beiden Fällen kann die Person unvollständig bleiben.
- Alle Dateien einer Person gehen in eine Mail. Die Größengrenze für Anhänge von Outlook und dem Postfach gilt für die Summe, große Fotos können sie sprengen.
- Lädt jemand nach dem Versand etwas nach, geht es nicht von allein raus: bei den Dateien der Person `Versendet` zurücksetzen.
- Unvollständige Uploads bleiben bis zum Kursbeginn liegen und werden dann gelöscht.

### Postfach

Ordner `Nachweise` anlegen und per Mailregel die Mails mit Betreff `Nachweis |` dorthin verschieben. Sie dürfen nicht im Posteingang bleiben, sonst bearbeitet sie der Mail-Router, und das Aufräumen erfasst sie nicht. In den Ordner gehört nichts anderes, der Workflow löscht dort alles, was älter als 7 Tage ist.

### Aufräum-Flow in Power Automate

Ein zweiter Flow läuft täglich:

| Was | Einstellung |
|---|---|
| Originale in SharePoint, bereits gesendet (`Versendet` = Ja) | 7 Tage nach der letzten Änderung, also nach dem Versand |
| Originale in SharePoint, unvollständig (`Versendet` = Nein) | ab dem ersten Kurstag laut Tabelle unten. Ordner ohne Eintrag werden **nicht** angefasst, weder hier noch bei den gesendeten Dateien |
| Löschaktion | „HTTP-Anforderung an SharePoint senden“: `POST _api/web/GetFileByServerRelativeUrl('<Pfad>')` mit `X-HTTP-Method: DELETE` und `IF-MATCH: *`. Die Aktion „Datei löschen“ reicht nicht, sie legt die Datei für 93 Tage in den Papierkorb |
| Gesendete Mails | Mails mit Betreff `Nachweis \|` aus „Gesendete Elemente“ und danach aus „Gelöschte Elemente“ löschen |

Kurstermine für die Aktion „Verfassen“ (Stand ISC 25.12.2026, neue Kurse hier nachtragen):

```json
{ "2027-CK-Uni": "2027-01-22", "2027-CK01": "2027-02-26", "2027-CK02": "2027-03-12", "2027-CK03": "2027-04-23", "2027-CK04": "2027-05-21", "2027-CK05": "2027-09-24", "2027-CK06": "2027-10-22", "2027-CK07": "2027-11-12" }
```

**Nicht erfasst:** Prüfungs-, Kraul- und Erwachsenenschwimmkurse, DRS Gold und alle Ordner aus 2026. Dort wird nichts gesendet und nichts gelöscht.

Den SharePoint-Teil zuerst nur auflisten lassen und den Ordnerfilter prüfen, dann das Löschen ergänzen. Mit einer Testdatei nachsehen, dass sie **nicht** im Papierkorb der Site landet. Gelöschte Originale lassen sich nicht zurückholen.

### Workflow

1. Erst das neue n8n-Image ausrollen (`image.tag`-PR nach dem Merge). Es enthält `vips` und `pdftoppm`, ohne sie werden keine Bilder gelesen.
2. `nachweise-erkennen.json` in n8n importieren.
3. In „Anhänge aufteilen“ `cfg.absender` prüfen: Das muss das Konto sein, unter dem der Flow sendet.
4. Credentials prüfen: `Netcup Automation` (IMAP), `carplay-api API Token`.
5. Workflow aktivieren.

---

## Löschen und Datenschutz

Nachweise enthalten Namen, Geburtsdaten und teils Gesundheitsangaben. Vorgabe: nicht länger als 10 Tage speichern. Gelöscht wird nach 7 Tagen, als Puffer für ausgefallene Läufe. **Ausnahme (entschieden am 25.12.2026):** Unvollständige Uploads bleiben in SharePoint bis zum Kursbeginn, damit der Sammel-Flow alle Dateien zusammenbekommt.

| Ort | Gelöscht | Durch |
|---|---|---|
| Arbeitsdateien im n8n-Pod | direkt nach der Umwandlung | Workflow |
| n8n-Ausführungsdaten | werden nicht gespeichert | Workflow-Einstellungen |
| Postfach, Ordner `Nachweise` | nach der Verarbeitung, spätestens nach 7 Tagen | Workflow |
| SharePoint, gesendet | 7 Tage nach dem Versand, endgültig | Aufräum-Flow |
| SharePoint, unvollständig | zum Kursbeginn, endgültig | Aufräum-Flow |
| Outlook des Flow-Kontos | nach spätestens 1 Tag | Aufräum-Flow |

**Nicht in unserer Hand**, die 10 Tage werden hier überschritten:

| Ort | Dauer | Abhilfe |
|---|---|---|
| Ausführungsverlauf von Power Automate | 28 Tage (Standard) | ein Admin kann ihn für Lösungs-Flows auf 7 Tage stellen |
| Exchange „Wiederherstellbare Elemente“ | 14 Tage (Standard) | nur ein Admin |
| Sicherungen von Microsoft für SharePoint | 14 Tage nach dem Löschen | keine |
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

Die Tests führen den Code der Workflow-Nodes mit Testdaten aus, ohne n8n, Postfach oder Modell.
