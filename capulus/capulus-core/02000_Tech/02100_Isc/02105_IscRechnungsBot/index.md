# ISC-Rechnungs-Bot — Rechnung, Zahlungserinnerung und Mahnung im ISC-Seminar (RPA)

Eigenständiger Dienst, der im DLRG-ISC (`https://dlrg.net`, App „Seminar“) für freigegebene Seminare Rechnungen auslöst, Zahlungserinnerungen und Mahnungen verschickt. Er steuert einen headless Chromium über Playwright und nutzt Login, Session, Helfer, Logger und Fehlerklassen des [ISC-News-Bots](../02104_IscNewsBot/index.md) per Import. n8n ist nur Auftraggeber: n8n ruft den Dienst täglich per HTTP auf, im n8n-Pod läuft kein Browser.

> **Cluster:** TECH · Ordner `argocd/apps/tech/isc-rechnungs-bot/` · kein Ingress, nur cluster-intern unter `http://isc-rechnungs-bot.isc-rechnungs-bot.svc.cluster.local:8080`. `kubectl`-Befehle in diesem Doc gelten für den TECH-Cluster ([Zugriff je Cluster](../../../../capulus-ansible/04000_Betriebssystem/04002_Overview.md#kubectl-zugriff-je-cluster)).

> **Achtung:** Mit dem Status „Bestätigt durch Verwalter“ verschickt das ISC echte Rechnungen per Mail. Der Bot ist deshalb standardmäßig im Dry-Run und auf freigegebene Seminare beschränkt ([Schutzmechanismen](#schutzmechanismen)).

---

## Architektur

```
n8n (Namespace n8n)                              Namespace isc-rechnungs-bot
 ├─ Zeitplan täglich 07:30 / manuell             ┌──────────────────────────────┐
 └─ Workflow „ISC-Rechnungen: …“                 │ isc-rechnungs-bot            │
      │  POST /lauf  (Bearer-Token)  ──────────▶ │ Node.js + Playwright         │
      │  NetworkPolicy: Ingress nur aus n8n      │ headless Chromium (uid 1000) │
      ▼                                          └──────────────┬───────────────┘
   ntfy-Meldung (Aktionen / Fehler)                             │ HTTPS 443 (Egress)
                                                                ▼
                                                        dlrg.net (ISC, App „Seminar“)
```

Der Dienst hat keinen eigenen Zugang von außen. Die NetworkPolicy erlaubt Eingang nur aus dem Namespace `n8n`, Ausgang nur zu DNS und TCP 443 außerhalb der privaten Netze. Gleiche Bauart wie [ISC-News-Bot](../02104_IscNewsBot/index.md): ein Pod, ein Lauf zugleich (Mutex), frischer Browser je Lauf.

---

## Fachregeln

Der Bot arbeitet je Teilnehmer und liest vor jeder Aktion den aktuellen Stand im ISC. Er führt keine eigene Merkliste.

**Auswahl:** Nur Teilnehmende mit Rolle „Teilnehmender“ und Status „aktiv“. Warteliste, Absagen, Gäste, Leiter und alle anderen Rollen und Status werden nie angefasst.

| Stand im ISC | Aktion | Status im ISC |
|---|---|---|
| Spalte „Verwalter“ = nein, „Rechnung“ = nein | Zahlungsziel des Seminars setzen, Rechnung anlegen, bestätigen | `5` Bestätigt durch Verwalter |
| „Verwalter“ = nein, „Rechnung“ = ja | nur bestätigen. Bei Nachrückern mit späterer Fälligkeit nur Hinweis (`manuell`) | `5` Bestätigt durch Verwalter |
| „Verwalter“ = ja, unbezahlt, Fälligkeit plus `ERINNERUNG_NACH_TAGEN` erreicht, keine Zahlungserinnerung in der Historie | Zahlungserinnerung | `25` Zahlungserinnerung, mit E-Mail |
| „Verwalter“ = ja, unbezahlt, genau eine Zahlungserinnerung, `MAHNFRIST_TAGE` danach | Mahnung | `25` Zahlungserinnerung (zweites Mal), mit E-Mail |
| „Verwalter“ = ja, „Rechnung“ = nein | nichts, Hinweis `manuell` | — |
| bezahlt (Spalte oder Rechnungsstatus) | nichts | — |
| zwei Zahlungserinnerungen in der Historie | nichts | — |

Die Bestätigung löst im ISC über die Autoaktion `Rechnung_Versenden` den Rechnungsversand aus. Eine eigene Statusstufe „Mahnung“ gibt es im ISC nicht. Die Mahnung ist deshalb eine zweite Zahlungserinnerung, die Historie des Teilnehmers (Reiter Status) zählt sie.

### Zahlungsziel und Nachrücker

Das Zahlungsziel (`fin_zahlungsziel`, Seminar → Details → „Werte für Rechnungen und Buchhaltung“) gilt für das ganze Seminar und wirkt beim Anlegen der Rechnung. „Sofortige Zahlung“ heißt daher: Zahlungsziel 0 Tage.

| Fall | Zahlungsziel beim Anlegen der Rechnung |
|---|---|
| Bestätigung nach dem Meldeschluss (Nachrücker, Jetzt > Meldeschluss) | 0 Tage |
| Bestätigung vor dem Meldeschluss, `FAELLIG_VOR_BEGINN_TAGE` gesetzt (Standard 1) | Tage von heute bis Beginn minus 1 Tag, mindestens 0 |
| `FAELLIG_VOR_BEGINN_TAGE=aus` | Wert des Seminars bleibt |

Der Bot setzt das Zahlungsziel **vor** dem Anlegen der Rechnung und stellt am Ende des Laufs den alten Wert wieder her. Ein Nachrücker, dessen Rechnung schon besteht und später als heute fällig ist, bekommt keine Bestätigung. Die Fälligkeit lässt sich nachträglich nicht mehr verkürzen, der Bot meldet `manuell` und überlässt es dem Menschen.

Zeitliche Abfolge je Teilnehmer: Zahlungsziel setzen → Rechnung anlegen → Status setzen → (am Laufende) Zahlungsziel zurücksetzen.

---

## Schutzmechanismen

| Schutz | Wirkung |
|---|---|
| Allowlist `SEMINAR_IDS` | Hart in der Konfiguration, Standard `388524` (Testseminar). Jede andere Seminar-ID wird bei der Validierung und in jeder ISC-Funktion abgelehnt (`SEMINAR_NOT_ALLOWED`, HTTP 403). Schreibfunktionen prüfen zusätzlich die URL der geöffneten Seite |
| Dry-Run als Standard | `dryRun` ist ohne Angabe `true`. Der Dry-Run liest alles und zeigt den Plan (Teilnehmer, alter Status, neuer Status, Zahlungsziel, Aktion), schreibt aber nichts |
| Zweiter Schalter | Echtes Schreiben braucht `dryRun: false` **und** `SCHREIBEN_ERLAUBT=true`. Sonst `VALIDATION_FAILED` |
| Neu lesen vor jeder Aktion | Ändert sich der Stand eines Teilnehmers seit der Planung, wird er übersprungen (`STATE_CHANGED`, Ergebnis `uebersprungen`) |
| Nachprüfung | Nach jedem Schritt liest der Bot nach (Zahlungsziel, Rechnungsnummer, Status in Liste oder Historie). Sonst `SAVE_UNCONFIRMED` für diesen Teilnehmer |
| Fehler isolieren | Ein Fehler bei einem Teilnehmer bricht den Lauf für die anderen nicht ab. Das Zahlungsziel wird auch dann zurückgesetzt |
| Kein Stichtag beim Schreiben | `stichtag` (Testdatum) ist nur im Dry-Run erlaubt |

Jede Aktion steht als JSON-Zeile im Log (Zeit, Seminar, Anmeldenummer, Aktion, Ergebnis). Teilnehmernamen stehen nur in der Antwort, nicht im Log. Zugangsdaten und Token loggt der Dienst nie.

---

## Ablauf eines Laufs

| Schritt | Was passiert | Bei Fehler |
|---|---|---|
| 1. Login | wie [ISC-News-Bot](../02104_IscNewsBot/index.md#ablauf-eines-laufs) | `LOGIN_FAILED`, `LOGIN_UNEXPECTED` |
| 2. Gliederung | Ziel-EDV `1002011` einstellen | `WRONG_GLIEDERUNG` |
| 3. Liste | Teilnehmerliste des Seminars lesen (wartet auf echte Zeilen, lädt die Seite einmal neu, bevor eine leere Liste gilt), Meldeschluss, Beginn und Zahlungsziel aus der Seite | `FORM_CHANGED` (Spalten nicht erkannt, Liste unvollständig) |
| 4. Details | je Teilnehmer, der Details braucht: Teilnehmerseite öffnen (Rechnungsnummern, Statushistorie) | Fehler nur für diesen Teilnehmer |
| 5. Rechnungsliste | `Seminar → Finanzen` mit Jahr (Jahr des Beginns) und Seminar filtern, warten bis sich die Liste gegenüber dem Stand vor dem Filtern geändert hat und stabil ist, Fälligkeit und Status lesen | `FORM_CHANGED` (Liste ändert sich nicht oder ist unvollständig) |
| 6. Plan | je Teilnehmer entscheiden (reine Logik, Tabelle oben) | — |
| 7. Ausführen | nur ohne Dry-Run: Zahlungsziel, Rechnung, Status | je Teilnehmer `SAVE_UNCONFIRMED` oder `STATE_CHANGED` |
| 8. Aufräumen | Zahlungsziel zurücksetzen, abmelden, Browser schließen | `zahlungszielZurueckgesetzt: false` in der Antwort |

Das Gesamt-Timeout beträgt `LAUF_TIMEOUT_MS` (Standard 30 Minuten). Ein Lauf braucht je Teilnehmer mehrere Seitenaufrufe, das ISC lädt langsam (mehrere Sekunden je Seite), ein Lauf mit zwei Teilnehmern dauerte im Dry-Run rund 30 Sekunden.

---

## API-Referenz

Alle Endpunkte außer `/healthz` und `/readyz` verlangen `Authorization: Bearer <API_TOKEN>`.

| Methode und Pfad | Zweck |
|---|---|
| `POST /lauf` | Lauf für ein Seminar (Body siehe unten) |
| `GET /healthz` | Lebenszeichen, ohne Browser, ohne Token |
| `GET /readyz` | Browser vorhanden? Ohne Token |

### Request `POST /lauf`

```json
{ "seminarId": 388524, "dryRun": true }
```

| Feld | Pflicht | Regeln |
|---|---|---|
| `seminarId` | ja | positive ganze Zahl, muss in `SEMINAR_IDS` stehen |
| `dryRun` | nein, Standard `true` | `false` schreibt, nur mit `SCHREIBEN_ERLAUBT=true` |
| `stichtag` | nein | `JJJJ-MM-TT` oder `JJJJ-MM-TTThh:mm`, ersetzt „jetzt“, nur im Dry-Run |

Unbekannte Felder führen zu `400`. Body-Limit 16 KB, `Content-Type: application/json`.

### Antwort

```json
{
  "ok": true,
  "dryRun": true,
  "seminarId": "388524",
  "stichtag": "29.11.2026 18:19",
  "meldeschlussVorbei": true,
  "zahlungszielSeminar": 14,
  "zaehler": { "geplant": 1, "ausgefuehrt": 0, "uebersprungen": 1, "manuell": 0, "fehler": 0 },
  "aktionen": [
    {
      "anmNr": "4300001",
      "teilnehmer": "Nachname, Vorname",
      "aktion": "rechnung_und_bestaetigung",
      "ergebnis": "geplant",
      "alterStatus": "aktiv, offen, Rechnung nein, unbezahlt",
      "neuerStatus": "Bestätigt durch Verwalter",
      "zahlungsziel": 0,
      "nachruecker": true,
      "grund": "nach dem Meldeschluss bestätigt, sofortige Zahlung"
    }
  ],
  "durationMs": 29745
}
```

`aktion`: `rechnung_und_bestaetigung`, `bestaetigung`, `erinnerung`, `mahnung`, `keine`, `manuell`. `ergebnis`: `geplant` (Dry-Run), `ausgefuehrt`, `uebersprungen`, `manuell`, `fehler`.

| `errorCode` | HTTP | Bedeutung | Was tun |
|---|---|---|---|
| `VALIDATION_FAILED` | 400 | Eingabe ungültig oder Schreiben nicht freigeschaltet | Body prüfen, `SCHREIBEN_ERLAUBT` prüfen |
| `SEMINAR_NOT_ALLOWED` | 403 | Seminar nicht in `SEMINAR_IDS` | Seminar bewusst freischalten ([Seminar freischalten](#seminar-freischalten)) |
| `LOGIN_FAILED` | 502 | Anmeldung abgelehnt | Secret `ISC_USERNAME`/`ISC_PASSWORD` prüfen |
| `LOGIN_UNEXPECTED` | 502 | Weder Startseite noch Login-Formular | ISC im Browser ansehen (Wartung? Dialog? 2FA?) |
| `WRONG_GLIEDERUNG` | 502 | Gliederungswechsel nicht gelungen | Zugang auf die Gliederung prüfen |
| `FORM_CHANGED` | 502 | Erwartetes Element fehlt oder Liste unvollständig, oft ein ISC-Update | `step` ablesen, [Selektoren anpassen](#selektoren-anpassen-bei-isc-änderungen) |
| `SAVE_UNCONFIRMED` | je Teilnehmer in `aktionen` | Schritt nicht bestätigt (Zahlungsziel, Rechnung oder Status) | Teilnehmer im ISC prüfen, bevor erneut gestartet wird |
| `STATE_CHANGED` | je Teilnehmer, Ergebnis `uebersprungen` | Stand hat sich seit der Planung geändert | nächster Lauf plant neu |
| `TIMEOUT` | 504 | Gesamt-Timeout überschritten | Teilnehmerzahl, ISC-Antwortzeit prüfen |
| `BUSY` | 429 | Ein anderer Lauf ist aktiv | später erneut senden |
| `INTERNAL` | 500 | Unerwarteter Fehler | Logs ansehen |

---

## Welche ISC-Stellen der Bot nutzt

| Zweck | Stelle im ISC |
|---|---|
| Teilnehmerliste | `/apps/seminar?page=planung&id=<ID>&sub=lehrgangTabTeilnehmer`, Tabelle `#seminarTeilnehmerEventsTable`. Die Zeilen kommen erst etwa 1,5 Sekunden nach dem Laden per Ajax, bis dahin steht dort ein Platzhalter `no-records-found` |
| Spalten | Rolle, Status, Bestätigt Tn, Rechnung, Verwalter, Bezahlt. Der Bot ordnet sie über die Spaltenüberschrift zu, nicht über feste Positionen |
| Meldeschluss | `#LehrgangDetailsMeldeschlussDatum` und `#LehrgangDetailsMeldeschlussZeit` |
| Beginn | Kopfzeile „Datum:“ des Seminars |
| Zahlungsziel | `#fin_zahlungsziel`. Eine Änderung speichert das ISC sofort per Ajax (`page=restFinanzen`), der Bot wartet auf die Antwort und liest den Wert zur Kontrolle neu |
| Rechnung anlegen | Teilnehmerseite → Reiter Finanzen → Formular `#teilnehmerRechnungAnlegen`, Button „Rechnung anlegen“. Die Gebühr ist vorbelegt, `#statusBdV` bleibt aus, den Status setzt der Bot getrennt |
| Status setzen | Teilnehmerliste → Teilnehmer ankreuzen → „Teilnehmeraktionen“ → „Status setzen“ (`#SeminarModalTnChangeStatus`), Auswahl `#teilnehmerStatusWechselNeuerStatus`, E-Mail Ja/Nein, „Status ändern/E-Mail senden“. Statuswechsel gehen nur über diesen Dialog |
| Status-IDs | `5` Bestätigt durch Verwalter, `25` Zahlungserinnerung (weitere: `28` Rechnung versenden, `7` bezahlt, `11` nicht bezahlt) |
| Statushistorie | Teilnehmerseite, Tabelle im Reiter Status (Am, Status, durch, Notiz, Empfänger, Fehler) |
| Rechnungsliste | `/apps/seminar?page=finanzen`, Filter Jahr (`#jahr`) und Seminar (`#lehrgang_id`). Spalten Rech.Nr, Rechnungsdatum, Fällig, Empfänger, Betrag, Status. Das Seminarjahr ist das Jahr des Beginns |

Alle Selektoren und URLs stehen zentral in [`src/isc/selectors.ts`](https://github.com/pkr-lab/capulus-core/blob/main/argocd/apps/tech/isc-rechnungs-bot/src/isc/selectors.ts). Die Entscheidungslogik ohne Browser steht in [`src/domain.ts`](https://github.com/pkr-lab/capulus-core/blob/main/argocd/apps/tech/isc-rechnungs-bot/src/domain.ts).

---

## Konfiguration

Die Werte kommen aus der ConfigMap `isc-rechnungs-bot-config` (`values.yaml` → `config`). Zugangsdaten und Token liegen im SealedSecret.

| Variable | Default | Bedeutung |
|---|---|---|
| `ISC_BASE_URL` | `https://dlrg.net` | nur `https://` (außer für lokale Tests) |
| `GLIEDERUNG_EDV` | `1002011` | Ziel-Gliederung (Ortsgruppe Andernach e.V.) |
| `SEMINAR_IDS` | `388524` | Allowlist, kommagetrennt |
| `SCHREIBEN_ERLAUBT` | `false` | zweiter Schalter für echte Änderungen |
| `FAELLIG_VOR_BEGINN_TAGE` | `1` | Fälligkeit vor Seminarbeginn. `aus` lässt das Zahlungsziel des Seminars unverändert |
| `ERINNERUNG_NACH_TAGEN` | `1` | Tage nach der Fälligkeit bis zur Erinnerung |
| `MAHNFRIST_TAGE` | `14` | Tage nach der Erinnerung bis zur Mahnung |
| `STATUS_MAIL` | `true` | „E-Mail versenden“ beim Status „Bestätigt durch Verwalter“. Erinnerung und Mahnung senden immer |
| `LISTE_SETTLE_MS` | `4000` | Mindestwartezeit nach dem Filtern der Rechnungsliste |
| `STEP_TIMEOUT_MS` | `45000` | Timeout je Schritt |
| `LAUF_TIMEOUT_MS` | `1800000` | Gesamt-Timeout je Lauf |
| `LOCK_WAIT_MS` | `60000` | Wartezeit auf einen freien Lauf, danach `BUSY` |
| `MAX_BODY_BYTES` | `16384` | Body-Limit |
| `PORT` | `8080` | HTTP-Port im Pod |

---

## Secrets anlegen und versiegeln

Im Secret `isc-rechnungs-bot-secrets` stehen drei Schlüssel: `ISC_USERNAME`, `ISC_PASSWORD` und `API_TOKEN`. Der Zugang ist der RPA-Account des ISC, derselbe Benutzer wie bei den anderen ISC-Bots (eigener Account, kein Hauptaccount). Bis zum Versiegeln steht der Chart auf `replicaCount: 0` und `secrets.enabled: false`, es läuft kein Pod.

1. **Versiegeln.** Im Repo-Wurzelverzeichnis von `capulus-core`, mit Zugriff auf den TECH-Cluster:
   ```bash
   scripts/seal-isc-rechnungs-bot.sh
   ```
   Das Skript fragt `ISC_USERNAME` und `ISC_PASSWORD` ab (oder liest sie aus der Umgebung), erzeugt den `API_TOKEN` (oder nimmt einen vorhandenen aus der Umgebungsvariable `API_TOKEN`), versiegelt alles mit `kubeseal`, trägt die Werte in `values.yaml` ein und setzt `secrets.enabled: true` und `replicaCount: 1`. Der Token wird am Ende einmal ausgegeben.
2. **Token für n8n.** Denselben Token als Header-Auth-Credential `ISC-Rechnungs-Bot API-Token` (Header `Authorization`, Wert `Bearer <API_TOKEN>`) in n8n hinterlegen und dem Node **Rechnungslauf** zuweisen.
3. **Register pflegen.** Die Einträge `isc-rechnungs-bot-isc-login` und `isc-rechnungs-bot-api-token` in [`ops/token-register.yaml`](https://github.com/pkr-lab/capulus-core/blob/main/ops/token-register.yaml) führen Rotationsdatum und Verantwortliche.
4. **Committen, mergen.** Erst der Merge rollt aus.

**Rotation des Tokens:**

1. Neues Credential in n8n anlegen. Die n8n-API kann Credentials nur anlegen und löschen, nicht ändern. Ein Löschen des alten Credentials bricht die Workflows, die daran hängen.
2. Token mit `kubeseal --raw` für `API_TOKEN` versiegeln und nur diese Zeile in `values.yaml` ersetzen.
3. Nach dem Merge den Pod prüfen (nächster Abschnitt) und die Nodes der Workflows auf das neue Credential umhängen. Ein aktiver Workflow muss danach neu veröffentlicht werden (n8n 2.x).
4. Erst nach einem erfolgreichen Lauf das alte Credential löschen.

**Gleichzeitigkeit beim Rollout:** Das SealedSecret ändert sich zusammen mit dem Deployment. Startet der neue Pod, bevor der Controller das Secret aktualisiert hat, liest er den alten Token aus seiner Umgebung (die Werte kommen bei Pod-Start). Dann antwortet der Dienst auf den neuen Token mit `401`, obwohl das Secret stimmt. Prüfen ohne den Wert zu zeigen:

```bash
pod=$(kubectl -n isc-rechnungs-bot get pod -o jsonpath='{.items[0].metadata.name}')
kubectl -n isc-rechnungs-bot exec "$pod" -- sh -c 'printf %s "$API_TOKEN" | sha256sum | cut -c1-16'
kubectl -n isc-rechnungs-bot get secret isc-rechnungs-bot-secrets -o jsonpath='{.data.API_TOKEN}' | base64 -d | sha256sum | cut -c1-16
```

Weichen die beiden Hashes ab: `kubectl -n isc-rechnungs-bot rollout restart deployment/isc-rechnungs-bot`.

---

## Deployment und Promotion

- **Deploy:** ArgoCD erkennt `argocd/apps/tech/isc-rechnungs-bot/` über den ApplicationSet `home-server-apps-tech` automatisch (Namespace `isc-rechnungs-bot`, AppProject `tech`). Die Registrierung steht in `capulus-ansible/roles/argocd/defaults/main.yml` (`argocd_workloads_apps`, `argocd_network_policy_refined_namespaces`). `projects.yaml` wird mit `make render-bootstrap CORE_DIR=<Pfad zu capulus-core>` erzeugt (der Parameter heißt `CORE_DIR`, nicht `DIR`).
- **AppProject kommt per Ansible:** Das AppProject `tech` wird von der Rolle `argocd` per `kubectl apply` gesetzt, nicht per GitOps. Ein Merge der gerenderten `projects.yaml` allein ändert den Cluster nicht. Fehlt der Namespace im Projekt, steht die Application auf `Sync Unknown` mit der Meldung `InvalidSpecError … do not match any of the allowed destinations in project 'tech'`. Abhilfe: `kubectl apply -f argocd/bootstrap/projects.yaml` oder die Rolle `argocd` laufen lassen. Vorher den PR in `capulus-ansible` mergen, sonst entfernt der nächste Ansible-Lauf den Namespace wieder.
- **Image:** `build-images.yml` baut bei Änderungen am Bot oder an `isc-news-bot/src` und `isc-news-bot/test` nach `ghcr.io/pkr-lab/isc-rechnungs-bot` und öffnet einen `image.tag`-PR. Bis dahin steht in `values.yaml` der Platzhalter `sha-0000000`, der Pod bleibt in `ImagePullBackOff`. Neue GHCR-Pakete sind zunächst privat. Die anderen ISC-Bots haben im Cluster kein `ghcr-pull`-Secret, ihre Pakete sind öffentlich. Beim neuen Paket nach dem ersten Build die Sichtbarkeit auf öffentlich stellen.
- **Netzwerk-Stufe:** `make argocd` setzt das `security-tier`-Label und die Tier-Policy nach dem ersten Sync.
- **Promotion:** keine. Der Dienst gibt es nur in TECH. Ein Lauf in ENTW würde mit echten Zugangsdaten gegen das echte ISC laufen. Tests laufen in TECH mit `dryRun`.

Prüfen nach dem Sync:
```bash
kubectl -n isc-rechnungs-bot get pods,networkpolicy
kubectl -n isc-rechnungs-bot logs deploy/isc-rechnungs-bot --tail=50
kubectl -n isc-rechnungs-bot port-forward svc/isc-rechnungs-bot 8080:8080 &
curl -s http://127.0.0.1:8080/readyz
```

---

## n8n-Workflow

Der Workflow `ISC-Rechnungen: Zahlung, Erinnerung und Mahnung` liegt unter [`argocd/apps/tech/n8n/workflows/isc-rechnungs-bot-lauf.json`](https://github.com/pkr-lab/capulus-core/blob/main/argocd/apps/tech/n8n/workflows/isc-rechnungs-bot-lauf.json).

- **Auslöser:** täglich 07:30 und manuell („Manuell starten“).
- **Konfiguration** (Node `Konfiguration`): `seminarIds` (Standard `['388524']`), `dryRun` (Standard `true`, nur ein ausdrückliches `false` schreibt), `ntfyTopic` (`isc-rechnungen`), `iscRechnungsBotUrl`.
- **Ablauf:** je Seminar `POST /lauf` mit dem Header-Auth-Credential, Auswertung, bei Aktionen oder Fehlern eine ntfy-Meldung über den Workflow „Publish: Benachrichtigung“. Bei Fehlern geht zusätzlich die Mail raus, die mit `teamsChat` = `seminare` in den Teams-Chat ISC Seminarverwaltung geht ([Teams-Chats](../../02700_Automatisierung/02701_N8n/index.md#teams-chats)). Meldungen ohne Fehler bleiben ohne Mail. Fehler gehen zusätzlich an den globalen Fehler-Workflow. Ohne Aktionen im Lauf kommt keine Meldung.
- **Einrichten:** Workflow importieren, Credential `ISC-Rechnungs-Bot API-Token` dem Node **Rechnungslauf** zuweisen, veröffentlichen. In der Repo-Datei steht ein Platzhalter für die Credential-ID.
- **ntfy-Thema:** ntfy läuft mit `auth-default-access: deny-all`. Das Thema `isc-rechnungen` braucht Schreibrecht für `ntfy-publisher` und Leserecht für die Abonnenten, sonst kommen keine Meldungen an.
- **Scharf stellen:** erst wenn der Dry-Run über mehrere Tage sauber war. Dann `schreibenErlaubt: "true"` in der `values.yaml` des Charts und `dryRun: false` im Node `Konfiguration`. Beides ist nötig.

Weitere Beispiele und die n8n-Grundlagen: [02012_N8n](../../02700_Automatisierung/02701_N8n/index.md#beispiel-workflow-isc-rechnungen).

---

## Seminar freischalten

1. Seminar-ID in `values.yaml` unter `config.seminarIds` ergänzen (kommagetrennt, z. B. `"388524,123456"`) und in n8n im Node `Konfiguration` unter `seminarIds` eintragen.
2. Zuerst im Dry-Run prüfen, ob der Plan stimmt (Zahlungsziel, Nachrücker, Teilnehmerauswahl).
3. Erst dann scharf stellen. Mit dem Status „Bestätigt durch Verwalter“ gehen echte Rechnungen raus.

---

## Dry-Run und Testlauf

Lokal, mit eigenen Zugangsdaten aus der Umgebung (nie in Dateien im Repo):

```bash
cd argocd/apps/tech/isc-rechnungs-bot
npm ci
npx playwright install chromium
read -rp "ISC-Benutzer: " ISC_USERNAME && read -rsp "ISC-Passwort: " ISC_PASSWORD && export ISC_USERNAME ISC_PASSWORD
npm run lauf -- --seminar 388524
npm run lauf -- --seminar 388524 --stichtag 2026-12-09
SCHREIBEN_ERLAUBT=true npm run lauf -- --seminar 388524 --ausfuehren
```

`--stichtag` simuliert ein anderes Datum, um Erinnerung und Mahnung im Dry-Run zu sehen. Der letzte Befehl schreibt wirklich.

Im Cluster per Port-Forward:

```bash
kubectl -n isc-rechnungs-bot port-forward svc/isc-rechnungs-bot 8080:8080 &
curl -s -X POST http://127.0.0.1:8080/lauf -H "Authorization: Bearer <API_TOKEN>" -H 'Content-Type: application/json' -d '{"seminarId":388524,"dryRun":true}'
```

---

## Selektoren anpassen bei ISC-Änderungen

Wenn das ISC die Oberfläche ändert, meldet der Dienst `FORM_CHANGED` oder `LOGIN_UNEXPECTED`.

1. `step` in der Antwort oder im Log prüfen.
2. Betroffenen Selektor in `src/isc/selectors.ts` anpassen. Die Logik liegt in `src/isc/lesen.ts` und `src/isc/schreiben.ts`.
3. Mock `test/fixtures/mock-isc.ts` angleichen und `npm test` laufen lassen. Der Mock lädt die Teilnehmerliste wie das ISC verzögert.
4. Vor dem Merge einen Dry-Run gegen das echte ISC machen.

```bash
cd argocd/apps/tech/isc-rechnungs-bot
npm ci
npx playwright install chromium
npm test
```

`npm test` führt Typecheck, Unit-Tests und Mock-Tests aus (kein Zugriff auf das echte ISC). Der Bot kompiliert die Quellen des News-Bots mit, die CI baut ihn deshalb auch ohne `node_modules` im Ordner des News-Bots, siehe [09004_HelmChartsTech](../../../09000_Hintergruende/09004_HelmChartsTech.md#isc-rechnungs-bot).

---

## Troubleshooting

| Symptom | Ursache und Lösung |
|---|---|
| Application `Sync Unknown`, `InvalidSpecError` | Namespace fehlt im AppProject `tech`, siehe [Deployment](#deployment-und-promotion) |
| Pod in `ImagePullBackOff` | Image-Tag noch `sha-0000000` oder GHCR-Paket privat |
| Pod in `CreateContainerConfigError` | SealedSecret nicht versiegelt oder nicht entschlüsselbar |
| n8n bekommt `401` nach Token-Wechsel | Pod hat den alten Token in der Umgebung, siehe [Gleichzeitigkeit beim Rollout](#secrets-anlegen-und-versiegeln) |
| Lauf meldet 0 Teilnehmer, obwohl welche da sind | Das ISC hat die Liste nicht rechtzeitig geliefert (Platzhalter `no-records-found`). Der Bot lädt die Seite einmal neu und akzeptiert erst eine zweite leere Antwort als leer. Bei einem Image ohne diese Korrektur (vor 2026-11-29) neu bauen. Tritt es weiter auf, im ISC prüfen, ob der Account das Seminar sehen darf |
| Alle Teilnehmer `manuell` mit „Rechnung des Teilnehmers nicht in der Rechnungsliste gefunden“ | Der Bot hat die Liste vor dem Filtern gelesen (das ISC zeigt nach dem Filtern kurz noch fremde Seminare) oder der Account sieht die Finanzübersicht nicht. Aktuelle Stände warten auf die geänderte Liste. Beim ISC-Account prüfen, ob unter Seminar → Finanzen die Rechnungen des Seminars erscheinen |
| `SEMINAR_NOT_ALLOWED` | Seminar nicht in `SEMINAR_IDS`, siehe [Seminar freischalten](#seminar-freischalten) |
| `VALIDATION_FAILED` „Schreiben ist nicht freigeschaltet“ | `SCHREIBEN_ERLAUBT` steht auf `false` |
| Teilnehmer `manuell`: Rechnung existiert schon mit späterer Fälligkeit | Nachrücker kann nicht mehr sofort zahlen. Rechnung im ISC von Hand anpassen oder neu anlegen |
| `zahlungszielZurueckgesetzt: false` | Das Zahlungsziel des Seminars steht noch auf dem Laufwert. Im ISC (Details → Werte für Rechnungen und Buchhaltung) auf den ursprünglichen Wert setzen |
| `SAVE_UNCONFIRMED` bei „rechnung-anlegen“ | Teilnehmer im ISC prüfen (Reiter Finanzen), bevor erneut gestartet wird, sonst entsteht eine doppelte Rechnung |
| Keine ntfy-Meldung | ACL für das Thema `isc-rechnungen` fehlt oder der Lauf hatte keine Aktion |
| Rechnungsstatus bleibt „offen“ | Normal. Das ISC setzt ihn bei der Bestätigung nicht auf „versandt“. Der Bot prüft nur auf „bezahlt“ |

---

## Teststand

- **Mock-Tests:** 27 Unit-Tests (Entscheidungslogik, Datum, Parser, Konfiguration, Allowlist, Validierung) und 11 Browser-Tests gegen einen Mock-ISC (Dry-Run, echter Lauf, Doppellauf, Erinnerung und Mahnung, Fehlerisolierung, Allowlist, Login-Fehler, langsame Rechnungsliste, Teilnehmerliste, die erst nach dem Neuladen kommt). Der Mock lädt die Teilnehmerliste verzögert und zeigt vor dem Filtern fremde Rechnungen wie das ISC.
- **Echtes ISC (Testseminar 388524, 29.11.2026):** Dry-Run und ein echter Lauf mit einem Nachrücker: Zahlungsziel 0 gesetzt, Rechnung angelegt (Fälligkeit am selben Tag), Status „Bestätigt durch Verwalter“ gesetzt, Zahlungsziel zurück auf 14, Bestätigungs-Mail im Verlauf des Teilnehmers. Beide Läufe liefen mit einem persönlichen ISC-Account, nicht mit dem RPA-Account.
- **Echtes ISC mit dem RPA-Account (2026-11-29, nur Dry-Run):** Der Account sieht Seminar, Teilnehmerliste, Rechnungsliste, „Status setzen“ und „Gebühren/Rechnungen zuordnen“. Der Dry-Run liest beide Teilnehmer samt Fälligkeit der Rechnungen und plant mit `--stichtag` eine Zahlungserinnerung. Ob der Account auch schreiben darf (Rechnung anlegen, Status setzen), ist nicht erprobt.
- **Container:** Das Image baut, startet mit schreibgeschütztem Dateisystem (uid 1000), `/healthz` und `/readyz` antworten, Allowlist und Schreibschalter greifen.
- **Noch nicht im echten ISC erprobt:** Erinnerung, Mahnung, der Pfad vor dem Meldeschluss und ein Lauf aus dem Cluster über n8n.

---

## Risiken

- **Echte Rechnungen und Mails.** Der Status „Bestätigt durch Verwalter“ verschickt Rechnungen. Deshalb Dry-Run als Standard, Allowlist und zweiter Schalter.
- **Zahlungsziel gilt seminarweit.** Während eines Laufs steht es vorübergehend auf einem anderen Wert. Legt in dieser Zeit jemand von Hand eine Rechnung an, bekommt sie denselben Wert. Läufe daher nicht in Zeiten legen, in denen Menschen im Seminar Rechnungen anlegen.
- **Nutzungsbedingungen DLRG.** Wie beim [ISC-News-Bot](../02104_IscNewsBot/index.md#risiken): Automatisierung eines Web-Interfaces ohne offizielle API.
- **Eigener Account.** Der RPA-Account braucht Seminar-Rechte der OG Andernach, nicht mehr.
- **Fragilität.** Das ISC kann die Oberfläche ändern. Dann meldet der Dienst `FORM_CHANGED`, schreibt aber nichts Falsches.
- **Netzwerk.** Egress nur DNS und TCP 443 außerhalb der privaten Netze, nicht öffentlich erreichbar.
