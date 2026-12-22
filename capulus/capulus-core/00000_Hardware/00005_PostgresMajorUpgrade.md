# Postgres-Major-Upgrade (allgemeine Anleitung)

Gilt für alle Postgres-Datenbanken in capulus-core (TECH: Mattermost, MDM, Zammad; PROD: Nextcloud, Wiki.js, Immich). App-spezifische Details und Beispiele stehen in den App-Docs, Abschnitt „Datenbank-Major-Upgrade“ ([Nextcloud](../01000_Prod/01100_Dateien/01101_Nextcloud/index.md), [Wiki.js](../01000_Prod/01200_Information/01201_Wikijs/index.md), [Immich](../01000_Prod/01100_Dateien/01102_Immich/index.md), [MDM](../02000_Tech/02800_Geraete/02801_Mdm/00004_Betrieb.md)).

---

## Grundsatz

- Ein reiner Tag-Wechsel reicht **nicht**. Postgres startet nicht mit dem Datenverzeichnis einer älteren Hauptversion. Ein Merge nach `main` rollt sofort aus, der Pod liefe in eine Crash-Schleife.
- Renovate-PRs für Postgres-Hauptversionen bleiben deshalb ungemergt, bis die Datenbank per Dump und Restore migriert ist. Ein Sprung über mehrere Hauptversionen (17 → 19) geht per Dump und Restore direkt.
- Das alte Datenverzeichnis bleibt unverändert als Rückweg liegen, mindestens 14 Tage.

## Reihenfolge

1. **Backup-Client zuerst.** `pg_dump` muss mindestens die Hauptversion des Servers haben. Das Image `backup.postgresImage` des [capulus-operator](../../capulus-operator/00000_Einrichtung/00002_Konfiguration.md) wird vor dem ersten Server-Upgrade angehoben, sonst scheitern die Backups der Server mit `server version mismatch`. `pg_dump` einer neueren Version sichert ältere Server problemlos.
2. Danach die Datenbanken einzeln, risikoärmste zuerst: TECH vor PROD, Nextcloud zuletzt und nur im Wartungsfenster.
3. Eine Datenbank vollständig abschließen (Backup, Upgrade, Verifikation, Doku), bevor die nächste folgt.

## Vorbereitung

| Schritt | Befehl oder Prüfung |
|---|---|
| Zielversion und Digest prüfen | `docker buildx imagetools inspect postgres:<N>-alpine`, Digest im Tag beibehalten (`<N>-alpine@sha256:…`) |
| Release Notes lesen | Änderungen an Image, `PGDATA`, Extensions, Passwort-Hashing, entfernten Parametern |
| Ist-Zustand | Version, Größe (`\l+`), PVC und StorageClass, `PGDATA` im Deployment, letzter erfolgreicher Backup-Lauf |
| Abhängige Apps | Wer verbindet sich? Alle müssen während des Umschaltens gestoppt sein |

## Backup (vor jeder Änderung)

```bash
kubectl -n <NAMESPACE> exec deploy/<DB-DEPLOYMENT> -- pg_dumpall -U <USER> --globals-only > globals-pg<ALT>-$(date +%F).sql
kubectl -n <NAMESPACE> exec deploy/<DB-DEPLOYMENT> -- pg_dump -U <USER> -Fc <DATENBANK> > <APP>-pg<ALT>-$(date +%F).dump
sha256sum globals-pg<ALT>-*.sql <APP>-pg<ALT>-*.dump
```

- Die Dateien liegen außerhalb des Pods und außerhalb des Repos. Passwörter nie in Befehle schreiben, Platzhalter `<PASSWORT>` verwenden.
- Zusätzlich ein Volume-Backup (restic-Lauf der App, wo vorhanden).
- **Große Datenbanken (mehrere GB):** Den Dump nicht über `kubectl exec` oder `kubectl cp` durch den API-Server holen, die Verbindung bricht ab (`websocket 1006`, `connection reset by peer`), und `pg_restore` meldet danach `end of file`. Stattdessen im Pod direkt auf die PVC schreiben (`pg_dump -Fc -f /var/lib/postgresql/data/dumps/<APP>-pg<ALT>.dump <DATENBANK>`, Ordner **neben** dem `PGDATA`-Unterordner, damit er den Pod-Wechsel übersteht) und dort `sha256sum` bilden. Für den Restore-Test die PVC in den Wegwerf-Pod schreibgeschützt einhängen.
- **Restore-Test:** Den Dump in einen Wegwerf-Pod mit der Zielversion einspielen und Zeilenzahlen mit dem Original vergleichen:
  ```bash
  kubectl -n <NAMESPACE> run pg-restore-test --image=postgres:<N>-alpine@sha256:<DIGEST> --restart=Never --env=POSTGRES_PASSWORD=<PASSWORT> -- sleep infinity
  ```
  Ohne bestandenen Test kein Upgrade. Den Wegwerf-Pod danach löschen.

## Upgrade

1. Schreibzugriffe stoppen. **Ein manuelles `kubectl scale` reicht nicht:** ArgoCD setzt `replicas` per Self-Heal binnen einer Sekunde zurück. Stattdessen `replicaCount: 0` per **eigenem, vorgelagertem PR** setzen (nicht im PR mit der Postgres-Änderung: Beim gemeinsamen Sync wird der alte Pod ersetzt, bevor der Final-Dump mit gestoppter App liegt) und prüfen, dass keine App-Pods laufen. Charts ohne `replicaCount`-Wert bekommen ihn vorher in einem kleinen PR (MDM: [00004_Betrieb](../02000_Tech/02800_Geraete/02801_Mdm/00004_Betrieb.md#postgres-hauptversion-wechseln)). Mit HPA (Nextcloud, Wiki.js) gehört `autoscaling.enabled: false` in denselben PR, sonst skaliert der HPA wieder hoch. Nextcloud zusätzlich `occ maintenance:mode --on`. Nach dem Restore stellt ein Folge-PR `replicaCount` zurück.
2. Letzten Dump ziehen, Prüfsumme bilden.
3. `PGDATA` auf einen **neuen, leeren** Unterordner `pgdata_pg<N>` setzen (oder neues Volume) und den Image-Tag mit Digest ändern. Beides im selben PR.
4. Nach dem Sync prüfen, dass der Server die neue Version meldet und die Datenbank **leer** ist. Dann den Dump **genau einmal** zurückspielen (`pg_restore -U <USER> -d <DATENBANK>`), Rollen aus dem Globals-Dump zuerst (`pg_dumpall --globals-only`). Gibt es mehrere Rollen (Nextcloud: `nextcloud` und `oc_admin`), den Restore **ohne** `--no-owner` ausführen, damit die Eigentümer erhalten bleiben. Bei langen Läufen ohne Ausgabe nicht ein zweites Mal starten und den Zeilenvergleich erst nach Ende des Prozesses ziehen.
5. App hochskalieren und prüfen.

## Verifikation

- Pod bereit, Logs ohne Fehler, App erreichbar, Login und typischer Ablauf geprüft.
- Zeilenzahlen und Größe wie vor dem Upgrade.
- Backup-Job der Datenbank läuft mit der neuen Version durch.

## Rückweg

| Auslöser | Maßnahme |
|---|---|
| Restore-Fehler, abweichende Zeilenzahlen, App-Fehler nach dem Start | App stoppen, `values.yaml` per Revert-PR auf alten Tag und alten `PGDATA` oder altes Volume, ArgoCD-Sync, prüfen |
| Altes Datenverzeichnis unbrauchbar | Dump zurückspielen |

Das alte Volume ist unverändert, es gehen nur Änderungen seit dem Stopp verloren. Deshalb vorher alle Schreibzugriffe stoppen.

## Aufräumen

Das alte Datenverzeichnis erst nach mindestens 14 Tagen störungsfreiem Betrieb löschen, per einmaligem Job.

## Fallstricke

| Symptom | Ursache |
|---|---|
| Pod startet nicht, `database files are incompatible with server` | Tag geändert, `PGDATA` zeigt noch auf das alte Verzeichnis |
| `pg_dump: aborting because of server version mismatch` | Backup-Image älter als der Server, siehe Reihenfolge |
| App läuft während Dump oder Restore weiter | ArgoCD hat `scale 0` zurückgesetzt, siehe Upgrade, Schritt 1. Vor dem Dump `kubectl get pods` prüfen |
| Zeilenzahl nach Restore höher als davor | Materialized Views werden beim Restore neu berechnet. Mit `select matviewname from pg_matviews` prüfen |
| `pg_restore` meldet hunderte Fehler `already exists` und `duplicate key` | Restore läuft gegen eine gefüllte Datenbank: entweder gegen den alten Server (Postgres-PR noch nicht ausgerollt, `select version()` prüfen) oder ein zweiter Lauf nach einem erfolgreichen. Es wird nichts doppelt eingefügt, aber ein darauf folgender Zeilenvergleich beweist nichts, solange der Server nicht die neue Version meldet |
| Renovate-PR wird gemergt | Rollt sofort aus, Rückweg wie oben. Passiert ist das mit dem Nextcloud-Image-PR (Entwurf mit Warnhinweis, trotzdem gemergt, siehe [01002_Nextcloud](../01000_Prod/01100_Dateien/01101_Nextcloud/index.md#app-update-bleibt-im-wartungsmodus-hängen-needsdbupgrade-true-503)). Seitdem legt Renovate Postgres-Major-PRs und den Nextcloud-Image-PR erst nach Freigabe im Dependency Dashboard an (`dependencyDashboardApproval` in `renovate.json`), die Freigabe ist der Startschuss für diese Anleitung |

## Bisherige Upgrades

| Datenbank | Von → nach | Datum | Verfahren | Hinweis |
|---|---|---|---|---|
| capulus-operator (nur `pg_dump`-Image) | 18 → 19 | 2026-12-15 | Tag-Wechsel, keine Datenbank | zuerst, damit Backups der Server weiterlaufen |
| Mattermost (TECH) | 18 → 19 | 2026-12-15 | Dump/Restore, neuer `PGDATA`-Unterordner `pgdata_pg19` auf derselben PVC | [09004_HelmChartsTech](../09000_Hintergruende/09004_HelmChartsTech.md#mattermost) |
| MDM (TECH) | 17 → 19 | 2026-12-15 | Dump/Restore, `pgdata_pg19` auf derselben PVC, mehrere PRs (Clients stoppen, Postgres, Clients starten) | [00004_Betrieb](../02000_Tech/02800_Geraete/02801_Mdm/00004_Betrieb.md#postgres-hauptversion-wechseln) |
| Wiki.js (PROD) | 18 → 19 | 2026-12-15 | Dump auf der PVC, Restore aus der PVC, `pgdata_fixed_pg19` auf derselben PVC, drei PRs (Wiki stoppen, Postgres, Wiki starten), Datenbank 4 GB | [01005_Wikijs](../01000_Prod/01200_Information/01201_Wikijs/index.md#datenbank-major-upgrade-postgres-18--19) |
| Nextcloud (PROD) | 18 → 19 | 2026-12-15 | Dump und Globals auf der PVC, `pgdata_pg19` auf derselben PVC, drei PRs (Nextcloud stoppen mit HPA aus, Postgres, Nextcloud starten), vorher hing ein App-Update im Wartungsmodus | [01002_Nextcloud](../01000_Prod/01100_Dateien/01101_Nextcloud/index.md#datenbank-major-upgrade-postgres-18--19) |
