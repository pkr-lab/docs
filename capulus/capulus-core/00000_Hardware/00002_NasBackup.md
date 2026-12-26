# NAS-Backup auf externe USB-Platte

Löst den in [capulus-core/00000_Hardware/00001_NasStorage.md → Backups auf externer NAS-Platte](00001_NasStorage.md#backups-auf-externer-nas-platte)
angekündigten Punkt ein: eine externe USB-Festplatte, direkt am UGREEN NAS
angeschlossen, sichert regelmäßig **beide** Storage-Pools (`volume1` und
`volume2`) — also sowohl den generischen Cluster-Storage
(`k8s-storage`, StorageClass `nas`) als auch den dedizierten
Immich-Storage (`immich-storage`, StorageClass `immich-nas`, siehe
[capulus-core/01000_Prod/01100_Dateien/01102_Immich/index.md](../01000_Prod/01100_Dateien/01102_Immich/index.md)).

Wie bei der NFS-Einrichtung in capulus-core/00000_Hardware/00001_NasStorage.md gibt es dafür bewusst **kein**
Ansible-Playbook — UGOS ist eine eigene Firmware ohne SSH-Ansible-Support
für diese Art Task, die Einrichtung läuft über UGOS Task Scheduler +
Docker (Container Manager), analog zu den bereits dokumentierten
node_exporter/smartctl_exporter-Containern.

---

## Architektur

```
┌─────────────────────────────── UGREEN NAS (UGOS) ───────────────────────────────┐
│                                                                                   │
│   /volume1  (k8s-storage, RAID1, 2×4TB)  ──┐                                     │
│                                             ├──▶  restic backup  ──▶  externe    │
│   /volume2  (immich-storage)  ─────────────┘      (Docker-Container,             │
│                                                     via UGOS Task Scheduler)      │
│                                                            │                      │
│                                                            ▼                      │
│                                              USB-Platte (z.B. /volumeUSB1/...)   │
│                                              verschlüsseltes restic-Repository    │
└───────────────────────────────────────────────────────────────────────────────┘
```

- **restic** statt rsync: inkrementell + dedupliziert (nur geänderte Blöcke
  werden übertragen/gespeichert), Snapshots mit Zeitstempel, eingebaute
  Verschlüsselung (relevant für Vaultwarden-/Immich-/Nextcloud-Daten auf
  der externen Platte), eingebaute Retention/Prune-Logik.
- Läuft **direkt auf dem NAS** als einmaliger `docker run`-Aufruf pro
  Snapshot, angestoßen durch die UGOS Task-Scheduler-Cron — nicht als
  CronJob im k3s-Cluster, weil die USB-Platte ein lokal am NAS
  angeschlossenes Gerät ist und nicht über NFS in den Cluster exportiert
  werden muss (spart einen unnötigen Netzwerk-Hop NAS→k3s-Node→NAS).

---

## Voraussetzungen

1. Externe USB-Platte am NAS angeschlossen, in UGOS unter
   **Speicher-Manager → Externe Geräte** formatiert (ext4 oder btrfs,
   keine NTFS-Berechtigungsprobleme unter Linux-Docker) und eingehängt.
   Den Mount-Pfad notieren — UGOS hängt externe Laufwerke typischerweise
   unter `/volumeUSB1/usbshare1` o. ä. ein; **exakten Pfad in UGOS unter
   Speicher-Manager prüfen**, das Beispiel unten ist ein Platzhalter.
2. Kapazität der USB-Platte ≥ tatsächlich genutzter Speicher auf
   `volume1` + `volume2` (nicht die Rohkapazität) **plus Puffer** für
   mehrere retinierte Snapshots (siehe [Aufbewahrung](#aufbewahrung-retention)
   unten — bei täglichen Backups mit restic-Dedup meist 20–40 % Aufschlag,
   nicht ein Vielfaches, da nur geänderte Blöcke zusätzlich Platz kosten).
3. Docker (Container Manager) auf dem NAS aktiv — bereits Voraussetzung
   für die Exporter in [capulus-core/00000_Hardware/00001_NasStorage.md → Monitoring](00001_NasStorage.md#monitoring-grafana-hardware-dashboards).

---

## Schritt 1 — restic-Repository einmalig anlegen

Passwort generieren und **sicher aufbewahren** (Passwort-Manager) — ohne
dieses Passwort ist das Backup nicht wiederherstellbar, auch nicht vom
NAS-Admin selbst:

```bash
openssl rand -base64 32
```

Repository auf der externen Platte initialisieren (Pfad an den echten
Mount-Punkt aus den Voraussetzungen anpassen):

```bash
docker run --rm \
  -v /volumeUSB1/usbshare1/nas-backup:/repo \
  -e RESTIC_REPOSITORY=/repo \
  -e RESTIC_PASSWORD='<generiertes-Passwort>' \
  restic/restic:latest init
```

---

## Schritt 2 — Backup-Skript für den UGOS Task Scheduler

**Systemsteuerung → Task Scheduler → Erstellen → Geplante Aufgabe →
Benutzerdefiniertes Skript.** Zeitplan siehe [Wie oft?](#wie-oft-empfehlungen)
unten (**04:00 Uhr**, nach allen Cluster-Jobs, siehe [Zeitplan der Nacht](#zeitplan-der-nacht)), Skript-Inhalt:

```bash
#!/bin/sh
set -eu

REPO=/volumeUSB1/usbshare1/nas-backup   # ← an echten Mount-Pfad anpassen
PASSWORD='<generiertes-Passwort-aus-Schritt-1>'

docker run --rm \
  -v /volume1:/data/volume1:ro \
  -v /volume2:/data/volume2:ro \
  -v "$REPO":/repo \
  -e RESTIC_REPOSITORY=/repo \
  -e RESTIC_PASSWORD="$PASSWORD" \
  restic/restic:latest \
  backup /data/volume1 /data/volume2 \
  --exclude='/data/volume1/@eaDir' \
  --exclude='/data/volume2/@eaDir'

# Alte Snapshots gemäß Aufbewahrungsrichtlinie entfernen + Speicher freigeben
docker run --rm \
  -v "$REPO":/repo \
  -e RESTIC_REPOSITORY=/repo \
  -e RESTIC_PASSWORD="$PASSWORD" \
  restic/restic:latest \
  forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
```

> `@eaDir` sind UGOS/Synology-typische versteckte Thumbnail-/Metadaten-
> Verzeichnisse — Ausschluss spart Platz und vermeidet unnötige Backup-Last.
> Falls UGOS einen anderen Namen für diese Verzeichnisse verwendet, per
> `ls -la /volume1` prüfen und die `--exclude`-Pfade anpassen.

> **Read-only Mounts (`:ro`):** Der Backup-Container kann die
> Quell-Volumes nicht verändern — ein Bug im Skript kann bestenfalls die
> externe Platte, nie die Produktivdaten beschädigen.

**Task Scheduler → Einstellungen:** "Nur bei Fehler benachrichtigen"
zusätzlich per E-Mail/NAS-eigene Push-Funktion aktivieren, falls
verfügbar, damit ein fehlgeschlagener Backup-Lauf nicht unbemerkt bleibt.

---

## Wie oft? Empfehlungen

restic dedupliziert Blöcke — nach dem ersten vollständigen Backup kostet
ein weiterer Lauf nur die tatsächlich **geänderten** Daten, nicht die
komplette Datenmenge erneut. Häufigere Backups sind mit restic also
deutlich günstiger als bei klassischem rsync-Vollkopie-Ansatz. Drei
sinnvolle Optionen:

| Option | Zeitplan | Max. Datenverlust (RPO) | Wann sinnvoll |
|---|---|---|---|
| **Täglich (empfohlen)** | Jede Nacht, 04:00 Uhr | ≤ 24 Stunden | Standardfall — Immich-Fotos, Nextcloud-Dateien und Vaultwarden-Tresor ändern sich laufend, dank Dedup kostet der tägliche Lauf kaum mehr als ein wöchentlicher |
| **Zweimal wöchentlich** | z. B. Mi + So, 02:00 Uhr | ≤ 3–4 Tage | Kompromiss, falls die USB-Platte über eine langsame Schnittstelle (USB 2.0) angebunden ist und ein täglicher Lauf spürbar Last erzeugt |
| **Wöchentlich** | z. B. So, 03:00 Uhr | ≤ 7 Tage | Nur falls Kapazität/Performance der Platte stark eingeschränkt ist — höheres Risiko, eine ganze Woche Fotos/Dokumente bei einem Ausfall zwischen zwei Läufen zu verlieren |

**Empfehlung: täglich um 04:00 Uhr**, mit der Aufbewahrungsrichtlinie aus
Schritt 2 (7 Tage täglich, 4 Wochen wöchentlich, 6 Monate monatlich —
danach werden ältere Snapshots automatisch durch `forget --prune`
entfernt). Der Lauf liegt hinter allen Cluster-Backups (siehe [Zeitplan der Nacht](#zeitplan-der-nacht)), damit die restic-Repositories der Apps nicht mitten im Schreiben auf die USB-Platte kopiert werden. Nachts, weil dann sowohl Cluster- als auch NAS-Last (SMB/NFS-
Zugriffe, Immich-Uploads) am geringsten sind.

### Aufbewahrung (Retention)

Die `--keep-*`-Flags in `forget` bestimmen, wie viele Snapshots erhalten
bleiben, unabhängig vom gewählten Backup-Intervall:

- `--keep-daily 7` — letzte 7 tägliche Snapshots
- `--keep-weekly 4` — dazu ein Snapshot pro Woche für die letzten 4 Wochen
- `--keep-monthly 6` — dazu ein Snapshot pro Monat für die letzten 6 Monate

Damit lässt sich z. B. eine versehentlich vor 3 Wochen gelöschte Datei
noch wiederherstellen, ohne dass die Platte mit täglichen Snapshots über
Monate hinweg vollläuft.

---

## Zeitplan der Nacht

Alles, was auf `local-path` liegt (SSD des Nodes `homeserver`), sieht der NAS-Task nicht. Diese Apps sichern deshalb zuerst per Cluster-Job auf das NAS-Volume (`volume1`), danach kopiert der NAS-Task `volume1` + `volume2` verschlüsselt auf die USB-Platte. Auf der USB-Platte liegt damit alles im restic-Repository des NAS-Tasks, die Cluster-Repositories der Apps sind zusätzlich selbst verschlüsselt.

| Zeit | Job | Cluster | Art | Verschlüsselt im Cluster |
|---|---|---|---|---|
| 01:30 | `vaultwarden-backup` | TECH | Spiegel (rsync) | nein |
| 01:50 | `immich-postgres-backup` | PROD | `pg_dump` | nein |
| 02:10 | `vaultwarden` | TECH | restic (Operator) | ja |
| 02:20 | `n8n-restic-backup` | TECH | restic | ja |
| 02:30 | `nextcloud-postgresql-backup` | PROD | `pg_dump` (7 Stück) | nein |
| 02:40 | `mdm-backup` | TECH | restic | ja |
| 02:50 | `uptime-kuma` | TECH | restic (Operator) | ja |
| 03:00 | `zammad` | TECH | restic (Operator, `pg_dump`) | ja |
| 04:00 | NAS-Task | NAS | restic auf USB | ja |

- **Immich** braucht keinen Cluster-Job für die Dateien: Bibliothek und Datenbankverzeichnis liegen auf `volume2` (`immich-nas`), dazu der `pg_dump`.
- **Nextcloud:** Daten und HTML liegen auf `volume1` (`nas`) und sind damit im NAS-Task. Die Datenbank liegt auf `local-path`, deshalb der nächtliche `pg_dump` auf das PVC `nextcloud-postgresql-backup` (`nas`). Der Dump ist im Cluster unverschlüsselt und liegt erst auf der USB-Platte verschlüsselt.
- **Neue Apps mit `local-path`-Daten** brauchen einen eigenen Cluster-Job und müssen **vor 04:00** fertig sein. Läuft ein Cluster-Job länger, den NAS-Task entsprechend später legen.

---

## Wiederherstellung

> **Vaultwarden-Redeploy:** Für den häufigsten Fall — die
> `vaultwarden-data`-PVC ist weg, die NAS-seitige `vaultwarden-backup`-PVC
> (gefüllt vom nächtlichen `backup-cronjob.yaml`) aber noch da — gibt es
> einen automatisierten Ansible-Weg, der nicht über restic/USB geht:
> [capulus-core/02000_Tech/02900_Admin/02903_Vaultwarden/index.md → Restore nach Redeploy / Disaster
> Recovery](../02000_Tech/02900_Admin/02903_Vaultwarden/index.md#8-restore-nach-redeploy--disaster-recovery)
> (`make vaultwarden-restore FORCE_RESTORE=true`). Der restic-Restore hier
> unten bleibt der Fallback, falls auch der NAS-Stand selbst verloren ist.

**Einzelne Datei/Ordner** (z. B. ein aus Nextcloud gelöschtes Dokument):

```bash
docker run --rm \
  -v /volumeUSB1/usbshare1/nas-backup:/repo \
  -v /volume1:/restore-target \
  -e RESTIC_REPOSITORY=/repo \
  -e RESTIC_PASSWORD='<Passwort>' \
  restic/restic:latest \
  restore latest --target /restore-target/RESTORE \
  --include /data/volume1/k8s-storage/<pfad-zur-datei>
```

**Snapshots auflisten** (um einen bestimmten Zeitpunkt statt `latest` zu wählen):

```bash
docker run --rm \
  -v /volumeUSB1/usbshare1/nas-backup:/repo \
  -e RESTIC_REPOSITORY=/repo \
  -e RESTIC_PASSWORD='<Passwort>' \
  restic/restic:latest snapshots
```

**Vollständiger Restore** (z. B. nach Verlust von `volume1`): analog mit
`--target` auf den wiederhergestellten Mount-Punkt, ohne `--include`-Filter.

---

## Integritätsprüfung

Monatlich empfehlenswert (separater Task-Scheduler-Eintrag oder manuell),
prüft Metadaten + optional Datenintegrität des Repositories:

```bash
docker run --rm \
  -v /volumeUSB1/usbshare1/nas-backup:/repo \
  -e RESTIC_REPOSITORY=/repo \
  -e RESTIC_PASSWORD='<Passwort>' \
  restic/restic:latest check
```

---

## Hinweis: Konsistenz laufender Datenbanken

Der Backup-Task sichert `volume1`/`volume2` auf Dateisystem-Ebene, auch
während PostgreSQL-Container (Wiki.js, Zammad, Nextcloud, Immich, …)
aktiv darauf schreiben. Das entspricht dem Zustand nach einem
Stromausfall — PostgreSQL erholt sich davon dank WAL-basiertem
Crash-Recovery beim nächsten Start, es ist aber **kein**
transaktions-konsistenter Snapshot wie bei einem `pg_dump`. Für die
meisten Home-Lab-Fälle ist das ausreichend; falls später ein stärkeres
Konsistenz-Garantie gewünscht ist, lässt sich das Skript in Schritt 2 um
`pg_dump`-Aufrufe (z. B. via `kubectl exec`) vor dem `restic backup`
erweitern — bewusst nicht Teil dieser ersten Iteration.

---

## restic für Vaultwarden (im Cluster)

Zusätzlich zur NAS-seitigen Sicherung läuft im Cluster ein eigener, verschlüsselter und versionierter Vaultwarden-Backup (`Backup` `vaultwarden` des [capulus-operator](../../capulus-operator/index.md), täglich 02:10, nach dem bestehenden Spiegel-Job um 01:30). Der Operator erzeugt daraus den CronJob `vaultwarden`. Der alte Job `vaultwarden-backup` bleibt vorerst bestehen, weil die Rolle `vaultwarden_restore` aus ihm wiederherstellt; er überschreibt seine Kopie bei jedem Lauf, ist unverschlüsselt und kennt keine Versionen.

- **Was:** Ein konsistenter `sqlite3 .backup` der Datenbank (`/stage/db.sqlite3`) plus das übrige Datenverzeichnis (`rsa_key*`, Anhänge, Sends, `config.json`; ohne `icon_cache` und `tmp`) in ein restic-Repository auf dem NAS-Volume (PVC `vaultwarden-restic`, StorageClass `nas`, 5 Gi). Aufbewahrung: 7 tägliche, 4 wöchentliche, 6 monatliche Snapshots (`restic forget --prune`); danach `restic check --read-data-subset=5%`.
- **Einrichten (einmalig):** `./scripts/seal-restic-password.sh` fragt das Repository-Passwort ab (leer = zufällig, wird einmal angezeigt), versiegelt es als `vaultwarden-restic` und schaltet `resticBackup.enabled` in `argocd/apps/tech/vaultwarden/values.yaml` ein. Das Passwort in den Passwortmanager legen, **ohne es sind alle Snapshots unlesbar**. Danach Merge. Der Job legt das Repository beim ersten Lauf an (`restic init`).
- **Prüfen:** Ersten Lauf auslösen: `kubectl -n vaultwarden create job --from=cronjob/vaultwarden restic-test`, `kubectl -n vaultwarden logs job/restic-test` (endet mit `fertig:`), danach `kubectl -n vaultwarden delete job restic-test`. Der Alarm `CapulusBackupStale` meldet, wenn der letzte Erfolg über 30 Stunden zurückliegt, `CapulusBackupFailed` bei einem fehlgeschlagenen Lauf ([nutzung](../../capulus-operator/01000_Nutzung/01001_Nutzung.md#metriken-und-alerts)).
- **Snapshots ansehen und Wiederherstellung testen (vierteljährlich, nicht im Live-Datenverzeichnis):**

```bash
kubectl -n vaultwarden apply -f - <<'YAML'
apiVersion: v1
kind: Pod
metadata:
  name: restic-restore-test
spec:
  restartPolicy: Never
  containers:
    - name: restic
      image: alpine:3.24
      command: ["sh", "-c", "apk add --no-cache restic sqlite >/dev/null && restic snapshots && restic restore latest --target /restore && ls -R /restore | head -20 && sqlite3 /restore/stage/db.sqlite3 'select count(*) from users' ; sleep 3600"]
      env:
        - name: RESTIC_REPOSITORY
          value: /repo
        - name: RESTIC_CACHE_DIR
          value: /tmp/cache
        - name: RESTIC_PASSWORD
          valueFrom:
            secretKeyRef: {name: vaultwarden-restic, key: password}
      volumeMounts:
        - {name: repo, mountPath: /repo, readOnly: true}
        - {name: restore, mountPath: /restore}
  volumes:
    - name: repo
      persistentVolumeClaim: {claimName: vaultwarden-restic}
    - name: restore
      emptyDir: {}
YAML
kubectl -n vaultwarden logs -f pod/restic-restore-test
kubectl -n vaultwarden delete pod restic-restore-test
```

Ein echtes Zurückspielen in das Datenverzeichnis läuft weiter über die Rolle `vaultwarden_restore` (aus dem Spiegel); eine Umstellung der Rolle auf `restic restore` und das Abschalten des Spiegel-Jobs ist der nächste Schritt, sobald ein Restore-Test aus dem Repository bestanden ist.

---

## restic für n8n (im Cluster)

n8n hat einen eigenen, verschlüsselten und versionierten Backup-Job (`n8n-restic-backup`, täglich 02:20, TECH-Cluster, Namespace `n8n`). Er entstand, weil die n8n-Daten nach dem Umzug von NFS auf `local-path` (SQLite blockierte auf NFS, siehe [02012_N8n](../02000_Tech/02700_Automatisierung/02701_N8n/index.md#architektur)) nur noch auf der SSD des Nodes `homeserver` liegen. Aufbau wie bei Vaultwarden, Chart-Dateien `restic-cronjob.yaml`, `restic-pvc.yaml` und `restic-sealedsecret.yaml` unter `argocd/apps/tech/n8n/templates/`, alles hinter `resticBackup.enabled` (Standard `false`).

- **Was:** Ein konsistenter Schnappschuss der Datenbank per `VACUUM INTO` (`/stage/database.sqlite`, danach `pragma integrity_check`, der Job bricht bei einem anderen Ergebnis als `ok` ab) plus das übrige Datenverzeichnis in ein restic-Repository auf dem NAS-Volume (PVC `n8n-restic`, StorageClass `nas`, 5 Gi). Wichtig darin: `config` mit dem Verschlüsselungsschlüssel der n8n-Credentials (ohne ihn sind alle gespeicherten Zugangsdaten in der Datenbank unlesbar), `whatsapp-session` (sonst muss der QR-Code neu gekoppelt werden), `nodes` und `ssh`. Vor dem Backup entfernt `restic unlock` Sperren, die seit 30 Minuten nicht erneuert wurden (Reste abgebrochener Läufe). Aufbewahrung: 7 tägliche, 4 wöchentliche, 6 monatliche Snapshots (`restic forget --prune`); danach `restic check --read-data-subset=5%`.
- **Ausgeschlossen:** `binaryData` (Zwischenablage der Ausführungen), `n8nEventLog*`, `crash.journal`, die Datenbankdateien im Quellverzeichnis (ersetzt durch den Dump) und die Chromium-Caches (`Cache`, `Code Cache`, `GPUCache`, `DawnGraphiteCache`, `DawnWebGPUCache`, `GPUPersistentCache`). Die Größe bestimmt der Datenbank-Dump, er wächst mit den gespeicherten Ausführungen (2026-12-09: 1,8 GB, siehe [02012_N8n](../02000_Tech/02700_Automatisierung/02701_N8n/index.md#architektur)).
- **Einrichten (einmalig):** `./scripts/seal-restic-password.sh n8n` fragt das Repository-Passwort ab (leer = zufällig, wird einmal angezeigt), versiegelt es als `n8n-restic` für den Namespace `n8n` und schaltet `resticBackup.enabled` in `argocd/apps/tech/n8n/values.yaml` ein. Das Passwort in den Passwortmanager legen, **ohne es sind alle Snapshots unlesbar**. Danach Merge. Der Job legt das Repository beim ersten Lauf an (`restic init`).
- **Prüfen:** Ersten Lauf auslösen: `kubectl -n n8n create job --from=cronjob/n8n-restic-backup restic-test`, `kubectl -n n8n logs job/restic-test` (endet mit `fertig:`), danach `kubectl -n n8n delete job restic-test`. Den Testjob nicht löschen, solange der Pod noch `ContainerCreating` ist. Der Alarm `BackupJobStale` (Name enthält `backup`) meldet, wenn der letzte Erfolg über 30 Stunden zurückliegt.
- **Der Job läuft auf `homeserver`:** Das PVC `n8n-data` ist `local-path` und damit an den Node gebunden, der Scheduler setzt den Backup-Pod automatisch dorthin. Er hängt das Datenverzeichnis schreibbar ein, weil SQLite im WAL-Modus zum Lesen die Datei `-shm` öffnen können muss. Die Pod-Labels tragen bewusst einen eigenen Namen (`n8n-restic-backup`), damit der Service `n8n` den Backup-Pod nicht als Ziel auswählt.
- **Laufzeitgrenze:** Ein Lauf dauert rund 5 Minuten und wird nach 1 Stunde abgebrochen (`resticBackup.activeDeadlineSeconds`). Der Job gilt dann als fehlgeschlagen ([Hintergrund](../09000_Hintergruende/09004_HelmChartsTech.md#n8n)).
- **Speicher:** Limit 1 GiB (`resticBackup.resources` in `argocd/apps/tech/n8n/values.yaml`). restic installiert der Job per `apk add` aus dem Alpine-Image, die restic-Version hängt also am Image-Tag (Alpine 3.24: restic 0.18.1, Alpine 3.25: restic 0.20.0). Endet ein Lauf mit `OOMKilled` (im Log zuletzt `using parent snapshot …`, auf der Konsole von `homeserver` `Memory cgroup out of memory: Killed process … (restic)`), das Limit anheben.
- **Snapshots ansehen und Wiederherstellung testen (vierteljährlich, nicht im Live-Datenverzeichnis):**

```bash
kubectl -n n8n apply -f - <<'YAML'
apiVersion: v1
kind: Pod
metadata:
  name: restic-restore-test
spec:
  restartPolicy: Never
  containers:
    - name: restic
      image: alpine:3.24
      command: ["sh", "-c", "apk add --no-cache restic sqlite >/dev/null && restic snapshots && restic restore latest --target /restore && ls -R /restore | head -20 && sqlite3 /restore/stage/database.sqlite 'select count(*) from workflow_entity; select count(*) from credentials_entity' ; sleep 3600"]
      env:
        - name: RESTIC_REPOSITORY
          value: /repo
        - name: RESTIC_CACHE_DIR
          value: /tmp/cache
        - name: RESTIC_PASSWORD
          valueFrom:
            secretKeyRef: {name: n8n-restic, key: password}
      volumeMounts:
        - {name: repo, mountPath: /repo, readOnly: true}
        - {name: restore, mountPath: /restore}
  volumes:
    - name: repo
      persistentVolumeClaim: {claimName: n8n-restic}
    - name: restore
      emptyDir: {}
YAML
kubectl -n n8n logs -f pod/restic-restore-test
kubectl -n n8n delete pod restic-restore-test
```

- **Echtes Zurückspielen:** n8n auf 0 skalieren (der ArgoCD-Selbstheilungslauf setzt Replicas zurück, dafür den `argocd-application-controller` kurz anhalten, siehe [00001_NasStorage](00001_NasStorage.md#migrations-runbook-hdd-worker-0sda--nas-nas)), den Restore in ein leeres `local-path`-PVC schreiben, `stage/database.sqlite` als `database.sqlite` ins Datenverzeichnis legen (ohne `-wal` und `-shm`), `config` und `whatsapp-session` aus `source/` übernehmen, Besitzer auf `1000:1000` setzen, n8n wieder hochskalieren.

---

## restic für Uptime Kuma (im Cluster)

Uptime Kuma (SQLite `kuma.db` auf `local-path`) sichert täglich um 02:50 über das `Backup` `uptime-kuma` des capulus-operators in ein restic-Repository auf dem NAS-Volume (PVC `uptime-kuma-restic`, StorageClass `nas`, 2 Gi). Der Operator macht erst einen konsistenten `sqlite3 .backup` samt `integrity_check`, dann sichert restic das Datenverzeichnis ohne die Live-Datenbank. Aufbewahrung 7 tägliche, 4 wöchentliche, 6 monatliche Snapshots. Chart-Dateien `restic-backup.yaml`, `restic-pvc.yaml`, `restic-sealedsecret.yaml` unter `argocd/apps/tech/uptime-kuma/templates/`, alles hinter `resticBackup.enabled` (Standard `false`).

- **Einrichten (einmalig):** `./scripts/seal-restic-password.sh uptime-kuma`, Passwort in den Passwortmanager legen, **ohne es sind alle Snapshots unlesbar**, danach Merge.
- **Prüfen:** `kubectl -n uptime-kuma create job --from=cronjob/uptime-kuma restic-test`, `kubectl -n uptime-kuma logs job/restic-test` (endet mit `fertig:`), danach `kubectl -n uptime-kuma delete job restic-test`. `kubectl -n uptime-kuma get backup` zeigt Phase und letzten Erfolg, `CapulusBackupStale` meldet nach 30 Stunden ohne Erfolg.
- **Wiederherstellung:** wie bei [Vaultwarden](#restic-für-vaultwarden-im-cluster) mit einem Test-Pod, Secret `uptime-kuma-restic` und PVC `uptime-kuma-restic`; die Datenbank liegt im Snapshot unter `stage/data/kuma.db`.

---

## restic für Zammad (im Cluster)

Zammad (PostgreSQL auf `local-path`, Anhänge liegen in der Datenbank, `storageVolume` ist aus) sichert täglich um 03:00 über das `Backup` `zammad` in ein restic-Repository (PVC `zammad-restic`, StorageClass `nas`, 10 Gi). Der Operator zieht per `pg_dump -Fc` einen konsistenten Dump von `zammad_production` (Host `zammad-postgres`, Passwort aus `zammad-secrets`), restic sichert ihn. Redis und Memcached sind Cache und werden nicht gesichert. Chart-Dateien unter `argocd/apps/tech/zammad/templates/restic-*.yaml`, hinter `resticBackup.enabled` (Standard `false`).

- **Einrichten (einmalig):** `./scripts/seal-restic-password.sh zammad`, Passwort in den Passwortmanager legen, danach Merge.
- **Prüfen:** `kubectl -n zammad create job --from=cronjob/zammad restic-test`, Logs mit `kubectl -n zammad logs job/restic-test`, danach den Job löschen.
- **Wiederherstellung:** Dump mit einem Test-Pod wie bei Vaultwarden aus dem Snapshot holen (`stage/postgres/zammad_production.dump`), dann `pg_restore --clean --if-exists -d zammad_production` in eine leere oder neu angelegte Datenbank, Zammad vorher auf 0 skalieren.

---

## Fehlerbehebung

**Task Scheduler zeigt Fehler / Backup läuft nicht:**

```bash
# UGOS-Task-Log prüfen (Systemsteuerung → Task Scheduler → Aufgabe → Ergebnis anzeigen)
# Manueller Testlauf per SSH, um die konkrete Fehlermeldung zu sehen:
ssh admin@192.168.178.97
sh /pfad/zum/backup-skript.sh
```

**`restic: repository not found` / falsches Passwort:**

Pfad in `RESTIC_REPOSITORY` und das in Schritt 1 vergebene Passwort
gegenprüfen — beides muss exakt zum ursprünglichen `init`-Aufruf passen.

**USB-Platte nicht eingehängt nach NAS-Neustart:**

UGOS-Einstellung für automatisches Einhängen externer Geräte prüfen
(Speicher-Manager → Externe Geräte → Automatisch einhängen), sonst
schlägt der nächste geplante Task fehl, weil der Mount-Pfad fehlt.

---

## Relevante Links

- [restic-Dokumentation](https://restic.readthedocs.io)
- [NAS-Storage (UGREEN NAS)](00001_NasStorage.md)
- [Immich](../01000_Prod/01100_Dateien/01102_Immich/index.md)
- [Vaultwarden](../02000_Tech/02900_Admin/02903_Vaultwarden/index.md)
