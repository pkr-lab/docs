# Secrets-Rotationsrunde: alle Secrets einmal rotieren

Plan für eine einmalige Rotation aller Secrets mit einem Wizard-Skript. Jedes rotierte Secret bekommt im Token-Register ([`ops/token-register.yaml`](https://github.com/pkr-lab/capulus-core/blob/main/ops/token-register.yaml)) ein Ausstellungs- und ein Ablaufdatum.

> **Stand (2026-12-31): AP1 und AP2 umgesetzt, noch nichts rotiert.** Das Register hat 121 Einträge, jeder mit Feld `rotate`. Bedienung: [06005_SecretsRotation](../06000_Sicherheit/06005_SecretsRotation.md#rotationswizard-rotate-allpy).
>
> Geprüft ist der Wizard auf einer Kopie mit Ersatz für `kubeseal` und Cluster und mit Test-Vault. Die Änderung von n8n-Credentials per API ist noch nicht an der laufenden Instanz ausprobiert (AP3). PROD- und ENTW-Cluster sowie externe Konten sind noch nicht abgeglichen.
>
> Abweichung vom Entwurf: Datenbank- und restic-Schritte führt der Wizard nicht selbst aus, er nennt sie vor und nach der Abfrage. Ein `expires` für jeden Eintrag verlangt die CI erst nach der Runde.

Bezug: [06005_SecretsRotation](../06000_Sicherheit/06005_SecretsRotation.md) (Runbooks), [cubi tokens](../../../cubi/01000_Nutzung/0100d_Tokens.md) (Anzeige), [0700b_SkripteUndWorkflowsReferenz](../07000_CiCd/0700b_SkripteUndWorkflowsReferenz.md) (`seal-*`-Skripte).

---

## Entscheidungen

| Frage | Entscheidung |
|---|---|
| Liste | `ops/token-register.yaml` |
| Ablaufdatum | Rotationsdatum + `max_age_days`; bei Zertifikaten und Tokens mit eigenem Ablauf das echte Datum |
| Werkzeug | ein Wizard-Skript `scripts/rotate-all.py` |
| Umfang | alles außer der MDM-SCEP-CA (gültig bis 2046, ein Tausch erzwingt die Neueinschreibung der Geräte) |

Der Sealed-Secrets-Schlüssel rotiert selbst. APNs-Zertifikat und DEP-Token werden bei Apple erneuert, nicht neu angelegt.

---

## Ausgangslage

Stand vor AP1.

- Das Register hat 86 Einträge (76 `manual`, 9 `scripted`, 1 `auto`). Nur 5 haben ein `expires`.
- Kein `scripted`-Eintrag hat ein `rotation.command`; cubi kann deshalb keinen davon ausführen.
- Die vorhandenen `seal-*`-Skripte decken nur einen Teil ab und lesen ihre Eingaben unterschiedlich (Datei, Umgebungsvariable, Abfrage).
- Die CI prüft, dass jedes SealedSecret im Register steht. Für alles andere gibt es keine Prüfung, und dort fehlen Einträge.

### Lücken im Register

Abgeglichen wurden GitHub-Secrets (Namen), der TECH-Cluster (Namen), Vault-Variablen in capulus-ansible und die Credential-Namen in den n8n-Workflow-Dateien. **Nicht geprüft:** PROD- und ENTW-Cluster, die laufende n8n-Instanz, externe Konten (Cloudflare, Apple, Netcup, NAS).

| Fundort | Fehlt oder unvollständig |
|---|---|
| n8n-Credentials | Apple Apps Token, DLRG Formulare, Instagram Seiten-Token, Mattermost Bot (News), MDM Formulare, Netcup Automation, Paperless, SMTP DLRG RPA, SSH Infotafel, SSH Private Key, Teams Webhook, Xibo OAuth2, Zammad EDV-Kretzer (+ API-Token), Zammad ticket.emue365 (+ API-Token), Zammad Token Auth, Webhook mattermost-befehl |
| GitHub-Secrets | `TAILSCALE_AUTHKEY` (capulus-core), `NETCUP_SSH_KEY` (website); `GITLAB_MIRROR_TOKEN` liegt in 12 Repos, das Register nennt keine Repos |
| TECH-Cluster ohne SealedSecret | ArgoCD-Admin (`argocd-secret`), ArgoCD-Repo-Zugang, `cluster-prod`, `argocd-notifications-secret`, `ghcr-pull` (2×), `headlamp/oidc`, `semaphore-bootstrap`, `grafana-admin`, `homeserver-ca-keypair` |
| Ansible-Vault | `scanner_smb_password`, sudo-Passwörter `vault_worker_0_become_password` und `vault_worker_1_become_password`, Healthcheck-UUID des alert-caller |

### Nebenbefunde

| Befund | Folge |
|---|---|
| `PAPERLESS_SECRET_KEY` in `apps/prod/paperless-ngx/values.yaml` ist ein Chiffretext, den das Chart unverändert als Umgebungsvariable setzt; das Repo ist öffentlich | der Schlüssel, mit dem Paperless Sitzungen signiert, ist öffentlich lesbar; als SealedSecret anlegen und neu erzeugen |
| `token-watch.yml` nutzt `MATTERMOST_BOT_TOKEN`, das Secret fehlt in capulus-core | die Mattermost-Meldung bei rotem Lauf kann nicht ankommen |
| `token-watch.yml` nutzt `TS_OAUTH_SECRET`, das Secret fehlt ebenfalls | die Live-Prüfung für Tailscale läuft nie |
| 06005 empfiehlt `ansible-vault rekey group_vars/all.yml` | `rekey` geht nur bei vollständig verschlüsselten Dateien, nicht bei einzelnen `!vault`-Werten; diese müssen einzeln neu verschlüsselt werden |
| 06005 und `seal-restic-password.sh` sagen, ein restic-Passwortwechsel mache Snapshots unlesbar | `restic key add` und `restic key remove` wechseln das Passwort ohne Datenverlust. Der Master-Key bleibt dabei gleich; bei Verdacht auf Abfluss reicht das nicht |

---

## Arbeitspakete

### AP1: Register vervollständigen

- Fehlende Einträge aus der Tabelle oben ergänzen, PROD, ENTW, n8n und externe Konten nachprüfen.
- Je Eintrag ein Feld `rotate` ergänzen, das der Wizard auswertet: Quelle (`generated`, `provider`, `data`, `skip`), Ziele (SealedSecret mit Namespace und Schlüssel, Vault-Variable, GitHub-Secret mit Repos, n8n-Credential) und bei `provider` die URL der Seite, auf der der Wert entsteht.
- `check-token-register.py` verlangt danach `rotate` und nach der Runde für jeden Eintrag außer `auto` und `skip` ein `expires`.

### AP2: Wizard `scripts/rotate-all.py`

| Eigenschaft | Verhalten |
|---|---|
| Aufruf | `rotate-all.py --block <n>`, `--only <id>`, `--dry-run`, `--status` |
| Vorprüfung | `kubectl`-Kontext, `kubeseal`, PROD-Zertifikat, `gh`-Anmeldung, Vault-Passwort, bevor etwas geändert wird |
| Werte | interne erzeugt das Skript; externe werden verdeckt abgefragt, mit Link zur richtigen Seite |
| Ziele | `kubeseal --raw` je Schlüssel, `ansible-vault encrypt_string`, `gh secret set` über stdin, n8n-API |
| Sicherheit | keine Werte in Dateien, Argumenten, Ausgaben oder im Fortschrittsstand |
| Fortsetzbar | Stand je `id` (offen, verteilt, geprüft, alt widerrufen) außerhalb des Repos |
| Register | `issued` und `expires` werden erst nach bestätigter Prüfung geschrieben |
| Überlappung | `overlap: true`: neu anlegen, ausrollen, prüfen, dann alt widerrufen. `overlap: false`: beide Seiten im selben Schritt |

Werte, die du im Passwort-Manager brauchst (Admin-Logins, restic), legst du während der Abfrage dort an und fügst sie ein. So zeigt das Skript nie ein Passwort an.

Zu klären beim Bau: ob die eingesetzte n8n-Version Credentials über die öffentliche API ändern kann. Falls nicht, zeigt der Wizard je Credential den Link zum Eintragen von Hand.

### AP3: Probelauf

- `--dry-run` über alle Blöcke: jeder Eintrag hat Ziele, jede Vorprüfung ist grün.
- Ein unkritisches Secret echt rotieren (zum Beispiel `isc-news-bot-api-token`) und die Kette bis zur Prüfung durchspielen.
- Vorher: aktuelles Backup prüfen und Sealed-Secrets-Schlüssel aller drei Cluster sichern.

### AP4: Rotationsrunde

Ein Branch und PR je Block und Repo.

| Block | Inhalt | Aufwand für dich |
|---|---|---|
| 1 | Ansible-Vault-Passwort: neues Passwort, alle `!vault`-Werte neu verschlüsseln, Semaphore nachziehen. Zuerst, damit alle späteren Werte schon mit dem neuen Passwort entstehen | ein Passwort anlegen |
| 2 | Intern erzeugte Werte: Tokens zwischen eigenen Diensten, Webhook-Tokens, HMAC, Write-Auth, MDM-Schlüssel, Garage-Keys | nur prüfen |
| 3 | GitHub, GitLab, ArgoCD-CI-Tokens, Tailscale, Cloudflare-Tunnel | Werte auf den Anbieterseiten erzeugen und einfügen |
| 4 | Fachsysteme: ISC- und SEWOBE-Logins samt TOTP, Zammad, Mattermost, Wiki.js, SMTP, SIP, Anthropic, Netcup, Instagram, Xibo, Teams, Alamos | je Anbieter einzeln |
| 5 | Datenbank-Passwörter (erst `ALTER USER`, dann Secret, dann Neustart) und restic (`key add`, Secret, Backup prüfen, `key remove`) | Wartungsfenster |
| 6 | Zugänge zum Betrieb selbst: ArgoCD-Admin samt `carplay-api-shutdown-code`, Vaultwarden-Admin, lldap, sudo-Passwörter, SSH-Schlüssel, `cluster-prod`, Zertifikate, APNs und DEP erneuern | einzeln, mit offener Zweitsitzung |

Die interne Root-CA wird nur neu ausgestellt, wenn alle Geräte die neue CA bekommen können; das ist vor Block 6 zu entscheiden.

### AP5: Abschluss

- Altwerte widerrufen: `--status` zeigt keine Einträge in „geprüft, alt noch gültig“.
- `check-token-register.py` ist grün, `token-watch` meldet für jeden Eintrag ein Datum.
- [06005_SecretsRotation](../06000_Sicherheit/06005_SecretsRotation.md) korrigieren (Vault, restic, Wizard) und dieses Doc als umgesetzt markieren.

---

## Rückweg

| Fall | Rückweg |
|---|---|
| Dienst nach Block ohne Anmeldung, `overlap: true` | PR zurücknehmen, altes Secret gilt noch |
| `overlap: false` | neuen Wert erneut auf beiden Seiten setzen; der alte ist ungültig |
| Datenbank | `ALTER USER` mit dem alten Passwort aus dem Passwort-Manager |
| restic | alten Schlüssel erst nach geprüftem Backup entfernen |
| Ansible-Vault | `git revert` und altes Passwort; es bleibt bis zum Abschluss im Passwort-Manager |
