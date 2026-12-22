# Mail-Router — Hintergründe

Begründungen und Fallstricke zu `argocd/apps/tech/n8n/workflows/mail-router.json` und den Ziel-Workflows mit IMAP-Trigger. Bedienung, Regeltabelle und Konfiguration stehen in [02012_N8n](../02000_Tech/02700_Automatisierung/02701_N8n/index.md#mail-router-posteingang-verteilen).

---

## Warum ein Workflow statt Postfachregeln

- **Teilstring-Vergleich.** Die Netcup-Regeln prüfen `From enthält peter.kretzer@dlrg.org`. Das trifft auch `peter.kretzer@dlrg.org.example.com` und jeden Anzeigenamen mit dieser Adresse. Die IMAP-Suche in den Triggern (`FROM`) ist ebenfalls ein Teilstring. Der Router vergleicht die geparste Adresse exakt.
- **Keine Prüfung des Inhalts.** Die Regeln sehen nur Absender und Betreff. Wer den Betreff kennt, kann Daten in jeden Ordner legen. Der Router verlangt zusätzlich eine `KeyFile.json` mit Token und Ort.
- **Der WhatsApp-Kanal war die Restregel.** Sie schloss alle anderen Betreffs einzeln aus (`not contains`). Jede neue Regel brauchte eine Änderung dort, und ein Fehler hätte interne Mails in einen öffentlichen Kanal gebracht. Im Router ist die Reihenfolge Code, und der Rest geht nach `Unklar`.
- **Nicht versionier- und testbar.** Die Regeln liegen nur im Webmail. Der Router liegt im Repo und hat Tests.
- **Der IMAP-Trigger kennt kein `NOT`.** Ein Trigger auf der INBOX kann Betreffs nicht ausschließen. Deshalb gibt es je Ziel einen eigenen Ordner, den nur der Router füllt.

## Sicherheitsmodell

| Schicht | Wirkung |
|---|---|
| Exakter Absender im Router | Fremde und ähnliche Adressen bleiben unberührt in der INBOX, ohne Meldung. Eine Meldung je Mail und Minute wäre ein Spam-Kanal für jeden, der Mails schickt |
| `KeyFile.json` mit Token und Ort | Wer den Absender fälscht, kennt den Token nicht. Gültiger Absender, aber kaputte oder fehlende KeyFile geht nach `Unklar` und wird einmal gemeldet |
| Nur der SHA-256 im Workflow | Der Klartext-Token steht weder im Repo noch in n8n. Ein Leck des Repos verrät ihn nicht |
| Prüfung in den Ziel-Workflows | Jeder Ziel-Workflow prüft den Absender nochmals und ignoriert `KeyFile.json` als Anhang. Das fängt Mails ab, die jemand direkt in einen Ordner legt |
| DKIM im Header `Authentication-Results` | Nur der oberste Eintrag zählt, ihn setzt der eigene Mailserver beim Empfang. Ein vom Absender mitgeschickter oder gefälschter Eintrag steht weiter unten und wird ignoriert. Verlangt wird `dkim=pass` für `dlrg.org`. `dmarc=pass` taugt nicht: für `dlrg.org` ist kein DMARC veröffentlicht, Microsoft meldet `dmarc=none`. Abschaltbar mit `authPruefen` |

- **Warum `Unklar` und nicht liegen lassen.** Eine Mail mit gültigem Absender und kaputter KeyFile bliebe ungelesen in der INBOX und löste jede Minute dieselbe Meldung aus. In `Unklar` wird sie einmal gemeldet.
- **Die KeyFile kommt Base64-kodiert an.** Der Power-Automate-Flow liefert den Anhang als Base64-Text, nicht als JSON. Der Router erkennt beides. Ohne das hätte die erste echte Mail nach `Unklar` geführt (aufgefallen mit einer Testmail am 22.12.2026).
- **Der Ort steht doppelt.** Er muss zum Ordner passen, den die Regel ermittelt. Ein gestohlener Token allein reicht nicht, um eine Mail in einen anderen Ordner zu lenken, als ihr Inhalt vorgibt.
- **Der Token reist in jeder Mail mit.** Er schützt vor Fälschung des Absenders, nicht vor Mitlesen. Bei Verdacht Token tauschen (Hash im Node `Konfiguration` und Klartext beim Absender).

## Entscheidungen

- **Betreff-Kennzeichen zuerst, JSON danach.** Die Kennzeichen sind das bisherige Protokoll der Netcup-Regeln. Die JSON-Regeln sind die zweite Linie für Mails ohne Kennzeichen.
- **`1002011` allein ist kein Kennzeichen.** Alle Kennzeichen (`HOMEPAGE1002011`, `INSTAGRAM1002011`, `1002011MATTERNEWS`, `1002011TaskCreation`, `ipad1002011`) enthalten diese Zahl. Eine Regel auf `1002011` würde alles nach `ISC-NEWS` ziehen.
- **`NewPerson` und `NewUebertrag` sind abgeschaltet.** Bisher füllt keine Netcup-Regel diese Ordner. Eine passende Mail geht nach `Unklar`. Ohne diese Zuordnung würde eine Mail mit JSON im Text in der Regel „kein JSON-Anhang“ landen und im WhatsApp-Kanal erscheinen.
- **`KeyFile.json` ist kein Daten-JSON.** Für die Regeln zählen nur die übrigen JSON-Anhänge. Sonst hätte jede Mail einen JSON-Anhang und Regel „WhatsApp“ träfe nie zu.
- **Ordnername `ISC-NEWS`.** Der Ordner heißt im Postfach in Großbuchstaben. Der Router verschiebt in den Namen, den der Server auflistet.
- **Testmodus meldet je UID einmal.** Erfolgreiche Läufe werden nicht gespeichert, deshalb ist ntfy der einzige Ort, an dem man das Ziel sieht. Die UIDs stehen in den statischen Daten des Workflows, damit eine liegende Mail nicht bei jedem Lauf erneut meldet.
- **Fehler beim Verschieben** gehen an `Publish: Fehler-Handler`. Die Mail bleibt in der INBOX und wird beim nächsten Eintreffen einer Mail erneut versucht.

## Fallstricke

- **Nur die JSON-Anhänge werden geladen,** nicht Bilder. Sonst würde bei jedem Lauf jede liegende Mail mit Fotos komplett heruntergeladen.
- **Der Router muss die Mails ungelesen lassen.** Die Ziel-Workflows suchen `UNSEEN`. Der Router listet die Mails per FETCH, lädt Anhänge schreibgeschützt und verschiebt sie, ohne Flags zu setzen (`n8n-nodes-imap` 2.17.1). Mit einer ungelesenen Testmail am 22.12.2026 belegt: Auflisten mit Headern und Anhang-Download ließen sie ungelesen, `moveEmail` mit dem Zielordner aus einem Ausdruck verschob sie, und sie kam im Zielordner ungelesen an.
- **Ausführungsreihenfolge.** `Anhaenge laden` liefert je Mail genau ein Item in derselben Reihenfolge wie die Eingabe. `Entscheiden` ordnet sie darüber zu und bricht bei abweichender Anzahl ab.
- **Trigger statt Zeitplan.** Der Router startet über einen IMAP-Trigger (IDLE, `postProcessAction: nothing`, nur `UNSEEN`) und markiert nichts als gelesen. Der Trigger ist nur das Signal, die Mails holt der Listen-Node. Fremde Mails bleiben ungelesen in der INBOX und lösen keinen weiteren Lauf aus, weil `trackLastMessageId` jede UID nur einmal meldet. Fällt der Trigger aus, startet ihn der Workflow-Watchdog neu ([02012_N8n](../02000_Tech/02700_Automatisierung/02701_N8n/index.md#workflow-watchdog)).
- **Laufzeit.** `executionTimeout` ist 50 Sekunden. Treffen zwei Mails kurz nacheinander ein, laufen zwei Läufe. Der zweite findet die Mail meist schon verschoben nicht mehr in der INBOX. Greifen beide dieselbe UID, schlägt das Verschieben fehl und der Fehler-Handler meldet es.
- **Dateiname der KeyFile.** Der Router und die Ziel-Workflows erkennen `KeyFile.json` auch als `Key File.json` oder `KeyFile (1).json`. Das verhindert, dass Mail-Programme den Anhang umbenennen und der Absender damit durchfällt.
- **Instagram.** Der Instagram-Workflow akzeptiert den Betreff exakt `INSTAGRAM1002011`, genau das Kennzeichen des Routers. Beide müssen zusammenpassen, sonst verwirft der Workflow die Mail nach dem Verschieben. Bis zur Umstellung auf dieses Kennzeichen war der Betreff `INSTAGRAM` und der Zielordner dennoch über eine Netcup-Regel auf `INSTAGRAM1002011` erreichbar, die der Workflow verwarf.
- **Der Router ändert die Ziel-Workflows nicht.** Neue Ziele brauchen einen Eintrag in `regeln` und `marker` im Node `Konfiguration` und einen Test.

## Rückweg

Router deaktivieren, Netcup-Regeln (Instagram, Homepage, iPads, WhatsAppKanal, Matter, Task Creation) wieder einschalten. Mails in `Unklar` von Hand prüfen.
