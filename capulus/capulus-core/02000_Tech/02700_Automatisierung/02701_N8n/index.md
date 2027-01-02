# n8n — Low-Code-Automatisierung

> **Cluster:** TECH · Ordner `argocd/apps/tech/n8n/` · URL `https://n8n.prod.homeserver`. `kubectl`-Befehle in diesem Doc gelten für den TECH-Cluster ([Zugriff je Cluster](../../../../capulus-ansible/04000_Betriebssystem/04002_Overview.md#kubectl-zugriff-je-cluster)).

n8n ist ein selbst gehosteter Workflow-Automatisierer (Open-Source-Alternative
zu Zapier/Make). Über eine visuelle Oberfläche lassen sich Dienste verknüpfen,
z. B.:

- Neues Dokument in Paperless → ntfy-Push
- Neuer GitHub-Release → Zammad-Ticket
- Wetterwarnung DWD → ntfy-Alert
- Neues Ticket in externem Zammad → KI-Antwortentwurf (alle 30 Minuten, lokales LLM)
- Neue Mail von einer bestimmten Adresse → Nachricht in einen WhatsApp-Kanal
- Neue Mail mit JSON und Bildern → Beitrag auf Instagram

---

## Architektur

```
n8n.prod.homeserver  →  Traefik  →  n8n (Port 5678)
                                   └── PVC: data (5 Gi, local-path, Node homeserver)
```

- **Datenbank:** SQLite (in `/home/node/.n8n`) auf `local-path`. Auf NFS (`nas`) blockierte das WAL regelmäßig (`Database ping failed`, `SqliteWriteConnectionMutex`), deshalb liegt das Volume auf dem Node `homeserver`.
- **Ausführungsdaten:** Fast die ganze Datenbank ist `execution_data`. Die Bereinigung läuft mit den n8n-Standards (höchstens 10.000 Ausführungen, höchstens 14 Tage), es greift die Anzahl, damit reichen die Daten rund drei Tage zurück. Häufige Workflows mit großen Antworten speichern erfolgreiche Läufe nicht (`saveDataSuccessExecution: none` in den Workflow-Einstellungen, im Editor „Save successful production executions: Do not save“). Das betrifft den Workflow-Watchdog. Fehlgeschlagene Läufe bleiben gespeichert. Die Datei schrumpft nach dem Bereinigen nicht von selbst, n8n verwendet die freien Seiten wieder.
- **Webhooks:** erreichbar unter `https://n8n.prod.homeserver/webhook/...` (HTTP wird von Traefik mit `301` auf HTTPS umgeleitet). Cluster-intern (alamos-relay, Alertmanager) gilt `http://n8n.n8n.svc.cluster.local/webhook/...` ohne Umleitung.

---

## Erster Start

n8n ist nach dem Deploy unter **https://n8n.prod.homeserver** erreichbar. Beim
ersten Öffnen wird ein Owner-Account angelegt. Das Konto sollte ein starkes
Passwort und 2FA (TOTP, *Einstellungen → Persönlich*) haben, denn wer
Workflows bearbeiten darf, führt über Code- und Execute-Command-Nodes Befehle im
Pod aus (siehe [Sicherheit](#sicherheit)).

---

## Webhook-Authentifizierung

Die Webhooks, die Tickets oder Benachrichtigungen auslösen, prüfen einen
Header. Der Webhook-Node steht auf *Authentication: Header Auth*, das
Credential (Typ „Header Auth“, Name `Authorization`, Wert `Bearer <Token>`)
liegt in der n8n-Datenbank und nicht im Repo. Ohne gültigen Header antwortet
n8n mit `403`.

| Webhook | Credential in n8n | Sender | Token beim Sender |
|---|---|---|---|
| `/webhook/alamos-einsatz` (GET und POST) | `Webhook alamos-einsatz` | [alamos-relay](../../02200_Alarmierung/02203_AlamosRelay/index.md) | Schlüssel `n8nToken` im SealedSecret `alamos-relay-secrets` |
| `/webhook/banana-pi-down` | `Webhook banana-pi-down` | Alertmanager (Receiver `n8n-banana-pi-down`) | SealedSecret `n8n-webhook-token` im Namespace `monitoring`, gemountet unter `/etc/vm/secrets/n8n-webhook-token/token` |
| `/webhook/nightly-worker-update` | `Webhook nightly-worker-update` | `nightly-worker-wake.sh` auf dem homeserver | Vault-Variable `vault_n8n_nightly_webhook_token`, Datei `/etc/nightly-worker-wake/n8n-auth-header` |

Jede Quelle hat ein eigenes Token, damit eine Rotation nur einen Sender betrifft.
Nach einem Workflow-Import in eine neue Instanz muss das Credential einmal
angelegt und im Webhook-Node ausgewählt werden.

Nicht abgesichert ist bewusst nur `/webhook/instagram-bild` (Meta holt das Bild
öffentlich ab, Exact-Match und `^[0-9a-f]{32}$`).

**Rotation eines Tokens:** neues Token erzeugen (`openssl rand -hex 24`), beim
Sender hinterlegen (siehe Tabelle) und das n8n-Credential mit
`Bearer <neues Token>` überschreiben. Bis beide Seiten stimmen, antwortet n8n
mit `403`. Das Skript des Nightly-Wake schreibt dann nur eine Journal-Warnung,
für Relay und Alertmanager gilt: Reihenfolge Sender zuerst nicht möglich, weil
der Header-Wert gleich sein muss. Rotation daher zu einer ruhigen Zeit.

---

## n8n-API-Key

Schlüssel für die n8n Public API (`/api/v1`, Header `X-N8N-API-KEY`) werden in der n8n-Oberfläche unter **Einstellungen → n8n API** erzeugt. Jeder gibt vollen Zugriff auf Workflows, Ausführungen und Credentials. Es gibt zwei Arten:

| Schlüssel | Ablauf | Wo gespeichert | Wofür |
|---|---|---|---|
| Watchdog-Schlüssel | ohne Ablaufdatum | Credential **n8n API (Watchdog)** (Header-Auth, Name `X-N8N-API-KEY`), im Register als `n8n-public-api-key` (`ops/token-register.yaml`) | [Workflow-Watchdog](#workflow-watchdog): liest alle 5 Minuten die Workflow-Liste über `http://localhost:5678/api/v1` und veröffentlicht Workflows erneut, die abgeschaltet sind oder deren Trigger ausgefallen ist |
| Deployment-Schlüssel | befristet, je Auftrag | nirgends | Workflows anlegen, ändern und veröffentlichen (`POST`/`PUT /api/v1/workflows`, `POST /api/v1/workflows/<id>/publish`), danach in n8n löschen. Ohne `versionId` im Body geht die zuletzt gespeicherte Version live, auch ein nicht veröffentlichter Entwurf |

Beim Löschen von Deployment-Schlüsseln den Watchdog-Schlüssel stehen lassen. Fehlt er, scheitert der Watchdog im Node *Workflows laden* mit `401 Unauthorized`, und der Fehler-Handler meldet das bei jedem Lauf. Das Register prüft für den Watchdog-Schlüssel nur das Alter (`max_age_days: 365`), die CI meldet ein Jahr nach `issued` eine überfällige Rotation.

**Wechsel des Watchdog-Schlüssels:**

1. In n8n unter Einstellungen → n8n API einen neuen Schlüssel ohne Ablaufdatum anlegen. Der alte bleibt bis zum Löschen gültig.
2. Im Credential **n8n API (Watchdog)** den Wert ersetzen (Name `X-N8N-API-KEY` bleibt). Per API geht das mit `PATCH /api/v1/credentials/<id>` und `{"data":{"value":"<SCHLUESSEL>"},"isPartialData":true}`.
3. Den nächsten Lauf abwarten. Der Watchdog speichert erfolgreiche Läufe nicht, ein Erfolg zeigt sich nur daran, dass keine fehlgeschlagene Ausführung dazukommt. Header-Auth-Credentials haben keine eigene Testfunktion.
4. In `ops/token-register.yaml` beim Eintrag `n8n-public-api-key` `issued` anpassen.
5. Den alten Schlüssel in n8n löschen.

Der Schlüssel gehört nicht ins Repo und nicht in Workflow-Dateien.

---

## Workflow-Watchdog

`workflow-watchdog.json` läuft alle 5 Minuten und veröffentlicht Workflows erneut, immer mit der Version, die zuletzt live war (`POST /api/v1/workflows/<id>/publish` mit `versionId`). Er greift in drei Fällen:

| Fall | Woran der Watchdog ihn erkennt | Versuche | Meldung |
|---|---|---|---|
| Workflow ist nicht mehr veröffentlicht | war beim letzten Lauf veröffentlicht, jetzt nicht mehr | jeder Lauf | „Wieder veroeffentlicht“ |
| Trigger zur Laufzeit ausgefallen (z. B. IMAP) | Der Fehler-Handler hat den Workflow in seinen statischen Daten unter `triggerAusfaelle` vermerkt | ab 2 Minuten nach dem Ausfall alle 10 Minuten, nach einer Stunde stündlich, 12 Stunden lang | nur beim ersten Versuch |
| n8n wurde neu gestartet | Startzeit des Containers (`/proc/1/stat`) hat sich geändert | Workflows mit aktivem IMAP-Trigger, alle 10 Minuten, 30 Minuten lang | keine, nur bei Ablehnung |

Ein ausgefallener Trigger lässt den Workflow in n8n **veröffentlicht**: Die API liefert `active: true`, der Editor zeigt beim Workflow einen Aktivierungsfehler, Mails kommen aber nicht mehr an. n8n startet den Trigger nach wenigen Versuchen nicht mehr von selbst, erst ein erneutes Veröffentlichen tut das. Bei einem laufenden Trigger ändert das erneute Veröffentlichen derselben Version nichts.

Workflows, die absichtlich unveröffentlicht bleiben sollen, stehen in `AUSNAHMEN` im Node **Abweichungen finden**. Die Meldungen gehen über `Publish: Benachrichtigung` an das ntfy-Thema `n8n-watchdog`. Der Fehler-Handler meldet einen Trigger-Ausfall selbst als „Trigger ausgefallen: <Workflow>“ mit Fehler und Ursache.

| Symptom | Ursache | Lösung |
|---|---|---|
| Workflow veröffentlicht, Editor zeigt einen Aktivierungsfehler, keine neuen Ausführungen | Trigger ausgefallen, Watchdog-Versuche noch nicht erfolgreich (Mailserver weiter nicht erreichbar) oder 12 Stunden vorbei | Erreichbarkeit des Mailservers prüfen, im Editor erneut veröffentlichen |
| „NICHT veroeffentlichbar (HTTP …)“ | n8n lehnt das Veröffentlichen ab, der Grund steht hinter dem HTTP-Code | Workflow im Editor öffnen, Fehler beheben. Die Meldung wiederholt sich frühestens nach 6 Stunden |
| Watchdog-Lauf scheitert mit `401` | Watchdog-Schlüssel gelöscht oder ersetzt | [Wechsel des Watchdog-Schlüssels](#n8n-api-key) |

---

## Zugang zu ntfy

Alle HTTP-Nodes, die an ntfy senden (`zammad-tickets-verarbeiten`, `email-to-whatsapp-kanal`, `isc-news-veroeffentlichen`, `instagram-post-per-mail`), nutzen das n8n-Credential **ntfy-publisher** (Typ „Header Auth“, Name `Authorization`, Wert `Bearer <publisher_token>`). Das Credential liegt in der n8n-Datenbank und nicht im Repo. Nach dem Import eines Workflows in eine neue Instanz muss es einmal angelegt und in den ntfy-Nodes ausgewählt werden, sonst scheitern sie mit `401`/`403`, sobald ntfy `auth-default-access: deny-all` hat. Token, Nutzer und Rotation: [02014_Ntfy](../../02300_Benachrichtigung/02301_Ntfy/index.md#authentifizierung-und-zugangsdaten).

---

## Benachrichtigungsmail an Peter Kretzer

Sechs Workflows schicken zusätzlich zu Zammad oder ntfy eine Mail an `peter.kretzer@dlrg.org`. Absender ist `workflow-n8n@edv-kretzer.de`, die letzte Zeile jeder Mail ist die Kennung `ID-IT-xi8klGKdh8` (dieselbe wie am Ende der KI-Signatur). Empfänger, Absender und Kennung stehen im jeweiligen Mail-bauen-Node.

| Workflow | Auslöser der Mail | Mail-Nodes | Inhalt |
|---|---|---|---|
| `zammad-tickets-verarbeiten` | KI-Antwort wurde in Zammad gespeichert (Mail-Entwurf oder interne Notiz) | `KI-Mail bauen`, `KI-Mail senden` | Ticketnummer, Titel, Link, Art der Ablage, Antwort ohne Signatur, interne Hinweise |
| `alamos-einsatz-to-zammad` | Einsatzalarm angekommen (kein Test-Call, kein Duplikat) | `Alarm-Mail bauen`, `Alarm-Mail senden` | Betreff und Rohdaten des Alarms wie im Ticket |
| `banana-pi-down-to-zammad` | Alertmanager meldet den Alarmmonitor als nicht erreichbar | `Ausfall-Mail bauen`, `Ausfall-Mail senden` | Text des Tickets samt letzten Metriken |
| `infotafel-herunterfahren` | Donnerstag 19:15, Erfolg oder Fehler | `Protokoll-Mail bauen`, `Protokoll-Mail senden` | Meldung wie auf ntfy |
| `mdm-auftrag-per-mail` | Auftrag per Mail oder Formular abgearbeitet, auch bei ungültigem Auftrag | `Zusammenfassung-Mail bauen`, `Zusammenfassung-Mail senden` | Zusammenfassung, was gemacht wurde, mit Problemen |
| `website-status-hinweis-schalten` (`website – Status-Hinweis schalten`) | Formular abgeschickt, parallel zum GitHub-Aufruf | `Status-Mail bauen`, `Status-Mail senden` | Aktion, Bereiche, Text, Gültigkeit |

Credential: **SMTP Netcup Automations** (Typ SMTP, Postfach `workflow-n8n@edv-kretzer.de`, Netcup-Server) in n8n angelegt und den Nodes `… Mail senden` zugewiesen. Nach einem Import in eine neue Instanz muss sie neu zugewiesen werden, Credential-IDs werden nicht übernommen.

Verhalten:

- Die Mail-Nodes haben `onError: continueRegularOutput`. Ein Fehler beim Senden (fehlende Credential, SMTP down) bricht den Workflow nicht ab und stoppt weder Ticket noch Push.
- Bei Alamos, Banana-Pi und Infotafel hängt die Mail parallel hinter dem Aufbereiten-Node und liegt auf dem Canvas oberhalb des Zammad- bzw. ntfy-Zweigs, damit sie bei einem Zammad-Fehler trotzdem rausgeht.
- Bei `zammad-tickets-verarbeiten` sitzt die Mail vor `Freigabe-Push senden`, nicht dahinter. So bleibt der Rückgabewert von `Abschluss (immer genau 1 Item)` unverändert, und ein ntfy-Ausfall verhindert die Mail nicht. Fehlgeschlagene Entwürfe (Ollama-Fehler, Speichern fehlgeschlagen) lösen keine Mail aus, dafür bleibt der Fehler-Push.
- Die Mails sind HTML mit Klartext-Fallback (`emailFormat: both`). Das Layout (farbiger Kopf je Workflow, Statusplakette, Feldtabelle, Button, Fußzeile mit Zeitstempel und Kennung) steckt als Hilfsfunktionen am Anfang des jeweiligen Mail-bauen-Nodes, Eingaben werden HTML-maskiert. Die Kennung `ID-IT-xi8klGKdh8` ist in HTML und Klartext die letzte Zeile.

---

## Publish: zentrale Meldung und Morgenbericht

Der Workflow `publish-benachrichtigung` („Publish: Benachrichtigung“) ist der gemeinsame Ausgang für Meldungen. Aufrufer starten ihn per Execute-Workflow-Node (Modus „Einmal je Eintrag“, ohne auf das Ergebnis zu warten). Er sendet je Aufruf an **Mattermost** (Bot `n8n-bot`), per **HTML-Mail** an `peter.kretzer@dlrg.org` (Absender `n8n@pkr-service.de`) und per **ntfy**. Jeder Weg fängt Fehler selbst ab, ein Ausfall eines Weges bricht den Aufrufer nicht ab.

| Eingabefeld | Wirkung |
|---|---|
| `quelle`, `titel`, `text`, `status` (`success`, `error`, `warning`, `info`) | Inhalt der Meldung, Farbe und Plakette der Mail |
| `kanal`, `kanalId`, `mattermostText` | Mattermost-Channel (Standard `Berichte`) und unveränderter Text |
| `thema`, `prioritaet`, `tags`, `aktionen`, `klick`, `anhang` | ntfy |
| `mattermost`, `ntfy`, `mail` | `false` schaltet den jeweiligen Weg ab, leer oder fehlend heißt aktiv |
| `mailHtml` | fertiger HTML-Inhalt für die Mail. Der Aufrufer maskiert selbst. Ohne das Feld wird `text` maskiert und mit Zeilenumbrüchen eingesetzt |
| `mailAbsaetze` | `true` setzt `mailHtml` ohne eigenen Rahmen direkt in den Mailrahmen |
| `teamsKarte` | JSON-Text `{"body": [...], "actions": [...]}` mit Adaptive-Card-Elementen (Version 1.4). Publish setzt Kopf in Statusfarbe, Quelle/Zeit und Rahmen dazu und hängt die fertige Karte unsichtbar an die Mail. Die [Teams-Weiterleitung](#teams-weiterleitung-der-mails) postet sie dann unverändert. Ohne das Feld baut Publish die Karte selbst aus `mattermostText` (Markdown) oder `text`, Buttons kommen aus `aktionen` (nur `view`) und `klick`. Über 26 KB kürzt Publish die Karte. Roh-Mails (`mailRoh`) bekommen nur dann eine Karte, wenn `teamsKarte` gesetzt ist |
| `teamsChat` | Ziel-Chat in Teams: `releases`, `betrieb`, `abzeichen`, `seminare`, `zammad`, `news`, `privat` oder eine Adresse `…@dlrg.org` (Direktnachricht). Leer oder unbekannt heißt `betrieb`. Bei Status `error` gilt immer `betrieb` (außer Direktnachricht). Siehe [Teams-Chats](#teams-chats) |
| `mailLayout` | strukturierte Mail, siehe [Strukturierte Mail](#strukturierte-mail-maillayout) |

### Morgenbericht 06:45

Der Workflow `morgenbericht-news` läuft täglich um 06:45 Uhr und ruft Publish mit `mattermostText` (Markdown), `mailHtml` (dasselbe als HTML), `titel` („Morgenbericht <Datum>“) und `mail: true` auf. Ergebnis ist derselbe Bericht im privaten Mattermost-Channel News und als Teams-Karte im privaten Chat mit `peter.kretzer@dlrg.org` (`teamsChat` = `privat`). ntfy ist aus. Der Node `Bericht bauen` wandelt Überschriften, Listen, Tabellen (Termine, Wetter, Versionen), Links, Fett, Kursiv und Trennlinien aus dem Markdown in HTML um.

| Abschnitt | Inhalt |
|---|---|
| 1. Termine heute | Eine Tabelle **Zeit, Termin, Ort, Kalender** über DLRG, Outlook und HiOrg (Node `Termine auswerten`, Feld `heute`). Kopfzeile mit Anzahl, belegtem Zeitraum und Zahl der Überschneidungen. Ganztägige Termine zuerst, mehrtägige mit Ende („bis 16.11.“, „ab 18:00 (mehrtägig)“), Dauer kursiv, überlappende Termine mit ⚠️ (als frei markierte zählen nicht). Danach Wetter und Wochenschau |
| 2. Sicherheitslücken | BSI, CISA KEV, heise, The Hacker News, KI-Auswahl über den Ollama-PC |
| 3. Health | VictoriaMetrics-Werte, Alerts aus dem Alertmanager (ohne stummgeschaltete und unterdrückte), Backups, Zertifikate, Tokens. Die Zeile „Updates“ zählt die Apps mit Update, darunter steht die Tabelle **App, läuft, neu** (Major-Sprünge mit ⚠️). Quelle ist `carplay-api /api/updates` aus dem [github-release-watcher](../../../07000_CiCd/07004_GithubReleaseWatcher.md), der alle Apps aus TECH und PROD prüft |
| 4. News der Woche | heise und The Hacker News |

Der Workflow in n8n enthält die echten ICS-Links der Kalender, im Repo stehen nur Platzhalter ([Hintergrund](../../../09000_Hintergruende/09004_HelmChartsTech.md#n8n)). Änderungen am Live-Workflow gehören deshalb in die betroffenen Nodes und nicht als Import der Repo-Datei.

| Symptom | Ursache | Abhilfe |
|---|---|---|
| Bericht kommt in Mattermost, aber nicht per Mail | `mail` im Node `Morgenbericht vorbereiten` steht auf `false` oder SMTP-Credential fehlt | Wert auf `true`, Credential am Node `HTML-Mail senden` in Publish prüfen |
| Mail zeigt rohes Markdown (`**`, `|---|`) | `mailHtml` wird nicht übergeben | Zuweisung `mailHtml` im Node `Morgenbericht vorbereiten` prüfen |

### Dienste-Ausfall per Mail

Der Workflow `dienste-ausfall-mail` („Dienste: Ausfall -> Mail“) fragt alle 2 Minuten die Uptime-Kuma-Statusseite `homelab` unter `https://status-prod.pkr-lab.de` ab. Das ist dieselbe Seite, die pkr-docs.de unter Updates als Live-Status zeigt (derzeit 8 Dienste). Bei einem Wechsel ruft er Publish mit `mailHtml` auf, Mattermost und ntfy sind aus (dafür gibt es Alertmanager):

| Ereignis | Mail |
|---|---|
| ein Dienst ist 5 Prüfungen in Folge Down (Uptime Kuma prüft jede Minute, also 5 Minuten) | rot, „x von y Diensten nicht erreichbar“, neu ausgefallene Dienste mit Fehlermeldung von Uptime Kuma, darunter alle Dienste mit Status und „seit“ |
| ein gemeldeter Dienst ist wieder Online | grün, „Alle y Dienste wieder erreichbar“ bzw. rot, solange noch einer fehlt |
| die Statusseite antwortet zwei Abfragen hintereinander nicht | rot, „Statusseite nicht erreichbar“ (dann ist auch der Live-Status der Website leer) |
| die Statusseite antwortet wieder | grün, „Statusseite wieder erreichbar“ mit dem aktuellen Stand |

Kürzere Aussetzer, „Prüfung läuft“ und „Wartung“ lösen nichts aus, auch keine Entwarnung. Die Schwelle steht als `MIN_FEHLPRUEFUNGEN` im Node `Zustand vergleichen`. Welche Dienste als ausgefallen gemeldet sind, merkt sich der Workflow in den statischen Workflow-Daten. n8n speichert sie nur bei aktiven Läufen, nicht bei manuellen Testläufen. Der erste aktive Lauf meldet nur Dienste, die gerade Down sind.

### Releases per Mail mit PR-Texten

Der Workflow `releases-mail-mit-pr-texten` („Releases: Mail mit PR-Texten“) prüft stündlich zur Minute 25 die GitHub-Releases aller Repos aus `data/projects.json` der Website (`pkr-lab/website`, dieselbe Liste wie der Release-Verlauf auf pkr-docs.de). Für jedes neue Release geht eine Mail über Publish raus, Mattermost und ntfy sind aus. Die Website zeigt nur eine Kurzfassung der Release-Notes, die Mail enthält dagegen:

- Link auf das Release und die Release-Notes als Liste (Neu, Behoben, Breaking)
- je Pull Request seit dem vorigen Release den **vollen PR-Text** mit Titel, Link, Autor und Merge-Zeit. Der Node `Mails bauen` zerlegt den Markdown selbst und baut daraus das Mail-HTML (je PR ein Kasten mit Überschriften, Listen, Code, Tabellen) und eine Teams-Karte im selben Aufbau (`teamsKarte`, etwa 22 KB, längere PR-Texte gekürzt mit Link auf GitHub)
- Renovate- und andere Bot-PRs nur als Titel unter „Abhängigkeiten“
- Commits, die ohne Pull Request direkt auf `main` kamen

Die PRs ergeben sich aus dem Vergleich vorheriger Tag ... neuer Tag (`Merge pull request #N` bzw. `(#N)` bei Squash). Alle GitHub-Aufrufe laufen mit der Credential `GitHub PAT (Status-Schalter)`, die auch der Morgenbericht nutzt. Beim ersten aktiven Lauf merkt sich der Workflow die vorhandenen Releases je Repo, ohne zu mailen. Ein Release gilt erst nach dem Versand als gesehen: Bricht ein GitHub-Aufruf ab, kommt die Mail im nächsten Lauf. Ein neues Repo in `projects.json` wird automatisch aufgenommen.

| Symptom | Ursache | Abhilfe |
|---|---|---|
| keine Mail nach einem Release | Workflow inaktiv, erster Lauf für das Repo oder Fehler (Fehler-Handler) | Ausführungen ansehen, Node `Neue Releases` zeigt die erkannten Releases |
| Fehler 401 oder 403 bei GitHub | PAT abgelaufen oder Rate-Limit | Credential `GitHub PAT (Status-Schalter)` erneuern ([Token-Register](../../../07000_CiCd/0700b_SkripteUndWorkflowsReferenz.md#token-register)) |
| Ausfall-Mail kommt bei jedem Lauf | statische Daten werden nicht gespeichert (Lauf manuell gestartet) | Workflow aktivieren, nicht manuell ausführen |
| Teams-Karte sieht aus wie früher (Text aus der Mail statt PR-Kästen) | Flow ohne Abzweig `Fertige_Karte` oder Mail ohne `[[teams-karte:` | Flow-Version prüfen, in der Mail-Quelle nach der Marke suchen |
| Teams zeigt „Die Teams-Karte konnte nicht gepostet werden“ | Teams hat die Karte abgelehnt (zu groß, ungültiges Element) | Karte aus der Mail dekodieren und im [Adaptive Cards Designer](https://adaptivecards.microsoft.com/designer) prüfen |

**Doku im Wiki.** Jede Release-Karte und -Mail verweist auf die Wiki-Seiten (`https://wiki-prod.pkr-lab.de/docs/…`), in denen die geänderten Teile stehen. Der Node `Mails bauen` lädt dazu bei jedem Lauf den Dateibaum von `pkr-lab/docs`, `PRs bestimmen` liefert die geänderten Dateien des Vergleichs. Zugeordnet wird nach dem Ordnernamen: `argocd/apps/<cluster>/<app>/…` und `roles/<rolle>/…` gehen auf die Seite mit gleichem Namen ohne Hex-Präfix (`isc-abzeichen-bot` → `02101_IscAbzeichenBot`), Workflow-Dateien auf die Seite, deren Name ihr Anfang ist (`isc-news-veroeffentlichen.json` → `IscNewsBot`, `mdm-*.json` → `Mdm`), sonst auf `N8n`. Bis zu drei Seiten stehen als Liste „Doku im Wiki“ in Karte und Mail, die wichtigste zusätzlich als Button `Doku`. Findet sich keine Seite (oder ist das erste Release ohne Vergleich), geht der Link auf die Startseite des Repos im Wiki. Ist GitHub nicht erreichbar, entfällt der Abschnitt, die Karte kommt trotzdem. Der Sammelrelease verweist auf `https://wiki-prod.pkr-lab.de/docs/releases/<Datum>`, die Seite gibt es erst nach dem Merge und dem nächsten Wiki-Sync.

### Sammelrelease alle 40 Tage

Die zweite Reihe desselben Workflows (`releases-mail-mit-pr-texten`, Nodes „Sammel: …“) erzeugt alle 40 Tage ein Sammelrelease über alle öffentlichen Repos von `pkr-lab` (ohne Forks; private bleiben draußen, weil `docs` öffentlich ist) und öffnet dafür einen Pull Request in `pkr-lab/docs`. n8n ist nur im LAN erreichbar, der Zweig arbeitet deshalb ausschließlich mit ausgehenden Aufrufen.

Ablauf:

1. **Fälligkeit (täglich 05:40):** `Sammel: Fällig?` endet ohne Ausgabe, wenn ein offener PR mit dem Titelanfang `docs(releases): Sammelrelease` existiert oder die neueste Datei `releases/YYYY-MM-DD.md` auf `main` jünger als 40 Tage ist. Der Zeitraum reicht vom Datum der letzten Datei bis heute 00:00 UTC, ohne Datei sind es die letzten 40 Tage.
2. **Ollama-PC:** einmal prüfen und bei Bedarf über `carplay-api` wecken.
3. **Commits:** je Repo die `main`-Stände am Anfang und Ende des Zeitraums bestimmen und deren Vergleich laden (siehe unten). Die Versionen kommen aus den GitHub-Releases des Repos, die im Zeitraum veröffentlicht wurden (ohne Entwürfe und Vorabversionen, 100 je Seite). `chore(release)`- und Merge-Commits fallen weg, Bot- und Dependency-Commits werden nur gezählt. Token-ähnliche Zeichenfolgen werden geschwärzt.
4. **Zusammenfassung:** `gemma3:27b-it-q8_0` je Repo (die Anfragen starten im Abstand von 60 Sekunden und dürfen samt Wartezeit 30 Minuten dauern) und einmal für alles. Ohne Ollama entsteht die Datei trotzdem mit allen Commits.
5. **Pull Request und Mail:** Branch `docs/sammelrelease-DATUM` von `main`, Datei `releases/DATUM.md`, PR gegen `main`, danach die Mail mit dem Link über Publish (Mattermost und ntfy aus). Gemergt wird von Hand. Ohne Merge gibt es keine neue Datei: Wird der PR geschlossen, legt der nächste Lauf einen neuen an.

Ein reiner Datumsfilter (`since`/`until`) reicht nicht: Er geht nach dem Commit-Datum, ein vor dem Zeitraum erstellter und erst darin gemergter Commit fiele in beiden Sammelreleases heraus. Deshalb:

- `Sammel: Commits laden` holt je Repo die Commits seit Beginn des Zeitraums (höchstens 3000, darüber bricht der Lauf ab).
- `Sammel: Stände bestimmen` folgt darin der ersten Elternlinie von `main`: `kopf` ist der letzte Stand vor dem Ende des Zeitraums, `basis` der letzte Stand vor seinem Beginn.
- `Sammel: Vergleich laden` holt `compare/basis...kopf`, also alles, was dazwischen auf `main` gelandet ist. Ist das Repo jünger als der Zeitraum, gibt es keine `basis`, dann zählen alle Commits bis `kopf`.

Nicht erkannt wird nur ein Fast-Forward-Push alter Commits direkt auf `main`, ohne neueren Commit obendrauf.

### Credential

`GitHub API (Release-Docs)` (Typ GitHub API): Fine-grained Token nur für `pkr-lab/docs` mit **Contents** und **Pull requests** (Read and write). Nach dem Import in allen Nodes auswählen, in denen sie steht (die ID `RELEASE-DOCS-GITHUB` im Repo ist ein Platzhalter).

| Node | Art | Grund |
|---|---|---|
| `Sammel: Release-Ordner laden`, `Sammel: Offene PRs laden`, `Sammel: Datei anlegen` | GitHub-Node | kann Dateien auflisten und anlegen sowie PRs eines Repos lesen |
| `Sammel: main laden`, `Sammel: Branch anlegen`, `Sammel: PR öffnen` | HTTP mit derselben Credential | der GitHub-Node kann weder Branches noch Pull Requests anlegen |
| `Sammel: Repoliste laden`, `Sammel: Releases laden`, `Sammel: Commits laden`, `Sammel: Vergleich laden` | HTTP mit `GitHub PAT (Status-Schalter)` | der GitHub-Node kann weder Commit-Listen noch Vergleiche laden, Releases brauchen die Seitenschleife; die Repos sind öffentlich |

### Aufbau der Datei

| Abschnitt | Inhalt |
|---|---|
| `Sammelrelease DATUM` | Zeitraum und Zähler |
| `Zusammenfassung` | 3 bis 5 Sätze über alle Repos |
| `Überblick` | Tabelle Repo, Commits, Dependency-Updates, Releases (bei mehreren Anzahl, erste und letzte Version) |
| `Änderungen je Repo` | KI-Stichpunkte, bis zu 60 Commits mit Link, Autor und PR, alle Versionen, Dependency-Zähler |
| `Ohne Änderungen` | Repos ohne Commits im Zeitraum |

### Fehler beim Sammelrelease

| Symptom | Ursache | Abhilfe |
|---|---|---|
| kein PR nach 40 Tagen | Workflow inaktiv, offener Sammelrelease-PR, keine Commits oder Fehler in einem Node | Ausführungen um 05:40 ansehen (`Sammel: Fällig?` ohne Ausgabe: PR offen oder Datei zu jung), sonst Meldung des Fehler-Handlers |
| 403 oder 404 bei `Sammel: Branch anlegen` | Token ohne Zugriff auf `pkr-lab/docs` oder ohne Contents-Schreibrecht, oder abgelaufen | Token mit den Rechten oben neu erstellen und in der Credential eintragen |
| 422 bei `Sammel: Branch anlegen` | Branch des Tages existiert schon, etwa nach einem abgebrochenen Lauf | Branch `docs/sammelrelease-DATUM` löschen und erneut ausführen, oder den nächsten Tag abwarten |
| Datei ohne Zusammenfassung | Ollama-PC nicht erreichbar oder Zeitüberschreitung | PC prüfen; Text im PR von Hand ergänzen oder PR schließen, Branch löschen und neu ausführen |
| ein Repo fehlt | privat oder ein Fork; ein nicht lesbares Repo bricht den Lauf mit seinem Namen ab | die Ausgaben von `Sammel: Repos bestimmen`, `Sammel: Stände bestimmen` und `Sammel: Vergleich laden` prüfen |

### Teams-Weiterleitung der Mails

Mails von `rpa@andernach.dlrg.de` an `peter.kretzer@dlrg.org` holt der Power-Automate-Flow **1002011-News-Chat** (Ordner Automations im Postfach) ab und postet sie als Adaptive Card in den Teams-Gruppenchat News. Der Flow liegt nicht in n8n und nicht im Repo, Änderungen daran macht man in Power Automate.

Zuerst sucht er in der Mail die Marke `[[teams-karte:BASE64]]`, die Publish bei gesetztem `teamsKarte` in einem unsichtbaren `<div>` anhängt (Action `Fertige_Karte`). Ist sie da, postet er diese Karte unverändert (`Fertige_Karte_posten`). Lehnt Teams sie ab, kommt nur der Betreff mit einem Hinweis auf die Mail. Ausfall- und Release-Mails nutzen diesen Weg, ihr Aussehen bestimmt also n8n und nicht der Flow.

Alle Mails, die n8n an `peter.kretzer@dlrg.org` schickt, tragen diese Karte (Stand 09.12.2026, Übersicht unten). Mails ohne Marke, zum Beispiel von außerhalb n8n, laufen weiter durch `Karte_erstellen`. Für diesen Rückfallweg liest der Flow bei Publish-Mails (Layout `div`):

| Teil der Karte | Quelle in der Mail |
|---|---|
| Kopfzeile und Titel | erster `<div>` mit `background`: Text in `<b>`, danach der Titel |
| Farbe | Hintergrundfarbe dieses `<div>` (`#c62828` rot, `#2e7d32` grün, `#ef6c00` orange, `#1565c0` blau) |
| Texte | der ganze Inhalt des ersten `<div>` mit `border:1px solid` bis zur letzten Tabelle (Quelle/Zeit), als Textblöcke mit Markdown: `<b>`/`<strong>` fett, `<i>`/`<em>` kursiv, Überschriften fett, `<li>` als •, Tabellenzeilen mit · getrennt, `<br>` als Absatz. Ein `<p>` mit `border-top` beginnt mit Trennlinie. Mehr als 18.000 Zeichen werden gekürzt |
| Fakten | nur die Zeilen der Tabelle direkt im Rahmen (Quelle, Zeit, ntfy-Thema) |
| Buttons | die Links im Rahmen, doppelte entfernt, höchstens 6 |

Stand 08.12.2026 (vorher kamen nur direkte `<p>` als Text an, jede Tabellenzeile als Fakt und jeder Link als Button). Andere Mails mit Tabellen-Layout (`padding:22px`) behandelt der Flow unverändert. Der Flow liest die Mail als XML. Ein nicht geschlossenes Tag (`<img>`, `<input>`) oder ein benanntes HTML-Entity außer `&amp;`, `&lt;`, `&gt;`, `&quot;` und `&nbsp;` lässt die Karte scheitern, dann postet er nur den Rohtext. Zeilenumbrüche deshalb genau als `<br>` schreiben, nicht `<br/>`. Für neue Meldungen mit viel Inhalt ist `teamsKarte` der einfachere Weg.

Absender ist `rpa@andernach.dlrg.de`, derselbe Benutzer wie bei der SMTP-Anmeldung. Der Mailserver lehnte den früheren Absender `rpa.pkr-service@andernach.dlrg.de` am 25.12.2026 mit `553 5.7.1 Sender address rejected` ab. Der Power-Automate-Flow filtert auf den Absender, beide Stellen müssen übereinstimmen. Fehler beim Versand melden sich nur bei Aufrufen mit `mailRoh`, sonst läuft `HTML-Mail senden` stillschweigend weiter. Das Feld `mailVon` der Mail-Bauer wertet Publish nicht aus.

### Teams-Chats

Die Meldungen sind nach Thema auf sieben Ziele verteilt. Davon ausgenommen sind Fehler und Störungen: Meldungen mit Status `error` (gesetzt oder aus den Tags `x`, `rotating_light`, `skull`, `boom` abgeleitet) gehen immer in den Chat Betrieb & Störungen, egal welches `teamsChat` der Aufrufer nennt und auch bei `mail: false` (zum Beispiel MDM). Nur Direktnachrichten an eine Person bleiben bei der Person. Warnungen bleiben im Themen-Chat. Publish setzt den Wert aus `teamsChat` als Feld `chat` in den Body des Power-Automate-Webhooks (`{"chat": "abzeichen", "type": "message", "attachments": [...]}`). Jeder Aufrufer trägt `teamsChat` in dem Node ein, der die Felder für Publish liefert (Set `… vorbereiten`, `Mail fuer Publisher` oder Code-Node `… bauen`).

| `teamsChat` | Teams-Chat | Workflows |
|---|---|---|
| `releases` | Releases | `releases-mail-mit-pr-texten` (Einzel- und Sammelrelease) |
| `betrieb` | Betrieb & Störungen | alle Fehlermeldungen, dazu Dienste-Ausfall, Banana-Pi, ALAMOS, Status-Hinweis, Infotafel, MDM-Fehler, Instagram, WhatsApp-Prüfung, Mail-Router, ELWIS, Fehler-Handler, Watchdog, ISC-Selbsttest, Fehler-Pushes aus `zammad-tickets-verarbeiten` und alles ohne eigenen Eintrag (auch `isc-duplikate-*`). Der Alertmanager postet nur in Mattermost, nicht in Teams |
| `abzeichen` | Abzeichen & Schnuppertraining | `isc-abzeichen-melden`, `isc-anwesenheit-melden`, `isc-ausbildungsstunden-melden`, dazu die Meldung „Neue Mitglieder“ aus `isc-manager-bot-neue-mitglieder` |
| `seminare` | ISC Seminarverwaltung | `isc-manager-bot-personen-anlegen`, `isc-manager-bot-sync`, `isc-rechnungs-bot-lauf`, `nachweise-erkennen`, der Abgleich aus `isc-manager-bot-neue-mitglieder` |
| `zammad` | Zammad KI-Antworten | `zammad-tickets-verarbeiten` (DLRG Zammad - Ticket), `zammad-administration-mail-entwuerfe`, `zammad-ki-mail-formular`: KI-Mails und Freigabe-Pushes |
| `news` | Automations (bestehender Teams-Chat, bisher News) | `isc-news-veroeffentlichen` |
| `privat` | Privatchat mit `peter.kretzer@dlrg.org` | `morgenbericht-news` |

**Direktnachricht an eine Person:** Steht in `teamsChat` eine Adresse `vorname.nachname@dlrg.org`, schickt der Flow (Action `Chat_ID`) die Karte als Flow-bot-Chat an diese Person. Andere Domains fallen auf `betrieb` zurück. Wie bei den Gruppen-Chats ersetzt Teams die Mail: `mail` muss aktiv sein, und `mailAn` ist entweder `peter.kretzer@dlrg.org` (Standard) oder dieselbe Adresse wie `teamsChat`, sonst geht nur die Mail raus. Kann Teams nicht zustellen (Adresse unbekannt), merkt Publish davon nichts, weil der Webhook mit `202` antwortet. Es gibt dann keine Rückfall-Mail, der Fehler steht nur im Ausführungsverlauf des Flows.

Der Power-Automate-Flow muss die Karte nach `chat` verteilen: eine Bedingung (Schalter) auf `triggerBody()?['chat']` mit je einer Aktion „Nachricht in einem Chat posten“ pro Ziel, jeweils mit der Chat-ID (`19:…@thread.v2`) und der Karte aus `attachments`. Der Standardzweig geht in den Chat Betrieb & Störungen. Solange der Flow das Feld nicht auswertet, landet weiterhin alles im bisherigen News-Chat. Zwei Ziele lassen sich zusammenlegen, indem der Schalter beide Werte auf dieselbe Chat-ID legt, in n8n ändert sich dann nichts.

Die Webhook-URL (neuer Flow, `cu/26`) steht im Node `An Teams senden` mit dem `sig` direkt in der URL. Das `token` legt die Credential `Teams Webhook Chats` (Custom Auth, `{"body":{"token":"<TOKEN>"}}`) in den Body. Der Power-Automate-Flow startet nur, wenn es mit der Bedingung im Trigger übereinstimmt, sonst antwortet er trotzdem mit `202` und tut nichts. Im Repo steht dort `SIG_PLATZHALTER`, der Live-Workflow trägt das echte `sig`. Bei einem Import der Repo-Datei muss es neu gesetzt werden, bei Änderungen an Publish deshalb gezielt im Live-Node arbeiten.

Der Rückfall per Mail (Webhook fehlgeschlagen) kennt kein `chat`, diese Mails postet die [Teams-Weiterleitung](#teams-weiterleitung-der-mails) wie bisher in den News-Chat.

### Zammad-Gruppenrechte der n8n-Credential

Die Credential `Zammad EDV-Kretzer` meldet sich als `n8n@pkr-service.de` an. Zammad vergibt Rechte je Gruppe, ein Recht auf `Administration` gilt nicht für Untergruppen wie `Administration::n8n`. Fehlt das Recht, endet der Zammad-Node mit `403 Not authorized`.

`Banana-Pi-Down -> Zammad-Ticket`, `MDM: Ablauf-Ueberwachung`, `Mattermost: Slash-Befehle` und `Mattermost: Aktionen` legen Tickets in `Administration::n8n` an. Der Benutzer braucht dort deshalb Vollzugriff (Zammad → Verwalten → Benutzer → `n8n@pkr-service.de` → Gruppenrechte). Am 23.12.2026 fehlte er, das Ticket zum Ausfall des Banana Pi wurde nicht angelegt.

### Wo n8n Mails verschickt

Gesendet wird ausschließlich in `Publish: Benachrichtigung` (Node `HTML-Mail senden`, Credential `SMTP DLRG RPA`, von `rpa@andernach.dlrg.de` an `peter.kretzer@dlrg.org`). Alle Workflows rufen Publish nur noch auf, Layout und Teams-Karte entstehen dort. `isc-abzeichen-melden` nutzt `mailRoh` mit eigener, knapper `teamsKarte` ([02008_IscAbzeichenBot](../../02100_Isc/02101_IscAbzeichenBot/index.md#versand)).

| Weg | Workflows | Karte |
|---|---|---|
| Standard-Mail (`mail` nicht auf `false`) | Dienste-Ausfall, Releases, Morgenbericht, Alertmanager, Uptime Kuma, Fehler-Handler, Workflow-Watchdog, die Freigabe- und Fehler-Pushes der Zammad-Workflows, ISC-News, ISC-Manager-Bot-Sync, Instagram, WhatsApp-Prüfung, Task-Formular (laut Ausführungen vom 09.12.2026 verschicken Zammad, Releases, Alertmanager, Morgenbericht, Uptime Kuma und Watchdog tatsächlich Mails, die übrigen setzen `mail: false` oder liefen nicht) | `teamsKarte` vom Aufrufer (Ausfall, Releases) oder von Publish aus `mattermostText`/`text` gebaut |
| `mailLayout` (strukturierte Mail) | ALAMOS-Einsatzalarm, Banana-Pi-Ausfall, Status-Hinweis pkr-docs.de, Infotafel herunterfahren, MDM-Auftrag per Mail, Pegel Rhein Andernach, ISC-Manager-Bot Neue Mitglieder, die KI-Mails der drei Zammad-Workflows (`zammad-tickets-verarbeiten`, `zammad-administration-mail-entwuerfe`, `zammad-ki-mail-formular`) | Publish baut Mail und Karte aus denselben Bausteinen |
| `mailRoh` (fertiges HTML) | nur noch für Sonderfälle, bei gesetztem `teamsKarte` hängt Publish die Karte an | `teamsKarte` vom Aufrufer |

### Strukturierte Mail (`mailLayout`)

Die acht Mail-Bauer (`…-Mail bauen`) liefern nur Daten und rufen danach einmal `Publish: Benachrichtigung` auf (Set `Mail fuer Publisher` mit `mailRoh`/`mattermost`/`ntfy` auf `false`, danach der Aufruf, bei den Zammad-Workflows anstelle des früheren SMTP-Nodes). Die Ausgabe des Bauers:

| Feld | Inhalt |
|---|---|
| `mailAn`, `mailVon`, `betreff`, `text` | Empfänger, Absender, Betreff und Klartext-Fassung der Mail |
| `mailLayout` | JSON-Text `{label, farbe, titel, badge, vorschau, idZeile, abschnitte}`. `farbe`: `rot`, `amber`, `gruen`, `blau`, `grau` oder `indigo` |

`abschnitte` sind Objekte mit `t` = `absaetze` (`text`), `felder` (`zeilen`: `[[Name, Wert]]`), `tabelle` (`kopf`, `zeilen`), `liste` (`eintraege`), `box` (`titel`, `farbe`, `inhalt`), `knopf` (`text`, `url`, `farbe`) oder `klein` (`text`). Die Hilfen `absaetze()`, `felder()`, `box()` usw. am Kopf jedes Bauers erzeugen diese Objekte, `layout()` macht daraus den JSON-Text. Publish baut daraus das Mail-HTML (600 px, farbiger Kopf, Fußzeile mit `idZeile`) und die Teams-Karte (Kopf in Mailfarbe, FactSet für `felder`, Spaltenzeilen für `tabelle`, Buttons aus `knopf`, höchstens 6) und hängt sie unsichtbar an die Mail. Mattermost und ntfy bleiben bei `mailLayout` aus, solange sie nicht ausdrücklich `true` sind, ein Versandfehler bricht den Aufruf ab. Änderungen am Aussehen gehören deshalb in den Node `Meldung aufbereiten` von Publish, nicht mehr in die einzelnen Workflows.

---

## Mail-Anhang `KeyFile.json` (Absender-Authentifizierung)

An jeder Mail des Absenders hängt eine `KeyFile.json`. Sie dient nur dazu, den Absender zu bestätigen, und gehört in keinen Ablauf. Alle Flows mit Mail-Trigger, die Anhänge lesen, entfernen sie gleich im ersten Code-Node, bevor sie Anhänge auswerten.

| Flow | Node |
|---|---|
| E-Mail von Absender → WhatsApp-Kanal | Nachricht bauen |
| DLRG-iPad-Nachricht → Mattermost | Nachricht aufbereiten |
| Instagram-Post per Mail | Mail lesen |
| ISC-News veröffentlichen | Mail lesen |
| MDM-Auftrag per Mail | Auftrag lesen |
| Task-Formular → Mattermost-Karte | Anhang parsen |
| ISC-Manager-Bot Personen anlegen | JSON lesen |
| Nachweise: Upload erkennen | Anhänge aufteilen |

- Erkannt wird der Dateiname ohne Beachtung der Groß-/Kleinschreibung: `KeyFile.json`, `Key File.json`, `key_file (1).json`.
- Die Datei wird aus den Anhängen entfernt. Sie wird nicht als Auftrags-JSON gelesen, nicht als Bild oder Datei gesendet und taucht in keiner Meldung auf (nicht in WhatsApp, Mattermost, ntfy oder in „ignorierte Anhänge“).
- Eine Mail mit nur der `KeyFile.json` gilt als Mail ohne Anhang.
- Flows ohne Anhangsverarbeitung (ELWIS, ISC-Manager-Bot Sync) sind nicht betroffen.
- Der Inhalt der Datei wird in n8n nicht geprüft. Die Absenderprüfung läuft weiter über den Absenderfilter des Triggers.

---

## Beispiel-Workflow: Paperless → ntfy

```
Trigger: Paperless Webhook (POST /webhook/paperless)
  → HTTP Request: GET paperless.prod.homeserver/api/documents/{id}/
  → ntfy Node: Push "📄 Neues Dokument: {title}"
```

1. In n8n: *Neuer Workflow* → Trigger: **Webhook**
2. Webhook-URL aus n8n kopieren
3. In Paperless: *Einstellungen* → *Workflow-Trigger* → URL eintragen
4. ntfy-Node hinzufügen, Topic und Server konfigurieren

---

## Beispiel-Workflow: xibosignage Inbox → Display

Fertiger, importierbarer Workflow unter
`argocd/apps/tech/n8n/workflows/xibosignage-inbox-to-display.json`: beobachtet
einen NFS-gemounteten Ordner (`/data/xibosignage-inbox`) per **Local File
Trigger**, skaliert neue Bilder auf eine Pi-taugliche Auflösung (**Edit
Image**) und schreibt sie nach `/data/xibosignage-display`, von wo ein
Raspberry-Pi-Kiosk sie per Slideshow anzeigt. Die beiden Ordner werden dafür
per statischer NFS-PV/PVC in den n8n-Pod gemountet
(`values.yaml` → `xibosignage`). Vollständige Anleitung inkl. NAS-Ordner-
Setup und Pi-Rollout: **[capulus-core/01000_Prod/01200_Information/01202_Xibosignage/index.md](../../../01000_Prod/01200_Information/01202_Xibosignage/index.md)**.

---

## Beispiel-Workflow: Jährliche Secrets-Rotation → Zammad-Ticket

Fertiger, importierbarer Workflow unter
`argocd/apps/tech/n8n/workflows/yearly-secrets-rotation-reminder.json`:
**Schedule Trigger** (jährlich, Default 15. Januar 08:00 Uhr) → nativer
**Zammad-Node** (Ticket → Create) eröffnet ein Ticket in der Gruppe
`Support::Administration` als Erinnerung, die zentralen Secrets zu prüfen/
rotieren. Nutzt den echten `n8n-nodes-base.zammad`-Node (Credential-Typ
„Zammad Token Auth API“), nicht den generischen HTTP-Request-Node wie beim
`banana-pi-down-to-zammad.json`-Workflow. Vollständige Anleitung inkl.
Rotations-Checkliste je Secret: **[capulus-core/06000_Sicherheit/06005_SecretsRotation.md](../../../06000_Sicherheit/06005_SecretsRotation.md)**.

---

## Beispiel-Workflow: Nightly Worker Update → Zammad-Ticket

Fertiger, importierbarer Workflow unter
`argocd/apps/tech/n8n/workflows/nightly-worker-update-to-zammad.json`:
**Webhook** (POST `/webhook/nightly-worker-update`) → **Code**-Node baut aus
dem JSON-Bericht Titel + lesbaren Text (Status je Worker, geänderte Pakete,
Ansible-PLAY-RECAP, automatischer Reboot) → nativer **Zammad-Node** (Ticket →
Create) eröffnet ein Ticket in der Gruppe `Support::Administration`.
Absender ist `nightly-worker-wake.sh` (läuft nachts um 01:00 Uhr auf dem
Homeserver, siehe [capulus-ansible/00000_Hardware/00100_Energie/00103_NightlyWorkerUpdate/index.md](../../../../capulus-ansible/00000_Hardware/00100_Energie/00103_NightlyWorkerUpdate/index.md))
— IMMER am Ende jedes Laufs, egal ob erfolgreich, teilweise fehlgeschlagen
oder komplett abgebrochen. Nutzt denselben `n8n-nodes-base.zammad`-Node wie
`yearly-secrets-rotation-reminder.json`.

---

## Beispiel-Workflow: ALAMOS-Einsatzalarm → Zammad-Ticket

Fertiger, importierbarer Workflow unter
`argocd/apps/tech/n8n/workflows/alamos-einsatz-to-zammad.json`: zwei
**Webhook**-Trigger (GET und POST, gleicher Pfad `/webhook/alamos-einsatz`,
je nachdem welche ALAMOS-Webhook-Variante konfiguriert ist — **einziger
Auslöser, kein Polling**, die Ziel-URL muss im Alamos-Account eingetragen
sein) → **Code**-Node führt Query-Parameter/JSON-Body zusammen, gibt alle
empfangenen Felder im Ticket-Text aus und filtert Mehrfach-Auslösungen
desselben Alarms innerhalb von 2 Minuten → nativer
**`n8n-nodes-base.zammad`-Node** (Ticket → Create, Credential-Typ „Zammad
Token Auth API", gleiches Muster wie
`nightly-worker-update-to-zammad.json`) eröffnet ein Ticket in der Gruppe
`Support::Administration`. Volle Anleitung inkl. Alamos-seitiger
Webhook-Einrichtung und offener Fragen zu den genauen Feldnamen:
[capulus-core/02000_Tech/02200_Alarmierung/02202_AlamosEinsatzZammad/index.md](../../02200_Alarmierung/02202_AlamosEinsatzZammad/index.md).

---

## Beispiel-Workflow: Externer Zammad → KI-Antwortentwurf (Ollama)

Zwei zusammengehörige, importierbare Workflows unter
`argocd/apps/tech/n8n/workflows/`: ein kleiner Auslöser (A) und die
eigentliche Ticket-Verarbeitung (B). Ollama läuft auf dem Desktop-PC und wird
in B bei Bedarf per Wake-on-LAN geweckt ([02016_Ollama](../02702_Ollama/index.md)).

### A) `zammad-externer-ki-lauf-taeglich.json` (Auslöser)

**Schedule Trigger** (**alle 30 Minuten**) und ein manueller
Trigger rufen per **Execute Workflow** Sub-Workflow B auf. Mehr passiert hier
nicht: Das Hochfahren und Herunterskalieren eines Ollama-Pods und das feste
Warten entfallen, weil der PC erst dann geweckt wird, wenn B ein Ticket
tatsächlich bearbeitet. Ohne Tickets ohne Entwurf bleibt der PC aus.

### B) `zammad-tickets-verarbeiten.json` (Sub-Workflow)

Kein eigener Zeitplan — startet ausschließlich per **Execute Workflow
Trigger**, aufgerufen von Workflow A. Nutzt
für alle drei direkten Zammad-Schritte den **nativen
`n8n-nodes-base.zammad`-Node**, dessen Ticket-Ressource *nur* die
Operationen `create`/`get`/`getAll`/`update`/`delete` kennt — es gibt
**keine eigene „Ticket Article“-Ressource** und `getAll` akzeptiert
**keinerlei Filter-/Query-Parameter** (ruft serverseitig ungefiltert
`GET /tickets` auf der externen Zammad-Instanz `https://ticket.emue365.de`
auf, anderer Account als `zammad.tech.homeserver`); zurückgegebene Ticket-Felder
sind zudem rohe IDs (`state_id`/`owner_id`/`group_id`), keine Namen. Der
Workflow filtert deshalb clientseitig im Code-Node „Nur relevante Tickets“
(Zahlenvergleiche numerisch, nicht als String): Es werden bearbeitet
(a) Tickets des Eigentümers `owner_id` 5 mit Status „new“, „open“ oder
„pending reminder“ oder „pending close“ (`state_id` 1/2/3/6) und (b) alle Tickets der Gruppe **Ausbildung**
mit Status „open“, „pending reminder“ oder „pending close“ (`state_id` 2/3/6), gleich wem sie
zugewiesen sind. Die Gruppen-ID der Gruppe **Ausbildung** steht fest als `AUSBILDUNG_GRUPPEN = [2]` im Node
(der Zammad-Account darf `GET /groups` nicht aufrufen, das lieferte `403 Not authorized`;
die ID ergibt sich aus Tickets, die an das Postfach der Ausbildung gehen). Beim ersten echten Testlauf (27.08.2026) zeigte sich außerdem:
der IF-Node verglich `owner_id` ursprünglich als **String** gegen das
tatsächlich numerische Zammad-Feld — unbemerkt, solange der Node mit
`typeValidation: loose` lief, aber sobald n8n ihn beim Öffnen/Speichern in
der UI automatisch auf das neuere Schema (`v2.2`, `typeValidation:
strict`) hochzieht, bricht der Vergleich hart mit `Wrong type` ab, sobald
ein Ticket mit numerischem `owner_id` durchläuft. Bei eigenen Anpassungen
an diesem IF-Node also auf numerische Operatoren/Werte für numerische
Zammad-Felder achten, nicht auf Strings. Der Node
„Ticket-Artikel laden“ ist `Ticket: Get` (Feld `id`) — die Zammad-API
liefert dabei automatisch ein `articles`-Array mit dem Verlauf mit (der
native Node ruft dafür intern zusätzlich `/ticket_articles/by_ticket/:id`
auf), eine separate „Get Many“-Artikelabfrage ist nicht nötig. Der
Artikel-Verlauf geht an den Ollama-PC. Die Nodes dafür:

1. **LLM-Eingabe bauen** (Code): macht aus Ticket und Artikeln die Eingabe
   (`mail`, `history`, `context`) als Base64-JSON, siehe
   [02016_Ollama](../02702_Ollama/index.md#zusatzkontext-und-verlauf-aus-zammad). Eine
   interne Notiz, die mit `Kontext:` beginnt, wird als Zusatzkontext
   mitgegeben.
2. **Ollama erreichbar?** (Execute Command): `node /opt/ollama-pc/cli.js probe`.
3. **PC schläft?** (IF): bei „nicht erreichbar“ weiter zu **Ollama-PC wecken**
   (HTTP-Request `POST /api/power/wake`, `{"target": "ollama-pc"}`,
   Credential „carplay-api API Token“, bei Fehler geht der Ablauf
   weiter und `cli.js` meldet danach `PC_NOT_WAKING`), sonst direkt zum
   nächsten Node.
4. **Ollama-Antwort erzeugen** (Execute Command): `cli.js chat` mit der Eingabe
   auf stdin. Das Skript wartet auf Ollama, lädt das Modell vor, baut den
   Prompt aus `prompts/email_system.md` und ruft `/api/chat` auf. Das Skript
   liegt als ConfigMap im n8n-Pod, die Konfiguration kommt aus `OLLAMA_*` in
   `values.yaml` (`ollamaPc.env`).
5. **Antwortentwurf extrahieren** (Code): liest die JSON-Ausgabe. Bei einem
   Fehler bricht der Workflow mit der Meldung des Skripts ab
   (`Ollama-Anfrage fehlgeschlagen (Ticket #…): PC_NOT_WAKING: …`), das Ticket
   bleibt unverändert und wird am nächsten Tag erneut versucht.

Danach entscheidet „LLM-Eingabe bauen“ je Ticket, ob überhaupt ein Entwurf nötig ist.
Übersprungen wird (Meldung im n8n-Pod-Log, der PC wird nicht geweckt), wenn

- der letzte öffentliche Artikel (ohne System-Nachrichten) vom Team stammt
  (`sender: Agent`), das Team also schon auf die letzte Kundenmail geantwortet hat,
- nach der letzten Kundenmail bereits eine KI-Notiz im Ticket steht (Erkennung am
  Zeile „KI-Entwurf (automatisch erstellt)“ am Ende der Notiz bzw. „Interne Hinweise zum KI-Entwurf“),
- das Ticket auf „pending reminder“ oder „pending close“ steht und der Kunde nach der letzten Team-Antwort
  nicht geschrieben hat (es wartet noch),
- keine Antwort nötig ist: Abwesenheitsnotiz (Betreff), Rundschreiben oder Festtagsgruß ohne Frage (Titel bzw.
  Kopf „Rundbrief Verteiler“, nur ohne frühere Team-Mail) oder ein kurzer reiner Dank nach einer Team-Mail ohne
  Anhang. Über das Formular „KI-Entwurf neu erstellen“ angeforderte Tickets werden trotzdem bearbeitet,
- keine Mail zum Beantworten da ist (nur interne Notizen), oder
- bei eigenen Tickets bereits ein Shared Draft im Ticket liegt
  (`GET /api/v1/tickets/<id>/shared_draft`, Node „Shared Draft prüfen“).

Der Ticket-Status bleibt **unverändert** (kein „pending close“ mehr). Einzige
Ausnahme: Stand das Ticket auf „pending reminder“ oder „pending close“ und hat der Kunde geantwortet,
setzt „Status wieder auf offen setzen“ es nach dem Entwurf auf „open“ (`state_id` 2). Den Schutz
vor Doppel-Entwürfen übernehmen deshalb diese Prüfungen statt des Statuswechsels,
Tags werden weiterhin nicht gesetzt. Beantwortet das Team die Kundenmail und
schreibt der Kunde danach erneut, entsteht ein neuer Entwurf.

Die Ablage hängt vom Ticket ab (`modus` aus `owner_id`):

- **Eigene Tickets** (`owner_id` 5): Der Entwurf wird per
  `PUT /api/v1/tickets/<id>/shared_draft` als **Shared Draft** (Typ E-Mail, Empfänger =
  `reply_to` bzw. `from` der Kundenmail) abgelegt und erscheint im Antwortfeld des
  Tickets, zum Absenden fehlt nur der Klick. Das braucht in Zammad
  (≥ 6.0) „Shared Drafts“ in der Gruppe und das n8n-Credential
  **„Zammad ticket.emue365 API-Token“** (Typ Header Auth, `Authorization:
  Token token=<TOKEN>`, Token mit Recht `ticket.agent`). Schlägt der Aufruf fehl
  (kein Credential, Funktion in der Gruppe aus), fällt der Workflow auf die interne
  Notiz zurück.
- **Alle anderen Tickets der Gruppe Ausbildung:** Der Entwurf wird per `Ticket: Update`
  (Feld `id`, **kein** `article`-Feld — das gibt es nur bei `create`) über
  `updateFields.note` gespeichert: Der native Node baut daraus serverseitig automatisch
  ein Artikel-Objekt mit `internal: true` / `type: note` /
  `content_type: text/html` — dadurch **zwingend ausschließlich eine
  interne Notiz**, es wird nichts automatisch an den Kunden verschickt. Interne
  Notizen sehen alle Agents mit Zugriff auf die Gruppe, ein Kunde sieht sie nicht.

Gibt das Modell `[INTERN: …]`-Hinweise zurück, landen sie in beiden Fällen
zusätzlich in einer eigenen internen Notiz. Alle drei nativen
Zammad-Nodes nutzen dasselbe, bereits in n8n hinterlegte Credential
**„Zammad ticket.emue365“** (Typ „Zammad Basic Auth API“). Zum Schluss
löst der Workflow einen ntfy-Push aus (Topic `zammad-ki-entwuerfe`, siehe
[capulus-core/02000_Tech/02300_Benachrichtigung/02301_Ntfy/index.md](../../02300_Benachrichtigung/02301_Ntfy/index.md)),
damit jemand den Entwurf prüfen und in Zammad manuell freigeben kann.

**Wichtig:** Der letzte Node „Abschluss (immer genau 1 Item)“ läuft im
Modus „Run Once for All Items“ und wird zusätzlich direkt vom
Trigger-Node gespeist — dadurch liefert dieser Sub-Workflow **immer genau
ein Ergebnis-Item** zurück, auch an Tagen mit 0 gefundenen Tickets. Nur so
läuft Workflow A zuverlässig bis zum Ende durch, statt bei
0 Tickets einfach steckenzubleiben. Die dabei gemeldete Zahl
`verarbeiteteTickets` zieht von der Item-Anzahl bewusst 1 ab
(`$input.all().length - 1`), weil genau diese eine garantierte
Passthrough-Item sonst mitgezählt würde — ungefixt hätte der Node an
Tagen mit 0 echten Tickets fälschlich „1 verarbeitet“ gemeldet (gefunden
beim ersten echten Testlauf, 27.08.2026).

Rein regelbasierte Standardanfragen sollten **nicht** über diesen
Workflow laufen, sondern direkt über Zammads eigene Trigger/Text-Module
in der externen Instanz — einfacher und ohne LLM-Kosten.

> **Hinweis zur Zuverlässigkeit:** Resource/Operation/Feldnamen der drei
> nativen Zammad-Nodes sind anhand des n8n-Zammad-Node-Quelltexts
> (`n8n-io/n8n`, `packages/nodes-base/nodes/Zammad`) verifiziert, aber die
> konkreten IDs (`state_id`, `owner_id`, `group_id` — instanzabhängig)
> **nicht gegen die laufende externe Zammad-Instanz getestet**. Nach dem
> Import jeden dieser Nodes einmal öffnen, die CHANGE-ME-Platzhalter durch
> echte Werte ersetzen (idealerweise per Dropdown, nicht als Text
> eintippen) und prüfen, ob Felder wie erwartet angezeigt werden.

**NACH DEM IMPORT zwingend nötig:**
1. **Beide Workflows importieren**, Sub-Workflow B zuerst. In Workflow A,
   Node „Zammad Tickets verarbeiten“ (Execute Workflow), die echte
   Workflow-ID von B eintragen — wird beim Import nicht automatisch
   verknüpft.
2. Credential **„carplay-api API Token“** (Header-Auth, `Authorization:
   Bearer <TOKEN>` — der bereits versiegelte `apiToken` aus
   `argocd/apps/tech/carplay-api/values.yaml`, siehe
   [02000_Tech/02800_Geraete/02802_CarplayApi/index.md](../../02800_Geraete/02802_CarplayApi/index.md)) anlegen und dem Node
   „Ollama-PC wecken“ in Workflow B zuweisen.
3. In den nativen Zammad-Nodes in Workflow B („Ticket-Artikel laden“, „Entwurf als interne Notiz speichern“,
   „Interne Hinweise als Notiz speichern“) das bestehende Credential
   **„Zammad ticket.emue365“** (Typ Zammad Basic Auth API) neu zuweisen —
   Credential-IDs werden beim Import nicht übernommen.
4. Für die Ticketliste und die Shared Drafts das Credential **„Zammad ticket.emue365 API-Token“**
   (Header Auth, Name `Authorization`, Wert `Token token=<TOKEN>`) anlegen und in
   den Nodes „Offene Tickets suchen“, „Shared Draft prüfen“ und „Shared Draft speichern“ auswählen. Den
   Token erzeugt der Eigentümer in Zammad unter Profil → Token-Zugriff.
5. In den Code-Nodes „Nur relevante Tickets“ und „LLM-Eingabe bauen“ die Konstante
   `OWNER_ID` auf die `owner_id` des Eigentümers der persönlichen Tickets setzen, in
   „Nur relevante Tickets“ zusätzlich `AUSBILDUNG_GRUPPEN` auf die Gruppen-ID.
6. Topic `zammad-ki-entwuerfe` in der ntfy-App abonnieren.
7. Der Ollama-PC muss vorher eingerichtet sein (Rolle `ollama_pc`, Modell
   geladen, `ollamaPc.env.OLLAMA_URL` gesetzt, Prompts gefüllt) — siehe
   [02000_Tech/02700_Automatisierung/02702_Ollama/index.md](../02702_Ollama/index.md).
8. **Beide Workflows aktivieren** — Import allein reicht nicht.

Vor dem produktiven Einsatz: Workflow A einmal manuell auslösen (nicht auf
den täglichen Trigger warten), mit einem Test-Ticket in der externen
Zammad-Instanz und schlafendem PC, damit der Wake-Weg mitgeprüft wird.

---

## Mail-Router: Posteingang verteilen

[`argocd/apps/tech/n8n/workflows/mail-router.json`](https://github.com/pkr-lab/capulus-core/blob/main/argocd/apps/tech/n8n/workflows/mail-router.json) (live `Mail-Router: Posteingang verteilen`) ersetzt die serverseitigen Regeln im Postfach `Netcup Automation`. Ein IMAP-Trigger (IDLE) auf der INBOX startet ihn, sobald eine Mail eintrifft. Der Router liest dann die ungelesenen Mails der INBOX und verschiebt sie in den Ordner, den der jeweilige Ziel-Workflow liest. Die Ziel-Workflows bleiben unverändert und suchen weiter `UNSEEN`, die Mails kommen deshalb ungelesen an. Die einzige Netcup-Serverregel, die bleibt, ist die für ELWIS (`abo@elwis.de` → `ELWIS`). Begründungen und Fallstricke stehen in [0900e_MailRouter](../../../09000_Hintergruende/0900e_MailRouter.md).

```
Neue Mail im Posteingang (IMAP-Trigger) ─► Konfiguration ─► Ungelesene Mails (INBOX) ─► Vorpruefen
                                                                          │ Absender exakt, Datum ab STARTDATUM
                                                                          ▼
                                                     JSON laden? ──► Anhaenge laden (nur JSON-Teile)
                                                                          │
                                                                          ▼
                                                                     Entscheiden ─► Testmodus? ─ ja ─► Test melden ─┐
                                                                                         │ nein                    ├─► ntfy senden
                                                                                         └► Verschieben ─► Unklar melden ┘
```

### Prüfung vor dem Verteilen

Eine Mail wird nur angefasst, wenn alle Punkte stimmen. Bei den ersten drei bleibt sie unverändert in der INBOX, ohne Meldung:

| Prüfung | Regel |
|---|---|
| Absender | genau eine From-Adresse, und sie ist exakt `peter.kretzer@dlrg.org` (Groß-/Kleinschreibung egal). Verglichen wird die geparste Adresse, kein Teilstring. `peter.kretzer@dlrg.org.example.com` oder der Anzeigename mit dieser Adresse genügen nicht |
| Datum | Mail ist nicht älter als `STARTDATUM` |
| Status | Mail ist ungelesen |
| `KeyFile.json` | genau einmal als Anhang, mit den Feldern `ort` und `token`. Die Datei darf als Klartext-JSON oder Base64-kodiert ankommen. Der SHA-256 des Tokens muss zum Hash im Konfigurations-Node passen (zeitkonstanter Vergleich) |
| DKIM | der oberste Eintrag von `Authentication-Results` zeigt `dkim=pass` für `dlrg.org` (Schalter `authPruefen`) |
| Ort | `ort` in der `KeyFile.json` muss zur ermittelten Regel passen (Spalte „Ort“ unten) |

Besteht der Absender, aber die `KeyFile.json` fehlt, ist doppelt, unlesbar oder hat einen falschen Token oder Ort, geht die Mail in den Ordner `Unklar`, und ntfy meldet den Grund (Thema `mail-router`). Der Klartext-Token steht weder im Workflow noch in der Doku, nur sein Hash. Den Dateinamen erkennt der Router auch in Varianten wie `KeyFile (1).json`.

### Regeln (erste passende gewinnt)

| Stufe | Bedingung | Zielordner | Ort in `KeyFile.json` |
|---|---|---|---|
| 1 | Betreff enthält `HOMEPAGE1002011` | `ISC-NEWS` | `homepage` |
| 1 | Betreff enthält `INSTAGRAM1002011` | `Instagram` | `instagram` |
| 1 | Betreff enthält `1002011MATTERNEWS` | `matter` | `matter` |
| 1 | Betreff enthält `1002011TaskCreation` | `task` | `task` |
| 1 | Betreff enthält `ipad1002011` | `Ausbildung-Ipads` | `ipads` |
| 1 | Betreff enthält `Nachweis \|` ([Nachweis-Erkennung](../../02100_Isc/02108_NachweisErkennung/index.md)) | `Nachweise` | `nachweise` |
| 2 | JSON-Anhang mit `ipadAuswahl` und `nachricht` | `matter` | `matter` |
| 2 | JSON-Anhang mit `titel` | `task` | `task` |
| 2 | JSON-Anhang mit `ipads` | `Ausbildung-Ipads` | `ipads` |
| 2 | JSON-Anhang: Liste oder Feld `personen`, jeder Eintrag mit `vorname`, `nachname`, `geburtsdatum` | `NewPerson` (**abgeschaltet**) | `newperson` |
| 3 | Mailtext ist JSON mit `vorname` und `nachname` | `NewUebertrag` (**abgeschaltet**) | `newuebertrag` |
| 4 | kein JSON-Anhang außer `KeyFile.json` | `WhatsApp-Kanal` | `whatsapp` |
| 5 | sonst | `Unklar` und ntfy-Meldung | – |

Die Betreff-Kennzeichen (Stufe 1) sind das bisherige Protokoll der Netcup-Regeln, die JSON-Regeln der Stufen 2 und 3 sind die zweite Linie. Ein Betreff mit nur `1002011` ist kein Kennzeichen. Die Groß-/Kleinschreibung ist bei den Kennzeichen egal. Die Regel 4 (WhatsApp) gilt nicht, wenn der Betreff mit `AW:`, `RE:` oder `Automatische Antwort` beginnt oder der Header `Auto-Submitted` nicht `no` ist. Solche Mails gehen nach `Unklar`.

`NewPerson` und `NewUebertrag` sind vorbereitet, aber in der Konfiguration mit `aktiv: false` abgeschaltet. Eine Mail, die dazu passt, geht nach `Unklar` (nie in den WhatsApp-Kanal). Aktivieren: `aktiv: true` im Node **Konfiguration**.

### Konfiguration (Node `Konfiguration`)

| Feld | Bedeutung | Standard |
|---|---|---|
| `STARTDATUM` | ältere Mails fasst der Router nie an (ISO-Zeitstempel mit Zeitzone) | `2026-12-22T00:00:00+01:00` |
| `TESTMODUS` | `true`: nichts verschieben, nur per ntfy melden, wohin verschoben würde (je UID einmal). `false`: echt verschieben | `false` |
| `erlaubterAbsender` | einziger zugelassener Absender | `peter.kretzer@dlrg.org` |
| `tokenHash` | SHA-256 (hex) des Tokens aus der `KeyFile.json` | Hash, nie Klartext |
| `authPruefen` | `true`: der oberste Eintrag des Headers `Authentication-Results` (vom eigenen Mailserver gesetzt) muss `dkim=pass` mit `header.d=` `authDomain` enthalten | `true` |
| `authDomain` | Domain, für die die DKIM-Signatur gültig sein muss | `dlrg.org` |
| `unklarOrdner` | Ordner für nicht zuzuordnende Mails | `Unklar` |
| `marker`, `regeln` | Betreff-Kennzeichen, Zielordner, Ort und `aktiv` je Regel | siehe Tabelle |

Token ändern: neuen Token erzeugen, den Hash berechnen und in `tokenHash` eintragen, den Klartext nur in die `KeyFile.json` des Absenders schreiben.

```bash
printf '%s' "<TOKEN>" | sha256sum
```

### Einrichten

1. Ordner `Unklar` im Postfach anlegen.
2. Workflow importieren, Credential `Netcup Automation` zuweisen, in den Einstellungen als Fehler-Workflow `Publish: Fehler-Handler` setzen (steht im Export).
3. Netcup-Regeln abschalten (außer ELWIS) und den Workflow aktivieren. Soll er zuerst nur melden, `TESTMODUS=true` setzen: Die ntfy-Meldungen im Thema `mail-router` nennen dann den Zielordner je Mail.
4. Eine Testmail schicken und prüfen, dass sie im erwarteten Ordner ankommt.
5. Den WhatsApp-Workflow zuerst mit `modus=tech` (Testkanal) prüfen, dann auf `prod` stellen.

**Rückweg:** Router deaktivieren und die Netcup-Regeln wieder einschalten. Mails, die schon in einem Ordner liegen, bleiben dort.

### Fehlersuche

| Symptom | Ursache |
|---|---|
| Mail bleibt in der INBOX | Absender nicht exakt `peter.kretzer@dlrg.org`, älter als `STARTDATUM` oder schon gelesen. Der Router meldet das bewusst nicht |
| Mail im Ordner `Unklar` | ntfy-Meldung im Thema `mail-router` nennt den Grund (`KeyFile.json` fehlt oder falscher Token/Ort, kaputtes JSON, keine Regel, Antwort oder automatische Mail, Regel abgeschaltet) |
| Keine Verschiebung, nur Meldungen „Router-Test“ | `TESTMODUS` ist `true` |
| Fehler-Meldung vom Fehler-Handler | Verschieben ist fehlgeschlagen (z. B. Ordner fehlt). Die Mail bleibt in der INBOX und wird in der nächsten Minute erneut versucht |
| Ziel-Workflow sieht die Mail nicht | Ordner heißt anders als in `regeln` (der Ordner `ISC-NEWS` schreibt sich in Großbuchstaben) |

Tests: [`mail-router-workflow.test.js`](https://github.com/pkr-lab/capulus-core/blob/main/argocd/apps/tech/n8n/ollama-pc/test/mail-router-workflow.test.js) deckt je Regel einen Fall ab, dazu fremde und ähnliche Absender, altes Datum, kaputtes JSON und alle KeyFile-Fehler (`npm test` in `argocd/apps/tech/n8n/ollama-pc`).

---

## Beispiel-Workflow: E-Mail von Absender → WhatsApp-Kanal

Mails mit `1002011` im Betreff werden im Node **Nachricht bauen** übersprungen und nie an den Kanal gesendet. Der IMAP-Trigger liest nur den Ordner `WhatsApp-Kanal`, nicht die INBOX. In diesen Ordner verschiebt der [Mail-Router](#mail-router-posteingang-verteilen) alle Mails von `peter.kretzer@dlrg.org`, die kein anderes Ziel haben, kein JSON mitbringen und eine gültige `KeyFile.json` tragen. Die übrigen Ordner (`ISC-NEWS`, `Instagram`, `matter`, `task`, `Ausbildung-Ipads`) füllt ebenfalls der Router. `KeyFile.json` wird in diesem Workflow nie als Anhang weitergegeben.

Fertiger, importierbarer Workflow unter
`argocd/apps/tech/n8n/workflows/email-to-whatsapp-kanal.json`: Trifft eine
Mail von einer bestimmten Adresse ein, landet eine Nachricht (Betreff +
Textauszug, Bilder/Videos als Anhang) in einem WhatsApp-Kanal. Gepostet wird
**ausschließlich in diesen einen Kanal — Chats und Gruppen sind gesperrt:**
`TARGET_ID` muss `<Ziffern>@newsletter` sein, sonst bricht der Workflow ab
(geprüft im Code-Node und noch einmal im Sendeprozess). Das Ziel steht fest im
Workflow und kommt nie aus den Mail-Daten.

```
Postfach (IMAP, IDLE) ── FROM-Filter ──► Nachricht bauen ──► An WhatsApp senden
   E-Mail von Absender                   (Absender nochmal      (Chromium +
   (Mail danach "gelesen")                prüfen, Betreff        eigener Node-Prozess:
                                          dekodieren, Text)      whatsapp-web.js,
                                                                 Session auf PVC)
                                                │                      │
                                                └── bei Fehler ────────┴──► ntfy "whatsapp-relay"
```

> **Inoffizieller Weg, Sperrrisiko akzeptiert.** Der Versand läuft über
> WhatsApp Web (Bibliothek [whatsapp-web.js](https://github.com/wwebjs/whatsapp-web.js)),
> nicht über die offizielle Cloud-API — die kann keine Kanäle befüllen.
> WhatsApp verbietet automatisierte Nutzung; das Konto kann gesperrt werden.
> Bewusst in Kauf genommen (Business-Konto).
>
> **Kanal-Beiträge sind für alle Follower sichtbar.** Der Text enthält
> standardmäßig die ersten 500 Zeichen der Mail. `MAX_BODY_CHARS = 0` im Node
> „Nachricht bauen“ schickt nur den Betreff.

### Warum ein neues Paket im Image

Das Image enthielt zuvor `wwebjs@1.23.1-alpha.7`: eine Alpha von 04/2024 mit
Puppeteer 18, ohne Kanal-Unterstützung (kein `Channel`, keine
`@newsletter`-IDs) und von einem anderen npm-Account veröffentlicht als das
offizielle Paket. Ersetzt durch **`whatsapp-web.js@1.34.8`** (Puppeteer 24,
`Channel`-Klasse, Senden per `client.sendMessage('<id>@newsletter', …)`).

### Warum ein eigener Prozess statt `require()` im Code-Node

Der n8n-Task-Runner (führt Code-Nodes aus) friert im Prozess alle globalen
Funktionen und ihre Prototypen ein (`freezeGlobals()` in `@n8n/task-runner`),
darunter `Error.prototype`. Puppeteer — von whatsapp-web.js für die
Chromium-Steuerung genutzt — setzt bei seinen Fehlerklassen `this.name = …` und
scheitert dann mit `Cannot assign to read only property 'name' of object
'Error'`. Der eigentliche Fehler ist dabei verdeckt. Nachgestellt mit der echten
Bibliothek: ohne Härtung lädt WhatsApp Web, mit Härtung bricht schon
Puppeteers rxjs beim Laden ab.

Deshalb startet der Node „An WhatsApp senden“ pro Ausführung einen **normalen
Node.js-Prozess** (`child_process.spawn`, Funktion `waChild` im Node, per stdin
mit den Beiträgen gefüttert, Ergebnis als JSON auf stdout). Der Prozess
startet Chromium, sendet, beendet alles und hat eine eigene Zeitüberwachung.
Nötig ist nur `NODE_FUNCTION_ALLOW_BUILTIN=child_process`; ein Code-Node lädt
whatsapp-web.js selbst nicht mehr. Das gibt Code-Nodes Shell-Zugriff — der
Execute-Command-Node ist wegen `NODES_EXCLUDE: "[]"` ohnehin aktiv, die
Angriffsfläche wächst also nicht.

### Laufzeit-Patches für den Medien-Versand

whatsapp-web.js kommt mit dem aktuellen WhatsApp Web beim Senden von
**Medien** (nicht bei Text) an einer Stelle nicht mehr zurecht. Der Sendeprozess
ändert deshalb vor dem Laden der Bibliothek deren Injektions-Funktion
(`patchMediaSend` in `waChild`); jede Änderung entfällt von selbst, sobald eine
künftige Version die Stelle behebt — dann Patch und Funktion entfernen und die
Version im Dockerfile anheben. Seit 1.34.8 entfällt das `__x_id`-Patch von selbst
(die Version enthält den Fix); der `avParams`-Ersatz bleibt nötig.

| Symptom | Ursache | Änderung |
|---|---|---|
| `Data passed to getter must include an id property (it's how we memoize) but got undefined` | Das interne `__x_id` des Medien-Modells überschreibt die Nachrichten-ID (Issues [#201921](https://github.com/wwebjs/whatsapp-web.js/issues/201921), [#201922](https://github.com/wwebjs/whatsapp-web.js/issues/201922)) | `delete message.__x_id;` |
| `msg.avParams is not a function` | WhatsApp Web hat `Msg.avParams()` entfernt (Issue [#201823](https://github.com/wwebjs/whatsapp-web.js/issues/201823), PR [#201824](https://github.com/wwebjs/whatsapp-web.js/pull/201824)) | Aufruf ersetzt durch `WAWebMediaMetadata.mediaMetadata(msg)` |

Stand 26.09.2026 (1.34.7): beide Fixes waren upstream nicht released. Geprüft gegen
WhatsApp Web `2.3000.1048563346`: `WAWebMediaMetadata.mediaMetadata` existiert,
`avParams` fehlt am Nachrichten-Modell, und beide Änderungen stehen im
injizierten `sendMessage`. Ob ein Bild damit tatsächlich im Kanal ankommt, ist
erst mit einem echten Lauf bestätigt; weitere Brüche im selben Pfad sind
möglich.

### Fehlerbild: Anhang scheitert mit `t`

Ein Lauf mit Text, aber ohne Bild meldet im ntfy-Topic `whatsapp-relay`
„Text gesendet, aber 1 Anhang/Anhänge fehlgeschlagen: `<Datei>`: t“. Der Text
steht im Kanal. Es gibt zwei Ursachen (Läufe vom 22.12.2026):

| Ursache | Erkennung | Behebung |
|---|---|---|
| **Bild als Base64-Text**: Power Automate legt eingefügte Teams-Bilder (`Eingefuegtes_Bild_1.png/.jpg`) teils als Base64-**Text** in die Datei. Die Datei beginnt mit `iVBORw0KGgo` (PNG) bzw. `/9j/` (JPEG) statt mit den Bytes. WhatsApp bekommt Text als Bild und wirft `t`; die Umwandlung in Chromium meldet `EncodingError: The source image cannot be decoded` | Anfang der Datei im Binärspeicher des Pods ansehen | „An WhatsApp senden“ erkennt das und dekodiert einmal (`unwrapBase64Text`) |
| **ID-Änderung in WhatsApp Web**: seit Juli 2026 heißt `_serialized` in Nachrichten-IDs `$1`. whatsapp-web.js 1.34.7 greift beim Medien-Versand auf `undefined` zu; `messageId` ist `null` | `messageId` der Text-Ergebnisse ist `null` | whatsapp-web.js **1.34.8** normalisiert die ID |

Der Node meldet Fehler mit Typ und erster Stack-Zeile. Gleiche Bilddaten, die
Teams zweimal liefert (eingefügt und als Datei), werden nur einmal gesendet.

### Mails, die nicht veröffentlicht werden

Ist ein Bild nicht verwendbar, geht von dieser Mail **nichts** in den Kanal, auch
der Text nicht. Dann endet „An WhatsApp senden“ im Fehlerzweig, und
„Fehler-Push (ntfy)“ meldet über
[Publish](#publish-zentrale-meldung-und-morgenbericht) „WhatsApp: Mail NICHT
veröffentlicht (Bild fehlt)“ an Mattermost, ntfy (`whatsapp-relay`) und per
Mail/Teams-Karte in den **News-Chat**. Die Mail ist im Postfach als gelesen
markiert; der Absender schickt sie neu.

| Fall | Erkennung |
|---|---|
| Bild nur als Link im Text: `graph.microsoft.com/…/hostedContents/…` oder `cid:`-Verweis, kein Anhang | „Nachricht bauen“ setzt `inlineImageMissing`; der Link wird aus dem Text entfernt |
| Bild nur als SharePoint/OneDrive-Link, Datei hängt **nicht** an der Mail. Gilt für Links im Text (`Name<https://…>`, nackte Adresse) und für Hypertext (`<a href>`) im HTML. Erkannt werden Links mit Bild-Dateiname (`…/<Datei>.png`) und Bildlinks ohne Dateiname (`…sharepoint.com/:i:/…`, `1drv.ms/i/…`) | wie oben. Bei Links mit Dateiname muss genau diese Datei anhängen, bei Links ohne Dateiname reicht irgendein Bild-Anhang. Hängt die Datei an, wird nur der Link aus dem Text entfernt und das Bild gesendet |
| Anhang ist nicht, was sein Typ sagt (kein JPEG/PNG/GIF/WebP/MP4/PDF nach den ersten Bytes, auch nach dem Entpacken von Base64-Text) | „An WhatsApp senden“ prüft die Dateikennung vor dem Senden |
| Anhang lässt sich nicht in JPEG umwandeln (Chromium kann ihn nicht dekodieren) | der Sendeprozess lässt alle Beiträge dieser Mail aus, bevor etwas gesendet wird |

n8n kann `hostedContents`-Links nicht abrufen (Anmeldung nötig); den Bild-Link
muss der Absender-Flow (Power Automate) als echten Anhang mitschicken.

### Links im Text

Teams liefert Links als `Linktext<https://…>`; das sah in WhatsApp kaputt aus.
„Nachricht bauen“ macht daraus den Linktext in einer Zeile und die Adresse in
der nächsten, die WhatsApp als klickbaren Link zeigt:

```
Pull Request #1182 · pkr-lab/capulus-core
https://github.com/pkr-lab/capulus-core/pull/1182
```

Tracking-Parameter (`utm_*`, `fbclid`, `gclid`, `mc_eid`, `mc_cid`, `igshid`,
`ref_src`, `mkt_tok`) werden aus allen Adressen entfernt, auch aus nackten im
Fließtext; Satzzeichen hinter der Adresse bleiben stehen. Ist der Linktext leer
oder selbst eine Adresse, steht nur die Adresse da. Die Linkvorschau (Karte mit Titel und Bild für den ersten Link) ist über `linkPreview: true` in `CONFIG` des Sende-Nodes eingeschaltet; `false` schaltet sie ab. Bei Mails ohne Textteil
(nur HTML) bleiben die Links aus `<a href>` erhalten. In der Code-Node-Sandbox gibt
es keine `URL`-Klasse; Adressen werden deshalb per Regex zerlegt.

### Einrichtung

1. **Image + Konfiguration ausrollen:** Änderung an `image/Dockerfile` und
   `values.yaml` mergen → [Build-Workflow](../../../07000_CiCd/07006_BuildImages.md)
   baut das Image, der Bump-PR setzt `image.tag`; nach dessen Merge startet der
   n8n-Pod neu. Reine `values.yaml`-Änderungen (Env) starten den Pod ebenfalls
   neu. Ohne `child_process` scheitert der Sende-Node mit
   `Module 'child_process' is disallowed`, ohne neues Image meldet der
   Sendeprozess `Cannot find module 'whatsapp-web.js'`.
2. **Workflow importieren** (n8n → Workflows → Import from File). Er kommt
   bewusst **inaktiv** herein.
3. **WhatsApp koppeln und Kanal-ID ermitteln** (einmalig, vom Rechner mit
   `kubectl`-Zugriff auf den TECH-Cluster):

   ```bash
   kubectl -n n8n exec -i deploy/n8n -- node - < argocd/apps/tech/n8n/scripts/whatsapp-pair.js
   ```

   Im Terminal erscheint ein QR-Code → am Handy in der WhatsApp-Business-App
   *Einstellungen → Verknüpfte Geräte → Gerät hinzufügen* scannen. Danach listet
   das Skript alle Kanäle (`…@newsletter`, mit Rolle: `owner`/`admin` dürfen
   posten) mit ID. Die Kanalliste füllt sich erst einige
   Sekunden nach dem Start, das Skript wartet dafür bis zu 45 s. Taucht ein
   Kanal trotzdem nicht auf, per Einladungslink auflösen (in der App: Kanal →
   Info → Link teilen; der Code steht hinter `whatsapp.com/channel/`):
   `kubectl -n n8n exec -i deploy/n8n -- node - --invite=<Code> < …/whatsapp-pair.js`.
   Die Session liegt danach unter `/home/node/.n8n/whatsapp-session` auf dem
   n8n-PVC und übersteht Pod-Neustarts.
4. **Platzhalter im Workflow setzen:**
   - Node „E-Mail von Absender“: IMAP-Credential zuweisen, in *Options → Custom
     Email Rules* die Adresse in `["UNSEEN", ["FROM", "…"]]` eintragen.
   - Node „Nachricht bauen“: `SENDER` — dieselbe Adresse (oder `@firma.de` für
     eine ganze Domain). Beides ist Absicht: der Trigger filtert serverseitig,
     der Code-Node prüft ein zweites Mal, bevor etwas in den Kanal geht.
   - Node „An WhatsApp senden“: `TARGET_ID` (Kanal-ID aus Schritt 3, endet auf
     `@newsletter`).
5. **ntfy-Topic `whatsapp-relay` abonnieren** ([ntfy](../../02300_Benachrichtigung/02301_Ntfy/index.md)) —
   dorthin geht der Rückfall bei Fehlern.
6. **Testen, bevor aktiviert wird:** im Node „Nachricht bauen“ per *Pin Data*
   ein Test-Item mit `from`, `subject`, `textPlain` setzen und den Workflow
   manuell ausführen → die Nachricht muss im Kanal erscheinen. Zuerst als
   [Trockenlauf](#trockenlauf-test) (`TEST = true`), dann echt. Danach
   **Workflow aktivieren** (Import allein reicht nicht) und eine echte
   Test-Mail vom Absender schicken.

### Kanal wechseln

Nur `TARGET_ID` im Node „An WhatsApp senden“ ändern — die ID des neuen Kanals
liefert `whatsapp-pair.js` (Schritt 3 der Einrichtung). Voraussetzung: **das
gekoppelte Konto muss Inhaber oder Admin des Kanals sein**; steht der Kanal
nicht in der Liste des Skripts, ist es das nicht. Ein Kanal-Inhaber fügt das Konto
in der App unter *Kanal → Admins* hinzu (Einladung im Konto annehmen), danach
erscheint der Kanal mit `Rolle: admin` in der Liste. Für einen Kanal, der nicht
aufgelistet wird, löst `--invite=<Code>` ID und Titel auf und sagt, ob das Konto
darin posten darf. Danach zuerst einen [Trockenlauf](#trockenlauf-test) machen.
Beiträge in einem echten Vereinskanal sind sofort für alle Follower sichtbar —
Tests deshalb weiter im Test-Kanal machen und erst zum Schluss umstellen.

### Trockenlauf (`TEST`)

`const TEST = true;` im Node „Nachricht bauen“ führt den Workflow komplett
aus — Absender prüfen, Text bauen, Anhänge laden, Chromium starten,
WhatsApp-Session prüfen — und **lässt nur den eigentlichen Sendeaufruf weg**.
„An WhatsApp senden“ liefert dann pro Beitrag ein Item mit `dryRun: true`,
`sent: false`, der Text-Vorschau (`text`) bzw. Dateiname und `bytes` des
Anhangs. Damit lassen sich Aufbereitung, Anhangs-Regeln, Ziel-ID-Prüfung und die
Session testen, ohne den Kanal zu befüllen. Ein Fehler wie „nicht gekoppelt“
erscheint im Trockenlauf genauso wie im Echtlauf. Nur der Wert `true` zählt
(`'false'` als Text schaltet nichts ein). Vor dem Aktivieren wieder auf `false`
setzen — steht `TEST` auf `true`, sendet der aktive Workflow **nichts** in den
Kanal. Der Trigger markiert die Mail auch im Trockenlauf als gelesen; zum
Testen deshalb besser Pin Data und manuelle Ausführung nutzen, statt eine
echte Mail zu verbrauchen.

### Verhalten und Grenzen

- **Die Mail wird als gelesen markiert**, sobald der Trigger sie abgeholt hat
  (so wird sie nicht doppelt verarbeitet). Schlägt der Versand fehl, ist sie
  trotzdem „gelesen“ — deshalb schickt der Fehlerzweig den geplanten Text per
  ntfy. Der Trigger merkt sich die zuletzt verarbeitete Mail; nach der
  Aktivierung werden ungelesene Mails des Absenders ab dem Aktivierungstag
  nachgeholt, ältere bleiben unberührt.
- **Rechne mit ca. 20–60 s Latenz** pro Mail plus Upload-Zeit je Anhang (Schätzwert, im Betrieb messen):
  Jede Ausführung startet Chromium, lädt WhatsApp Web, sendet und beendet
  alles wieder. Trifft eine zweite Mail währenddessen
  ein, wartet sie per Lock-Verzeichnis (`whatsapp-session.lock`) bis zu 2 min
  auf die erste; zwischen mehreren Nachrichten einer Ausführung liegen 4 s.
- **Anhänge** werden als eigene Beiträge direkt nach dem Text gesendet (der
  Trigger lädt sie herunter, „Nachricht bauen“ reicht sie durch). Was WhatsApp
  zulässt: **Bilder (JPEG, PNG, GIF, WebP) und MP4-Videos**. Dokumente wie
  PDF/Office/ZIP nimmt whatsapp-web.js für Kanäle nicht an.

  Scheitert ein Anhang beim Senden, ist der Text schon im Kanal. Die übrigen
  Anhänge werden trotzdem versucht, danach meldet der Workflow `Text gesendet,
  aber N Anhang/Anhänge fehlgeschlagen: …` per ntfy — der Fehlerzweig wiederholt
  nichts, es entsteht also kein doppelter Text.

  Was nicht übertragen wird, steht namentlich im Text: `📎 Nicht übertragen:
  bericht.pdf (Dateityp im Kanal nicht möglich)`. Grenzen: 15 MB je Anhang, 3
  Anhänge je Mail. Es werden nur echte Anhänge geladen, in den Text eingebettete
  Bilder (z. B. Signatur-Logos) nicht. Komplett ignorieren:
  `SEND_ATTACHMENTS = false` im Node „Nachricht bauen“ und im Trigger *Download
  Attachments* ausschalten. Im Binary-Modus `filesystem` holt der Runner den
  Inhalt über `helpers.getBinaryDataBuffer` nach, im Modus `default` steckt er
  direkt im Item — beides ist berücksichtigt.
- **Umlaute:** Der IMAP-Trigger dekodiert Quoted-Printable-Text nur bei exakt
  `charset=UTF-8` richtig; sonst kommen UTF-8-Bytes als Latin-1-Zeichen an
  („Grüßen“ → „GrÃ¼Ãen“). „Nachricht bauen“ macht das rückgängig, wenn die
  Bytes gültiges UTF-8 ergeben; echter Latin-1-Text bleibt unverändert.
- **Absender nicht kryptographisch geprüft:** Der Filter vertraut dem
  `From`-Header. Ein gefälschter Absender kommt durch, wenn der Mailserver
  ihn nicht schon vorher aussortiert (SPF/DKIM/DMARC dort prüfen).
- **Chromium-Profil liegt auf dem NFS-PVC** (`nas`, wie die n8n-SQLite). Das
  funktioniert, ist aber langsamer und bei Lock-Problemen die erste Verdächtige;
  ggf. für die Session ein eigenes `local-path`-Volume einhängen.

### Fehlerbehebung

| Symptom | Ursache / Lösung |
|---|---|
| `Module 'child_process' is disallowed` | `NODE_FUNCTION_ALLOW_BUILTIN=child_process` noch nicht ausgerollt. Prüfen: `kubectl -n n8n exec deploy/n8n -- env \| grep NODE_FUNCTION` |
| `WhatsApp-Prozess endete mit Code 1: … Cannot find module 'whatsapp-web.js'` | Neues Image noch nicht ausgerollt. Prüfen: `kubectl -n n8n exec deploy/n8n -- ls /opt/wwebjs/node_modules/whatsapp-web.js` |
| `TARGET_ID muss ein WhatsApp-Kanal sein …` | Absichtliche Sperre: nur `<Ziffern>@newsletter` wird akzeptiert, keine Gruppen/Chats |
| `Text gesendet, aber N Anhang/Anhänge fehlgeschlagen: … Data passed to getter must include an id property` | Bekannter Fehler beim Medien-Versand, siehe [Laufzeit-Patches](#laufzeit-patches-für-den-medien-versand). Der Text ist im Kanal. Erscheint er trotz Patch, ist wahrscheinlich eine neue WhatsApp-Web-Version inkompatibel: Issues von whatsapp-web.js prüfen, Anhänge vorübergehend mit `SEND_ATTACHMENTS = false` abschalten |
| `Text gesendet, aber N Anhang/Anhänge fehlgeschlagen: … msg.avParams is not a function` | Entfernte WhatsApp-Web-Funktion, siehe [Laufzeit-Patches](#laufzeit-patches-für-den-medien-versand). Tritt auf, wenn der Node noch die Version ohne diesen Patch enthält: aktuelle JSON importieren |
| `whatsapp-pair.js --invite=…`: `getRoleByIdentifier is not a function` | Die Bibliothek sucht die Funktion im alten WhatsApp-Web-Modul. Das Skript hier fragt selbst ab und findet sie im neuen Modul (`WAWebNewsletterRoleIdentifier`); gilt nur für das Skript, der Workflow nutzt die Einladung nicht |
| `Cannot assign to read only property 'name' of object 'Error'` | Puppeteer läuft im Runner statt im eigenen Prozess (alte Workflow-Version ohne `waChild`). Aktuelle JSON importieren |
| `WhatsApp-Session nicht (mehr) gekoppelt (QR-Code angefordert)` | Session fehlt oder wurde ungültig (z. B. Gerät in der App entfernt, Handy lange offline). `whatsapp-pair.js` erneut ausführen |
| `Ein anderer WhatsApp-Versand läuft noch (Lock …)` | Lock von einem hart beendeten Lauf, wird nach ~5 min automatisch übernommen. Sofort: `kubectl -n n8n exec deploy/n8n -- rmdir /home/node/.n8n/whatsapp-session.lock` |
| `WhatsApp Web wurde nicht rechtzeitig bereit` | Chromium zu langsam/OOM (Pod-Limit 2 Gi): `kubectl -n n8n top pod`, `kubectl -n n8n describe pod` auf `OOMKilled` prüfen; NFS-Latenz; ggf. `READY_TIMEOUT_MS` erhöhen |
| Senden schlägt fehl, obwohl gekoppelt | Konto ist im Kanal nicht Inhaber/Admin → in der Ausgabe von `whatsapp-pair.js` muss bei der Rolle `owner` oder `admin` stehen |
| Nichts passiert bei neuen Mails | Workflow aktiv? Execution-Liste ansehen. Wird die Mail vom Filter gefunden (Adresse exakt wie im `From`, IMAP-Suche ist ein Teilstring-Vergleich)? Bei „Trigger lieferte N Mail(s), aber keine passt zu SENDER“ stimmen Trigger-Filter und `SENDER` nicht überein |

---

## Rückmeldung zu den DLRG-KI-Entwürfen

Ziel: sehen, was das Team an den Entwürfen ändert.

1. `zammad-tickets-verarbeiten` legt jeden Entwurf in der n8n-Datentabelle `dlrg_ki_rueckmeldung` ab (Node „Entwurf für Rückmeldung merken“; Fehler halten den Lauf nicht auf).
2. `dlrg-ki-rueckmeldung` (täglich 05:30) holt zu offenen Zeilen die erste Team-Mail nach dem Entwurf und speichert `gesendet`, `gesendet_am`, `aehnlichkeit` (0–100), `entfernt` und `ergaenzt` (Sätze). Gab es zu einem Ticket mehrere Entwürfe vor der Antwort, zählt nur der neueste; ältere Zeilen bekommen `aehnlichkeit = -1` und bleiben beim Auswerten außen vor.

Einmalig vor dem Import die Datentabelle anlegen (n8n → Data tables):

| Spalte | Typ |
|---|---|
| `ticket_id`, `aehnlichkeit` | Number |
| `ticket_nummer`, `entwurf`, `gesendet`, `entfernt`, `ergaenzt` | String |
| `erstellt`, `gesendet_am` | Date |

Die Tabelle enthält Mailtexte mit personenbezogenen Daten und bleibt in der n8n-Datenbank im Cluster. Sie wird nicht automatisch geleert.

## Beispiel-Workflow: ISC-News veröffentlichen

Fertiger, importierbarer Workflow unter
`argocd/apps/tech/n8n/workflows/isc-news-veroeffentlichen.json`: News per Mail entgegen (Betreff `HOMEPAGE1002011`, JSON- und Bild-Anhänge),
alternativ über das Formular. Der Workflow baut daraus HTML und Base64-Bilder und ruft den internen Dienst
`isc-news-bot` auf. Der legt die News im DLRG ISC an (siehe [0200b_IscNewsBot](../../02100_Isc/02104_IscNewsBot/index.md)).
Erfolg und Fehler kommen per ntfy, optional mit Freigabe-Button vorher. Einrichtung und
Credential: [0200b_IscNewsBot, n8n-Workflow einrichten](../../02100_Isc/02104_IscNewsBot/index.md#n8n-workflow-einrichten).

Der Workflow spricht den Dienst cluster-intern an. Dafür braucht es **keine** eigene
Egress-Policy im n8n-Chart: n8n hat bewusst keine Egress-Einschränkung (siehe
[06003_NetworkPolicies](../../../06000_Sicherheit/06003_NetworkPolicies.md), Ingress-only). Eine Policy, die n8n-Egress
einschränkt, würde jeden anderen ausgehenden Aufruf von n8n sperren. Die Ingress-Seite steht
im Chart des Dienstes (`allow-ingress-n8n`).

## Beispiel-Workflow: ISC-Rechnungen

`argocd/apps/tech/n8n/workflows/isc-rechnungs-bot-lauf.json`: Täglich 07:30 (und manuell) ruft der Workflow einmal `POST /lauf` beim `isc-rechnungs-bot` auf. Der Dienst ermittelt für Seminare mit Beginn in 14 bis 400 Tagen die offenen Rechnungen und legt sie nur im Modus `active` an (siehe [ISC-Rechnungs-Bot](../../02100_Isc/02105_IscRechnungsBot/index.md)). Offene Fälle und Fehler gehen über „Publish: Benachrichtigung“ nur in den Teams-Chat Seminarverwaltung. Credential: Header Auth `ISC-Rechnungs-Bot API-Token`.

## Beispiel-Workflow: ISC-Abzeichen melden

`argocd/apps/tech/n8n/workflows/isc-abzeichen-melden.json`: Donnerstags von 17:00 bis 19:10 Uhr und dienstags von 18:30 bis 19:45 Uhr fragt der Workflow alle 5 Minuten `GET /abnahmen` beim `isc-abzeichen-bot` ab, schickt je neuer Abnahme eine Mail über Publish und meldet im letzten Lauf des Tages (Do 19:10, Di 19:45), wenn nichts abgenommen wurde. Das Fenster je Wochentag steht im Node `Konfiguration` unter `fenster`. Fehler kommen per Mail und ntfy (Topic `isc-urkunden`). Braucht das Credential **ISC-Abzeichen-Bot API-Token**. Details: **[capulus-core/02000_Tech/02100_Isc/02101_IscAbzeichenBot/index.md](../../02100_Isc/02101_IscAbzeichenBot/index.md)**.

## Beispiel-Workflow: ISC-Anwesenheit melden

`argocd/apps/tech/n8n/workflows/isc-anwesenheit-melden.json`: Donnerstags um 16:00 Uhr (Wiederholung 16:10 und 16:20) fragt der Workflow per `POST /anwesenheiten` beim `isc-anwesenheit-bot` ab, wie oft die Personen zu den DLRG-Manager-IDs in den letzten 180 Tagen anwesend waren. Bei genau 2 Anwesenheiten geht eine Erinnerung an die Mitgliedschaft per Mail über Publish, ab 3 eine rote Warnung, jeweils eine Mail pro Person, die in den Teams-Chat News geht. Fehler kommen per Mail und ntfy (Topic `isc-urkunden`). Braucht das Credential **ISC-Anwesenheit-Bot API-Token**. Details: **[capulus-core/02000_Tech/02100_Isc/02102_IscAnwesenheitBot/index.md](../../02100_Isc/02102_IscAnwesenheitBot/index.md)**.

## Beispiel-Workflow: Instagram-Post per Mail

Fertiger, importierbarer Workflow unter
`argocd/apps/tech/n8n/workflows/instagram-post-per-mail.json`: Eine Mail mit Betreff `INSTAGRAM` im Ordner `Instagram` (JSON-Anhang plus Bilder) wird zu einem Instagram-Beitrag, ein Bild als Einzelpost, mehrere als Karussell. Der Workflow wandelt die Bilder in JPEG um, schneidet sie bei Bedarf auf das erlaubte Seitenverhältnis zu und veröffentlicht über die offizielle Instagram Graph API. Erfolg und Fehler kommen per ntfy (Topic `instagram`), optional mit Freigabe-Button vorher.

Meta lädt Bilder nur per öffentlicher URL. Ein zweiter Zweig im selben Workflow liefert die kurz abgelegten JPEGs deshalb unter `https://instagram-bilder-prod.pkr-lab.de/webhook/instagram-bild` aus; nur dieser Pfad ist nach außen geroutet, der Rest von n8n bleibt intern. Das erfordert Chart-Änderungen (`instagram.*` in der `values.yaml`, ein `emptyDir`, ein zweiter Ingress). Einrichtung, Meta-Token, Mail-Format, Sicherheit und Fehlerbehebung: **[capulus-core/02000_Tech/02600_Kommunikation/02602_InstagramPostPerMail/index.md](../../02600_Kommunikation/02602_InstagramPostPerMail/index.md)**.

---

## Beispiel-Workflow: ELWIS-Sperrungen → Meldung

`argocd/apps/tech/n8n/workflows/elwis-sperrungen-melden.json` (live `ELWIS: Sperrungen -> Meldung`): Das ELWIS-Abo schickt die Nachrichten für die Binnenschifffahrt (NfB) zur Wasserstraße Rhein an `n9n@pkr-service.de`. Eine Serverregel im Postfach `Netcup Automation` (die einzige, die neben dem [Mail-Router](#mail-router-posteingang-verteilen) bleibt) legt sie im Ordner `ELWIS` ab, der Trigger (IMAP, Credential `Netcup Automation`) liest neue Mails und markiert sie als gelesen. Verarbeitet werden nur Mails mit Absender `abo@elwis.de` (Konstante `ABSENDER`), alles andere im Ordner wird ignoriert.

Der Node **Mails auswerten** erkennt die RIS-Nachrichten von `abo@elwis.de` (Betreff `RIS Nachricht <Jahr>/<Nr>/<Version> (neue|geänderte|zurückgezogene RIS Nachricht): …`) und liest ihre Felder: `Wasserstraße`, `Örtlichkeit`, `km von`/`km bis` (auch mehrere Abschnitte), `Einschränkung`, `Grund`, `gültig von`/`gültig bis`, den Block „Zusätzliche Informationen“ und den Direktlink zur Nachricht. Daraus wird:

| Inhalt der Mail | Meldung |
|---|---|
| zurückgezogene oder aufgehobene Nachricht | Freigabe, „Durchfahrt wieder frei“ |
| `Einschränkung` enthält „Teilsperrung“ | Teilsperrung, „Durchfahrt eingeschränkt“ |
| `Einschränkung` enthält „Sperrung“ | Sperrung, „Durchfahrt gesperrt“ |
| sonstige `Einschränkung` (Festmacheverbot, Sog und Wellenschlag vermeiden …) | Einschränkung, „Durchfahrt möglich“ plus die Einschränkung |

Die Meldung beginnt mit dieser Zeile, danach folgen Strecke, Grund, Gültigkeit, NfB-Nummer und der Zusatztext. Ein Klick auf die Meldung öffnet die Nachricht in ELWIS. Nachrichten zu einer anderen Wasserstraße oder zu Rhein-km außerhalb `GEBIET_VON` bis `GEBIET_BIS` (Standard 595 bis 635) fallen weg, es sei denn, Andernach wird genannt. Alles andere geht an [Publish: zentrale Meldung](#publish-zentrale-meldung-und-morgenbericht) (Mattermost-Kanal `Berichte`, ntfy-Thema `elwis-sperrungen`, HTML-Mail). Sperrung und Teilsperrung im Einsatzgebiet kommen mit Priorität `high`.

Mails in anderem Format (zum Beispiel weitergeleitete Freitext-Mails) laufen über eine Stichwortsuche nach Sperrung/Freigabe und `km`-Angaben. Ohne erkennbare Strecke gehen sie mit dem Hinweis „Strecke nicht erkannt“ raus, damit nichts still verschwindet.

**Lage fürs Rhein-Dashboard.** RIS-Nachrichten im Einsatzgebiet speichert der Node **Lage speichern** in den statischen Daten des Workflows, je NfB-Nummer die neueste Fassung (Durchfahrt, Strecke, Einschränkung, Grund, Gültigkeit, Hinweis, Link). Eine zurückgezogene Nachricht löscht den Eintrag, abgelaufene (`gültig bis` vorbei) fallen beim Speichern und beim Lesen weg. Der Webhook **Lage abfragen** (`GET /webhook/elwis-meldungen`) gibt die Lage als JSON zurück:

```json
{"stand": "2026-12-08T20:20", "stufe": 1, "lage": "Einschränkung", "anzahl": 1,
 "meldungen": [{"Durchfahrt": "Durchfahrt möglich", "Stufe": 1, "Strecke": "Rhein-km 612,2 – 612,7 (Fahrwasser Rhein)", "Einschränkung": "Festmacheverbot, Landgangverbot", "Grund": "Bauarbeiten", "Gültig ab": "05.02.2026 09:30", "Gültig bis": "31.12.2027 23:59", "Hinweis": "…", "NfB": "2026/0357", "Link": "https://www.elwis.de/…"}]}
```

`stufe` ist die höchste Stufe der gerade gültigen Meldungen: 0 keine, 1 Einschränkung, 2 Teilsperrung, 3 Sperrung. Angekündigte Meldungen (`gültig ab` in der Zukunft) stehen mit „ab …“ in der Liste, zählen aber nicht zur Stufe. Grafana fragt den Webhook clusterintern über `http://n8n.n8n.svc.cluster.local/webhook/elwis-meldungen` ab, Anzeige siehe [Rhein-Dashboard](../../02400_Monitoring/02404_RheinDashboard/index.md#elwis-meldungen-im-dashboard). Die Lage füllt sich erst mit den nächsten ELWIS-Mails, ältere Nachrichten kennt der Workflow nicht.

| Einstellung | Wo |
|---|---|
| Einsatzgebiet in Rhein-km | `GEBIET_VON`, `GEBIET_BIS` im Node *Mails auswerten* |
| ntfy-Thema, Mattermost-Kanal | `NTFY_THEMA`, `MM_KANAL` im selben Node |
| Postfachordner | Node *E-Mail aus Ordner ELWIS* |
| Fehler | Fehler-Workflow `Publish: Fehler-Handler` |

Das Thema `elwis-sperrungen` muss in der ntfy-App abonniert werden. Hintergrund zu den Sperrungen und warum das Rhein-Dashboard sie nicht selbst anzeigt: [Rhein-Dashboard](../../02400_Monitoring/02404_RheinDashboard/index.md).

---

## Beispiel-Workflows: MDM für iPads

Zwölf Workflows (`mdm-*.json`) betreiben den MDM-Stack: Basisprofile für neue Geräte, Sperrbildschirm-Text ändern, Ablauf-Überwachung, Verlängerung per Formular, DEP-Sync-Kontrolle, Healthcheck, Backup-Check, Nachricht an iPads, iPads sperren mit Nachricht, App auf iPads installieren, Hintergrundbild ändern und Auftrag per Mail oder Formular (Ordner `Ausbildung-Ipads`). Sie nutzen die Credentials `MDM NanoMDM API`, `MDM NanoDEP API`, `MDM Automation DB` und `MDM Formulare` (angelegt von `argocd/apps/tech/mdm/scripts/mdm-n8n-setup.sh`) sowie die bestehenden `ntfy-publisher` und `Zammad EDV-Kretzer`. Zwei Webhooks (`/webhook/mdm-event-<Token>`, `/webhook/mdm-dep-sync-<Token>`) rufen NanoMDM und depsyncer aus dem Namespace `mdm` auf. Beschreibung, Auslöser und Fehlerfälle: [00003_Automatisierung](../../02800_Geraete/02801_Mdm/00003_Automatisierung.md).

## Custom Image (n8n-nodes-imap, whatsapp-web.js)

`argocd/apps/tech/n8n/image/Dockerfile` baut ein eigenes Image auf
Basis des offiziellen `n8nio/n8n`-Images mit `n8n-nodes-imap` vorinstalliert
(braucht sonst manuelle Installation über die UI, die bei jedem Pod-Neustart
verloren ginge, da `~/.n8n` zwar persistent ist, `N8N_CUSTOM_EXTENSIONS`
aber bewusst außerhalb davon liegt — Details im Dockerfile-Kommentar).
Zusätzlich sind `whatsapp-web.js` + `qrcode` und ein Chromium unter
`/opt/wwebjs` bzw. `/usr/bin/chromium-browser` enthalten (siehe
[E-Mail → WhatsApp-Kanal](#beispiel-workflow-e-mail-von-absender--whatsapp-kanal)).
Gebaut/gepusht wird automatisiert über `.github/workflows/build-images.yml`
(siehe [Chart-README dort](../../02a00_Entfernt/02a01_Pacman/00001_Komponente.md#image-bauen)
fürs allgemeine Vorgehen, [07006_BuildImages.md](../../../07000_CiCd/07006_BuildImages.md)
für Details): jeder Push nach `main`, der `image/Dockerfile` ändert, löst
automatisch einen Build+Push nach `ghcr.io/pkr-lab/n8n-custom` aus — kein
manuelles `argo submit` mehr nötig.

Bei einem n8n-Versions-Update: `FROM n8nio/n8n:<version>` im Dockerfile
anpassen und committen/pushen — das baut automatisch. Den im Job-Summary
des Workflow-Runs gemeldeten Tag (`sha-<commit-sha>`) danach manuell in
`image.tag` in `values.yaml` eintragen und committen. `n8n-nodes-imap`-
Version im Dockerfile (`npm install n8n-nodes-imap@<version>`) unabhängig
davon aktuell halten, siehe [npm-Registry](https://www.npmjs.com/package/n8n-nodes-imap).

---

## Backup

Die Daten liegen auf `local-path` und damit nur auf der SSD des Nodes `homeserver`. Dagegen läuft täglich um 02:20 der verschlüsselte, versionierte restic-Job `n8n-restic-backup` auf das NAS-Volume (Datenbank per `VACUUM INTO`, dazu `config` mit dem Credential-Schlüssel, `whatsapp-session`, `nodes` und `ssh`). Einrichtung, Test und Wiederherstellung stehen in [00002_NasBackup](../../../00000_Hardware/00002_NasBackup.md#restic-für-n8n-im-cluster). Der Credential-Schlüssel in `config` und das restic-Passwort sind die beiden Dinge, ohne die eine Wiederherstellung nicht funktioniert.

---

## Konfiguration (values.yaml)

| Key | Bedeutung | Default |
|---|---|---|
| `env.N8N_HOST` | Hostname für interne Links und Webhooks | `n8n.prod.homeserver` |
| `env.WEBHOOK_URL` | Basis-URL für Webhook-Endpunkte | `https://n8n.prod.homeserver/` |
| `env.N8N_EDITOR_BASE_URL` | Basis-URL der Oberfläche | `https://n8n.prod.homeserver` |
| `env.N8N_PROTOCOL` | Protokoll des Pod-Listeners, TLS endet an Traefik | `http` |
| `env.N8N_SECURE_COOKIE` | Session-Cookie mit `Secure`-Flag | `true` |
| `persistence.size` | Datenspeicher (Workflows + SQLite) | `5Gi` |
| `env.NODE_FUNCTION_ALLOW_BUILTIN` | Node.js-Builtins für Code-Nodes (WhatsApp-Sendeprozess, MDM-Workflows: `crypto`, `tls`) | `child_process,crypto,tls` |
| `env.N8N_RESTRICT_FILE_ACCESS_TO` | Ordner, die die Nodes zum Lesen und Schreiben von Dateien betreten dürfen | `/data/xibosignage-inbox;/data/xibosignage-display;/data/instagram-bilder` |
| `instagram.enabled` | Ablage der Instagram-Bilder (`emptyDir`) und öffentlicher Ingress `instagram-bilder-prod.pkr-lab.de` für den Bild-Abruf durch Meta | `true` |
| `xibosignage.enabled` | xibosignage-Inbox/Display-NFS-Mounts aktivieren | `true` |
| `resticBackup.enabled` | verschlüsselter restic-Backup-Job (`n8n-restic-backup`), braucht `resticBackup.encryptedPassword` aus `scripts/seal-restic-password.sh n8n` | `false` |
| `resticBackup.schedule` | Zeitplan des Backup-Jobs (Zeitzone `resticBackup.timezone`) | `20 2 * * *` |
| `resticBackup.activeDeadlineSeconds` | Höchstlaufzeit des Backup-Jobs in Sekunden | `3600` |
| `resticBackup.keepDaily` / `keepWeekly` / `keepMonthly` | Aufbewahrung der Snapshots | `7` / `4` / `6` |

---

## Sicherheit

- **Formulare:** Jeder Form-Trigger verlangt Basic-Auth mit der Credential `MDM Formulare`. Einzige Ausnahme ist `isc-nummer-vergeben` mit `DLRG Formulare`, diese Credential wird an keinem anderen Node verwendet.
- **Anmeldung:** läuft über die eingebaute Benutzerverwaltung von n8n (Owner-Konto). Die Variable `N8N_BASIC_AUTH_ACTIVE` gibt es seit n8n 1.0 nicht mehr und steht nicht in `values.yaml`.
- **Codeausführung:** `NODE_FUNCTION_ALLOW_BUILTIN=child_process,crypto,tls` und `NODES_EXCLUDE: "[]"` sind bewusst gesetzt (WhatsApp-Sendeprozess, Aufräumjobs von Xibo und Instagram, Aufruf des Ollama-PCs im KI-Lauf). Wer in n8n Workflows bearbeiten darf, führt damit Befehle im Pod aus und erreicht die NFS-Mounts, die Credentials und das ServiceAccount-Token. Deshalb: starkes Passwort und 2FA für das Owner-Konto, keine weiteren Konten ohne Bedarf. Hintergrund: [09004_HelmChartsTech](../../../09000_Hintergruende/09004_HelmChartsTech.md#n8n).
- **Cookie:** `Secure`, die Oberfläche ist nur über HTTPS nutzbar.
- **Webhooks:** siehe [Webhook-Authentifizierung](#webhook-authentifizierung).

---

## Interne CA

Node.js vertraut nur seinem eingebauten Root-Store. Ohne weitere Konfiguration lehnt n8n deshalb HTTPS-Ziele mit Zertifikat der Homeserver-Root-CA ab (`UNABLE_TO_VERIFY_LEAF_SIGNATURE`), zum Beispiel `https://zammad.tech.homeserver`. Der Chart legt die Root-CA als ConfigMap `n8n-ca` an (Kopie von `pki/homeserver-root-ca.pem` in `argocd/apps/tech/n8n/files/`), mountet sie unter `/etc/ssl/homeserver-ca` und setzt `NODE_EXTRA_CA_CERTS=/etc/ssl/homeserver-ca/homeserver-root-ca.pem`.

- Credentials und HTTP-Nodes, die interne `*.homeserver`-Hosts per HTTPS aufrufen, brauchen keine Option „Ignore SSL Issues“.
- Die Zammad-Credential `Zammad EDV-Kretzer` zeigt auf `https://zammad.tech.homeserver`. Mit `http://` antwortet der TECH-Traefik mit `308`, und der Zammad-Node meldet `Permanent Redirect` (Nightly-Worker-Update, 2026-11-03).
- Cluster-interne Service-Aufrufe (`http://ntfy.ntfy.svc.cluster.local`, NanoMDM, Relay) bleiben HTTP, dort gibt es kein TLS und keinen Redirect.
- Bei einem Tausch der Root-CA die Kopie in `files/` mit aktualisieren, siehe [06004_InternalTls](../../../06000_Sicherheit/06004_InternalTls.md#neuen-host-hinzufügen--zertifikat-erneuern). Eine Änderung der ConfigMap startet den Pod nicht von selbst neu, `kubectl -n n8n rollout restart deploy/n8n` nötig.

---

## Infotafel: Herunterfahren

`argocd/apps/tech/n8n/workflows/infotafel-herunterfahren.json` fährt die Infotafel (Raspberry Pi, Tailscale-IP `100.105.105.92`) jeden Donnerstag um 19:15 Uhr (Europe/Berlin) per SSH herunter.

| | |
|---|---|
| Auslöser | Zeitplan `15 19 * * 4` |
| Ablauf | SSH-Node mit dem Credential `SSH Infotafel (Herunterfahren)` (Benutzer `pela`, eigener Key) führt `sudo /usr/bin/systemctl poweroff` aus. Ergebnis und Fehler gehen per ntfy an `Home-Lab-System` |
| Voraussetzung auf dem Pi | Ansible-Rolle [infotafel_poweroff](../../../../capulus-ansible/00000_Hardware/00200_Kiosks/00201_InfotafelKiosk/00002_RolleInfotafelPoweroff.md): Der Public Key ist per forced command auf diesen einen Befehl beschränkt, dazu eine sudoers-Freigabe |
| Netz | Der n8n-Pod muss `100.105.105.92:22` über den Tailscale-Knoten `homeserver` erreichen. Ist die Infotafel aus oder offline, kommt eine ntfy-Fehlermeldung |
| Wiederstart | Der Pi startet nur nach Stromtrennung oder per Zeitschaltuhr |
