# Helm-Charts im PROD-Cluster — Hintergründe

Begründungen zu `argocd/apps/prod/*`. Vieles gilt wie im TECH-Cluster und steht in [09004_HelmChartsTech](09004_HelmChartsTech.md) (HPA mit
`replicas: null`, `local-path`, Squash, Root-Container, Zertifikate). Hier stehen die Besonderheiten der PROD-Kopien und der PROD-Apps.
Die Datenmigration von TECH nach PROD steht in [09003_ArgocdUndBootstrap](09003_ArgocdUndBootstrap.md#migrationen-argocdbootstrap-prodmigrations).

---

## Regeln für alle PROD-Kopien

- **Nie mit leeren Volumes starten.** Die PROD-Kopien (Nextcloud, Immich, Paperless-ngx, Wiki.js, Xibo) sind am **2026-09-19** aus TECH
  übernommen worden ([migrations/README](../04000_Plattform/04009_BootstrapProdMigrations.md)). Ein Start mit leerem Volume legt eine neue
  Datenbank, neue Konten und neue Secrets an. Beim Umschalten (Teil B der Migration) steht die App während der Endkopie auf `0`, weil der
  Kopier-Job das Zielvolume leert, danach auf `1`. Die Postgres-/MySQL-Deployments haben einen eigenen Schalter (`replicas: 0` = gestoppt, für
  Umzug oder Wartung).
- **Release-Name = Ordnername.** Secrets, PVCs und Deployments heißen in PROD wie in TECH, damit namensgebundene SealedSecrets passen
  ([09003_ArgocdUndBootstrap](09003_ArgocdUndBootstrap.md#prod-im-hub-argocdbootstrap-prod)).
- **SealedSecrets sind mit dem PROD-Schlüssel versiegelt**, nicht mit dem TECH-Schlüssel (`scripts/reseal-for-prod.sh`, siehe
  [09003_ArgocdUndBootstrap](09003_ArgocdUndBootstrap.md#sealedsecrets-fallstricke-beim-versiegeln)).
- **Keine Node-Vorgabe.** TECH pinnt `local-path`-Apps auf `homeserver`, in PROD gibt es nur die `prod-vm`.
- **NetworkPolicy `default-ingress` je App-Namespace** (`templates/networkpolicy.yaml`, Schalter `networkPolicy.enabled`). PROD hatte bis zum 2026-10-17 keine einzige Policy, ein kompromittierter Pod
  erreichte jeden anderen Pod. Die Policy erlaubt Ingress nur aus dem eigenen Namespace, aus `kube-system` (Traefik) und aus den Namespaces in `networkPolicy.extraIngressNamespaces`. Anders als in TECH
  fehlen `monitoring` (PROD hat keinen) und `cloudflared`: Der PROD-Tunnel ruft nur Traefik auf, nie einen App-Service direkt. In TECH war genau diese Annahme der Grund für den Tunnel-Ausfall vom
  13.08.2026 ([06003_NetworkPolicies](../06000_Sicherheit/06003_NetworkPolicies.md#incident-während-des-rollouts-cloudflare-tunnel-ausfall)). **Wer einen Pod hinzufügt, der einen anderen Namespace direkt aufruft** (wie
  `wiki-docs-sync` → `wikijs`), trägt dessen Namespace im Ziel-Chart unter `extraIngressNamespaces` ein, sonst kommt der Aufruf ohne Fehlermeldung nicht an (Timeout). Nach jeder Änderung beide Wege testen:
  den internen Host (`*.prod.homeserver`) und den öffentlichen über den Tunnel (`*.pkr-lab.de`). Ohne Policy bleiben bewusst `kube-system`, `cert-manager` (der API-Server ruft den Webhook auf),
  `sealed-secrets`, `cloudflared` und die beiden NFS-Provisioner.
- **Externe Hosts** laufen über den eigenen PROD-Tunnel (`homeserver-prod`, [09004_HelmChartsTech](09004_HelmChartsTech.md#cloudflared)). Bei der PROD-Kopie von
  `demo-app` fiel `demo-prod.pkr-lab.de` vorerst weg, weil cloudflared `*.pkr-lab.de` auf den Traefik in TECH routet und PROD (noch) nicht kannte.
- PROD-Apps haben kein zentrales SSO, weder Authentik-Middleware noch -Outpost (beides im Oktober 2026 entfernt). Es schützt nur die eigene Anmeldung der App.

---

## Nextcloud

- **Version nicht ungeprüft hochziehen.** Tatsächlich auf der PVC installiert ist `34.0.2.1` (geprüft am 2026-08-17 mit
  `require version.php; implode(".", $OC_Version)` gegen die echte `html`-PVC). Ein Tag-Wechsel löst beim nächsten Pod-Start Nextclouds
  Upgrade-Pfad aus, und der ist auf diesem NAS aktuell fatal. **Rollback 2026-08-30:** Renovate-PR #201 hob den Tag automatisiert auf
  `34.0.3-apache` an, der Pod ging in den endlosen `CrashLoopBackOff` (siehe unten), zurückgesetzt auf `34.0.2-apache`. Das Image ist in
  `renovate.json` pausiert. Bis ein sicherer Upgrade-Weg (z. B. Primärspeicher auf S3/MinIO, [01002_Nextcloud](../01000_Prod/01100_Dateien/01101_Nextcloud/index.md))
  existiert, wird der Tag **nur manuell und vorsichtig** angehoben.
- **Warum das Upgrade scheitert (`all_squash`):** Der offizielle Entrypoint wählt seine `rsync`-Optionen für den App-Code-Sync anhand von `id -u`. Als
  root nutzt er `-rlDog --chown www-data:www-data` und versucht Owner/Group auf **jeder einzelnen** der tausenden App-Dateien zu setzen, sobald
  `version.php` auf der PVC von der Image-Version abweicht. Unter `all_squash` schlägt jeder `chown` mit „Operation not permitted“ fehl, `rsync` endet mit
  Exit 23, der Container crasht, bei jedem Neustart erneut (empirisch reproduziert mit dem Tag-Bump auf 34.0.3, Troubleshooting in 01002_Nextcloud). Als
  Nicht-root wählt der Entrypoint die `chown`-freie Variante (`-rlD`). Das wurde geprüft und verworfen: Das Image ist nicht für beliebige
  Nicht-root-UIDs gebaut, z. B. ist `/usr/local/etc/php/conf.d/` nur für root beschreibbar, dort schreibt der Entrypoint u. a. die Redis-Session-Config
  hinein („Permission denied“ schon vor dem App-Sync, per Testpod verifiziert). Root beizubehalten ist deshalb die einzig praktikable Option.
- Das Apache-Image läuft als root (kein `USER`, der Apache-Master-Prozess braucht Port 80), analog zu Vaultwarden ohne `runAsNonRoot`. Ein früherer
  Kommentar nahm an, der `nas`-Export sei mit `no_root_squash` freigegeben, das ist seit dem Umstieg auf `all_squash` überholt.
- **Mehrere App-Pods sind sicher**, obwohl `html`/`data` `ReadWriteOnce`-PVCs sind: Nextcloud nutzt ein eigenes Redis (per `REDIS_HOST` verdrahtet) für
  verteiltes Datei-Locking. Solange der Storage geteilt **und** das Locking extern ist, unterstützt die Architektur mehrere Pods. Wegen RWO/NFS zusätzlich
  `podAffinity`, damit alle Replicas auf demselben Node laufen (die Affinity steht fest im Deployment-Template, kein konfigurierbarer Wert mehr). Das Redis
  hat keine PVC: Locks und Transactional-Cache sind bei einem Neustart unkritisch und werden neu aufgebaut.
- `trustedDomains` enthält den internen Host (`*.homeserver`, Traefik) **und** den externen (Cloudflare). Ohne beide weist Nextcloud Requests mit
  „Access through untrusted domain“ ab. Die `overwrite*`-Einstellungen (`overwritehost`, `overwriteprotocol`, `overwrite.cli.url`) erzwingen den öffentlichen Host für alle
  generierten URLs (v. a. Freigabe-Links), unabhängig davon, über welchen Host man zugreift. Gesetzt wird das per `occ` aus dem PostSync-Reparatur-Job. In **PROD ist der Job aus**: `config.php` kommt
  aus TECH und ist schon korrekt, auf einem leeren Volume würde er scheitern.
- **Postgres:** Major-Upgrade 16 → 18 am 2026-08-30, 18 → 19 am 2026-12-15 (Dump/Restore, [01002_Nextcloud](../01000_Prod/01100_Dateien/01101_Nextcloud/index.md#datenbank-major-upgrade-postgres-18--19)). `PGDATA` in
  `postgres-deployment.yaml` zeigt seitdem auf `pgdata_pg19`, der Ordner `pgdata_pg18` ist am 2026-12-15 gelöscht, einen Rückweg auf PG 18 gibt es nicht mehr (nur Restore aus dem nächtlichen Backup). Zum Stoppen
  der App gehören `replicaCount: 0` **und** `autoscaling.enabled: false` per PR, der HPA würde sonst wieder hochskalieren. Die DB liegt auf `local-path`, Files und Blobs bleiben auf `nas`.

## Immich

- **Postgres** ist das offizielle `immich-app/postgres`-Image mit VectorChord: Das Standard-Postgres-Image reicht nicht, weil die Vektor-Ähnlichkeitssuche
  eine Extension braucht, die Immich selbst mitliefert. Major-Upgrade 14 → 16 am 2026-08-30 (Dump/Restore, [01001_Immich](../01000_Prod/01100_Dateien/01102_Immich/index.md)):
  Es gibt keinen exakten `pgvectors0.2.0`-Tag für Postgres 16 (GHCR-Tag-Liste geprüft), der nächste Treffer derselben `vectorchord0.4.3`-Familie ist
  `pgvectors0.2.1` (Patch-Bump, innerhalb des laut Immich-Doku unterstützten Bereichs VectorChord `>=0.3,<2.0`). `PGDATA` zeigt auf `pgdata_fixed_pg16`, der
  alte `pgdata_fixed`-Ordner ist Rollback-Fallback und kann nach ein paar störungsfreien Tagen aufgeräumt werden.
- **Server:** Mehr Pods helfen gegen Abstürze durch **viele gleichzeitige** Uploads (mehr parallele Job-Verarbeitung), lösen aber **nicht** das Problem, dass ein
  einzelnes sehr großes Foto oder Video mehr RAM braucht, als `resources.limits` erlaubt: dafür `limits.memory` anheben. Die Pods laufen per `podAffinity`
  immer auf demselben Node wie die vorhandenen Server-Pods, weil die `library`-PVC `ReadWriteOnce` ist.
- **Machine-Learning** (Gesichtserkennung, CLIP-Suche) ist reine CPU-Inferenz, kein GPU-Passthrough. `maxReplicas` ist bewusst niedriger als beim Server,
  jede Inferenz-Instanz belegt bis zu 4 CPU-Kerne und 4 Gi RAM. Co-Location per `podAffinity` wegen des `RWO`-Model-Caches.
- Der Redis/Valkey-Speicher (Job-Queue) hat **keine PVC**: Jobs werden bei einem Neustart aus der Postgres-Datenbank neu eingeplant. Die Empfehlung der Immich-Doku
  für Datenintegrität ist gesetzt. Der Postgres-Backup-CronJob liefert zusätzlich zum Datei-Backup (restic auf `immich-nas`) einen transaktionskonsistenten, einzeln
  rückspielbaren Dump ([0a008_MultiClusterEntwProdTech](../0a000_Planung/0a008_MultiClusterEntwProdTech.md)).
- Der Storage `immich-nas` ist mit `no_root_squash` exportiert, das Image läuft ohne erzwungenes `runAsNonRoot` (analog zu Nextcloud).
- **Externe Bibliothek** (optional, standardmäßig aus): direkter, read-only NFS-Mount für vorhandene Fotoordner (z. B. ein Massen-Export aus OneDrive), die nicht
  über die Upload-API laufen, sondern per Immichs „External Library“ eingelesen werden. Die Dateien bleiben als normale Ordnerstruktur auf dem NAS, ohne
  Duplikat in der `library`-PVC. Der Unterordner auf dem NAS muss vorher manuell angelegt werden ([01001_Immich](../01000_Prod/01100_Dateien/01102_Immich/index.md), „Externe Bibliothek“).

## Wiki.js und wiki-docs-sync

- Wiki.js speichert Seiten **und Assets** vollständig in PostgreSQL, der App-Pod braucht kein PVC und keine NodeAffinity (Postgres schon). Postgres-Major-Upgrade
  16 → 18 am 2026-08-30, 18 → 19 am 2026-12-15 (Verfahren: [01005_Wikijs](../01000_Prod/01200_Information/01201_Wikijs/index.md#datenbank-major-upgrade-postgres-18--19)). `PGDATA` = `pgdata_fixed_pg19`, der Ordner `pgdata_fixed_pg18` ist am 2026-12-15 gelöscht. Das Chart hat seit dem 2026-12-15 einen DB-Backup-Job (`wikijs-postgresql-backup`, täglich 03:30, die letzten 4 Dumps auf eigener PVC, siehe [01005_Wikijs](../01000_Prod/01200_Information/01201_Wikijs/index.md#datenbank-backup)).
  Das Postgres-Passwort ist **ein** Wert, den Postgres (`POSTGRES_PASSWORD`) und Wiki.js (`DB_PASS`) gemeinsam lesen.
- **`maxReplicas` ist auf 1 gedeckelt.** Die Seiten liegen zwar vollständig in PostgreSQL, aber Wiki.js cached den API-Enable-Status und die Key-Validierung offenbar
  pro Pod-Instanz ohne Sync zwischen Replicas (ohne Redis o. Ä.). Mehrere gleichzeitig aktive Pods führten zu inkonsistenten „API Key invalid“/„API disabled“-Fehlern
  beim wiki-docs-sync. Das Wiki selbst stoppt man mit `wikijs.autoscaling.enabled=false` plus `wikijs.replicaCount=0` per PR, nicht per `kubectl scale`: ArgoCD setzt `replicas` per Self-Heal binnen einer Sekunde zurück.
- **wiki-docs-sync:** Aufbau und Betrieb stehen in [wiki-sync](../0b000_Projekt/0b006_WikiSync.md). Begründungen zum Chart:
  - Der Code liegt im Repo capulus-wiki-sync und läuft als eigenes Image; das Chart enthält kein Skript mehr. Früher steckte `sync.py` in einem ConfigMap auf dem Standard-Image `python`, jede Skriptänderung war ein Chart-Commit und die Logik war nicht testbar.
  - Der CronJob läuft alle 15 Minuten. Der Sync lädt das Docs-Repo als **Tarball**: ein GitHub-API-Aufruf pro Lauf, egal wie viele Ordner das Repo hat. Das alte Contents-Listing brauchte einen Aufruf pro Ordner und lag damit schon am Limit für anonyme Anfragen (60/h). Der PAT (Secret `github-api-token`, `scripts/seal-github-token.sh`) ist deshalb nur noch Komfort und für private Repos nötig; er kommt aus einem **vorhandenen** Secret, das der Chart nicht anlegt.
  - `wikijs.url` ist der **interne ClusterIP-Service**, nicht die öffentliche Cloudflare-Tunnel-URL: Cloudflares Bot-Schutz blockt Requests von `urllib` (403, „error code 1010“), und der Sync-Job läuft ohnehin im selben Cluster wie Wiki.js.
  - **`locale` steht separat vom `pathPrefix`:** Wiki.js reserviert zweistellige Pfad-Segmente (z. B. `en`) für das Locale, es wird **nicht** Teil des `pathPrefix`, sondern von Wiki.js automatisch vor den Pfad gehängt.
  - Der Sync prüft die `responseResult` jeder Mutation. Früher blieb ein abgelehntes `create` oder `update` still, weil nur GraphQL-Fehler ausgewertet wurden.
  - Ein Lauf schreibt nur geänderte Seiten. Sonst entstünde bei jedem Lauf eine neue Wiki.js-Version jeder Seite.
  - `dryRun` ist beim Einführen an, weil der Sync alles unter dem Präfix löscht, was keine Quelle hat.
  - Der Wiki.js-API-Token liegt als SealedSecret `wiki-docs-sync-wikijs-token` im Chart-Template (Wiki.js: Administration → Utilities → API Access). Die Templates lesen keinen `secrets:`-Block aus den Values.
  - Die frühere NetworkPolicy-Ausnahme wiki-docs-sync → wikijs (`argocd_network_policy_extra_ingress`) gibt es nicht mehr: Beide Apps laufen in PROD, und dort gibt es keine Standard-Policy ([0a008_MultiClusterEntwProdTech](../0a000_Planung/0a008_MultiClusterEntwProdTech.md), [06003_NetworkPolicies](../06000_Sicherheit/06003_NetworkPolicies.md)).

## Xibo (xibosignage)

- **MySQL** ist ein eigenes Deployment mit dem offiziellen Image, **kein** Bitnami-Subchart (wie bei Wiki.js und Immich), mit Persistenz auf `nas`. Major-Upgrade 8.4 → 26.7
  am 2026-08-30 (Dump/Restore, [01006_Xibosignage](../01000_Prod/01200_Information/01202_Xibosignage/index.md)): Der `mountPath` zeigt seitdem per `subPath` auf `mysql-data-v26`, die alten
  8.4-Daten liegen als Rollback-Fallback an der PVC-Wurzel und können nach einigen störungsfreien Tagen aufgeräumt werden. Das DB-Passwort ist **ein** Wert, den
  MySQL und Xibo CMS gemeinsam lesen.
- **CMS-Container läuft mit Default-User (root):** Das offizielle `xibo-cms`-Image braucht beim ersten Start root. `entrypoint.sh` schreibt `/root/.my.cnf`, konfiguriert
  Apache/PHP/cron unter `/etc` und schreibt `web/settings.php` im Container-eigenen Rootfs. Mit erzwungenem `runAsUser: 1000` schlagen alle Schritte mit
  „Permission denied“ fehl (`CrashLoopBackOff`). Nur die Datenbank bekommt `runAsUser`/`runAsGroup`.
- **Zusatzdienste**, die die CMS-Oberfläche erwartet, auch wenn sie hier wenig nutzen: **XMR** (Xibo Message Relay, ZeroMQ-Broker zwischen CMS und Playern) ist für den
  Chromium-Kiosk-Ansatz (kein echter Xibo-Player) aktuell ungenutzt, aber Teil der offiziellen CMS-Referenzarchitektur. **Memcached** ist der Objekt-/Session-Cache
  (`CMS_USE_MEMCACHED`/`MEMCACHED_HOST`, `-m 15` = 15 MiB wie im offiziellen `docker-compose.yml`). **QuickChart** rendert Chart-Widgets serverseitig als PNG (optional).
- Der eingebaute Cron des CMS-Containers ist aktiviert: Er erledigt periodische Wartungs-Tasks (Layout-Status, Thumbnails, Stats-Aggregation, Player-Actions), ohne ihn bleiben
  Displays und Layouts nach dem ersten Sync nicht aktuell. Das Upload-Limit ist hoch gesetzt, damit große Fotos vom Handy oder NAS-Sync nicht daran scheitern. Weitere
  Variablen: `config.env.template` im Upstream-Repo `xibosignage/xibo-docker`.
- `custom`, `backup`, `userscripts` und `ca-certs` (aus dem offiziellen `docker-compose.yml`) teilen sich **eine kleine PVC** mit unterschiedlichen `subPath`s (spart drei winzige PVCs).
- **Zwei verschiedene Ordner nicht verwechseln:** Xibo verwaltet seine Medien-Bibliothek (interne Dateinamen und Hashes) **exklusiv selbst**. Das ist **nicht** der Ordner, in den
  n8n/OnlineSync Rohdateien legt (`xibosignage-inbox`/`-display` in `argocd/apps/tech/n8n`, [01006_Xibosignage](../01000_Prod/01200_Information/01202_Xibosignage/index.md)).
- Der externe Host läuft **ohne** ForwardAuth-SSO: Nur das CMS-Login schützt ihn, analog zum früheren n8n-Setup. Der n8n-Playlist-Sync
  braucht per NetworkPolicy eine Ingress-Ausnahme auf `cms-web`. Die Ausnahme gilt nur in TECH, in PROD gibt es keine Standard-Policy, sie hätte das CMS sonst auf einen
  nicht vorhandenen `n8n`-Namespace isoliert ([0a008_MultiClusterEntwProdTech](../0a000_Planung/0a008_MultiClusterEntwProdTech.md)).

## Paperless-ngx

- **Paperless-ngx** wurde am 2026-09-19 von TECH kopiert. Der v3-Sprung ging von `2.20.15` (Zwischenschritt, siehe `git log`) aus: Die Konfiguration war schon sauber
  für v3 (`PAPERLESS_SECRET_KEY` und `PAPERLESS_DBENGINE` gesetzt, keine deprecated Env-Vars, keine Verschlüsselung im Einsatz), der Such-Index baut sich beim ersten
  Start automatisch neu auf (Whoosh → tantivy). `PAPERLESS_URL` (öffentliche Adresse hinter dem Reverse-Proxy) setzt `CSRF_TRUSTED_ORIGINS` und `ALLOWED_HOSTS`. Ab Paperless 3.5 akzeptiert `ALLOWED_HOSTS` dann nur noch den Host aus der URL und `localhost`; die httpGet-Probes des Charts senden die Pod-IP als Host und bekämen 400, deshalb steht `PAPERLESS_ALLOWED_HOSTS: "*"` in den Values (Verhalten wie vor 3.5). Ohne sie scheitert das Login
  mit „CSRF verification failed / Origin checking failed“ (TLS endet im Traefik, Django sieht HTTP). OCR: Deutsch plus Englisch (`deu+eng`, weitere per `deu+eng+fra`), ein
  Worker/Thread reicht für den Heimbetrieb. Der `SECRET_KEY` gehört in ein SealedSecret, ein fester Platzhalter ist nur vorläufig und nach dem Deploy sofort zu ersetzen.

## Sonstiges

- **demo-app** (ENTW, PROD): Der anzuzeigende Text steckt in der Environment-Variable `MESSAGE`, die man live mit `kubectl set env …` überschreibt. Kubernetes ersetzt `$(MESSAGE)` durch den
  Wert, `http-echo` gibt danach exakt diesen Text als Body aus.
- **cert-manager (PROD):** Zertifikat und Issuer siehe [09004_HelmChartsTech](09004_HelmChartsTech.md#zertifikate-und-tls).
- **PROD-Namespaces** müssen in `argocd/bootstrap-prod/appproject.yaml` stehen, sonst scheitert der Sync mit
  `application destination … is not permitted in project 'prod'` ([04003_ArgocdProjects](../04000_Plattform/04003_ArgocdProjects.md)).
