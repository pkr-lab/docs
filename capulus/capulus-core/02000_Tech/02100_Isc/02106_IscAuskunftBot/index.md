# ISC-Auskunft-Bot — Anmeldestand zu Statusfragen nachschlagen (RPA, nur lesend)

Eigenständiger Dienst, der im DLRG-ISC (`https://dlrg.net`, App „Seminar“) nachschlägt, wie die Anmeldung einer Person steht: Status, Bestätigung, Rechnung, Zahlung und Voraussetzungen. n8n ruft ihn auf, wenn ein Ticket der Gruppe Ausbildung eine Statusfrage enthält, und hält das Ergebnis als interne Notiz im Ticket fest. Er nutzt Login, Logger und Fehlerklassen des [ISC-News-Bots](../02104_IscNewsBot/index.md) per Import und ist vom [Rechnungs-Bot](../02105_IscRechnungsBot/index.md) unabhängig.

> **Cluster:** TECH · Ordner `argocd/apps/tech/isc-auskunft-bot/` · kein Ingress, nur cluster-intern unter `http://isc-auskunft-bot.isc-auskunft-bot.svc.cluster.local:8080`.

---

## Ablauf

| Schritt | Wo | Was passiert |
|---|---|---|
| 1. Anstoß | Workflow „DLRG Zammad - Ticket“ | Nach dem Speichern des Shared Drafts, nur Gruppe Ausbildung, ohne auf das Ergebnis zu warten |
| 2. Erkennen | `cli.js auskunft` | Stichwortfilter, danach fragt Ollama, ob es eine Statusfrage ist und um welche Personen es geht |
| 3. Nachschlagen | `POST /auskunft` | Teilnehmerlisten nach dem Namen durchsuchen, bei Treffern die Teilnehmerseite lesen |
| 4. Notiz | Workflow „Zammad: ISC-Auskunft ergänzen“ | Interne Notiz: Gesucht, Gefunden, Fundstelle, Zeitpunkt |
| 5. Entwurf (abschaltbar) | derselbe Workflow | Ollama schreibt die Antwort mit dem Stand neu, ein fester Statusabschnitt wird angehängt |

Der bisherige Ticket-Ablauf läuft unabhängig davon weiter. Schlägt die Auskunft fehl, bleibt der Entwurf unverändert.

---

## API

`POST /auskunft` mit `Authorization: Bearer <API_TOKEN>`:

```json
{ "email": "absender@example.org", "personen": [{ "vorname": "Vorname", "nachname": "Nachname" }] }
```

Antwort: `treffer` je Anmeldung mit `sicherheit`, `seminarId`, `titel`, `beginn`, `status`, `bestaetigtTn`, `bestaetigtVerwalter`, `rechnung`, `bezahlt`, `voraussetzungen` (`text`, `erfuellt`), dazu `geprueft` und `unvollstaendig`. Bemerkungen zu Voraussetzungen und Kontaktdaten gibt der Dienst nicht zurück.

| `sicherheit` | Bedeutung | Wirkung |
|---|---|---|
| `email` | Name passt und die Absenderadresse ist bei der Person hinterlegt | Notiz, bei eingeschaltetem Schalter auch Entwurf |
| `name` | Nur der Name passt | Nur Notiz mit Warnung |

---

## Schutz gegen Änderungen

Das ISC löst viele Änderungen über einfache `GET`-Links aus (`action=saverechnungfromanmnr…`, `action=removerechnung…`). „Nur `GET` erlauben“ reicht deshalb nicht. Nach Login und Gliederungswechsel lässt der Browser auf `/apps` nur diese Aufrufe durch, alles andere bricht er ab (`src/nurlesen.ts`):

| `page` unter `/apps/seminar` | `action` |
|---|---|
| `planung` | keine |
| `restPlanungTeilnehmer` | keine |
| `restAdminUebersicht` | `seminarAdminList` |
| `restVoraussetzungen` | `offenetn` |
| `restNachweise` | `list` |

Ändert das ISC diese Aufrufe, schlägt die Abfrage fehl (`FORM_CHANGED` oder `TIMEOUT`), sie schreibt nichts.

---

## Grenzen

- Gesucht wird in Seminaren mit Beginn ab 30 Tagen zurück bis 400 Tage voraus, höchstens 60 (`RUECKBLICK_TAGE`, `HORIZONT_TAGE`, `MAX_SEMINARE`). Darüber hinaus steht `unvollstaendig`.
- Nachweise (hochgeladene Dateien) liest er nicht, nur die Liste der Voraussetzungen.
- Voraussetzungen ergeben sich aus zwei Abfragen: erfasste Nachweise mit „Erfüllt“ (`restNachweise`) und Voraussetzungen ohne Nachweis (`restVoraussetzungen`, Alternativen mit „oder“ verbunden).
- Kostenfreie Seminare haben keine Angaben zu Rechnung und Zahlung, die Notiz lässt sie dann weg.
- Ist die Teilnehmerseite nicht lesbar, bleibt der Treffer als Namenstreffer erhalten, mit „Voraussetzungen: nicht lesbar“. Den Grund nennt das Log des Pods.
- Ein Elternteil, dessen Adresse nicht bei dem Kind hinterlegt ist, ergibt nur einen Namenstreffer.
- Der Dienst nutzt den RPA-Zugang des ISC. Ob gleichzeitige Läufe anderer Bots die Sitzung stören, ist noch nicht geprüft.

---

## Inbetriebnahme

| Nr. | Schritt |
|---|---|
| 1 | PR in `capulus-ansible` (Namespace `isc-auskunft-bot`) und PR in `capulus-core` mergen, dann die [Projektdatei anwenden](#projektdatei-anwenden) |
| 2 | Image abwarten: `build-images` setzt `image.tag` |
| 3 | [Secrets versiegeln](#secrets-anlegen-und-versiegeln) und mergen |
| 4 | In n8n das Header-Auth-Credential `ISC-Auskunft-Bot API-Token` anlegen |
| 5 | Workflow „Zammad: ISC-Auskunft ergänzen“ (liegt inaktiv in n8n): Credential am HTTP-Knoten wählen, aktivieren |
| 6 | Workflow „DLRG Zammad - Ticket“ aus dem Repo nach n8n übernehmen |
| 7 | Einige Tage nur die Notizen prüfen, dann im Knoten „Konfiguration“ `entwurfErgaenzen` auf `true` setzen |

Schritt 6 erst nach Schritt 1: `cli.js auskunft` muss im n8n-Pod vorhanden sein.

### Projektdatei anwenden

`argocd/bootstrap/projects.yaml` rollt nicht per GitOps aus. Bis die Datei im Hub angewendet ist, erlaubt das Projekt `tech` den Namespace nicht: Die Application steht auf `Unknown` und es startet kein Pod ([Hintergrund](../../../09000_Hintergruende/09003_ArgocdUndBootstrap.md)). Im Repo `capulus-core`, erst vergleichen, dann anwenden:

```bash
git fetch -q && git show origin/main:argocd/bootstrap/projects.yaml | kubectl --context default diff -f -
```

```bash
git show origin/main:argocd/bootstrap/projects.yaml | kubectl --context default apply -f -
```

### Secrets anlegen und versiegeln

```bash
scripts/seal-isc-auskunft-bot.sh
```

Das Skript fragt ISC-Benutzer und -Passwort ab, erzeugt das API-Token, setzt `secrets.enabled: true` und `replicaCount: 1` und gibt das Token für n8n aus.
