# ISC-Rechnungs-Bot — Rechnungen kommender ISC-Seminare melden oder anlegen (RPA)

Eigenständiger Dienst, der im DLRG-ISC (`https://dlrg.net`, App „Seminar“) ermittelt, für welche Teilnehmenden der kommenden Seminare eine Rechnung anzulegen wäre. Im Modus `dry` (Standard) **liest er nur**, im Modus `active` legt er die Rechnungen an und bestätigt die Teilnehmenden ([Schalter](#schalter-dry--active)). Erinnerungen und Mahnungen verschickt er in keinem Modus. Er steuert einen headless Chromium über Playwright und nutzt Login, Session, Helfer, Logger und Fehlerklassen des [ISC-News-Bots](../02104_IscNewsBot/index.md) per Import. n8n ruft ihn täglich auf und meldet das Ergebnis in den Teams-Chat Seminarverwaltung.

> **Cluster:** TECH · Ordner `argocd/apps/tech/isc-rechnungs-bot/` · kein Ingress, nur cluster-intern unter `http://isc-rechnungs-bot.isc-rechnungs-bot.svc.cluster.local:8080`. `kubectl`-Befehle in diesem Doc gelten für den TECH-Cluster ([Zugriff je Cluster](../../../../capulus-ansible/04000_Betriebssystem/04002_Overview.md#kubectl-zugriff-je-cluster)).

---

## Architektur

```
n8n (Namespace n8n)                              Namespace isc-rechnungs-bot
 ├─ Zeitplan täglich 07:30 / manuell             ┌──────────────────────────────┐
 └─ Workflow „ISC-Rechnungen: …“                 │ isc-rechnungs-bot            │
      │  POST /lauf  (Bearer-Token)  ──────────▶ │ Node.js + Playwright         │
      │  NetworkPolicy: Ingress nur aus n8n      │ headless Chromium (uid 1000) │
      ▼                                          └──────────────┬───────────────┘
   Teams-Chat Seminarverwaltung (Publish)                       │ HTTPS 443 (Egress)
                                                                ▼
                                                        dlrg.net (ISC, App „Seminar“)
```

Die NetworkPolicy erlaubt Eingang nur aus dem Namespace `n8n`, Ausgang nur zu DNS und TCP 443 außerhalb der privaten Netze. Ein Pod, ein Lauf zugleich (Mutex), frischer Browser je Lauf.

---

## Fachregeln

### Welche Seminare

Alle Seminare mit **Beginn von 14 Tagen zurück bis 400 Tage voraus** (`RUECKBLICK_TAGE`, `HORIZONT_TAGE`). Abgesagte, stornierte und gelöschte Seminare fallen weg. Geöffnet werden nur Seminare mit mindestens einer Anmeldung (ohne Warteliste), kostenfreie Seminare ergeben keine Aktion.

### Was er meldet

Nur Personen mit Status „aktiv“ und Rolle „Teilnehmender“, „Mitglied DLRG Andernach e. V.“ oder „Einsatzgruppen-/JET-/Riegenleitermitglied“. Die Namen müssen genau übereinstimmen (`src/domain.ts`); wird eine Rolle im ISC umbenannt, muss die Liste angepasst werden.

| Stand im ISC | Meldung |
|---|---|
| Verwalter = nein, Rechnung = nein, Gebühr zugeordnet | hätte Rechnung angelegt (mit Zahlungsziel) und bestätigt |
| Verwalter = nein, Rechnung = nein, keine Gebühr zugeordnet | hätte die [passende Gebühr](#gebühr-ohne-zuordnung) zugewiesen, Rechnung angelegt und bestätigt |
| Verwalter = nein, Rechnung = ja, vor dem Meldeschluss | hätte bestätigt |
| Verwalter = nein, Rechnung = ja, nach dem Meldeschluss | bitte prüfen (Fälligkeit) |
| Verwalter = ja, Rechnung = nein, unbezahlt, Gebühr zugeordnet | hätte nur die Rechnung angelegt. Der Status bleibt, **den Versand prüft ein Mensch** |
| Verwalter = ja, Rechnung = nein, unbezahlt, keine Gebühr zugeordnet | hätte die [passende Gebühr](#gebühr-ohne-zuordnung) zugewiesen und die Rechnung angelegt |
| sonst | nichts |

Da der Bot nichts ändert, erscheint ein offener Fall in jedem Lauf erneut, bis ihn jemand im ISC erledigt.

### Gebühr ohne Zuordnung

Eine im ISC schon zugeordnete Gebühr übernimmt der Bot immer. Ist keine zugeordnet:

1. **Das Seminar hat Gebührenregeln im ISC** (Zuweisung „Regel“ oder „jedem“, `src/regeln.ts`): Es gelten nur diese. Der Bot wertet „jedem“, „Rolle“ und „wenn keine Regel greift“ aus. Bei anderen Regelarten, ohne Treffer oder bei mehreren Treffern meldet er „bitte prüfen“. „Wenn keine Regel greift“ gilt unabhängig von der Prüfreihenfolge erst, wenn keine Rollenregel passt.
2. **Das Seminar weist nur von Hand zu:** Der Bot wählt nach der **bei der Person angegebenen Gliederung** (`src/gebuehr.ts`), auch wenn sie nicht bestätigt ist:

**Gebühren für Einsatzkräfte** sind alle mit `RL`, `EG`, `JET`, `Einsatz…` oder `Riegenleit…` im Namen, z. B. „Einsatzgruppen-/JET/Riegenleitermitglied“. Sie bekommt nur, wer die **OG Andernach** in der Person stehen hat.

| Person und Seminar | Ergebnis |
|---|---|
| OG Andernach, Einsatzseminar mit Gebühr für Einsatzkräfte | diese Gebühr |
| OG Andernach, Ausbildungsseminar mit Gebühr für Einsatzkräfte | bitte prüfen: **manuell anlegen**, weil die Gliederung die Funktion nicht zeigt |
| sonst: eine Gebühr nennt die OG der Person, z. B. „DLRG Mayen-Koblenz“ für Mayen (nicht für Koblenz) | diese Gebühr |
| sonst, auch ohne Gliederung | „Teilnahmegebühr“ |
| keine „Teilnahmegebühr“ vorhanden, Person nicht aus der OG Andernach oder ohne Gliederung | „Externe Teilnehmer*innen“ |
| auch das fehlt und keine Gliederung angegeben | „Nichtmitglieder“ |
| mehrere passende Gebühren oder keine eindeutige Teilnahmegebühr | bitte prüfen |

**Einsatzseminare** erkennt der Bot am Fachbereich, mit oder ohne Zusatz „(zentral)“: Boot, Einsatz, Erste-Hilfe, Fernerkundung, IuK, Katastrophenschutz, Medizin, Rettungshunde, Strömungsrettung, Tauchen, Wasserrettungsdienst. Alle anderen Fachbereiche zählen als Ausbildung.

Im Modus `active` ordnet der Bot die gewählte Gebühr über „Nur Gebühr zuordnen“ zu, prüft das auf der Teilnehmerseite und legt erst dann die Rechnung an. Im Modus `dry` meldet er sie nur. **Grenzen:** Die Gliederung stammt von der Person selbst. Wer sie nicht angibt, bekommt die Gebühr für Externe oder Nichtmitglieder, auch als Mitglied.

### Zahlungsziel

| Fall | Gemeldetes Zahlungsziel |
|---|---|
| nach dem Meldeschluss (Nachrücker) | 0 Tage |
| vor dem Meldeschluss, `FAELLIG_VOR_BEGINN_TAGE` gesetzt (Standard 1) | Tage von heute bis Beginn minus 1 Tag, mindestens 0 |
| `FAELLIG_VOR_BEGINN_TAGE=aus` | keine Angabe |

---

## Schalter dry / active

`config.modus` in `argocd/apps/tech/isc-rechnungs-bot/values.yaml` (Umgebungsvariable `MODUS`). Umschalten per PR, ArgoCD startet den Pod nach dem Merge neu.

| | `dry` (Standard) | `active` |
|---|---|---|
| Im ISC | nichts | ggf. Gebühr zuordnen, Zahlungsziel setzen, Rechnung anlegen, Status „Bestätigt durch Verwalter“ (entfällt, wenn schon bestätigt), Zahlungsziel zurücksetzen |
| E-Mails | keine | Das ISC verschickt die **echte Rechnung** an die Teilnehmenden, dazu die Status-Mail (`STATUS_MAIL`) |
| Browser | bricht alles außer `GET`/`HEAD`, jede URL mit `actionMain` und jeden `action`-Aufruf ab, der nicht auf der Liste der Lese-Aktionen steht (`edit`, `list`, `offenetn`, `seminarAdminList`) (`src/nurlesen.ts`, `blockierteZugriffe`) | keine Sperre |
| `stichtag` | erlaubt | `400` |
| Meldung | „hätte …“ | „hat …“ |

**Vor dem Umschalten:** Die `dry`-Meldungen ansehen. Der erste aktive Lauf erledigt alle dort gemeldeten „hätte“-Fälle in allen Seminaren des Zeitfensters.

Schutz im Modus `active`:

- Vor jeder Aktion liest der Bot den Teilnehmer neu. Hat sich der Stand geändert, wird er übersprungen (`STATE_CHANGED`).
- Nach jedem Schritt prüft er, ob er im ISC angekommen ist (`SAVE_UNCONFIRMED`).
- „bitte prüfen“-Fälle führt er nie aus, auch nicht Nachrücker mit schon vorhandener Rechnung.
- Scheitert das Zurücksetzen des Zahlungsziels, steht das mit „ACHTUNG“ in der Meldung.
- Das Zahlungsziel gilt seminarweit. Während des Laufs keine Rechnungen von Hand anlegen.

`POST /lauf` kann den Modus nicht ändern. Teilnehmernamen stehen nur in der Antwort, nicht im Log.

---

## Ablauf eines Laufs

| Schritt | Was passiert | Bei Fehler |
|---|---|---|
| 1. Login | wie [ISC-News-Bot](../02104_IscNewsBot/index.md#ablauf-eines-laufs) | `LOGIN_FAILED`, `LOGIN_UNEXPECTED` |
| 2. Gliederung | Ziel-EDV `1002011` einstellen, im Modus `dry` danach Schreibsperre aktivieren | `WRONG_GLIEDERUNG` |
| 3. Seminarliste | `/apps/seminar?page=planung`, Liste je Startjahr des Zeitfensters laden | `FORM_CHANGED` |
| 4. Je Seminar | Teilnehmerliste, Meldeschluss, Beginn, Zahlungsziel, kostenfrei lesen | Fehler nur für dieses Seminar |
| 5. Je offene Rechnung | Teilnehmerseite, Reiter Finanzen: Ist eine Gebühr zugeordnet, welche stehen zur Wahl? Ohne Zuordnung: Gebührenregeln des Seminars lesen | Fehler nur für diesen Teilnehmer |
| 6. Ausführen | nur `active`: je Teilnehmer neu lesen, schreiben, nachprüfen, am Ende des Seminars Zahlungsziel zurücksetzen | Fehler nur für diesen Teilnehmer |

---

## API-Referenz

| Methode und Pfad | Zweck |
|---|---|
| `POST /lauf` | Lauf über alle Seminare im Zeitfenster, Body `{}` oder `{"stichtag":"JJJJ-MM-TT"}` |
| `GET /healthz`, `GET /readyz` | ohne Token |

`/lauf` verlangt `Authorization: Bearer <API_TOKEN>` und `Content-Type: application/json`. Die Antwort enthält `ok`, `von`, `bis`, `seminare[]` (je `titel`, `beginn`, `aktionen[]`), `zaehler`, `ohneAnmeldungen` und `blockierteZugriffe`. `aktion`: `rechnung_und_bestaetigung`, `rechnung`, `bestaetigung`, `keine`, `manuell`. `ergebnis`: `geplant`, `ausgefuehrt`, `uebersprungen`, `manuell`, `fehler`.

---

## Konfiguration

ConfigMap `isc-rechnungs-bot-config` (`values.yaml` → `config`).

| Variable | Default | Bedeutung |
|---|---|---|
| `ISC_BASE_URL` | `https://dlrg.net` | nur `https://` (außer für lokale Tests) |
| `GLIEDERUNG_EDV` | `1002011` | Ortsgruppe Andernach e.V. |
| `MODUS` | `dry` | `dry` oder `active` |
| `STATUS_MAIL` | `true` | „E-Mail versenden“ beim Status „Bestätigt durch Verwalter“ |
| `RUECKBLICK_TAGE` | `14` | frühester Seminarbeginn, Tage vor heute |
| `HORIZONT_TAGE` | `400` | spätester Seminarbeginn ab heute |
| `FAELLIG_VOR_BEGINN_TAGE` | `1` | Fälligkeit vor Seminarbeginn |
| `LISTE_SETTLE_MS`, `STEP_TIMEOUT_MS`, `LAUF_TIMEOUT_MS`, `LOCK_WAIT_MS`, `MAX_BODY_BYTES`, `PORT` | siehe `src/config.ts` | Zeitgrenzen und Port |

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

`ISC-Rechnungen: anstehende Rechnungen` in [`isc-rechnungs-bot-lauf.json`](https://github.com/pkr-lab/capulus-core/blob/main/argocd/apps/tech/n8n/workflows/isc-rechnungs-bot-lauf.json).

- **Auslöser:** täglich 07:30 und manuell.
- **Ablauf:** ein `POST /lauf`, Auswertung, Meldung über „Publish: Benachrichtigung“ mit `teamsChat` = `seminare` in den Teams-Chat ISC Seminarverwaltung ([Teams-Chats](../../02700_Automatisierung/02701_N8n/index.md#teams-chats)). Mattermost und ntfy sind abgeschaltet. Ohne offene Fälle und ohne Fehler kommt keine Meldung.
- **Umstellen:** erst den neuen Image-Stand des Bots ausrollen, dann den Workflow einspielen. Der alte Dienst lehnt den neuen Aufruf ab, der neue den alten.

---

## Deployment

ArgoCD erkennt den Ordner über das ApplicationSet `home-server-apps-tech`. `build-images.yml` baut das Image und öffnet einen `image.tag`-PR. Der Dienst gibt es nur in TECH. Das AppProject `tech` setzt Ansible ([09003_ArgocdUndBootstrap](../../../09000_Hintergruende/09003_ArgocdUndBootstrap.md#generierte-bootstrap-dateien)).

```bash
kubectl -n isc-rechnungs-bot get pods,networkpolicy
kubectl -n isc-rechnungs-bot logs deploy/isc-rechnungs-bot --tail=50
```

---

## Lokal ausführen und testen

```bash
cd argocd/apps/tech/isc-rechnungs-bot
npm ci
npx playwright install chromium
read -rp "ISC-Benutzer: " ISC_USERNAME && read -rsp "ISC-Passwort: " ISC_PASSWORD && export ISC_USERNAME ISC_PASSWORD
npm run lauf
npm run lauf -- --stichtag 2027-03-01
npm test
```

`npm test` führt Unit-Tests und Browser-Tests gegen einen Mock-ISC aus, ohne Zugriff auf das echte ISC.

---

## Troubleshooting

| Symptom | Ursache und Lösung |
|---|---|
| `FORM_CHANGED` bei `seminare` | Seminarliste oder ihre Felder haben sich geändert: `ladeSeminarListe` und `parseSeminarListe` prüfen |
| `FORM_CHANGED` bei einem Seminar | ISC-Oberfläche geändert, Selektoren in `src/isc/selectors.ts` anpassen |
| `400` „Unbekannte Felder“ | n8n-Workflow ist noch der alte Stand |
| Keine Meldung in Teams | keine offenen Fälle, oder Publish prüfen |
| n8n bekommt `401` nach Token-Wechsel | Pod hat den alten Token, siehe [Secrets](#secrets-anlegen-und-versiegeln) |

---

## Risiken

- **Nutzungsbedingungen DLRG.** Wie beim [ISC-News-Bot](../02104_IscNewsBot/index.md#risiken): Automatisierung eines Web-Interfaces ohne offizielle API.
- **Fragilität.** Das ISC kann die Oberfläche ändern, dann meldet der Dienst `FORM_CHANGED`.
