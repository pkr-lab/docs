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

Ob ein Nachweis für den Kurs **ausreicht**, entscheidet ein Mensch. Höchstalter und geforderte Arten je Kurs kennt der Workflow nicht.

---

## Einrichtung

### Power-Automate-Flow

| Schritt | Einstellung |
|---|---|
| Auslöser | SharePoint „Wenn eine Datei erstellt wird (nur Eigenschaften)“ auf der Bibliothek der Site `andernach.ausbildung` |
| Bedingung | Ordnerpfad enthält eine Seminarnummer, z. B. `2027-CK01` |
| Aktion | SharePoint „Dateiinhalt abrufen“ |
| Aktion | Outlook „E-Mail senden (V2)“ an das Automations-Postfach, Datei als Anhang |
| Betreff | `Nachweis \| 2027-CK01 \| <Dateiname>` |

Die Seminarnummer muss die Form `JJJJ-XXnn` haben (zwei bis vier Großbuchstaben), sonst steht in der Meldung „ohne Seminarnummer“.

### Postfach

Ordner `Nachweise` anlegen und per Mailregel die Mails mit Betreff `Nachweis |` dorthin verschieben. Sie dürfen nicht im Posteingang bleiben, sonst bearbeitet sie der Mail-Router, und das Aufräumen erfasst sie nicht. In den Ordner gehört nichts anderes, der Workflow löscht dort alles, was älter als 7 Tage ist.

### Aufräum-Flow in Power Automate

Ein zweiter Flow läuft täglich:

| Was | Einstellung |
|---|---|
| Originale in SharePoint | Dateien der Kursordner, die vor mehr als 7 Tagen erstellt wurden. Löschen über „HTTP-Anforderung an SharePoint senden“: `POST _api/web/GetFileByServerRelativeUrl('<Pfad>')` mit `X-HTTP-Method: DELETE` und `IF-MATCH: *`. Die Aktion „Datei löschen“ reicht nicht, sie legt die Datei für 93 Tage in den Papierkorb |
| Gesendete Mails | Mails mit Betreff `Nachweis \|` aus „Gesendete Elemente“ und danach aus „Gelöschte Elemente“ löschen |

Den SharePoint-Teil zuerst nur auflisten lassen und den Ordnerfilter prüfen, dann das Löschen ergänzen. Mit einer Testdatei nachsehen, dass sie **nicht** im Papierkorb der Site landet. Gelöschte Originale lassen sich nicht zurückholen.

Im ersten Flow bei „Dateiinhalt abrufen“ und „E-Mail senden“ unter „Einstellungen“ „Sichere Eingaben“ und „Sichere Ausgaben“ einschalten.

### Workflow

1. Erst das neue n8n-Image ausrollen (`image.tag`-PR nach dem Merge). Es enthält `vips` und `pdftoppm`, ohne sie werden keine Bilder gelesen.
2. `nachweise-erkennen.json` in n8n importieren.
3. In „Anhänge aufteilen“ `cfg.absender` prüfen: Das muss das Konto sein, unter dem der Flow sendet.
4. Credentials prüfen: `Netcup Automation` (IMAP), `carplay-api API Token`.
5. Workflow aktivieren.

---

## Löschen und Datenschutz

Nachweise enthalten Namen, Geburtsdaten und teils Gesundheitsangaben. Vorgabe: nicht länger als 10 Tage speichern. Gelöscht wird nach 7 Tagen, als Puffer für ausgefallene Läufe.

| Ort | Gelöscht | Durch |
|---|---|---|
| Arbeitsdateien im n8n-Pod | direkt nach der Umwandlung | Workflow |
| n8n-Ausführungsdaten | werden nicht gespeichert | Workflow-Einstellungen |
| Postfach, Ordner `Nachweise` | nach der Verarbeitung, spätestens nach 7 Tagen | Workflow |
| SharePoint | nach 7 Tagen, endgültig | Aufräum-Flow |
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
