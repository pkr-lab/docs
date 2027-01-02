# Plaudi — Chat mit dem eigenen Ollama-PC

> **Cluster:** PROD · Ordner `argocd/apps/prod/plaudi/` · URL `https://plaudi-prod.pkr-lab.de` (extern, Cloudflare Tunnel), `plaudi.prod.homeserver` (intern). `kubectl`-Befehle für PROD laufen per `ssh ubuntu@192.168.178.99 "sudo k3s kubectl …"` ([Zugriff je Cluster](../../../../capulus-ansible/04000_Betriebssystem/04002_Overview.md#kubectl-zugriff-je-cluster)).

Selbst gehosteter Chat mit eigenem Verlauf je Chat. Die Antworten kommen ausschließlich vom Desktop-PC `ollama-pc` ([02016_Ollama](../../../02000_Tech/02700_Automatisierung/02702_Ollama/index.md)), die Chatinhalte verlassen das eigene Netz nicht. Ein einzelner Node-Prozess mit SQLite, Quellcode und Entwicklerdoku im Repo [pkr-lab/chatbot](https://github.com/pkr-lab/chatbot). Hier steht nur der Betrieb im Cluster.

## Aufbau

```
Browser ──https──► Cloudflare ──► cloudflared (PROD) ──► Traefik ──► plaudi (Namespace plaudi, Port 3000)
                                                                        │ /data (PVC, SQLite)
                                                                        ▼
                                                  Mail: POST https://ticket-gate-tech.pkr-lab.de/v1/mail
                                                        (Bearer MAIL_WEBHOOK_TOKEN) ──► ticket-gate ──► SMTP netcup

plaudi ──► Vorrang-Proxy ollama-pc:11435 ──► Ollama :11434 ◄── n8n (Zammad, Nachweiserkennung), immer vorrangig
plaudi ──► power-agent controlplane-0:9103 /wake ──► Wake-on-LAN ──► ollama-pc
```

| Baustein | Umsetzung |
|---|---|
| Anmeldung | Passwort (scrypt) plus Code per Mail oder aus einer Authenticator-App. Gemerkte Geräte brauchen 30 Tage lang (höchstens 180) nur das Passwort. Sitzungen laufen nach 7 Tagen ohne Nutzung oder spätestens nach 30 Tagen ab. Sperre nach 3 Fehlversuchen je IP oder 20 je Konto für 24 Stunden. Alles serverseitig in Plaudi, siehe `docs/anmeldung.md` im Chatbot-Repo |
| Mailversand | `MAIL_TRANSPORT=webhook` gegen den [Mail-Endpunkt von ticket-gate](../../../02000_Tech/02500_Support/02502_TicketGate/index.md#mail-endpunkt-für-andere-dienste). Die SMTP-Zugangsdaten liegen nur dort |
| Daten | SQLite in `/data`, PVC `plaudi-data` (2 Gi, `local-path`), ein Pod, Strategie `Recreate` |
| Image | `ghcr.io/pkr-lab/plaudi`, gebaut vom Workflow `build.yml` im Chatbot-Repo (Tag `sha-<commit>`), Pull-Secret `ghcr-pull`. Der Tag wird [automatisch ausgerollt](#automatisches-update) |
| Pod | nicht root (UID 1000), read-only Dateisystem, nur `/data` und `/tmp` beschreibbar, ohne Capabilities |

Die Mail-Code-Prüfung bleibt in Plaudi. Das Bestätigungstoken von ticket-gate lässt sich nur beim Anlegen eines Zammad-Tickets einlösen und taugt deshalb nicht als zweiter Faktor für andere Dienste.

## Konfiguration

`values.yaml` (`config:` → ConfigMap) und das SealedSecret `plaudi-secrets`. Alle Variablen des Dienstes stehen in `docs/deployment.md` des Chatbot-Repos.

| Variable | Wert | Hinweis |
|---|---|---|
| `PUBLIC_URL` | `https://plaudi-prod.pkr-lab.de` | Links in Mails werden nie aus der Anfrage gebildet |
| `COOKIE_SECURE` | `true` | Cookie mit `__Host-`-Präfix, nur über HTTPS |
| `TRUST_PROXY` | `2` | zwei Proxys davor (Traefik, cloudflared), damit die Limits die echte IP sehen |
| `MAIL_TRANSPORT` / `MAIL_WEBHOOK_URL` | `webhook` / `https://ticket-gate-tech.pkr-lab.de/v1/mail` | |
| `MAIL_FROM` | `Plaudi <info@pkr-service.de>` | wird von ticket-gate ignoriert, dort gilt `SMTP_FROM` mit `MAIL_RELAY_FROM_NAME` |
| `OLLAMA_URL` | `http://192.168.178.66:11435` | Vorrang-Proxy auf dem PC, nicht Ollama direkt |
| `OLLAMA_MODEL` / `OLLAMA_NUM_CTX` | `gemma3:12b-it-qat` / `16384` | eigenes, kleineres Modell nur für Plaudi, siehe [Antworttempo](#antworttempo) |
| `OLLAMA_KEEP_ALIVE` | `4m` | zusammen mit 1 Minute Leerlauf auf dem PC ergibt das etwa 5 Minuten bis zum Ausschalten |
| `OLLAMA_WAKE_URL` / `OLLAMA_WAKE_TARGET` | `http://192.168.178.94:9103/wake` / `ollama-pc` | Nur-Wecken-Zugang des [power_agent](../../../../capulus-ansible/00000_Hardware/00100_Energie/00104_PowerAgent/index.md) |
| `OLLAMA_WAKE_TOKEN` (Secret) | Bearer-Token | Inhalt von `/etc/power-agent/wake-token` auf controlplane-0 |
| `ADMIN_EMAIL` (Secret) | erster Administrator | wird bei jedem Start sichergestellt |
| `MAIL_WEBHOOK_TOKEN` (Secret) | Bearer-Token für den Mail-Endpunkt | muss dem `MAIL_RELAY_TOKEN` in ticket-gate entsprechen |

---

## PC einschalten und ausschalten

- Nach der Anmeldung zeigt Plaudi, solange der PC aus ist, nur den Knopf **PC einschalten**. Nur angemeldete Nutzer können wecken.
- Jedes Tippen im Eingabefeld und jede Antwort halten das Modell 4 Minuten geladen. Danach schaltet der [Auto-Suspend](../../../02000_Tech/02700_Automatisierung/02702_Ollama/index.md#auto-suspend) den PC nach rund 1 Minute Leerlauf aus, insgesamt also etwa 5 bis 6 Minuten nach dem letzten Tippen. Direkt nach dem Einschalten dauert es mindestens 6 Minuten.
- Der PC bleibt an, solange jemand am PC angemeldet ist, eine Schlafsperre aktiv ist, die Last hoch ist oder ein anderer Aufrufer (n8n) ein Modell nutzt.

## Wissensdatenbank der DLRG

Plaudi kennt die Wissensdatenbank der DLRG OG Andernach e.V., hat aber keinen Internetzugriff. Quelle sind dieselben Dateien wie für die Mail-Entwürfe in n8n (`argocd/apps/tech/n8n/ollama-pc/knowledge/dlrg`); im Plaudi-Chart liegen nur Verweise darauf unter `argocd/apps/prod/plaudi/wissen/`. Eine Änderung dort gilt nach dem Merge für beide.

Dazu kommt die Wissensdatenbank **Einsatz** unter `argocd/apps/prod/plaudi/wissen/einsatz/`. Sie gilt nur für Plaudi. Die Mail-Entwürfe in n8n haben dafür zwei kurze eigene Dateien (`alle/17_…` und `alle/18_…`, siehe [Ollama](../../../02000_Tech/02700_Automatisierung/02702_Ollama/index.md)), die Plaudi in `plaudi.json` ausschließt.

- Zu jeder Frage wählt Plaudi per Stichwort nur die passenden Dateien aus (letzte zwei Nachrichten, höchstens 14.000 Zeichen).
- Themen-Stichwörter: `knowledge-refs/themen.json` (gemeinsam mit n8n). Zusätzlich für Plaudi: `wissen/plaudi.json` (allgemeine Vereinswörter, Prävention, Einsatz, ausgeschlossene Dateien).
- Die E-Mail-Regeln `00_hinweise_fuer_die_ki.md` lädt Plaudi nicht.
- Neue Themendatei: in `themen.json` ein Muster eintragen, sonst wird sie nicht geladen (Ausnahme: Ordner `alle/`). Einsatz-Dateien bekommen ihr Muster in `wissen/plaudi.json`.

### Wissensdatenbank Einsatz

Von Hand aus den Einsatz-Seiten von [andernach.dlrg.de](https://andernach.dlrg.de/mitmachen/wasserrettungsdienst/) zusammengefasst, Stand Januar 2027: Wasserrettungsdienst, Tauchen, Strömungsrettung, Bootswesen, Sanitätsdienst, Eisrettung, RUND, Fahrzeuge und Einsatztagebuch (Zahlen je Jahr, Einträge 2026).

Es gibt keinen automatischen Abgleich. Ändert sich die Website oder kommen Einsätze dazu, die Dateien von Hand nachziehen. Keine Angaben zu betroffenen Personen aus Einsatzberichten übernehmen.

### Interne Wissensdateien

Interne Unterlagen (Dienstanweisung WRD, Funkrufnamen) gelten nur für Plaudi. Weil `capulus-core` öffentlich ist, liegen sie dort **nur verschlüsselt** im SealedSecret `plaudi-wissen-intern` (`templates/sealedsecret-wissen.yaml`). Kubernetes entschlüsselt es, Plaudi liest die Dateien zusammen mit dem übrigen Wissen unter `/wissen`.

- Klartext: `argocd/apps/prod/plaudi/wissen-intern/*.md`, per `.gitignore` ausgeschlossen. Er liegt nur auf dem Rechner, an dem er gepflegt wird, also dort mitsichern.
- Nach jeder Änderung neu versiegeln und `sealedsecret-wissen.yaml` committen: `./scripts/seal-plaudi-wissen.sh` (braucht `~/prod-sealed-secrets.pem`). Das Skript versiegelt den ganzen Ordner, fehlende Dateien fallen also aus Plaudi heraus.
- Muster je Datei in `wissen/plaudi.json` unter `intern/<dateiname>`.
- Plaudi gibt die Dienstanweisung vollständig wieder, auch die Ablageorte von Schlüsseln und Tankkarte. Keine privaten Telefonnummern, Mailadressen oder Zugangsdaten (PIN, Passwörter) aufnehmen.
- n8n lädt diese Dateien nicht, in Zammad-Entwürfen kommen sie also nicht vor.
- Plaudi liest das Wissen nur beim Start. Das SealedSecret hat deshalb `sync-wave: "-1"`: ArgoCD entschlüsselt erst und startet danach den Pod neu. Antwortet Plaudi trotzdem mit altem Stand, den Pod neu starten.
- Wissen gibt es nur auf Befehl (`befehle` in `wissen/plaudi.json`): `/dlrg` (Verein, Ausbildung, Prävention), `/ausbildung` (Kurse), `/einsatz` (Einsatzbereich und Dienstanweisung). Er gilt für den ganzen Chat, der zuletzt genannte zählt. Neue Befehle sind eine Zeile in dieser Datei.
- Hat ein Chat noch keinen Befehl und fragt jemand nach dem Verein, antwortet Plaudi mit einem festen Hinweis auf den passenden Befehl statt mit dem Modell, das sonst Angaben erfindet. Auslöser ist die enge Wortliste `hinweis` in `wissen/plaudi.json`. Nachrichten über 300 Zeichen und Textaufgaben („Formuliere …“) sind ausgenommen. Fehlt ein Wort oder schlägt der Hinweis zu oft an, die Liste dort ändern.
- Jedes Plaudi-Konto kann diese Inhalte erfragen. Konten nur an Personen vergeben, die sie kennen dürfen.

## Quellen und Bewertung

- Nutzt Plaudi die Wissensdatenbank, stehen unter der Antwort die verwendeten Dateien als **Quellen**, und die Antwort wird nüchterner erzeugt (Temperatur 0,2).
- Jede Antwort lässt sich mit Daumen hoch oder runter bewerten. Bei „runter“ sieht der Admin Frage, Antwort und Quellen ohne Namen im **Admin-Panel → Negative Antworten** (Knopf in der Seitenleiste) und kann Einträge als erledigt markieren. Mit dem Chat wird auch die Bewertung gelöscht.

## Antwortstil

Plaudi bearbeitet Anfragen direkt und knapp, ohne Begrüßung und Selbstvorstellung. Seinen Namen nennt es nur auf die Frage, wer es ist.

## Antworttempo

Plaudi nutzt `gemma3:12b-it-qat` (8,9 GB, liegt ganz in den 12 GB Grafikspeicher, rund 74 Tokens pro Sekunde). n8n (Zammad, Nachweiserkennung usw.) bleibt bei `gemma3:27b-it-q8_0`, das nur zu etwa einem Drittel auf der GPU liegt und rund 3 Tokens pro Sekunde schreibt (gemessen am 02.01.2027).

Beim Wechsel zwischen beiden lädt Ollama neu, gemessen 3 bis 4 Sekunden bei laufendem PC. Das 12B ist bei Feinheiten schwächer: Beim Umformulieren einer Mahnung ließ es im Test die angedrohte Folge weg. Zurück zum großen Modell: `OLLAMA_MODEL` in `values.yaml` ändern.

## Nutzung am Handy

Plaudi lässt sich auf dem Handy wie eine App ablegen: im iPhone-Safari über **Teilen → Zum Home-Bildschirm**, in Chrome auf Android über **Menü → Zum Startbildschirm hinzufügen**.

## Vorrang für Zammad und Bilderkennung

Nach der Anmeldung weist Plaudi darauf hin, dass andere Aufgaben Vorrang haben. Nach „Verstanden“ erscheint der Hinweis je Benutzer erst eine Woche später wieder.

Plaudi steht immer hinten an. Der Vorrang-Proxy auf dem PC lässt eine Plaudi-Anfrage erst zu Ollama, wenn seit 30 Sekunden niemand sonst von außen mit Ollama verbunden ist. Kommt währenddessen ein anderer Aufruf, bricht er die Plaudi-Antwort ab und setzt sie danach an derselben Stelle fort. In Plaudi erscheint „Plaudi wartet, bis der PC frei ist“. Nach 30 Minuten Warten endet die Anfrage mit einer Fehlermeldung.

---

## Inbetriebnahme

1. **Image:** Im Chatbot-Repo auf `main` mergen, der Workflow `build.yml` baut `ghcr.io/pkr-lab/plaudi:sha-<commit>`. Das Package ist anfangs privat.
2. **Pull-Secret** in PROD anlegen (der Namespace entsteht beim ersten Sync, bis dahin `ImagePullBackOff` ist unkritisch, die App startet mit `replicaCount: 0`):

   ```bash
   ssh ubuntu@192.168.178.99 "sudo k3s kubectl create namespace plaudi --dry-run=client -o yaml | sudo k3s kubectl apply -f -"
   ssh ubuntu@192.168.178.99 "sudo k3s kubectl -n plaudi create secret docker-registry ghcr-pull --docker-server=ghcr.io --docker-username=<user> --docker-password=<PAT mit read:packages>"
   ```

3. **Secrets versiegeln:** Zuerst die Rollen ausrollen (`make power-agent`, `make ollama-pc` in capulus-ansible) und auf controlplane-0 mit `sudo cat /etc/power-agent/wake-token` das Token lesen. `scripts/seal-plaudi.sh` fragt `OLLAMA_WAKE_TOKEN` und `ADMIN_EMAIL`, erzeugt das Relay-Token und versiegelt es zweimal: für PROD (`~/prod-sealed-secrets.pem`, Namespace `plaudi`) in `values.yaml` von Plaudi und für TECH (Namespace `ticket-gate`) als `encryptedRelayToken` in `values.yaml` von ticket-gate. Das Skript setzt `secrets.enabled: true` und `replicaCount: 1`. Der kubectl-Kontext muss TECH sein.
4. **Image-Tag:** `image.tag` in `argocd/apps/prod/plaudi/values.yaml` setzt der Build selbst, siehe [Automatisches Update](#automatisches-update).
5. PR mergen. ticket-gate muss mit dem Mail-Endpunkt laufen, bevor sich jemand anmeldet (`build-images.yml` baut das Image und bumpt `image.tag`, erst dieser Bump-PR aktiviert den Endpunkt).
6. Anmelden: *Passwort vergessen* mit der `ADMIN_EMAIL` löst eine Mail zum Festlegen des Passworts aus.

## Betrieb

- **Update:** Läuft von selbst nach jedem Merge im Chatbot-Repo, siehe [Automatisches Update](#automatisches-update). Die Daten bleiben im PVC.
- **Backup:** Alle Daten liegen in `/data/chatbot.sqlite`. Das PVC liegt auf `local-path` der prod-vm und ist **nicht** Teil eines Cluster-Backups. Sicherung: Deployment kurz auf 0 skalieren und das Verzeichnis des PVC unter `/var/lib/rancher/k3s/storage/` auf der prod-vm kopieren, danach wieder auf 1 skalieren.
- **Nur eine Instanz:** Limits, Sperren und laufende Antworten werden nicht zwischen Instanzen geteilt.
- **Telefon verloren:** Wiederherstellungscode benutzen. Fehlen auch die, im Admin-Panel bei der Person *App zurücksetzen*, vorher die Identität prüfen. Ist es der einzige Administrator, `totp_secret` in der Tabelle `users` der Datenbank leeren.
- **Notzugang:** Fällt der Mailversand aus, ist keine Anmeldung möglich. Dann kurzzeitig `MAIL_TRANSPORT: console` setzen und den Code aus dem Pod-Log lesen.
- **Logs des Vorrang-Proxys:** `journalctl -u ollama-priority-proxy` auf dem PC.

## Automatisches Update

Ein Merge nach `main` im Chatbot-Repo geht ohne weiteren Klick nach PROD:

1. `build.yml` baut und pusht `ghcr.io/pkr-lab/plaudi:sha-<commit>`.
2. Der Job `rollout` setzt `image.tag` in `capulus-core` auf dem Branch `bump/plaudi-image` und öffnet einen PR.
3. Er wartet auf den Workflow `ci.yml` dieses PR und mergt ihn nur bei Erfolg.
4. ArgoCD rollt aus. Plaudi ist dabei kurz nicht erreichbar (`Recreate`), laufende Antworten brechen ab.

- **Token:** Actions-Secret `PROMOTE_TOKEN` im Repo `pkr-lab/chatbot`. Fine-grained Token nur für `capulus-core` mit Contents (read/write), Pull requests (read/write) und Actions (read).
- **CI rot oder Merge abgelehnt:** Der PR bleibt offen und der Lauf schlägt fehl. Ursache beheben, dann im Chatbot-Repo den Job neu starten.
- **Zurück auf den alten Stand:** Den Bump-Commit in `capulus-core` per PR zurücknehmen. Der nächste Merge im Chatbot-Repo setzt wieder den neuesten Tag.
- **Warum nicht `latest`:** ArgoCD rollt nur aus, wenn sich in Git etwas ändert. Ein gleichbleibender Tag würde das neue Image nie ziehen.

---

## Rotation

| Secret | Vorgehen |
|---|---|
| Wake-Token | `/etc/power-agent/wake-token` auf controlplane-0 löschen, `make power-agent`, `scripts/seal-plaudi.sh` ausführen (erzeugt dabei auch ein neues Relay-Token), PR mergen |
| Relay-Token | `scripts/seal-plaudi.sh` ausführen, beide `values.yaml` in einem PR mergen. Zwischen dem Rollout beider Seiten schlagen Mails mit `401` fehl, die Anmeldung ist kurz nicht möglich |
| `PROMOTE_TOKEN` im Chatbot-Repo | Neues Fine-grained Token erzeugen (Rechte siehe [Automatisches Update](#automatisches-update)), dann `gh secret set PROMOTE_TOKEN -R pkr-lab/chatbot` |

## Fehlersuche

| Symptom | Ursache | Lösung |
|---|---|---|
| Neue Version kommt nicht an | Job `rollout` in `build.yml` fehlgeschlagen (Token abgelaufen, CI rot) | Log des Laufs und offenen PR `bump/plaudi-image` prüfen |
| `ImagePullBackOff` | Pull-Secret fehlt oder Tag existiert nicht | `ghcr-pull` im Namespace `plaudi` prüfen, Tag in `values.yaml` |
| Pod startet nicht, „ADMIN_EMAIL“ fehlt | `secrets.enabled: false` | `scripts/seal-plaudi.sh` ausführen |
| Kein Code in der Mail | ticket-gate ohne Endpunkt (`404`), Token falsch (`401`), Limit (`429`) | `kubectl -n ticket-gate logs deploy/ticket-gate` (TECH), Log von Plaudi: „Mail-Webhook antwortete mit Status …“ |
| Anmeldung meldet Herkunft abgelehnt | Proxy ändert den `Host`-Header | Ingress und Tunnel prüfen, `Host` muss `plaudi-prod.pkr-lab.de` bleiben |
| „nicht erreichbar und es ist kein Wecken eingerichtet“ | `OLLAMA_WAKE_URL` oder `OLLAMA_WAKE_TOKEN` fehlt | ConfigMap und Secret prüfen |
| „Der PC ist aus“, obwohl er läuft | Vorrang-Proxy läuft nicht oder UFW sperrt Port 11435 | `systemctl status ollama-priority-proxy`, `sudo ufw status` auf dem PC |
| Plaudi wartet dauerhaft | ein anderer Client hält eine Verbindung zu Port 11434 offen | `ss -tn state established '( sport = :11434 )'` auf dem PC |
| „Das Wecken des Rechners ist fehlgeschlagen (Status 401/403)“ | Wake-Token falsch oder Ziel nicht erlaubt | `OLLAMA_WAKE_TOKEN` und `OLLAMA_WAKE_TARGET` prüfen |
| „nach dem Wecken nicht rechtzeitig bereit“ | Wake-on-LAN im BIOS aus oder Ollama-Dienst startet nicht | BIOS prüfen, `systemctl status ollama` auf dem Rechner, `OLLAMA_WAKE_TIMEOUT_SECONDS` erhöhen |
| „Modell … nicht vorhanden“ | Modell nicht heruntergeladen | Auf dem Rechner `ollama pull <Modell>` |
| Alle Nutzer teilen sich das Anmelde-Limit | `TRUST_PROXY` passt nicht zur Zahl der Proxys | Wert in `values.yaml` anpassen |
