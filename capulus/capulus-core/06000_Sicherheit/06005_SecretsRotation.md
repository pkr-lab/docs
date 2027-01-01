# Secrets-Rotation-Checkliste (Security-Härtung Phase 7)

Detail-Doku zu Phase 7 aus [capulus-core/06000_Sicherheit/06002_SecurityHardeningRoadmap.md](06002_SecurityHardeningRoadmap.md).

**Ziel:** Keine dokumentierte Rotationskadenz für die zentralen Secrets
dieses Setups. Statt einer reinen Doku, die niemand von sich aus wieder
aufschlägt, erinnert ein jährliches Zammad-Ticket aktiv daran — siehe
[Automatisierte Erinnerung](#automatisierte-erinnerung-n8n--zammad)
unten. Diese Seite ist das Ziel, auf das das Ticket verlinkt.

**Seit der Umsetzung des Token-Managements aus
[0a009_StandbyClusterHaPaar](../0a000_Planung/0a009_StandbyClusterHaPaar.md#token-management)**
gibt es zusätzlich ein maschinenlesbares Register aller Tokens und
SealedSecrets: [`ops/token-register.yaml`](https://github.com/pkr-lab/capulus-core/blob/main/ops/token-register.yaml).
Diese Seite bleibt das **Wie** (Runbooks je Secret), das Register plus der
tägliche Workflow [`token-watch.yml`](https://github.com/pkr-lab/capulus-core/blob/main/.github/workflows/token-watch.yml)
sind das **Wann** — er meldet nahende Abläufe automatisch als GitHub-Issue,
statt auf das jährliche Zammad-Ticket zu warten. `scripts/check-token-register.py`
erzwingt im CI, dass jede `SealedSecret`-Datei im Repo dort auch auftaucht, dass jeder Eintrag ein `max_age_days` hat, dass ein Eintrag mit bekanntem `issued` nicht älter als `max_age_days` ist und dass kein `expires` in der Vergangenheit liegt. Richtwerte: Passwörter, API-Tokens, Zertifikate und Tunnel-Credentials 365 Tage, Auth-Keys 90, der Sealed-Secrets-Schlüssel 30. Für 25 Einträge steht `issued` als **Näherung**: das Datum, an dem die Datei mit dem SealedSecret an ihrem heutigen Pfad zuerst eingecheckt wurde (`git log --diff-filter=A`; für 22 davon der 2026-09-19, den Tag der Verschiebung nach `argocd/apps/tech/`). Das echte Anlegedatum liegt davor, das Alter ist also zu klein eingeschätzt (um bis zu vier Monate). Bei der nächsten Rotation das tatsächliche Datum eintragen. Bei Einträgen mit `issued: null` (Vault-Variablen, GitHub-PATs, Auth-Key, Sealed-Secrets-Schlüssel, Tokens außerhalb des Repos) ist das Alter unbekannt, das Skript meldet deren Zahl als Hinweis.

---

## Rotationswizard `rotate-all.py`

[`scripts/rotate-all.py`](https://github.com/pkr-lab/capulus-core/blob/main/scripts/rotate-all.py) rotiert die Secrets blockweise. Was je Eintrag passiert, steht im Feld `rotate` im Token-Register. Planung und Blöcke: [0a00e_SecretsRotationsrunde](../0a000_Planung/0a00e_SecretsRotationsrunde.md).

### Voraussetzungen

| Was | Wofür |
|---|---|
| `kubectl` auf TECH, `kubeseal` | Werte versiegeln und nach dem Sync prüfen |
| `~/prod-sealed-secrets.pem` (`PROD_SEALED_CERT`) | Secrets für PROD |
| Checkout von capulus-ansible neben capulus-core (`ANSIBLE_REPO`), Python-Modul `ansible` | `!vault`-Werte |
| `gh` angemeldet | GitHub-Secrets |
| n8n-API-Key mit `credential:update` (Abfrage oder `N8N_API_KEY`) | n8n-Credentials |

In beiden Repos muss ein eigener Branch ausgecheckt sein, auf `main` bricht das Skript ab.

### Ablauf je Block

1. `python3 scripts/rotate-all.py prepare --block 2 --dry-run` zeigt die Ziele, ohne etwas zu ändern.
2. `python3 scripts/rotate-all.py prepare --block 2` erzeugt oder erfragt die Werte, versiegelt sie und schreibt die Dateien.
3. PR in capulus-core (und capulus-ansible) mergen, ArgoCD-Sync abwarten.
4. `python3 scripts/rotate-all.py activate --block 2` setzt n8n-Credentials und GitHub-Secrets und nennt die Handschritte. Erzeugte Werte liest das Skript aus dem Cluster; steht dort noch der alte, bricht der Eintrag ab. Erfragte Werte gibst du ein zweites Mal ein.
5. Prüfen, alten Wert widerrufen, dann `python3 scripts/rotate-all.py done --block 2`. Das trägt `issued` und `expires` ins Register ein; die Änderung committen.

Block 1 (Ansible-Vault) läuft stattdessen mit `python3 scripts/rotate-all.py rekey-vault`, mit `--dry-run` zur Probe. Danach `prepare`, `activate` und `done` mit `--only ansible-vault-password` für den Registereintrag.

`status` zeigt den Stand je Eintrag, `--only <id>` wählt einzelne Einträge. Der Stand liegt in `~/.local/state/capulus-rotation.json` und enthält keine Werte, nur deren verschlüsselte Form. Ob der Sync durch ist, prüft `activate` am `SealedSecret` im Cluster.

**Zwischen Merge und `activate`** hat der Dienst schon den neuen Wert, n8n noch den alten. Die betroffenen Workflows scheitern in dieser Zeit; `activate` deshalb direkt nach dem Sync ausführen.

---

## Die vier zentralen Secrets

| Secret | Wo | Empfohlener Turnus | Rotieren |
|---|---|---|---|
| **Ansible-Vault-Passwort** | Schützt alle `!vault \|`-Werte in `group_vars/`, `host_vars/` | Alle 1–2 Jahre, oder sofort bei Verdacht auf Kompromittierung | `python3 scripts/rotate-all.py rekey-vault` (verschlüsselt jeden `!vault`-Wert einzeln neu; `ansible-vault rekey` geht nur bei vollständig verschlüsselten Dateien) — neues Passwort danach auch in `semaphore_vault_password` (capulus-ansible/02000_Tech/02100_Cluster/02103_Semaphore/index.md) und bei allen, die lokal `--ask-vault-pass` nutzen, aktualisieren |
| **restic-Passwort** (NAS-Backup) | Verschlüsselt das komplette Backup-Repository, siehe [capulus-core/00000_Hardware/00002_NasBackup.md](../00000_Hardware/00002_NasBackup.md) | **Nicht routinemäßig rotieren** — `restic key add` und `restic key remove` wechseln das Passwort ohne Datenverlust, der Master-Key bleibt dabei gleich. Bei tatsächlichem Verdacht auf Kompromittierung reicht das nicht, dann das Repository migrieren (`restic copy`, aufwendig) | Passwort: `restic key add`, Secret neu versiegeln, Backup prüfen, `restic key remove`. Verdacht auf Abfluss: neues Repo anlegen und per `restic copy` migrieren, siehe [restic-Doku](https://restic.readthedocs.io/en/stable/070_encryption.html) |
| **ArgoCD-Admin-Passwort** | Login unter `https://argocd.tech.homeserver` | Alle 6–12 Monate | `argocd account update-password` (oder `kubectl -n argocd patch secret argocd-secret ...`, siehe [ArgoCD-Doku](https://argo-cd.readthedocs.io/en/stable/faq/#i-forgot-the-admin-password-how-do-i-reset-it)) |
| **Sealed-Secrets-Schlüssel** | Verschlüsselt alle `SealedSecret`-Objekte im Repo | **Rotiert automatisch** — der Controller generiert standardmäßig alle 30 Tage einen neuen aktiven Schlüssel (`--key-renew-period`, hier auf Chart-Default belassen, siehe `argocd/apps/tech/sealed-secrets/values.yaml`). Alte Schlüssel bleiben für bereits versiegelte Secrets nötig und werden nicht automatisch gelöscht | Nichts zu tun für neue Secrets. Nur bei Verdacht auf Kompromittierung: `kubeseal --re-encrypt` auf alle bestehenden SealedSecrets im Repo anwenden, danach alte Controller-Keys manuell löschen (siehe [sealed-secrets-Doku](https://github.com/bitnami-labs/sealed-secrets#secret-rotation)) |

### Was seit der Multi-Cluster-Umstellung dazukommt

Die vier Secrets oben sind die zentralen. Mit den drei Clustern gibt es weitere Werte, die **je Cluster**
existieren und bei einer Rotation mitzudenken sind:

| Secret | Wo | Hinweis |
|---|---|---|
| **Sealed-Secrets-Schlüssel je Cluster** | TECH, PROD und ENTW haben jeweils eigene Controller-Schlüssel | Rotiert je Controller automatisch (siehe oben). Ein Secret muss für den **Ziel-Cluster** versiegelt sein, für PROD mit `scripts/reseal-for-prod.sh` |
| **ArgoCD-Admin-Passwort ENTW** | Eigene ArgoCD-Instanz auf der `entw-vm` | Unabhängig vom Hub-Passwort, Passwort-Update per UI/CLI der ENTW-Instanz ([03001_EntwArgocd](../03000_Entw/03001_EntwArgocd.md#argocd-oberfläche)) |
| **Cluster-Token `argocd-manager` (PROD im Hub)** | Secret `cluster-prod` im Hub, ServiceAccount-Token in der `prod-vm` | Berechtigt den Hub zu Cluster-Admin in PROD, bei Verdacht neu ausstellen ([capulus-core/04000_Plattform/0400a_BootstrapProd.md](../04000_Plattform/0400a_BootstrapProd.md)) |
| **Cloudflare-Tunnel-Credentials** | Tunnel `homeserver` (TECH) und `homeserver-prod` (PROD), je als SealedSecret | Rotation je Tunnel, siehe [05009_CloudflareDeploy](../05000_Netzwerk/05009_CloudflareDeploy.md#credentials-rotieren) |
| **Interne CA** | Root-CA-Schlüssel (nur lokal) und PROD-Intermediate-CA | Siehe [06004_InternalTls](06004_InternalTls.md#prod-cluster-phase-28-multi-cluster-plan) |
| **lldap-Secrets** | `lldap-secrets` als SealedSecret in TECH | Aufbau und Betrieb: [02906_Lldap](../02000_Tech/02900_Admin/02906_Lldap/index.md) |

---

## Automatisierte Erinnerung: n8n → Zammad

Eine reine Markdown-Checkliste wird erfahrungsgemäß nie von sich aus
wieder aufgeschlagen. Deshalb: ein n8n-Workflow
([argocd/apps/tech/n8n/workflows/yearly-secrets-rotation-reminder.json](https://github.com/pkr-lab/capulus-core/blob/main/argocd/apps/tech/n8n/workflows/yearly-secrets-rotation-reminder.json))
mit einem **jährlichen Schedule-Trigger**, der ein Zammad-Ticket in der
Gruppe **`Support::Administration`** eröffnet — Titel, Fälligkeits-
Charakter und ein Link auf diese Seite, nicht die volle Checkliste im
Ticket-Text dupliziert (diese Seite bleibt die Quelle der Wahrheit für
das *Wie*, das Ticket ist nur der *Auslöser*).

Nutzt den nativen `n8n-nodes-base.zammad`-Node (Ticket → Create), nicht
den generischen HTTP-Request-Node wie beim älteren
`banana-pi-down-to-zammad.json`-Workflow — auf Wunsch, um n8n-eigene
Zammad-Credentials (Type: `zammadTokenAuthApi`) statt eines rohen
API-Tokens im HTTP-Header zu nutzen.

**Import-Anleitung:**

1. In n8n: **Workflows → Import from File** →
   `yearly-secrets-rotation-reminder.json` auswählen.
2. Node **"Zammad-Ticket erstellen"** öffnen → Credential neu anlegen/
   zuweisen (Credential-IDs werden beim Import nicht mitgenommen):
   - Typ: **Zammad Token Auth API**
   - Base URL: `https://zammad.tech.homeserver`
   - Access Token: neuen Token in Zammad unter **Profil → Token Access**
     erzeugen (Berechtigung `ticket.agent` reicht), analog zu
     [capulus-core/07000_CiCd/07004_GithubReleaseWatcher.md → Schritt 1](../07000_CiCd/07004_GithubReleaseWatcher.md#schritt-1--zammad-api-token-erzeugen)
3. Trigger-Zeitpunkt bei Bedarf anpassen (Node "Jährlicher Trigger" —
   Default: 15. Januar, 08:00 Uhr; bewusst nicht der 1. Januar, um nicht
   im Feiertagsrauschen unterzugehen).
4. Workflow **aktivieren** (Schalter oben rechts — Import allein reicht
   nicht, wie bei jedem n8n-Workflow in diesem Repo).
5. Zum Testen: Trigger-Node → **Test Workflow** einmalig manuell ausführen,
   prüfen, dass das Ticket wie erwartet in Zammad unter
   **Support → Administration** auftaucht.

**Ticket-Anfrager (`customer`):** `info@edv-kretzer.de`, wie beim
bestehenden `banana-pi-down-to-zammad.json`-Workflow — muss ein
bereits existierender Zammad-User sein (siehe Hinweis in
[capulus-core/07000_CiCd/07004_GithubReleaseWatcher.md](../07000_CiCd/07004_GithubReleaseWatcher.md#schritt-3--valuesyaml-anpassen)).

---

## Fehlersuche

| Symptom | Ursache | Lösung |
|---|---|---|
| CI-Job `token register` schlägt fehl | Register unvollständig, Rotation überfällig, SealedSecret ohne Eintrag | Meldungen: [0700b_SkripteUndWorkflowsReferenz: Token-Register](../07000_CiCd/0700b_SkripteUndWorkflowsReferenz.md#token-register) |
| `token-watch` legt ein Issue `Token laeuft ab: …` an | Ablauf in höchstens 60 Tagen | Token rotieren, Datum eintragen ([cubi tokens](../../../cubi/01000_Nutzung/0100d_Tokens.md)) |
| `token-watch`-Lauf ist rot | Token läuft in weniger als 7 Tagen ab | sofort rotieren |
| Dienst nach Rotation ohne Anmeldung (401/403) | altes Token widerrufen, bevor alle Verbraucher umgestellt waren | Überlappungsregeln beachten: neues Token anlegen, umstellen, prüfen, dann altes widerrufen |
| SealedSecret lässt sich nach der Rotation nicht entschlüsseln | falscher Cluster oder Name | [Sealed Secrets: Fehlersuche](../04000_Plattform/04006_SealedSecrets.md#fehlersuche) |
| Shutdown-Code in der iOS-App geht nicht mehr | ArgoCD-Admin-Passwort rotiert, `carplay-api-shutdown-code` nicht nachgezogen | [carplay-api: Ersteinrichtung](../02000_Tech/02800_Geraete/02802_CarplayApi/index.md#ersteinrichtung) Schritt 4 |
| Rotationsskript meldet einen Fehler | Voraussetzungen fehlen | [0700b_SkripteUndWorkflowsReferenz: Skripte](../07000_CiCd/0700b_SkripteUndWorkflowsReferenz.md#skripte-zum-versiegeln-und-für-tokens) |
| `cubi tokens` kann nicht rotieren (`Im Register fehlt rotation.command`) | `scripted`-Einträge ohne Befehl | [cubi: Tokens](../../../cubi/01000_Nutzung/0100d_Tokens.md#bekannte-einschränkung-scripted-ohne-rotationcommand) |

Allgemeine Fehlersuche: [zentrale Fehlersuche](../00000_Hardware/00004_TroubleshootingZentral.md).
