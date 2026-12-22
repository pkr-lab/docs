# Mattermost — Team-Chat für das Vereinsteam

Mattermost Team Edition für ein kleines Team (bis 20 Nutzer) im TECH-Cluster. Eigenes Chart mit eigenem PostgreSQL-Deployment. Dient als Chat und als Ziel für Benachrichtigungen aus n8n und Alertmanager.

> **Cluster:** TECH · Ordner `argocd/apps/tech/mattermost/` · URLs `mattermost.tech.homeserver` (intern) und `matter-tech.pkr-lab.de` (extern) · Chart-Version `0.1.0`, Mattermost 12.x

---

## Architektur

| Teil | Wert |
|---|---|
| Server | Deployment `mattermost-team-edition`, Port 8065, `runAsNonRoot` (UID 2000), alle Capabilities verworfen |
| Datenbank | eigenes Postgres-Deployment `mattermost-postgresql`, `strategy: Recreate`, PVC `local-path` 10 Gi |
| Daten | PVC `data` (10 Gi) und `plugins` (1 Gi), beide `local-path` |
| Plugin | Boards (`focalboard`) über einen Init-Container mit fixierter Version und SHA256 |
| Ingress | Traefik, beide Hosts auf `/` |
| Secrets | SealedSecrets `mattermost-secrets` (Datasource, Postgres- und SMTP-Passwort) und `mattermost-restic` |

Konfiguration kommt über `MM_*`-Umgebungsvariablen aus der ConfigMap (`values.yaml` → `config`). Wichtige Einstellungen:

| Variable | Wert | Bedeutung |
|---|---|---|
| `MM_TEAMSETTINGS_MAXUSERSPERTEAM` | `20` | Teamgröße |
| `MM_TEAMSETTINGS_ENABLEOPENSERVER` | `false` | Registrierung nur per Einladung |
| `MM_SERVICESETTINGS_ENABLEONLYADMININTEGRATIONS` | `true` | Webhooks und Slash-Commands nur durch Admins |
| `MM_SERVICESETTINGS_ALLOWEDUNTRUSTEDINTERNALCONNECTIONS` | `n8n.n8n.svc.cluster.local` | erlaubt Aufrufe zu n8n im Cluster |
| `MM_EMAILSETTINGS_*` | SMTP über Port 465 (TLS) | E-Mail-Benachrichtigungen, Passwort im SealedSecret |

---

## Backup

Das `Backup`-Objekt `mattermost` nutzt den [capulus-operator](../../../09000_Hintergruende/0900c_CapulusOperator.md) mit `pg_dump` und restic auf das NAS (`storageClassName: nas`).

| Einstellung | Wert |
|---|---|
| Zeitplan | täglich 03:15 (`Europe/Berlin`) |
| Aufbewahrung | 7 täglich, 4 wöchentlich, 6 monatlich |
| Repository-Passwort | SealedSecret `mattermost-restic` |

Das `pg_dump`-Image des Operators muss mindestens die Hauptversion der Datenbank haben (aktuell 19).

---

## Betrieb

- Postgres-Major-Upgrade (18 → 19 am 2026-12-15): [Postgres-Major-Upgrade](../../../00000_Hardware/00005_PostgresMajorUpgrade.md). Fallstricke zum Chart: [Helm-Charts TECH](../../../09000_Hintergruende/09004_HelmChartsTech.md#mattermost).
- Image-Tag wird von Renovate mit Digest gepflegt. Ein Postgres-Major-Update nie einfach mergen.
- ArgoCD setzt ein manuelles `kubectl scale --replicas=0` binnen einer Sekunde zurück. Für Wartung `replicaCount: 0` per PR setzen.

---

## Fehlersuche

```bash
kubectl -n mattermost get pods
kubectl -n mattermost logs deploy/mattermost-team-edition --tail=100
kubectl -n mattermost logs deploy/mattermost-postgresql --tail=100
```

| Symptom | Ursache | Lösung |
|---|---|---|
| Pod startet nicht, Datenbankfehler | Postgres noch nicht bereit oder Passwort im SealedSecret passt nicht | Postgres-Pod und Logs prüfen, SealedSecret neu versiegeln |
| Webhook von n8n schlägt fehl | Ziel nicht in `ALLOWEDUNTRUSTEDINTERNALCONNECTIONS` | Host dort eintragen |
| Boards fehlt | Init-Container konnte Plugin nicht laden | Version, URL und SHA256 unter `boardsPlugin` prüfen |
| Keine E-Mails | SMTP-Zugang oder Passwort falsch | `MM_EMAILSETTINGS_*` und SealedSecret prüfen |
