# Wiki.js

> **Cluster:** PROD · Ordner `argocd/apps/prod/wikijs/` und `argocd/apps/prod/wiki-docs-sync/` · URL `https://wiki.prod.homeserver` und `https://wiki-prod.pkr-lab.de`. `kubectl`-Befehle in diesem Doc gelten für den PROD-Cluster ([Zugriff je Cluster](../../../../capulus-ansible/04000_Betriebssystem/04002_Overview.md#kubectl-zugriff-je-cluster)).

Wiki.js ist ein Open-Source-Wiki/Knowledge-Base-System mit Markdown-Editor,
eingebauten Benutzergruppen und pfadbasierten Zugriffsregeln (Page Rules).
Die Deployment-Konfiguration liegt unter `argocd/apps/prod/wikijs/`. Die Inhalte kommen aus dem Docs-Repo `pkr-lab-docs` und werden vom CronJob `wiki-docs-sync` gespiegelt, siehe [wiki-sync](../../../0b000_Projekt/0b006_WikiSync.md); Änderungen am Inhalt macht man im Docs-Repo, nicht im Wiki.

---

## Übersicht

| Komponente        | Technologie                            | Namespace |
|--------------------|-----------------------------------------|-----------|
| Wiki.js App        | Node.js (ghcr.io/requarks/wiki)         | `wikijs`  |
| Datenbank          | PostgreSQL 16 (eigenes Deployment)      | `wikijs`  |
| Ingress            | Traefik                                 | `wikijs`  |
| Secrets            | SealedSecrets                           | `wikijs`  |
| Persistenz         | StorageClass `nas` (UGREEN NAS, NFS)    | —         |

Wiki.js speichert **sämtliche** Inhalte — Seiten, Versionshistorie und
hochgeladene Assets (Bilder, PDFs, etc.) — direkt in PostgreSQL. Der
Wiki.js-Pod selbst ist zustandslos und braucht kein eigenes PVC; nur
PostgreSQL benötigt Persistenz. PostgreSQL läuft mit `storageClassName: nas`
(siehe [capulus-core/00000_Hardware/00001_NasStorage.md](../../../00000_Hardware/00001_NasStorage.md)) — keine NodeAffinity
mehr nötig, damit liegen alle Wiki-Daten auf dem NAS statt auf der
Homeserver-System-SSD.

> **Warum kein Bitnami-PostgreSQL-Subchart wie bei Zammad?**
> Bitnami hat im August 2025 sein kostenloses Chart-Katalog-Angebot stark
> eingeschränkt (Legacy-Images ohne weitere Updates, neue Versionen nur noch
> per Subscription). Für eine einzelne, kleine Wiki-Datenbank reicht ein
> schlankes eigenes Deployment mit dem offiziellen `postgres`-Image —
> weniger Abhängigkeiten, kein Risiko durch zukünftige Bitnami-Breaking-Changes.

---

## Voraussetzungen

- ArgoCD läuft und das Root-ApplicationSet ist aktiv (`argocd/bootstrap/root-applicationset.yaml`)
- Sealed-Secrets Controller ist installiert (`argocd/apps/tech/sealed-secrets/`)
- **`nas-storage`-App ist deployt** (`argocd/apps/tech/nas-storage/`) und die
  StorageClass `nas` existiert: `kubectl get storageclass nas`
- **NAS ist online und der NFS-Export erreichbar** (siehe
  [capulus-core/00000_Hardware/00001_NasStorage.md](../../../00000_Hardware/00001_NasStorage.md)) — sonst bleibt die
  PostgreSQL-PVC auf `Pending`
- `kubeseal` CLI ist lokal installiert
- `kubectl` ist mit dem Cluster verbunden

---

## Schritt 1 — Secret versiegeln

Vor dem ersten Deployment muss das Datenbank-Passwort versiegelt werden.
Im Gegensatz zu Zammad reicht hier **ein** Wert für **einen** Secret-Key —
sowohl PostgreSQL (`POSTGRES_PASSWORD`) als auch Wiki.js (`DB_PASS`) lesen
denselben Key `db-password` aus demselben Secret.

```bash
# Passwort generieren
DB_PASS=$(openssl rand -base64 32 | tr -d '=+/' | head -c 32)
echo "DB_PASS: $DB_PASS"   # sicher speichern (z. B. Passwort-Manager)

# Versiegeln
echo -n "$DB_PASS" | kubeseal --raw \
  --namespace wikijs \
  --name wikijs-secrets \
  --controller-namespace sealed-secrets \
  --controller-name sealed-secrets-controller
```

Die Ausgabe in `argocd/apps/prod/wikijs/values.yaml` eintragen:

```yaml
secrets:
  enabled: true
  name: wikijs-secrets
  encryptedDbPassword: "<Ausgabe von kubeseal>"
```

> **Wichtig:** Niemals Klartext-Passwörter committen — nur den versiegelten Ciphertext-Blob.

---

## Schritt 2 — Deployment via ArgoCD

Nach dem Commit der Änderungen erkennt das Root-ApplicationSet den neuen Ordner
`argocd/apps/prod/wikijs/` automatisch und erstellt die ArgoCD-Application.

```
ArgoCD → Home → wikijs
Status: Syncing → Healthy
```

Sync-Fortschritt beobachten:

```bash
kubectl get pods -n wikijs -w
```

Erwartete Reihenfolge:
1. `wikijs-postgresql-*` startet zuerst (PVC auf `nas`, kein Node-Pin mehr)
2. `wikijs-*` (App-Pod) — verbindet sich mit PostgreSQL und führt beim ersten
   Start automatisch die DB-Migrationen durch (kann 1–2 Minuten dauern)

> Falls `wikijs-postgresql-*` dauerhaft `Pending` bleibt: das NAS ist
> offline oder die `nas`-StorageClass fehlt — siehe
> [capulus-core/00000_Hardware/00001_NasStorage.md](../../../00000_Hardware/00001_NasStorage.md) → Fehlerbehebung.

**DNS:** Wiki.js läuft im **PROD**-Cluster, deshalb steht `wiki.prod.homeserver` in
`dnsmasq_prod_vm_hosts` (`capulus-ansible/group_vars/all.yml`) und zeigt auf die PROD-VM (`.99`); die
allgemeine Wildcard `address=/homeserver/<server-ip>` würde auf TECH zeigen (siehe
[capulus-core/05000_Netzwerk/05006_DomainTiers.md](../../../05000_Netzwerk/05006_DomainTiers.md#dns-tier-und-cluster-sind-zwei-verschiedene-dinge)).

---

## Schritt 3 — Ersten Admin-Account anlegen

1. Browser öffnen: `https://wiki.prod.homeserver`
2. Setup-Wizard durchlaufen:
   - **Site-Titel** vergeben
   - **Admin-Account**: E-Mail + Passwort festlegen
   - Telemetrie-Einstellung nach Wunsch
3. Login mit den im Wizard erstellten Zugangsdaten

---

## Schritt 4 — Berechtigungskonzept: Bereiche mit unterschiedlichen Rechten

**Kurze Antwort auf die Ausgangsfrage:** Eine zweite App ist dafür **nicht**
nötig. Wiki.js bringt mit **Groups** + **Page Rules** genau dieses Feature
bereits eingebaut mit:

- Eine **Group** definiert globale Basis-Rechte (lesen/schreiben/verwalten)
  für ihre Mitglieder.
- Pro Group lassen sich zusätzlich **Page Rules** anlegen: pfadbasierte
  Regeln (z. B. "Pfad beginnt mit `vereins-intern/`"), die Lesen/Schreiben/
  Verwalten gezielt erlauben oder verweigern — unabhängig von den globalen
  Rechten der Group.
- Spezifischere Regeln überschreiben generischere; bei gleicher Spezifität
  gewinnt "Verweigern" gegen "Erlauben". Ohne explizite Erlaubnis ist eine
  Aktion **immer verweigert** (Default-Deny).

### 4.1 — Beispiel-Konzept: "öffentlich lesbar" + "intern voller Zugriff"

In Wiki.js (**Administration → Groups → Erstellen**) zwei Groups anlegen:

**Group "Lesend"**
1. Tab **Permissions**: nur `read:pages` global aktivieren
2. Tab **Page Rules → Erstellen**:
   - Pfad: `/` (oder gezielt `public/`), Match: `Start (Starts with)`
   - Berechtigung: `Lesen` → Erlauben
   - Optional: Pfad `intern/`, Match: `Start`, Berechtigung `Lesen` → **Verweigern**
     (überschreibt die generischere `/`-Regel für diesen Unterpfad)

**Group "Redaktion"**
1. Tab **Permissions**: `read:pages`, `write:pages`, `manage:pages`, `read:comments`, `write:comments` global aktivieren
2. Keine einschränkenden Page Rules nötig — volle Rechte überall

So entsteht z. B. ein öffentlich lesbarer Bereich (Checklisten, SOPs für
alle) und ein interner Bereich, den nur die Redaktion sehen und bearbeiten
kann — ein einziges Wiki, klar getrennte Sichtbarkeiten.

> Mehr Details zu Match-Typen (Starts With / Ends With / Regex / Exact) und
> Regel-Priorität: [docs.requarks.io/groups](https://docs.requarks.io/groups).

---

## Datenbank-Major-Upgrade (Postgres 16 → 18)

Gleiches Prinzip wie bei [Nextcloud](../../01100_Dateien/01101_Nextcloud/index.md#datenbank-major-upgrade-postgres-16--18):
ein reiner Tag-Bump auf `postgres:18-alpine` lässt den Pod crashloopen,
weil das bestehende Datenverzeichnis noch im Postgres-16-Format ist.
Hier zusätzlich zu beachten: `PGDATA` zeigt schon auf `pgdata_fixed` (nicht
`pgdata`) — Folge des Squash-Identity-Fixes weiter oben in dieser Datei
(NFS-Export squasht auf UID/GID `1000:10`). Für das Upgrade denselben
Trick anwenden, nur mit einem weiteren neuen Unterordner:

1. **Dump** (zusätzlich zum nächtlichen restic-Backup, siehe
   [capulus-core/00000_Hardware/00002_NasBackup.md](../../../00000_Hardware/00002_NasBackup.md)):
   ```bash
   kubectl -n wikijs exec deploy/wikijs-postgresql -- \
     pg_dump -U wikijs -Fc wiki > wikijs-pg16-$(date +%F).dump
   ```
2. Wiki.js auf 0 Replicas skalieren (`kubectl -n wikijs scale deploy/wikijs --replicas=0`).
3. In der Chart-Vorlage:
   - `values.yaml`: `postgresql.image.tag: "16-alpine"` → `"18-alpine"`
   - `templates/postgres-deployment.yaml`: `PGDATA` von
     `/var/lib/postgresql/data/pgdata_fixed` auf
     `/var/lib/postgresql/data/pgdata_fixed_pg18` ändern. `runAsUser`/
     `runAsGroup: 1000/10` bleiben unverändert — die Squash-Identität
     betrifft nur den Verzeichnis-Owner, nicht die Postgres-Version.
   - Committen/pushen, ArgoCD syncen lassen.
4. Dump zurückspielen (`kubectl cp` + `pg_restore -U wikijs -d wiki`,
   analog zu Nextcloud).
5. Wiki.js wieder hochskalieren, Login + ein paar Seiten prüfen.
6. **Rollback:** Schritt 3 revertieren, alter `pgdata_fixed`-Ordner liegt
   unangetastet auf derselben PVC.
7. Nach störungsfreier Testphase alten `pgdata_fixed`-Ordner aufräumen.

---

## Datenbank-Backup

Seit 2026-12-15 sichert ein CronJob die Datenbank (`argocd/apps/prod/wikijs`, Werte unter `backup`):

| Wert | Stand |
|---|---|
| CronJob | `wikijs-postgresql-backup`, täglich 03:30 Berlin (eine Stunde nach dem Nextcloud-Backup) |
| Inhalt | `pg_dump -F c` der Datenbank `wiki` mit dem Image des Postgres-Servers, Datei `wiki-<Datum>.dump`; zuerst `.dump.new`, umbenannt nur bei nicht leerem Ergebnis |
| Ablage | PVC `wikijs-postgresql-backup` (20 Gi, `nas`, `Delete=false`), die letzten 4 Dumps (`backup.keep`) |
| Dauer, Größe | etwa 8 Minuten, rund 2,3 GB je Dump |
| Zeitlimit | `activeDeadlineSeconds: 3600` |

Von Hand anstoßen: `kubectl -n wikijs create job --from=cronjob/wikijs-postgresql-backup <NAME>`, im Log erscheint am Ende `==> fertig: …`. Zurückspielen wie im Upgrade-Abschnitt (`pg_restore` in eine leere Datenbank, Dump vorher aus der Backup-PVC bereitstellen). Wächst die Datenbank, `backup.size` und `backup.keep` anpassen: Platzbedarf ist Dumpgröße mal `keep`.

## Datenbank-Major-Upgrade (Postgres 18 → 19)

Durchgeführt am 2026-12-15. Allgemeines Vorgehen: [00005_PostgresMajorUpgrade](../../../00000_Hardware/00005_PostgresMajorUpgrade.md). Der Dump entstand von Hand, weil das Chart damals noch keinen Backup-Job hatte. Seitdem gibt es einen ([Datenbank-Backup](#datenbank-backup)).

| Wert | Stand |
|---|---|
| Version | 18.7 → 19.0 (`postgres:19-alpine@sha256:5ff0…`) |
| `PGDATA` | `pgdata_fixed_pg18` → `pgdata_fixed_pg19` (gleiche PVC `wikijs-postgresql-data`, 20 Gi `nas`) |
| Größe | Datenbank 4 GB, Dump 2,2 GB, 91 Tabellen |
| Dauer | Dump etwa 9 Minuten, Restore etwa 4 Minuten, dazu Sync-Zeiten der drei PRs |
| Rollen | eine Rolle `wikijs` (Superuser), kein Globals-Dump nötig |

Ablauf in **drei PRs**, weil ArgoCD ein manuelles `kubectl scale` binnen einer Sekunde zurücksetzt (Self-Heal):

1. **Wiki stoppen** (PR 1): `wikijs.replicaCount: 0` und `wikijs.autoscaling.enabled: false` in `argocd/apps/prod/wikijs/values.yaml`. Der HPA muss mit aus, sonst skaliert er das Deployment wieder hoch. Prüfen, dass nur `wikijs-postgresql` läuft.
2. **Final-Dump** mit gestopptem Wiki, **auf der PVC** (nicht über `kubectl cp`, siehe Fallstricke), dazu Prüfsumme und Zeilenzahlen aller Tabellen:
   ```bash
   kubectl -n wikijs exec deploy/wikijs-postgresql -- sh -c 'mkdir -p /var/lib/postgresql/data/dumps && pg_dump -U wikijs -Fc wiki -f /var/lib/postgresql/data/dumps/wiki-pg18-final.dump && sha256sum /var/lib/postgresql/data/dumps/wiki-pg18-final.dump'
   ```
   ```bash
   kubectl -n wikijs exec deploy/wikijs-postgresql -- psql -U wikijs -d wiki -At -c "select format('select %L, count(*) from %I.%I', relname, schemaname, relname) from pg_stat_user_tables order by 1" | sed 's/$/;/' | kubectl -n wikijs exec -i deploy/wikijs-postgresql -- psql -U wikijs -d wiki -At -F ' ' > rows-wiki-pg18.txt
   ```
3. **Postgres wechseln** (PR 2): in `values.yaml` `postgresql.image.tag` auf `19-alpine@sha256:<DIGEST>`, in `templates/postgres-deployment.yaml` `PGDATA` auf `/var/lib/postgresql/data/pgdata_fixed_pg19`. `runAsUser`/`runAsGroup: 1000/10` bleiben (NFS-Squash, siehe oben). Nach dem Sync **vor** dem Restore prüfen: `select version();` zeigt 19.0 und `\dt wiki.*` ist leer.
4. **Restore aus der PVC**, genau einmal:
   ```bash
   kubectl -n wikijs exec deploy/wikijs-postgresql -- pg_restore -U wikijs --no-owner -d wiki /var/lib/postgresql/data/dumps/wiki-pg18-final.dump
   ```
   Danach die Zeilenzahlen noch einmal ziehen und gegen `rows-wiki-pg18.txt` vergleichen (`diff`, bei gestopptem Wiki **gleich**, auch `jobs` und `jobHistory`), dann `ANALYZE;` ausführen (nach einem Restore gibt es keine Planer-Statistiken).
5. **Wiki starten** (PR 3): Revert von PR 1 (`replicaCount: 1`, `autoscaling.enabled: true`). Prüfen: Log meldet `Using PostgreSQL v19.0.0`, Login, Seiten, Assets, Suche, eine Test-Änderung, der nächste Lauf von `wiki-docs-sync`.

**Restore-Test vorab** (Wegwerf-Pod `postgres:19-alpine@sha256:5ff0…` mit der PVC schreibgeschützt unter `/alt`): 89 von 91 Tabellen identisch. Abweichungen nur bei `jobHistory` und `jobs`, den Tabellen der Hintergrundjobs des laufenden Wikis. Sie fallen im echten Lauf mit gestopptem Wiki weg.

**Rollback:** Wiki aus lassen, PR 2 per Revert zurücknehmen (Tag `18-alpine@sha256:160c…`, `PGDATA` `pgdata_fixed_pg18`), Sync abwarten, dann Wiki starten. Der alte Ordner ist unverändert, etwa 10 Minuten. Es gehen nur Änderungen seit dem Stopp verloren, und die gibt es bei gestopptem Wiki nicht.

**Aufräumen:** `pgdata_fixed_pg18` und der Ordner `dumps/` (zwei Dumps zu je 2,2 GB) sind am 2026-12-15 gelöscht, nachdem der erste Lauf des neuen Backup-Jobs einen vollständigen PG-19-Dump (2,26 GB) geliefert hatte. Damit gibt es **keinen Rückweg auf PG 18** mehr, nur noch den Restore aus einem Dump des Backup-Jobs. Gelöscht per `kubectl exec` im laufenden Postgres-Pod (`rm -rf pgdata_fixed_pg18 dumps`), der aktive Ordner `pgdata_fixed_pg19` bleibt.

### Fallstricke

| Symptom | Ursache und Lösung |
|---|---|
| `kubectl exec -i … > datei` oder `kubectl cp` bricht bei 2 GB ab (`websocket 1006`, `connection reset by peer`), `pg_restore` meldet `end of file` | Der Dump läuft durch den API-Server. Im Pod auf die PVC schreiben und von dort restoren |
| `pg_restore` meldet 467 Fehler (`already exists`, `duplicate key`) | Er lief gegen eine gefüllte Datenbank, nicht gegen die neue. Zuerst `select version();` prüfen. Ein zweiter Lauf nach erfolgreichem Restore erzeugt dieselben Fehler und ändert nichts, ein Zeilenvergleich in dieser Lage beweist aber nichts, solange der Server noch 18 meldet |
| Wiki startet nach dem Stopp von selbst wieder | HPA noch an oder `kubectl scale` statt PR, ArgoCD setzt zurück |
| `wiki-docs-sync` schlägt während des Fensters fehl | Erwartet, solange das Wiki steht. Der nächste Lauf nach dem Start holt es nach |
| HPA zeigt direkt nach dem Start `<unknown>` | Die Metriken kommen erst nach einigen Sekunden |

---

## Troubleshooting

### Wiki.js-Pod startet, bleibt aber `Not Ready`

```bash
kubectl logs -n wikijs -l app.kubernetes.io/name=wikijs
```

Meist liegt es an einer noch laufenden DB-Migration (erster Start) oder
einer falschen `DB_HOST`/`DB_PASS`-Kombination.

### PostgreSQL-Pod startet nicht / `CrashLoopBackOff`

```bash
kubectl logs -n wikijs -l app.kubernetes.io/name=wikijs-postgresql
kubectl describe pod -n wikijs -l app.kubernetes.io/name=wikijs-postgresql
```

### SealedSecret wird nicht entschlüsselt

```bash
kubectl describe sealedsecret -n wikijs wikijs-secrets
kubectl logs -n sealed-secrets -l app.kubernetes.io/name=sealed-secrets
```

### PostgreSQL-PVC bleibt `Pending`

PostgreSQL läuft auf der `nas`-StorageClass (NFS, UGREEN NAS):

```bash
kubectl describe pvc -n wikijs wikijs-postgresql-data
kubectl -n nas-storage get pods
```

Details: [capulus-core/00000_Hardware/00001_NasStorage.md](../../../00000_Hardware/00001_NasStorage.md) → Fehlerbehebung.

---

## Ressourcenverbrauch (Richtwerte Home Lab)

| Komponente   | CPU Request | RAM Request | RAM Limit | Storage                |
|---------------|-------------|--------------|-----------|--------------------------|
| Wiki.js App   | 100m        | 256Mi        | 512Mi     | —                        |
| PostgreSQL    | 50m         | 256Mi        | 512Mi     | 20Gi (`nas`)             |
| **Gesamt**    | ~150m       | ~512Mi       | ~1Gi      | 20Gi auf dem NAS         |

Die 20Gi für PostgreSQL sind ein Startwert (Seiten + Assets liegen beide in
der DB) — bei Bedarf in `argocd/apps/prod/wikijs/values.yaml` unter
`postgresql.persistence.size` erhöhen.

---

## Autoskalierung (HPA)

Die Wiki.js-App-Komponente skaliert per HPA auf 1–3 Replicas (CPU 75% /
RAM 80%) — da Seiten und Assets vollständig in PostgreSQL liegen (kein
PVC am App-Pod), ist das ohne weitere Vorkehrungen (kein Affinity-Trick
nötig) sicher. PostgreSQL selbst bleibt unangetastet (Single-Writer,
kein HPA). Details für alle Apps: [../04000_Plattform/04004_HpaAutoscaling.md](../../../04000_Plattform/04004_HpaAutoscaling.md).

---

## Relevante Links

- [Wiki.js Dokumentation](https://docs.requarks.io)
- [Wiki.js — Groups & Permissions](https://docs.requarks.io/groups)
- [Wiki.js Docker-Installation](https://docs.requarks.io/install/docker)
- [Wiki.js GitHub Repository](https://github.com/requarks/wiki)
- [NAS-Storage (UGREEN NAS)](../../../00000_Hardware/00001_NasStorage.md)
- [DNS-Architektur (Wildcard `*.homeserver`)](../../../05000_Netzwerk/05001_DnsArchitecture.md)
- [ArgoCD Setup](../../../04000_Plattform/04002_Argocd.md)
