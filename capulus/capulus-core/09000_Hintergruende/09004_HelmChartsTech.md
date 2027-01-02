# Helm-Charts im TECH-Cluster — Hintergründe

Begründungen zu `argocd/apps/tech/*/values.yaml`, zu den Chart-Templates und den Dockerfiles der TECH-Apps. Bedienung der Apps steht in
den Docs unter `01000_Prod / 02000_Tech/`. Themen mit eigenem Doc: Monitoring in [09006_MonitoringUndAlerting](09006_MonitoringUndAlerting.md), lldap in
[09007_Lldap](09007_Lldap.md), carplay-api in [09008_CarplayApiUndIosApp](09008_CarplayApiUndIosApp.md), pacman in
[09009_PacmanSchulungsobjekt](09009_PacmanSchulungsobjekt.md), der MDM-Stack in [0900d_Mdm](0900d_Mdm.md). PROD-Apps stehen in [09005_HelmChartsProd](09005_HelmChartsProd.md).

---

## Gemeinsame Muster

### Scheduling auf controlplane-1 (Toleration und bevorzugte Affinity)

Planung: [0a00a_ControlplaneHaZweiServer](../0a000_Planung/0a00a_ControlplaneHaZweiServer.md#ap5-apps-nach-controlplane-1). controlplane-1 trägt den weichen Taint `capulus.homeserver/protected=true:PreferNoSchedule`, damit ungepinnte Pods den Node meiden. Eine App, die dort laufen soll, bekommt zwei Werte in der `values.yaml`:

| Wert | Inhalt | Begründung |
|---|---|---|
| `tolerations` | `capulus.homeserver/protected`, `Exists`, `PreferNoSchedule` | Hebt den Score-Malus des Taints für diese App auf |
| `affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution` | Gewicht 100 auf `kubernetes.io/hostname In [controlplane-1]` | Zieht die App dorthin, **ohne sie festzunageln**. Fällt controlplane-1 aus, weicht sie auf controlplane-0 aus |

Kein `nodeSelector`: Ein hartes Pinning hielte die App bei Ausfall von controlplane-1 in `Pending`. Pods wandern erst, wenn sie neu gestartet werden (Rollout nach der Wertänderung), laufende Pods werden nicht verschoben. Die Charts brauchen dafür `tolerations` und `affinity` im Pod-Template. In `pacman` fehlten die Felder und wurden ergänzt.

### HPA und `replicas: null`

- Bei Charts, deren Values-Schema keine Autoscaling-Schlüssel kennt (headlamp, kubeseal-webgui, zammad nginx/railsserver), definiert der
  Wrapper eine **eigene** `HorizontalPodAutoscaler`-Vorlage. `scaleTargetRef.name` ist der **literale** Deployment-Name, den der
  Upstream-Chart rendert (per `helm template` geprüft), kein Helm-`include`, weil die Templates des Upstream-Charts nicht uns gehören.
- Der Replica-Wert steht in den Values auf **`null`** (nicht weggelassen): Das Upstream-Template rendert `replicas:` leer,
  Kubernetes behandelt das Feld als nicht gesetzt, defaultet bei der Erstellung auf 1 und rührt es danach nicht mehr an. So bekämpft
  `selfHeal` von ArgoCD den HPA nicht bei jedem Sync. Ein festes `1` würde die Deployments nach jedem HPA-Scale-Up sofort auf 1
  zurücksetzen. Der Wert „Only used while `autoscaling.enabled` is false“ gilt in allen anderen Charts: Danach übernimmt der HPA.
- Skaliert wird oft **nur nach CPU**: Memory-Utilization triggerte bei zammad-railsserver ständig auf `maxReplicas`, obwohl die
  CPU-Last einstellig blieb (Rails pendelt sich dauerhaft über 80 % des Requests ein, normales RAM-Verhalten). Bei cloudflared,
  pacman und whoami ist der Footprint winzig oder speicherunabhängig.
- Der Ignore-Eintrag im ApplicationSet-Template ([09003_ArgocdUndBootstrap](09003_ArgocdUndBootstrap.md#ignoredifferences-im-applicationset-template))
  ist das Gegenstück auf ArgoCD-Seite.

### Speicher: `local-path`, NAS und Squash

- **`local-path` bindet den Pod an den Node**, auf dem die PVC zuerst provisioniert wird. Diese Apps sind deshalb fest auf
  `homeserver` gepinnt (aktuell ohnehin der einzige Ready-Node), damit der Scheduler sie nicht zufällig auf worker-0/worker-1 legt
  ([00001_NasStorage](../00000_Hardware/00001_NasStorage.md)).
- Die StorageClass **`nas`** (NFS, UGREEN NAS `192.168.178.97`, RAID1) ersetzt die alte `hdd`-StorageClass (worker-0/sda). Eigenschaften:
  `reclaimPolicy: Retain` (Daten bleiben beim Löschen der PVC), `volumeBindingMode: Immediate` (NFS ist von jedem Node mountbar), keine
  Volume-Expansion (der `nfs-subdir-external-provisioner` kann PVCs nicht vergrößern). Pods brauchen **keine** NodeAffinity mehr, und der
  Provisioner läuft auf jedem Node, die „Bindung“ ist der NFS-Mount und nicht der lokale Pfad. Die Leader-Election des Provisioners
  läuft über Endpoints im eigenen Namespace.
- `immich-nas` ist ein **eigener** Provisioner für den Export `/volume2/immich-storage`, getrennt vom generischen Export
  `/volume1/k8s-storage`: Kapazitätsplanung und Backup der Fotobibliothek bleiben so unabhängig vom übrigen Cluster-Storage. Er ist mit
  `no_root_squash` exportiert.
- Das NAS erzwingt inzwischen **`all_squash`** auf der `nas`-Klasse (kein `no_root_squash` mehr verfügbar), auch Root-Requests werden
  gesquasht. Deshalb liegen **reine State-Daten** auf `local-path`: die Postgres-Datenverzeichnisse von Zammad, Nextcloud, Wiki.js und
  Immich, VictoriaMetrics und Vaultwarden. Dateien und Blobs bleiben auf `nas`. Ein Umzug bestehender PVCs braucht das
  Migrations-Runbook in [00001_NasStorage](../00000_Hardware/00001_NasStorage.md), denn `storageClassName` ist immutable.
- `local-path` legt das Verzeichnis als `root:root` (0777) an. `fsGroup` setzt nur die Gruppe, nicht den Owner, deshalb scheitert der
  interne `chmod`-Fixup eines Nicht-root-Postgres (UID 1001) wie zuvor auf NFS. Der Bitnami-Fix ist ein Init-Container
  (`volumePermissions`), der einmalig als root vorchownt.

### Root-Container und `runAsNonRoot`

Diese Images laufen bewusst **als root** oder brauchen einen Root-Start, ein erzwungenes `runAsNonRoot`/`runAsUser` bricht sie:

| App | Grund |
|---|---|
| uptime-kuma | Das Image hat kein `USER` und erwartet root: Der Entrypoint (`/app/extra/entrypoint.sh`) `chown`t `/app/data` selbst nach `$PUID:$PGID` und wechselt danach per `setpriv`. Mit erzwungenem Nicht-root-Start scheitert der `chown` immer mit „Operation not permitted“, unabhängig von StorageClass und Volume-Ownership. `PUID`/`PGID` steuern den Privilege-Drop (läuft am Ende als 1000:1000). |
| uptime-kuma (CORS) | Die Website ruft die Status-Page-API im Browser ab, Kuma sendet dafür keine CORS-Header. Die Middleware `uptime-kuma-cors` am öffentlichen Ingress erlaubt nur die Website-Ursprünge und nur lesende Methoden. Ohne sie bleibt der Live-Status auf `updates.html` leer („nicht abrufbar“), obwohl die Status-Page 200 liefert. |
| lldap | Der Entrypoint startet als root, `chown`t `/app` und `/data` auf UID/GID (Default 1000) und wechselt per `gosu` (gleiches Muster wie uptime-kuma). |
| vaultwarden | Das offizielle Image läuft als root (kein `USER`), anders als n8n. |
| pihole | FTL braucht root plus Capabilities (`NET_ADMIN`/`NET_RAW` laut Upstream-Doku, auch ohne DHCP), um Port 53 zu binden. Kein `drop: ALL` mehr: Der Entrypoint braucht das normale Docker-Default-Set (u. a. `CHOWN`, `SETGID`, `SETUID`, `FOWNER`), um auf den internen `pihole`-User zu wechseln und Volume-Dateien zu `chown`en. Mit `drop: ALL` brach der Start mit einer Kette von „Operation not permitted“ ab. Da der Container ohnehin als root läuft (Single-Tenant-Node), bringt selektives Droppen hier keinen relevanten Gewinn. |
| pacman | Distroless-Image: Das Basis-Image `:nonroot` hat bereits die numerische UID 65532. `USER nonroot` (symbolisch) im Dockerfile würde einen nicht-numerischen User in die OCI-Config schreiben, den die `runAsNonRoot`-Prüfung des kubelet ablehnt („image has non-numeric user (nonroot)“). Das Dockerfile setzt deshalb die **numerische** UID explizit (`USER 65532:65532`), das ist derselbe Wert wie der Image-Default. |

**Seccomp und n8n-Image.** Die selbst gebauten und gehärteten Charts (alamos-apager, alamos-relay, carplay-api, cloudflared in TECH und PROD, github-release-watcher, mediamtx, ntfy-bridge, wiki-docs-sync) setzen im Container-`securityContext` `seccompProfile: RuntimeDefault`. Containerd wendet ohne diese Angabe kein Seccomp-Profil an. Die Images (Python, cloudflared, mediamtx) wurden vorab lokal unter Dockers Standardprofil, als Nicht-root, mit `--read-only` und `--cap-drop ALL` gestartet. Nicht umgestellt sind Charts mit Root-Start oder Fremd-Images (Tabelle oben, außerdem Zammad, Monitoring, Argo Workflows, Semaphore, MinIO, n8n, Nextcloud, Immich und weitere), weil ein Profil dort nur pro App mit Test eingeführt werden kann. Das n8n-Image bekommt kein explizites `USER`: Es läuft ohnehin als `node`, und jede Änderung am Dockerfile löst einen Rebuild und Neustart des empfindlichen n8n aus (SQLite auf dem NAS).

Die Backup-CronJobs (Immich, Nextcloud, Wiki.js, Vaultwarden, MDM) und die Container des Wartungs-Workflows (`alpine:3.25`) setzen ebenfalls `RuntimeDefault` und `allowPrivilegeEscalation: false`.

Die Dockerfiles von carplay-api und pacman sind Multi-Stage-Builds: Ein statisches Go-Binary kommt auf ein Distroless-Image ohne Shell,
Paketmanager und libc — nichts, was ein Angreifer im kompromittierten Container nutzen könnte, und nichts zu patchen. Beim carplay-api ist
die im Image gesetzte UID nur der Image-Default, das `securityContext` des Deployments (`runAsUser: 1000`) überschreibt sie.

### Images und Build

- **Keine schwebenden Tags.** `lldap` steht auf `v0.6.3` und quickchart (Xibo) auf `v1.8.1`; das waren `stable` und `latest` mit demselben Digest wie die konkreten Tags, der Wechsel ändert also nichts am laufenden Image. Das einzige verbleibende `busybox` ohne Tag gehört zum Helm-Test-Pod des Zammad-Charts (`wget`-Test), der nicht deployt wird und sich über Values nicht ändern lässt. Renovate schreibt die Digests dazu ([07002_Renovate](../07000_CiCd/07002_Renovate.md)).
- Tags sind zur Reproduzierbarkeit **gepinnt**. Selbst gebaute Images (pacman, carplay-api, n8n, isc-news-bot, isc-rechnungs-bot, alert-caller) baut
- Tags sind zur Reproduzierbarkeit **gepinnt**. Selbst gebaute Images (pacman, carplay-api, n8n, isc-news-bot, isc-manager-bot, alert-caller) baut
  `.github/workflows/build-images.yml` bei jeder Änderung an `Dockerfile`/`src`; der Lauf öffnet einen PR, der `image.tag` setzt
  ([0900a_CiWorkflowsUndSkripte](0900a_CiWorkflowsUndSkripte.md), [07006_BuildImages](../07000_CiCd/07006_BuildImages.md)).
- Ist das GHCR-Package privat, braucht der Namespace ein Pull-Secret:
  `kubectl -n carplay-api create secret docker-registry ghcr-pull --docker-server=ghcr.io --docker-username=<user> --docker-password=<pat>`.
- **Chart-Versionen schweben:** `argo-workflows` hängt mit `version: "*"` am Community-Chart (beobachtet zum Zeitpunkt
  der Erstellung: argo-helm 1.0.x). Ein neuer Upstream-Stand wird also automatisch gezogen. Eine konkrete Version
  festlegen, sobald sie mit `helm search repo` geprüft ist. Das frühere `minio`-Chart ist mit dem Wechsel auf Garage entfallen.

### Externe Hosts, Namen und ForwardAuth

- Externe Hosts hängen am Cloudflare-Tunnel-Wildcard (`*.pkr-lab.de`) und werden an Traefik weitergereicht
  ([05006_DomainTiers](../05000_Netzwerk/05006_DomainTiers.md)). Externe Namen tragen einen **Bindestrich** statt Punkt (Cloudflares kostenloses
  Universal-SSL deckt nur eine Label-Ebene ab), z. B. `wiki-prod.pkr-lab.de`. Zwei Namen weichen bewusst vom App-Namen ab: `status`
  statt `uptime-kuma` (damit die eingesetzte Software nicht aus der URL erkennbar ist) und `support` statt `zammad` (so lautet der
  öffentliche Hostname in cloudflared).
- **Kein zentrales SSO:** Authentik-ForwardAuth ist im Oktober 2026 entfernt worden, jede App sichert sich mit ihrem eigenen Login. Das war für
  Vaultwarden (die Bitwarden-Apps und Browser-Erweiterungen sprechen die API direkt, Master-Passwort und eigenes 2FA sichern sie, ein Redirect würde
  Login/Sync brechen), Grafana (keine wichtigen Daten dahinter, Nutzerentscheidung 22.08.2026), den externen Status-Host von Uptime Kuma, Xibo (nur das
  CMS-Login), mediamtx (eigene interne Auth, siehe unten) und lldap (nur intern) schon vorher so.
- **Zweite Ingresses:** Bei Semaphore als `semaphore-api.tech.homeserver`, weil die Rolle `semaphore_bootstrap` die REST-API ohne
  Browser-Session-Cookie anspricht. Uptime Kuma hat weiterhin den `-native`-Ingress aus der Authentik-Zeit, der ohne SSO nur ein zweiter Host auf
  dieselbe App ist. Alle vom `*.homeserver`-Wildcard automatisch aufgelöst.
- **Admin-Tools bleiben intern** (lldap, Headlamp, Semaphore, MinIO: „Nicht freigeben“ in
  [05008_CloudflareTunnel](../05000_Netzwerk/05008_CloudflareTunnel.md)). Ein Dienst wird nur öffentlich, wenn sein `ingress.hosts` einen
  eigenen `*-pkr-lab.de`-Host enthält.

---

## Zertifikate und TLS

**Warum es kein Wildcard-Zertifikat gibt.** Ein echtes `*.homeserver` ist strukturell unmöglich (Single-Label-TLD, RFC-6125-/
`X509_check_host`-Regel, unabhängig vom Tool, siehe [06004_InternalTls](../06000_Sicherheit/06004_InternalTls.md)). Das Zertifikat
`homeserver-wildcard-tls` (Namespace `kube-system`) enthält deshalb eine **explizite `dnsNames`-Liste**, tier-behaftet
(`<app>.tech.homeserver`, `<app>.prod.homeserver`). Ein neuer Host braucht **einen Eintrag dort plus Commit**. Das ist inhärent zur
fehlenden Wildcard-Fähigkeit, nicht spezifisch für cert-manager.

| Stelle | Begründung |
|---|---|
| cert-manager statt manuellem Ablauf | Ersetzt „SAN-Liste live aus dem Cluster ziehen, mit `openssl` signieren, `kubeseal`“ und das committete SealedSecret. cert-manager erneuert vor Ablauf (`duration`/`renewBefore`), der Kalender-Reminder für den 11.11.2028 entfällt. Der alte SealedSecret trug noch die **untierte** Liste von vor der Domain-Tier-Migration, das war der eigentliche Grund für Hostname-Mismatches auf jedem tier-behafteten Host. |
| SAN-Einträge, die man leicht vergisst | `argocd.tech.homeserver` (Web-UI per Ingress), der Journal-Upload-Host (Rolle `journal_upload`: ohne Eintrag scheitert die TLS-Prüfung, und der Upload-Dienst läuft in eine Fehlerschleife), `nextcloud.prod.homeserver` (`originServerName` des TECH-Tunnels für die PROD-Hosts, siehe [028](../08000_Incidents/08100_Security/0001c_028-cloudflared-zu-traefik-ohne-tls-pruefung.md)), `alamos-relay.prod.homeserver` und `pacman.prod.homeserver` (liefen noch in TECH, hatten aber keinen SAN-Eintrag: TLS-Prüfung gegen `https://alamos-relay.prod.homeserver` scheiterte mit Hostname-Mismatch, Sweep 2026-09-24). Authentik braucht **einen** Hostnamen (Authelia brauchte wegen einer statischen Cookie-Domain pro Tier zwei), die lldap-Web-UI ist LAN/Tailscale-only. |
| ClusterIssuer nutzt die **bestehende** Root-CA | Kein `SelfSigned`-Bootstrap mit neu erzeugter Root-CA (der cert-manager-Standardweg): Das würde eine komplett neue CA erzeugen und auf **jedem Client-Gerät** einen erneuten Trust-Store-Rollout brauchen. Stattdessen wird die vorhandene CA (`rootCA.pem`/`rootCA-key.pem`) einmalig als Kubernetes-Secret importiert, das auf allen Geräten installierte `pki/homeserver-root-ca.pem` bleibt gültig (Befehl in 06004_InternalTls, „Einmaliger Import“). |
| CA-Key **nicht** als SealedSecret | Der CA-Key wandert bewusst ins Cluster (cert-manager muss selbst signieren und erneuern können), ist aber höherwertig als ein App-Secret: Ein Leak der Sealed-Secrets-Controller-Keys aus dem Repo darf ihn nicht mit offenlegen. Der Import bleibt ein einmaliger manueller `kubectl create secret`-Schritt außerhalb von GitOps, das Secret existiert nur im Cluster. |
| PROD: eigene Intermediate-CA | Der PROD-Issuer signiert mit einer PROD-eigenen Intermediate-CA aus der gemeinsamen Root-CA (Entscheidung 0.3, Baustein 4 in [0a008_MultiClusterEntwProdTech](../0a000_Planung/0a008_MultiClusterEntwProdTech.md)). Clients vertrauen weiter nur der Root-CA, kein neuer Trust-Rollout. Der Root-Key verlässt den Rechner nicht, nur der Intermediate-Key liegt in PROD (Secret `homeserver-ca-keypair` im Namespace `cert-manager`, einmalig manuell importiert, nie im Repo, auch nicht versiegelt). Das PROD-Zertifikat hat dieselben Secret-/Namespace-Namen (`homeserver-wildcard-tls` in `kube-system`), damit das `TLSStore` unverändert greift, aber nur die `*.prod.homeserver`-Hosts. |
| cert-manager-Values | CRDs sind Teil des Helm-Release (ArgoCD wendet alles in einem Sync an, kein manueller Vorab-Schritt). Sie bleiben erhalten, falls die App aus ArgoCD entfernt wird: Ein versehentliches Prune soll nicht alle Zertifikatsdefinitionen mitreißen. Die `startupapicheck` ist **deaktiviert**: Ihr Job hängt bei jedem Sync ein zusätzliches Job-Objekt an, das manuell aufgeräumt werden müsste (ArgoCD prunt abgeschlossene Jobs nicht), die echte Verifikation läuft über den Status des `Certificate`. |
| `TLSStore` `default` | Der Name `default` ist keine freie Wahl, sondern die von Traefik reservierte Sonder-Ressource, die für jeden Router ohne explizites `TLSStore` gilt. Ohne sie fiele jeder Router auf Traefiks selbstsigniertes Zertifikat zurück (Browser-Warnung trotz Verschlüsselung). Bewusst **ein** `TLSStore` statt `spec.tls.secretName` an jedem der ~36 Ingress-Objekte. |
| Globaler HTTP→HTTPS-Redirect (`ports.web.http.redirections`) | Ohne ihn beantwortet Traefik Port 80 für jeden Host weiterhin unverschlüsselt, das Zertifikat greift nur auf `:443`. Sichtbar wurde das über Authentik: Dessen ForwardAuth-Middleware berechnet die Rückkehr-URL dynamisch aus dem tatsächlichen Request-Schema (`trustForwardHeader: true`), kam der Request über Port 80, blieb der gesamte Login-Flow samt Auth-Cookie auf Klartext-HTTP. cloudflared zeigt für externe Hosts ohnehin auf den HTTPS-Entrypoint und ist vom Redirect nicht betroffen. |
| Folge des Redirects | Der Redirect ist ein **308**, und viele Clients folgen ihm bei `POST` nicht (`urllib`, `systemd-journal-upload`, `ansible.builtin.uri`). Deshalb sind `https://` und der Port Pflicht bei `journal_upload`, `semaphore_api_base`, vmagent und der Zammad-URL des github-release-watcher ([09001_AnsibleRollen](../../capulus-ansible/09000_Hintergruende/09001_AnsibleRollen.md)). |

### Traefik-Metriken und `HelmChartConfig`

- Die `HelmChartConfig` braucht ein **explizites `metadata.namespace: kube-system`** (wie `coredns-custom`). Ohne landet das Objekt in
  der Namenskonvention des ApplicationSets (Namespace `traefik-config`, passend zum Ordner), wo k3s’ interner helm-controller es nie
  findet, weil er nur nach einer `HelmChartConfig` mit demselben Namen **und** Namespace wie das zugehörige `HelmChart` sucht.
- `expose.default: false` nimmt Port 9100 nicht nur aus dem Ingress, sondern **komplett aus dem generierten `traefik`-Service**
  (`kubectl get svc traefik -n kube-system` zeigte nur `web`/`websecure`). Der `VMServiceScrape` referenziert einen Service-Port namens
  `metrics`, ohne den lief der Scrape ins Leere: VictoriaMetrics hatte **null** `traefik_*`-Metriken, und alle „User Requests“-Panels in den
  generierten Pro-App-Dashboards standen dauerhaft auf „No data“ (korrigiert 2026-09-15, live verifiziert). Der Fix
  `metrics.prometheus.service.enabled: true` lässt den Traefik-Chart einen **zusätzlichen, rein clusterinternen** ClusterIP-Service
  `traefik-metrics` mit einem Port `metrics` rendern (gleicher Selektor plus `app.kubernetes.io/component: metrics`), ohne Port 9100 auf den
  externen LoadBalancer-Service zu legen. Geprüft mit `helm show values traefik/traefik --version 40.1.0` (entspricht dem k3s-Addon
  `traefik-40.1.4+up40.1.0`).
- Der Scrape selektiert nur `app.kubernetes.io/name: traefik` (nicht zusätzlich die Instance), weil k3s’ Addon-Charts den Instance-Suffix
  je nach Version anders benennen (`kubectl get svc traefik -n kube-system --show-labels`). Er trifft **zwei** Services (Haupt-Service ohne
  Port `metrics`, `traefik-metrics` mit dem Port), nur dort greift der Endpoint.
- **`honorLabels: true` ist nötig:** Ohne schreibt VMAgent beim Scrapen sein eigenes `service`-Label (= Name des gescrapten k8s-Service,
  hier `traefik-metrics`) über Traefiks `service`-Label (der eigentliche Router-Service, z. B. `pacman-pacman-80@kubernetes`, per
  `addServicesLabels: true`). Traefiks Original landet dann nur in `exported_service`. Live verifiziert am 2026-09-15: Alle
  `traefik_service_requests_total`-Serien trugen `service="traefik-metrics"`, wodurch jede Dashboard-Query mit `service=~"^<namespace>-.*"` leer
  blieb, obwohl die Metriken längst ankamen.

### coredns-custom

k3s-CoreDNS lädt automatisch alle ConfigMap-Keys mit dem Suffix `.server` aus diesem ConfigMap (`import /etc/coredns/custom/*.server`).
Hintergrund: dnsmasq auf dem Host (`192.168.178.94:53`) löst `*.homeserver` für LAN und Tailscale auf, Cluster-Pods nutzen aber CoreDNS
(`10.43.0.10`) und kennen die Domain nicht. Anfragen an z. B. `semaphore.tech.homeserver` scheiterten mit „no such host“. Der Block
leitet alle `*.homeserver`-Anfragen an dnsmasq weiter.

**Zweites CoreDNS-Replikat per HPA** (`hpa.yaml` im selben Verzeichnis): Das Deployment `coredns` gehört dem k3s-Addon-Controller (`objectset.rio.cattle.io/owner-name: coredns`, Manifest `/var/lib/rancher/k3s/server/manifests/coredns.yaml` mit `replicas: 1`). Eine manuelle Skalierung oder ein Patch durch ArgoCD kann beim erneuten Anwenden des Addons zurückgesetzt werden, und ArgoCD würde ein fremd verwaltetes Deployment nicht übernehmen. Ein HPA mit `minReplicas: 2` und `maxReplicas: 2` stellt die Anzahl nach jedem Zurücksetzen binnen Sekunden wieder her, ohne das Addon zu berühren. Wohin das zweite Replikat kommt, regeln die vorhandenen `topologySpreadConstraints` des Addons (`kubernetes.io/hostname`, `DoNotSchedule`): immer auf den anderen Server. Fällt controlplane-1 aus, bleibt das zweite Replikat `Pending` und der erste läuft weiter. Die CPU-Schwelle (100 %) spielt wegen `min == max` keine Rolle, die Metrik ist nur nötig, weil ein HPA mindestens eine verlangt.

### cloudflared

- **Zwei Replicas** = zwei unabhängige Edge-Verbindungen für denselben Tunnel (cloudflared unterstützt das nativ, kein Leader-Election
  nötig). Wirksam solange `autoscaling.enabled=false`, danach übernimmt der HPA (`minReplicas: 2`, damit zwei Verbindungen das Minimum
  bleiben). Skalierung nur nach CPU (winziger Footprint: 32Mi Request, 128Mi Limit).
- **Origin-Zertifikat wird geprüft (kein `noTLSVerify`).** Der Hop cloudflared → Traefik (`https://traefik.kube-system.svc.cluster.local:443`) lief früher mit `noTLSVerify: true`: Ein Pod, der den Service-Namen verbiegt, hätte den Tunnelverkehr lesen können. Jetzt prüft cloudflared das Zertifikat gegen die Homeserver-Root-CA (`caPool: /etc/cloudflared/origin-ca.pem`, die öffentliche CA steht in `values.yaml` als `tunnel.originCaPem`, identisch zu `pki/homeserver-root-ca.pem`, und kommt über die vorhandene ConfigMap in den Pod). Der Service-Name `traefik.kube-system.svc.cluster.local` steht nicht in der SAN-Liste, deshalb setzt `originServerName` einen Namen, der drin steht: im TECH-Wildcard `homeserver`, in den PROD-Hostregeln (und in der Konfiguration des PROD-Tunnels) `nextcloud.prod.homeserver`. Das ist nur der Name für SNI und Prüfung, geroutet wird weiter über den `Host`-Header. Traefik liefert für beide Namen sein Standardzertifikat (TLSStore). Vor der Umstellung geprüft mit `openssl s_client -verify_hostname` und einem Go-`tls.Dial` (RootCAs nur die Root-CA, `ServerName` wie oben) gegen beide Traefik-Instanzen. **Fallstrick:** Verschwindet der Name aus der SAN-Liste (PROD: `nextcloud.prod.homeserver`) oder ändert sich die Root-CA, bricht jeder Tunnel-Aufruf mit 502; der Pod bleibt `Ready`, weil die Liveness-Probe nur `/ready` des Tunnels prüft. Dann in `originServerName` einen vorhandenen Namen eintragen. Die Prüflauf-Spuren stehen im Log (`kubectl -n cloudflared logs deploy/cloudflared | grep -i 'x509\|certificate'`).
- **Verteilung auf beide Control-Planes:** Statt der Affinity auf controlplane-1 gilt eine **bevorzugte Pod-Anti-Affinity** auf den Hostnamen (Gewicht 100) und dieselbe Toleration für den weichen Taint. Hinter der Wahl steht der Zweck der Replicas: zwei Edge-Verbindungen sollen nicht am selben Node hängen. Mit einer Affinity auf controlplane-1 wären alle Pods dort, ein Neustart des Nodes trennte den Tunnel ganz. Die Anti-Affinity verlangt kein Verteilen (`preferred`), bei einem Node-Ausfall laufen alle Pods auf dem verbleibenden. Das Ziel `traefik.kube-system.svc` und das Secret `cloudflared-credentials` sind clusterweit erreichbar, es hängt nichts an einem Node. Die Anti-Affinity matcht `app.kubernetes.io/instance: cloudflared`, das ist der Helm-Release-Name (gleich dem ArgoCD-Application-Namen).
- Tunnel-Name und Tunnel-ID (UUID aus `cloudflared tunnel create`) sind **kein Secret**, nur Bezeichner, unbedenklich im Klartext.
- **Der TECH-Tunnel bedient auch die PROD-Hosts.** Seit dem Wechsel auf `pkr-lab.de` (2026-11-12) zeigt bei Cloudflare nur noch ein Wildcard-CNAME auf den TECH-Tunnel. Für `nextcloud-prod`, `immich-prod`, `wiki-prod` und `xibo-prod` steht in `argocd/apps/tech/cloudflared/values.yaml` je eine Regel **vor** dem Wildcard, die an `https://192.168.178.99:443` (Traefik des PROD-Clusters) weiterreicht, mit `originServerName: nextcloud.prod.homeserver`. Der PROD-Tunnel `homeserver-prod` läuft weiter, bekommt aber keinen Verkehr mehr und soll abgebaut werden. **Fallstrick:** Der TECH-Tunnel ist jetzt ein gemeinsamer Ausfallpunkt für TECH- und PROD-Hosts.

---

## Apps

### alamos-apager und alamos-relay

- **alamos-apager:** Hält pro Standort nur den Redirect Stationsname → AMweb-URL und einen Heartbeat-Zeitstempel vor. Die echte AMweb-URL
  (Secret-Volume unter `STATIONS_DIR`) verlässt den Cluster nie Richtung Pi. `GET /start?station=<name>` → 302 auf die AMweb-URL,
  `GET /heartbeat?station=<name>` → Lebenszeichen des Pi, `GET /metrics` → Prometheus-Metriken. Ein Hintergrund-Thread prüft
  periodisch, ob ein Standort länger als `HEARTBEAT_TIMEOUT_SECONDS` keinen Heartbeat gesendet hat, und meldet das per ntfy (kein
  Zammad-Ticket, [02001_AlamosApager](../02000_Tech/02200_Alarmierung/02201_AlamosApager/index.md)). Der Timeout soll **deutlich über dem Heartbeat-Intervall** des
  Pi-Timers liegen (Timer der Rolle `banana_pi_kiosk`), damit ein einzelner verpasster Ping keinen Fehlalarm auslöst.
- **`/metrics`** exportiert je Standort den Zeitstempel der letzten erfolgreichen `/start`-Anfrage (= der Kiosk-Browser hat die echte
  AMweb-URL tatsächlich angefragt) und des letzten Heartbeats. Genutzt vom n8n-Workflow „Banana-Pi-Down → Zammad-Ticket“, um im Ticket zu
  zeigen, wann der Standort zuletzt erfolgreich war ([0000a_VereinsheimAlarmmonitor](../../capulus-ansible/00000_Hardware/00200_Kiosks/00202_VereinsheimAlarmmonitor/index.md)). Es wird
  **cluster-intern per `VMServiceScrape`** gescrapt und funktioniert unabhängig davon, ob ein Standort per LAN oder Tailscale angebunden ist,
  weil alamos-apager selbst immer im Cluster läuft. Das SealedSecret mit den Standort→URL-Paaren (ein Key pro Standort) erzeugt der Chart
  **nicht**, der `kubeseal`-Befehl steht in 30010.
- **alamos-relay:** Öffentlich per Cloudflare-Tunnel erreichbar, damit ALAMOS AMweb ohne Blockade durch Private Network Access den
  Webhook aufrufen kann, ohne n8n selbst öffentlich zu machen ([02003_AlamosRelay](../02000_Tech/02200_Alarmierung/02203_AlamosRelay/index.md)). Einziger Endpunkt:
  `GET/POST /relay/<TOKEN>`. Das Token kommt aus dem SealedSecret (`RELAY_TOKEN`), der Pfadvergleich läuft per `hmac.compare_digest`
  (konstante Laufzeit, kein Timing-Seitenkanal). Jede andere Pfad/Methode-Kombination bekommt **exakt dieselbe** 404-Antwort wie ein falsches
  Token, ein Angreifer kann Pfad und Token nicht unterscheiden. Bei Treffer wird der Request 1:1 (Methode, Query, Body, Content-Type) an
  `N8N_TARGET_URL` weitergereicht und n8ns Antwort 1:1 zurückgegeben, damit ALAMOS dieselbe Rückmeldung sieht wie bei einem direkten Aufruf.
  Der Aufruf ist ein normaler Server-zu-Server-Call, kein Browser beteiligt (vermuteter Grund, warum der direkte Aufruf von AMweb aus nicht
  funktionierte, [02002_AlamosEinsatzZammad](../02000_Tech/02200_Alarmierung/02202_AlamosEinsatzZammad/index.md), „Private Network Access“). Das Ziel ist der **interne
  Cluster-DNS-Name** (`n8n` im Namespace `n8n`, Port 80), **nicht** Traefik/`n8n.prod.homeserver`: ein unnötiger Umweg über den
  Ingress-Controller. Token-Erzeugung mit `tr -d '\n'`: [09003_ArgocdUndBootstrap](09003_ArgocdUndBootstrap.md#sealedsecrets-fallstricke-beim-versiegeln).
- **Mehrere Verbindungen, Timeout, Body-Grenze, Token nicht im Log.** Der Relay lief mit dem einthreadigen `HTTPServer` ohne Socket-Timeout: Eine einzige offen gehaltene Verbindung (Slowloris) hätte die Weiterleitung weiterer Alarme blockiert. Er nutzt jetzt `ThreadingHTTPServer`, jede Verbindung läuft mit dem Handler-Timeout von 10 Sekunden, ein Body über 1 MiB bekommt `413`, eine kaputte `Content-Length` `400`. Die Zugriffszeile des Servers enthält den Pfad und damit das Token; `log_message` ersetzt es durch `***`, sonst stünde es im Pod-Log (und im zentralen VictoriaLogs). Das Token liegt weiterhin im Pfad, weil AMweb den Aufruf nicht mit Header sendet; Traefik- und Cloudflare-Logs enthalten es deshalb weiter.
- **Egress-Beschränkung nur hier:** Dieser Pod ist der einzige, der selbst Egress einschränkt (`networkpolicy-default-deny-egress`,
  sonst bleibt die Egress-Seite der ansible-verwalteten Policy offen, was für einen **öffentlich erreichbaren** Pod nicht reicht). Selbst wer
  Pfad/Token errät oder den Python-Prozess kompromittiert, erreicht nur n8ns Webhook-Port. Erlaubt sind nur DNS (ohne die
  DNS-Ausnahme blockiert das Default-Deny auch die Auflösung, ein klassischer Fehler bei Egress-Policies) und die **n8n-Pods** (nicht „irgendwas im
  n8n-Namespace“) auf ihrem Webhook-Port. Ingress bleibt unangetastet (`kube-system` und `cloudflared` müssen den Pod erreichen). Die
  n8n-Seite spiegelt das über `argocd_network_policy_extra_ingress → n8n` in `capulus-ansible/roles/argocd/defaults/main.yml`, sonst blockt
  n8ns eigene verfeinerte Policy den Namespace weiterhin ([06003_NetworkPolicies](../06000_Sicherheit/06003_NetworkPolicies.md), Schritt 2).

### argo-workflows und garage

- **Kaniko ist entfernt (2026-10-18).** Das WorkflowTemplate `kaniko-build-push` lief mit `gcr.io/kaniko-project/executor` (zuletzt auf `v1.24.0` fixiert, gleicher Digest wie `latest`); das kaniko-Projekt von Google ist archiviert, der Scan zeigte 5 CRITICAL / rund 150 HIGH, und `build-images.yml` hat das Template ersetzt. Zuletzt lief es vor rund 61 Tagen. Der alte Docker-Config-Secret `ghcr-push` ist übrig (siehe [07001_ArgoWorkflows](../07000_CiCd/07001_ArgoWorkflows.md)).

- **`clusterWorkflowTemplates.enabled: false` für Server und Controller.** Mit `singleNamespace: true` legt das Chart (2.0.13) zwar die ClusterRoleBindings `argo-workflows-server-cluster-template` und `argo-workflows-workflow-controller-cluster-template` an, aber nicht die dazugehörigen ClusterRoles (deren Template verlangt `not singleNamespace`). Die Bindings zeigten ins Leere, und jede künftig angelegte ClusterRole mit diesem Namen hätte sofort Rechte an die beiden ServiceAccounts vergeben. Es gibt keine `ClusterWorkflowTemplate` im Cluster, die Funktion wird nicht gebraucht; wer sie später nutzen will, muss `singleNamespace` auf `false` stellen und beide Schalter wieder einschalten.

- **argo-workflows:** Controller und Server sind auf den Release-Namespace beschränkt (einfacher und sicherer als cluster-weit für ein
  Ein-Nutzer-Heim-CI). HTTP im Klartext, TLS endet bzw. entfällt hinter Traefik im LAN. Artefakt-Repository und Log-Archiv liegen auf Garage
  (cluster-intern, `region: garage`), die Zugangsdaten kommen aus dem Secret `argo-artifacts-s3` und **müssen dem Key in `garage-secrets`
  entsprechen** (beide aus einem Lauf von `scripts/seal-garage.sh`).
  Eine ClusterRole erlaubt dem `argo-workflow`-ServiceAccount, Pods und
  Workloads in allen Namespaces zu lesen, zu skalieren und zu überwachen, ausschließlich vom Workflow `nightly-pod-maintenance` genutzt.
- **minio:** Der Chart-Default für `replicas` ist 16 (verteilt), im Standalone-Betrieb muss das überschrieben werden, damit Scheduling und
  Validierung einen einzelnen Pod erwarten. Der Default-Request von **16 Gi Speicher** wäre auf dem Homeserver nie schedulbar und wird hart
  überschrieben. Die S3-API bleibt cluster-intern (`minio.minio.svc:9000`), nur die Konsole hat einen Ingress. Buckets werden beim ersten
  Start angelegt, seit 2026-11-15 aber nicht mehr: `buckets: []` und `users: []`. Der Chart legt dafür den PostSync-Job `minio-post-job`
  mit `quay.io/minio/mc` an. MinIO veröffentlicht die Images auf quay.io und Docker Hub nicht mehr öffentlich (`401`), der Hook hing in
  `ImagePullBackOff` und der Sync blieb stehen (`ArgoSyncOperationStuck`). Der Bucket `argo-artifacts` liegt auf der PVC und bleibt.
  Geht die PVC verloren, muss er von Hand angelegt werden. Der Chart-Default `users` hätte zudem den Benutzer `console` mit
  `consoleAdmin` und öffentlich bekanntem Passwort angelegt. Das Chart ist auf `5.4.0` fixiert (vorher `*`). Das Server-Image
  `quay.io/minio/minio` ist ebenfalls nicht mehr öffentlich, der Pod startet nur, solange das Image auf dem Node liegt. Liegt die bestehende PVC schon auf einer anderen StorageClass, muss vor dem Sync manuell migriert werden
  (`storageClassName` ist immutable, Runbook in 20000). Die Root-Zugangsdaten sind ein SealedSecret (`minio-root`, Schlüssel `rootUser`/
  `rootPassword`).

### github-release-watcher

- Der CronJob läuft alle 120 Minuten. **`*/120` im Minutenfeld ist kein gültiger Cron-Ausdruck** (das Feld endet bei 59), Schrittweite muss
  im Stundenfeld stehen.
- **Installierte Version aus dem Repo (`currentFrom`, seit 2026-11-15).** Vorher stand sie als `currentVersion` von Hand in den Values und
  veraltete nach jedem Upgrade (Nextcloud stand auf `v34.0.2`, lief `34.0.5`), außerdem waren nur 8 Apps eingetragen. Jetzt liest der
  Watcher Image-Tag bzw. Chart-Version aus `pkr-lab/capulus-core@main`. Das ist der Stand, den ArgoCD ausrollt. Ein manueller Eingriff im
  Cluster (Auto-Sync aus) fällt dabei nicht auf, dafür gibt es `ArgoAppOutOfSync`.
- **Höchste Version statt `/releases/latest`.** Nextcloud markiert Backport-Releases (`v33.0.11`) als „latest“, der Watcher hätte
  `34.0.5` als aktuell gemeldet. Gezählt wird die höchste Versionsnummer der Releases ohne Draft/Pre-Release, Tags auf `rc`/`beta`/`alpha`
  sind zusätzlich ausgeschlossen. `has_update` vergleicht Zahlen, nicht Zeichenketten (`v12.0.2` = `12.0.2`, `release-4.5.5` < `4.5.6`).
- **`tagPrefix` und State-Schlüssel.** Monorepos (`VictoriaMetrics/helm-charts`) liefern mehrere Produkte, der Präfix trennt sie. Der
  State-Schlüssel ist dann `repo#prefix`. Einträge ohne Präfix behalten `repo` als Schlüssel, damit bestehende Einträge nicht neu
  initialisiert werden.
- **Nicht erfasst:** selbst gebaute Images (`ghcr.io/pkr-lab/*`, `sha-…`), Basis-Images (python, alpine, postgres, redis),
  `argo-workflows` (Chart `*` ohne Lock, ArgoCD löst immer die neueste Version auf) und `kubeseal-webgui` (Chart-Version und
  App-Releases haben verschiedene Nummern). Zammad wird über das Chart (`zammad/zammad-helm`) verglichen, das App-Repo veröffentlicht
  keine GitHub-Releases. GitHub-Releases des Charts können der Helm-Repo-Index vorauslaufen.
- **`ttlSecondsAfterFinished: 86400`.** `failedJobsHistoryLimit: 3` hält die letzten drei fehlgeschlagenen Jobs für immer. Drei Jobs vom
  August hielten `KubeJobFailed` monatelang offen. Mit der TTL löscht Kubernetes jeden beendeten Job nach einem Tag.
- Ein optionaler GitHub-PAT hebt das Limit der unangemeldeten API (60 Anfragen/h; seit 2026-11-15 braucht ein Lauf rund 55 Anfragen, 30 Release-Listen und gut 20 Repo-Dateien) auf 5000/h. Er
  kommt aus einem **vorhandenen** Secret, das der Chart nicht anlegt ([09003_ArgocdUndBootstrap](09003_ArgocdUndBootstrap.md)).
- Die Zammad-Ticket-URL ist `https://`, nicht `http://`: Traefik antwortet mit 308, und `urllib` folgt einem 308 bei POST nicht (die
  Ticketanlage schlüge fehl). Die interne Root-CA kommt aus `templates/ca-configmap.yaml`. Die Zammad-Gruppe erwartet bei Untergruppen
  den vollqualifizierten Namen mit `::` (`ParentGruppe::Untergruppe`), Agenten der Gruppe bekommen eine E-Mail, wenn ihre Profil-Benachrichtigung
  „Neues Ticket“ aktiv ist. Die Anfrager-Adresse **muss vor dem Aktivieren** (`suspend: false`) angepasst werden.
- `role.yaml`: `create` lässt sich nicht per `resourceNames` einschränken (das Objekt existiert vorher nicht), es ist eine eigene Regel ohne
  `resourceNames`. Eine zweite Rolle erlaubt dem carplay-api-ServiceAccount (anderer Namespace) **nur** das Lesen der Update-Status-ConfigMap,
  keinen Zugriff auf die State-ConfigMap oder sonst etwas ([09008_CarplayApiUndIosApp](09008_CarplayApiUndIosApp.md)). Der ServiceAccount-Name muss zu
  `carplay-api` passen (`kubectl get sa -n carplay-api`).

### Benachrichtigungen: ntfy, ntfy-bridge

- **ntfy `base-url` muss der extern erreichbare HTTPS-Host sein**, nicht der interne `.tech.homeserver`-Name. Für iOS relayt ntfy.sh nur einen
  stillen „Wake-up“-Push, den Nachrichtentext holt das Handy danach über die Notification-Service-Extension per GET auf `${base-url}/…`. Ist
  die `base-url` ein LAN-only-Name (außerhalb WLAN/Tailscale nicht auflösbar) oder reines HTTP (von iOS App Transport Security geblockt),
  scheitert der Abruf still: Die Benachrichtigung kommt an (der APNs-Relay-Teil funktioniert), aber **ohne Inhalt**, und in der App wird nichts nachgeladen.
  Live bestätigt am 2026-09-15 (Tausende `messages_published`, `base-url` stand noch auf dem internen Host).
- `auth-default-access: deny-all` heißt: Ohne Token oder Login geht weder Publizieren noch Abonnieren, auch nicht von außen über `ntfy-tech.pkr-lab.de`. Der Default stand zuvor auf
  `read-write` (jeder durfte alles) und darf nur auf `deny-all` stehen, wenn **alle** Sender und Leser Zugangsdaten haben ([02014_Ntfy](../02000_Tech/02300_Benachrichtigung/02301_Ntfy/index.md#authentifizierung-und-zugangsdaten)).
  Der Default gilt auch für Aufrufe aus dem Cluster (`http://ntfy.ntfy.svc.cluster.local`): ntfy-bridge, alamos-apager, n8n und carplay-api brauchen deshalb alle einen
  Token, ein Sender ohne Token verstummt mit `403`, ohne dass ein Pod ausfällt. Die Token-Umgebungsvariable `NTFY_TOKEN` ist in den Charts optional
  (`secrets.ntfyToken.enabled`), ohne Token sendet das Skript wie bisher anonym, damit die Reihenfolge Chart → Umstellung nicht an einem Deploy-Zeitpunkt hängt.
- Nutzer, ACLs und Tokens liegen in `auth.db` im Daten-PVC (`local-path`, ein Node). Geht das PVC verloren, sind sie weg und mit `deny-all` kommt nichts mehr an.
  Vor jeder Änderung `auth.db` aus dem Pod sichern.
- **Anhänge sind nur mit `attachment-cache-dir` erlaubt.** Ohne den Eintrag lehnt ntfy jeden PUT mit Datei ab (`invalid request: attachments not allowed`). Das traf am
  11.10.2026 den Fehler-Screenshot des ISC-News-Workflows. Das Verzeichnis liegt auf dem Daten-PVC (1 Gi), deshalb sind Datei- und Gesamtgröße begrenzt (5 MB, 100 MB). Ein Anhang
  hat Ablaufzeit, ntfy räumt ihn selbst auf.
- **ntfy-bridge** bekommt die Basis-URL **ohne Topic**, z. B. `http://ntfy.ntfy.svc.cluster.local`.

### alert-caller

Telefon-Alarm im Cluster, Bedienung in [02019_TelefonAlarm](../02000_Tech/02300_Benachrichtigung/02303_TelefonAlarm/index.md). Der Anrufer wurde zuerst für eine externe VM gebaut ([09001_AnsibleRollen](../../capulus-ansible/09000_Hintergruende/09001_AnsibleRollen.md#alert_caller)), läuft aber vorerst als Pod,
weil ein Ausfall des Clusters (und damit kein Anruf) bewusst in Kauf genommen wird.

- **`hostNetwork: true`, `dnsPolicy: ClusterFirstWithHostNet`, `strategy: Recreate`, `nodeSelector` auf `homeserver`.** baresip handelt mit ICE und STUN eine Adresse für den Medienstrom aus. Im Pod-Netzwerk maskiert Flannel jeden neuen Fluss mit
  `MASQUERADE --random-fully` und wählt den Quellport zufällig, die per STUN gesehene Adresse und der Port zur Gegenstelle können dann auseinanderfallen (Überlegung aus den iptables-Regeln des Homeservers, nicht mit Linphone gemessen). Im Host-Netzwerk benutzt baresip den
  Port des Hosts, die Zuordnung übernimmt dann nur noch der Heimrouter (üblicherweise unabhängig vom Ziel, nicht geprüft). Folgen: Zwei Pods würden um Port 9310 und 10000–10100 streiten (deshalb `Recreate` statt Rolling), der Pod gehört auf den `homeserver` (Worker schlafen, dort gäbe es den Pod nicht),
  und `NetworkPolicy`s gelten für Pods im Host-Netzwerk nicht. Deshalb hat das Chart keine eigenen Policies. Den Port 9310 erreichen Pods über den Service, von außen blockiert UFW ihn (nur der Pod-CIDR ist erlaubt).
  Der Webhook hat keine Authentifizierung: Jeder Pod im Cluster könnte einen Anruf auslösen. Das ist wegen des Aufwands für einen Angreifer und des geringen Schadens (ein Anruf) in Kauf genommen. Ändert sich das, bekommt der Webhook ein Bearer-Token (`http_config.authorization` im Alertmanager).
- **`caller.py` liegt im Chart (`src/caller.py`) und kommt per ConfigMap in den Pod** (`.Files.Get`), nicht ins Image. So braucht eine Änderung am Skript keinen Image-Build, nur einen Merge: Die Prüfsumme der ConfigMap (`checksum/script`) startet den Pod neu. Das Image enthält die Werkzeuge,
  die sich selten ändern: `baresip` 4.12.0 (selbst gebaut, siehe 60020 für den Grund), Piper samt Stimme und sox. Das Dockerfile und `.dockerignore` sind die einzigen Pfade, die `build-images.yml` auslösen. Dieselbe `caller.py` benutzt die Ansible-Rolle für die VM.
- **`libre` wird gepatcht** (`patches/libre-sips-route.patch`, `patch -p1` im Dockerfile). Linphone antwortet mit `Record-Route: <sips:sip11.linphone.org:5061;lr>`, `libre` kennt in Routen nur `sip:` und liefert `ENOSYS`: Der ACK wird nicht gesendet und der Anruf direkt nach dem Abheben beendet. Der Patch akzeptiert `sips:` (mit TLS). Er gehört zu `re` v4.12.0, bei einem Versionssprung prüfen, ob `sip_request_alloc` in `src/sip/request.c` noch passt oder inzwischen selbst `sips` kennt. `.dockerignore` lässt deshalb `patches/` durch, und Änderungen dort lösen den Image-Build aus.
- **`baresip` wird ebenfalls gepatcht** (`patches/baresip-srtp-no-gcm.patch`): Wechselt die Gegenstelle mitten im Gespräch die SRTP-Suite, setzt baresip nur die Empfangsseite zurück und sendet mit der alten Suite weiter, das iPhone hört dann Stille. Der Patch nimmt die GCM-Suiten nicht an, damit Linphones re-INVITE (GCM zuerst) bei `AES_CM_128_HMAC_SHA1_80` bleibt. Wer GCM will, muss stattdessen in `modules/srtp/srtp.c` auch `srtp_tx` zurücksetzen und gründlich gegen Linphone testen. Auch hier bei einem baresip-Update prüfen, ob die Stelle noch passt.
- **ICE bleibt ungepatcht, bewusst:** `libre` arbeitet die Prüfliste kettenartig ab und wartet auf alle toten Kandidatenpaare des iPhones, deshalb beginnt die Ansage 16 bis 24 s nach dem Abheben. Schnellere Patches (Takt alle 20 ms, 4 statt 7 Wiederholungen) liefen am 2026-10-11 in ein Rennen: Prüfungen liefen in den Timeout, bevor das iPhone antwortete, das Paar wurde danach gültig, blieb aber im Status `Failed` (`icecomp: set_selected: invalid state 'Failed'`), und die Ansage kam nur manchmal. Deshalb wieder entfernt, Details in 10020. Das Dockerfile wendet alle Dateien `patches/libre-*.patch` und `patches/baresip-*.patch` der Reihe nach an.
- **Gepinnte Lieferkette im Build.** `re` und `baresip` werden nicht mehr per Git-Tag geklont (ein Tag lässt sich verschieben), sondern über den Commit (`BARESIP_RE_SHA`, `BARESIP_SHA`: `git init`, `git fetch --depth 1 <url> <sha>`, `checkout FETCH_HEAD`). Beide SHAs gehören zu `v4.12.0`; bei einem Versionssprung beide ARGs und `BARESIP_VERSION` zusammen ändern (`git ls-remote https://github.com/baresip/re.git refs/tags/vX.Y.Z`) und die Patches prüfen. Piper kommt aus `requirements.txt` mit Hashes aller Abhängigkeiten (`pip install --require-hashes`), erzeugt unter Python 3.12 (wie Ubuntu 24.04) mit `pip-compile --generate-hashes --allow-unsafe --strip-extras` aus `requirements.in`; die Kommentare, die `pip-compile` schreibt, sind entfernt. Neu erzeugen: `docker run --rm -v "$PWD":/w -w /w python:3.12-slim sh -c 'pip install pip-tools && pip-compile --generate-hashes --allow-unsafe --strip-extras --output-file=requirements.txt requirements.in'`, danach die `#`-Zeilen löschen. `requirements.txt` steht in `.dockerignore` (`!requirements.txt`) und in den Pfad-Filtern von `build-images.yml`. Das Basis-Image `ubuntu:24.04` pinnt Renovate per Digest ([07002_Renovate](../07000_CiCd/07002_Renovate.md)).
- **Das Dockerfile baut zweistufig** (Build-Stage mit Compiler, Laufzeit-Stage nur mit Bibliotheken) und kopiert `/opt/baresip` und `/opt/piper` (venv samt Stimme) herüber. Beides hängt an absoluten Pfaden, deshalb müssen beide Stages dieselbe Basis (`ubuntu:24.04`, Python 3.12) haben.
  `CMAKE_INSTALL_RPATH` ist nötig, sonst findet `baresip` seine Bibliotheken in `/opt/baresip/lib` nicht. Das Image läuft als Nutzer 1000 mit schreibgeschütztem Dateisystem. Beschreibbar sind nur `emptyDir`s: `/var/lib/alert-caller` (Ansage, Aufnahme), `/run/alert-caller` (Konfiguration von baresip, das in sein Verzeichnis schreibt) und `/tmp`.
- **Das SIP-Konto entsteht aus Umgebungsvariablen** (`SIP_USER`, `SIP_DOMAIN`, `SIP_PASSWORD`, …). Im Secret steht deshalb nur das Passwort statt einer ganzen Kontozeile, die man von Hand versiegeln müsste. Das Passwort darf kein `;`, `"` oder Leerzeichen enthalten, der Caller prüft das beim Start.
- **STUN:** `config.sip.stunServer` zeigt auf `stun.cloudflare.com:3478`, nicht auf den STUN-Server von Linphone: Der antwortet mit veralteten RFC-3489-Attributen, baresip lehnt das ab und die ICE-Sammlung scheitert (gesehen beim ersten Testanruf am 2026-10-11, Details in 10020).
- **Probes sind `tcpSocket`.** Der Webhook-Server hat keinen eigenen Health-Pfad.
- **`HC_PING_URL` ist ein optionaler Schlüssel** (`secretKeyRef.optional: true`): Ohne ihn läuft der Caller ohne healthchecks.io.
- Der Pod findet VictoriaMetrics über den Service-Namen (`config.vmUrl`), die Kontext-Abfragen der Paging-Regeln laufen also nur, solange VictoriaMetrics läuft.
- Registrierung: `alert-caller` steht in `argocd_platform_apps` und `argocd_network_policy_refined_namespaces` (`capulus-ansible/roles/argocd/defaults/main.yml`), `argocd/bootstrap/projects.yaml` wird mit `make render-bootstrap CORE_DIR=<Pfad zu capulus-core>` erzeugt. Die Tier-Policy aus `make argocd` greift nicht auf den Pod, weil er im Host-Netzwerk läuft.
- **`caller.py` kommt über die ConfigMap, nicht über das Image** (`.Files.Get "src/caller.py"` mit `checksum/script` am Deployment). Eine Code-Änderung braucht deshalb nur einen Merge, keinen Image-Build.
- **Zugriffsschutz:** `ALERT_CALLER_TOKEN` kommt aus dem SealedSecret `alert-caller-secrets` (`optional: true`, der Pod startet auch ohne Schlüssel), `ALERT_CALLER_AUTH_MODE` aus `config.auth.mode` (`log` oder `enforce`). Ablauf und Gründe:
  [02019_TelefonAlarm](../02000_Tech/02300_Benachrichtigung/02303_TelefonAlarm/index.md#zugriffsschutz-token). `hostNetwork` bleibt: SIP/ICE und der RTP-Bereich `10000`–`10100` laufen direkt auf dem Host, und eine NetworkPolicy greift dort nicht.

### mediamtx

- Die Konfiguration enthält nur die von den Defaults abweichenden Keys, mediamtx merged sie über seine eingebauten Standardwerte.
- **Publish (RTMP/RTSP) läuft als NodePort** für Encoder wie OBS/ffmpeg und ist **bewusst nicht** über den Cloudflare-Tunnel erreichbar:
  Streaming-Quellen bleiben intern ([02010_Mediamtx](../02000_Tech/02600_Kommunikation/02603_Mediamtx/index.md), „Warum Publish nicht über Cloudflare läuft“). Die
  NodePorts sind durch die UFW-Regeln bereits auf LAN und Tailnet beschränkt, es ist keine zusätzliche Firewall-Änderung nötig. Welche Ports
  extern freigegeben werden, steuert ausschließlich `ingress` bzw. `argocd/apps/tech/cloudflared/values.yaml`.
- Die Absicherung des Playbacks läuft komplett über mediamtx’ **eigene interne Benutzerverwaltung** (`authMethod: internal`), sie deckt
  Publish und Playback ab, kein externer Identity-Provider und kein JWKS-Endpunkt nötig. Der Browser bekommt einen normalen HTTP-Basic-Dialog von
  mediamtx selbst. Nutzername und Passwort liegen als **SHA256-Hash** (`sha256:<Base64>`) in `values.yaml`. Das ist ein ungesalzener Hash über den Klartext,
  kein Passwortschutz: Kurze oder wörterbuchnahe Passwörter lassen sich offline erraten, das Repo ist öffentlich. Die Passwörter müssen deshalb lang und zufällig sein; ein Wechsel auf `argon2:` mit SealedSecret ist offen. Die
  Platzhalter im Chart sind **absichtlich ungültige Hashes**: Auth ist damit standardmäßig für jeden dicht, bis echte Hashes eingetragen sind.
- **Keine API, kein `any`-Benutzer.** Die mediamtx-API (`api: no`, Port 9997 weder im Pod noch im Service) ist abgeschaltet. Sie erlaubt Änderungen an der Pfadkonfiguration bis hin zu `runOnInit`-Kommandos und war mit dem passwortlosen
  internen Benutzer `any` für jede Quell-IP offen; Metrics waren nie aktiviert. Der einzige Verbraucher war die Readiness-Probe, die jetzt per `tcpSocket` auf den HLS-Port prüft. Wer die API zum Debuggen braucht, schaltet sie in der
  ConfigMap vorübergehend ein und ergänzt einen Benutzer mit fester Quell-IP statt `ips: []`.
- **Speicher:** 256Mi reichten im Leerlauf, unter echter Last (aktiver Publish plus HLS-Muxing für mehrere Zuschauer) kam es aber zu
  wiederkehrendem OOMKilled → Pod-Neustart → 502 beim Zuschauer. Deshalb 512Mi als Puffer.

### n8n

- **HTML-Tags in ollama-pc nur über `ohneTags` entfernen (`lib/fakten.js`).** Die Funktion ersetzt so lange, bis sich nichts mehr ändert. Ein einzelner Durchlauf kann durch verschachtelte Eingaben neue Tags übrig lassen (CodeQL `js/incomplete-multi-character-sanitization`).
- **restic-Backup mit `VACUUM INTO` statt `.backup` (2026-12-20).** `sqlite3 .backup` kopiert seitenweise und beginnt von vorn, sobald n8n währenddessen
  in die Datenbank schreibt. Bei rund 1,9 GB lief der Job dadurch mehrfach stundenlang (einmal 7 h 51 min, am 20.12. über 17 h mit rund 16 TB
  geschriebenen Daten). Die Dauerlast auf der NVMe des `homeserver` bremste etcd (`EtcdWalFsyncSlow`, `NodeDiskIOSaturation`) und das Backup blieb aus
  (`BackupJobStale`). `VACUUM INTO` liest in einer einzigen Lesetransaktion und startet nicht neu. `activeDeadlineSeconds` begrenzt einen hängenden Lauf.
- **Alert-Zahl in `/status` und Morgenbericht aus dem Alertmanager.** Die Metrik `ALERTS` enthält auch stummgeschaltete und unterdrückte Alerts
  (worker-1 und controlplane-1 offline), am 20.12. waren das 38 statt 5. Beide Workflows fragen deshalb `/api/v2/alerts` ohne diese ab und lassen
  Signal-Alerts mit `severity: none` weg.
- **Heap-Limit und Parallelität (2026-11-15).** Am 14.11. ist n8n zweimal mit `JavaScript heap out of memory` abgestürzt. Der Workflow
  „Alertmanager → Mattermost“ scheiterte bei jedem Lauf am nicht vorhandenen Kanal `alerts`, Alertmanager wiederholte jede
  fehlgeschlagene Zustellung, und rund 15 dauerhaft feuernde Alert-Gruppen (schlafender worker-1) erzeugten 148 Läufe in einer Stunde,
  dazu je Fehler den Error-Workflow. Der Heap stieg in wenigen Minuten auf 1,4 bis 1,9 GB. `NODE_OPTIONS=--max-old-space-size=1536`
  lässt Platz für Nicht-Heap-Speicher unter dem Limit von 2Gi. `N8N_CONCURRENCY_PRODUCTION_LIMIT=10` stellt weitere Produktionsläufe in die
  Queue, statt sie parallel zu starten.
- **Nachweis-Erkennung (`nachweise-erkennen.json`).** Die Dateien kommen per Mail, weil der HTTP-Connector in Power Automate eine
  Premium-Lizenz braucht und n8n dafür einen öffentlichen Pfad bräuchte. Bei einem Foto las `gemma3:27b` im Test am 25.12.2026 einmal das
  Ausstellungsjahr falsch (2024 statt 2026), ohne Unsicherheit zu melden. Deshalb ist jede aus einem Bild gelesene Angabe als „bitte prüfen“
  markiert. `poppler-utils`, `vips-tools` und `vips-heif` im Image wandeln Scans und HEIC in JPG um, das Modell liest nur JPG und PNG.
  Die Workflow-Einstellungen speichern keine Ausführungen, weil diese die Nachweise enthielten und im restic-Backup landen könnten.
  Gelöscht wird nach 7 statt 10 Tagen, damit ein ausgefallener Lauf die Frist nicht reißt. „Aktuelle Datei“ ist ein leerer Node hinter der Schleife, damit die Code-Nodes nicht auf einen Ausgang des Schleifen-Nodes verweisen.
- **Nachweis-Bot (`isc-nachweis-bot`).** Eigener Dienst statt eines weiteren Endpunkts im Auskunft-Bot, damit dieser rein lesend bleibt.
  Ohne `modus: active` sperrt der Browser jeden Schreibzugriff, auch bei einem Fehler im Code. Im Modus `active` geht nur das Abhaken
  ohne Mail für die gerade bearbeitete Anmeldung durch.
- **Postfach-Aufräumen (`postfach-aufraeumen.json`).** Verschiebt nur in den Papierkorb, damit sich ein Fehlgriff zurückholen lässt. `Nachweise` ist
  ausgenommen, weil Zertifikate sonst im Papierkorb liegen blieben.
- Das Image ist ein Custom-Build (`argocd/apps/tech/n8n/image/Dockerfile`): `n8n-nodes-imap` plus `whatsapp-web.js` und Chromium für die
  Workflows, die WhatsApp-Nachrichten aus einem Code-Node senden. Verwendet wird das offizielle npm-Paket `whatsapp-web.js`
  (github.com/wwebjs/whatsapp-web.js), **nicht** das ältere `wwebjs@1.23.1-alpha.7` (Alpha von 04/2024 mit Puppeteer 18 und ohne
  Kanal-Unterstützung, also ohne `@newsletter`-IDs).
- Der Code-Node „An WhatsApp senden“ startet `whatsapp-web.js`/Chromium in einem **eigenen Node-Prozess** (`child_process`), weil der Task-Runner
  alle Prototypen einfriert und Puppeteer darin scheitert. Externe npm-Module braucht der Code-Node deshalb nicht, `whatsapp-web.js` lädt nur der
  Kindprozess.
- **Webhook-Authentifizierung und Absicherung (Incident 012, 2026-10-17)** ([02012_N8n](../02000_Tech/02700_Automatisierung/02701_N8n/index.md#webhook-authentifizierung)):
  - **Header Auth mit `Authorization: Bearer`.** Alertmanager setzt diesen Header nativ (`http_config.authorization`, wie beim alert-caller), und alamos-relay sowie das Shell-Skript brauchen
    keinen eigenen Headernamen. Je Sender ein eigenes Credential, damit eine Rotation nur einen Sender trifft.
  - **Reihenfolge beim Einschalten: erst die Sender, dann n8n.** Ein Webhook mit Header Auth lehnt Anfragen ohne Header mit `403` ab. Würde n8n zuerst umgestellt, gingen Einsatzalarme (Relay)
    und Banana-Pi-Meldungen (Alertmanager) verloren, bis die Sender nachgezogen haben. Die Sender schicken den Header vorher schon mit, n8n ignoriert ihn solange.
  - **Der Relay reicht den Header selbst an.** Er kennt das Token aus dem Schlüssel `n8nToken` desselben SealedSecret wie das Pfad-Token. Alamos selbst kann keinen Header setzen und ruft weiter nur die
    geheime Relay-URL.
  - **Nightly-Wake: `https://` statt `http://` und `curl --fail`.** Traefik leitet HTTP mit `301` auf HTTPS um, curl folgt nicht, der Bericht kam mit der alten URL nicht an und die Journal-Warnung
    erschien nur bei Verbindungsfehlern. Mit `--fail` löst jetzt auch ein `403` oder `301` die Warnung aus.
  - **`N8N_PROTOCOL` bleibt `http`.** Der Pod-Listener spricht HTTP, TLS endet an Traefik, Liveness- und Readiness-Probe sind HTTP. Ein `https` würde n8n ohne eigenes Zertifikat nicht sinnvoll bedienen
    und ein ausgefallenes n8n verliert Einsatzalarme. Die Links in Oberfläche und Webhook-URLs kommen aus `WEBHOOK_URL` und `N8N_EDITOR_BASE_URL`, beide auf HTTPS.
  - **`N8N_SECURE_COOKIE: "true"`.** Die Oberfläche ist per `301` ohnehin nur über HTTPS erreichbar. `N8N_BASIC_AUTH_ACTIVE` ist seit n8n 1.0 wirkungslos und wurde entfernt, die Anmeldung läuft über die Benutzerverwaltung.
  - **`child_process` und Execute Command bleiben bewusst.** Der WhatsApp-Sendeprozess (siehe oben), die Aufräumjobs von Xibo und Instagram (`find -delete`, `rm`) und der KI-Lauf (liest das ServiceAccount-Token zum Skalieren von Ollama) brauchen sie. Ersatz
    durch CronJobs würde laufende Workflows umbauen und eigene Rechte für NFS und Ollama verlangen. Das Restrisiko (Codeausführung durch jeden, der Workflows bearbeiten darf) wird durch 2FA am Owner-Konto begrenzt.
  - **ISC-News hat keinen HTTP-Webhook.** News kommen per Mail (Mail-Router prüft Absender und `KeyFile.json`) oder über das Formular mit Basic Auth. Ein Webhook ohne Anmeldung hätte Veröffentlichungen für jeden ermöglicht.
- **Instagram-Bilder** (`instagram.*` in der `values.yaml`, Workflow `instagram-post-per-mail.json`, [02007_InstagramPostPerMail](../02000_Tech/02600_Kommunikation/02602_InstagramPostPerMail/index.md)):
  - **Öffentlicher Pfad statt Upload.** Die Graph API nimmt für Bilder nur eine `image_url`, die Meta selbst abruft. Deshalb beantwortet n8n für genau diesen
    Zweck Anfragen aus dem Internet. Das ist die einzige Abweichung vom Grundsatz „n8n bleibt unerreichbar“ (siehe alamos-relay unten). Ein eigener Relay-Dienst
    wurde bewusst nicht gebaut: Er bräuchte Image, Chart, NetworkPolicy und einen Upload von n8n dorthin, für Dateien, die nach Sekunden wieder gelöscht werden.
  - **Zweiter Ingress mit `pathType: Exact`.** Der bestehende Ingress `n8n.prod.homeserver` bleibt unverändert. Der neue Host `instagram-bilder-prod.pkr-lab.de` routet
    nur `/webhook/instagram-bild`, alles andere auf diesem Host hat keine Regel und endet bei Traefik mit 404. Mit `Prefix` würde jeder spätere Webhook, dessen Pfad so
    beginnt, mitveröffentlicht. Der Wildcard `*.pkr-lab.de` zeigt schon auf den TECH-Tunnel, deshalb ist kein DNS-Eintrag nötig.
  - **`emptyDir` statt PVC.** Die Bilder sind kurzlebig und dürfen einen Pod-Neustart nicht überleben. Auf dem NFS-PVC lägen öffentlich abrufbare Dateien neben der n8n-
    Datenbank. Der Mount stellt zugleich sicher, dass der Ordner existiert und für uid 1000 beschreibbar ist (`fsGroup`), ohne dass der Workflow sich darum kümmern muss.
  - **`N8N_RESTRICT_FILE_ACCESS_TO`** enthält jetzt `/data/instagram-bilder`. Die Variable ersetzt den n8n-Standard (`~/.n8n-files`), nicht ergänzt ihn: Wer sie setzt, muss alle
    erlaubten Ordner aufzählen. Der Lese-Node im öffentlichen Zweig kann damit nichts außerhalb des Bilderordners lesen, auch wenn der Pfadcheck im Code-Node versagte.
  - **Token statt Dateiname.** Die Datei heißt `<32 Hex-Zeichen>-<Nr>.jpg`. Der Code-Node lässt nur dieses Muster zu und baut den Pfad selbst, nie aus der Anfrage. Ein
    erratbarer Name (Zähler, Zeitstempel) wäre öffentlich lesbar.
  - **Wait-Node mit POST.** Der n8n-Wait-Node nimmt den Fortsetzungs-Aufruf standardmäßig per GET an, der ntfy-Button `method=POST` sendet aber POST und bekäme `404`. Der Node
    „Warten auf Freigabe“ steht deshalb auf `httpMethod: POST`, in `instagram-post-per-mail.json` und in `isc-news-veroeffentlichen.json` (dort am 11.10.2026 nachgezogen, vorher
    lief der Button ins Leere).
  - **Zuschnitt rechnet in der EXIF-ausgerichteten Ansicht.** Edit Image dreht ein EXIF-gedrehtes JPEG vor dem Zuschnitt. Rechnet man den Zuschnitt im ungedrehten Raum, wird ein
    Hochkantfoto falsch beschnitten (beobachtet mit n8n `2.42.3`).
  - **Zuschnitt mit Sicherheitsabstand** (`0,805` statt `0,8`, `1,905` statt `1,91`): Nach dem Skalieren rundet das Bild auf ganze Pixel und könnte sonst knapp außerhalb
    von 4:5 bis 1,91:1 landen, was Meta ablehnt.
  - **Gleiche JSON-Datei wie beim ISC-Workflow.** Der Power-Automate-Flow liefert den Anhang Base64-kodiert und mit deutschen Feldnamen (`titel`). „Mail lesen“ dekodiert deshalb bei Bedarf, „Beitrag pruefen“ kennt `titel` und `untertitel`. Ohne das endete der erste Lauf mit „JSON-Anhang ist nicht lesbar“ (gleicher Fehler wie beim ISC-Workflow am 11.10.2026).
  - **Betreff `INSTAGRAM1002011` statt `HOMEPAGE1002011`.** Der [Mail-Router](0900e_MailRouter.md) ordnet Betreffe mit `HOMEPAGE1002011` dem Ordner `ISC-NEWS` zu. Ein Betreff mit diesem Kennzeichen landete dort und
    der Instagram-Trigger sähe ihn nie.
- **ISC-Duplikate-Bot** (Bot `argocd/apps/tech/isc-duplikate-bot`, Workflows `isc-duplikate-*.json`, [02107_IscDuplikateBot](../02000_Tech/02100_Isc/02107_IscDuplikateBot/index.md)):
  - **Freigabe je Paar für Unsicheres.** Zusammenführen ist nicht umkehrbar und trifft bei einer Fehlzuordnung zwei Menschen. Automatisch laufen nur die sicheren Paare (seit 25.12.2026), alle anderen brauchen die Freigabe.
  - **Abbruch beim ersten Problem.** Ändert das ISC seine Oberfläche, trifft es höchstens ein Paar.
  - **Manuell ist Testlauf.** Ein Klick auf „Manuell starten“ soll nichts löschen.
  - **Stand aus dem Testlauf.** Der echte Lauf verlangt den Fingerabdruck beider Datensätze. So wird nur ausgeführt, was freigegeben wurde.
  - **Erlaubnisliste statt Sperrliste.** Die Vergleichsmaske speichert einzelne Aktionen sofort (`duplikateService`). Der Bot lässt nur die zwei Formulare des freigegebenen Paars und das Löschen der zuvor gefundenen Platzhalter durch.
  - **Verschieben nur mit „Alles nach links/rechts“.** Die Sammelaktion folgt den Regeln des ISC. Einzeln löscht der Bot nur Platzhalter (Mailadresse, Anschrift), danach lädt er die Maske neu und prüft, dass sie weg sind.
  - **Liste per `fetch` und `DOMParser`.** Die Tabelle blendet je Seite nur 25 Zeilen ein, die Server-Antwort enthält alle. Die Abfrage dauerte am 25.12.2026 rund 60 Sekunden.
- **ISC-Abzeichen-Bot** (Bot `argocd/apps/tech/isc-abzeichen-bot`, Workflow `isc-abzeichen-melden.json`, [02008_IscAbzeichenBot](../02000_Tech/02100_Isc/02101_IscAbzeichenBot/index.md)):
  - **Eigener Dienst, gemeinsamer Code.** Login, Gliederungswechsel, `ladeUrkundenListe` und Filter kommen aus `libs/isc-common` (siehe unten, isc-bots).
  - **Liste über `dlrg_DoPost` statt über HTML.** Die Tabelle wird per JavaScript nachgeladen. Der Bot ruft im Browser dieselbe Funktion wie die Oberfläche auf.
  - **Filter nach PO-Nummer, nicht nach Namen.** Bezeichnungen ändern sich, die Nummern 111, 121 bis 123 und 141 nicht.
  - **„Heute abgenommen“ ist `pruefungAm`.** Der Vorgänger verglich mit dem Stand vom Abendbeginn, Einträge von vor 17:25 fehlten deshalb. Über den Prüfungstag zählt jede Abnahme des Tages, nachgetragene ältere Prüfungen nicht.
  - **Stand in n8n, nicht im Bot.** Gesehene UIDs liegen mit Datum in den Static Data.
  - **Fehler nur einmal je Code.** Bei 5-Minuten-Takt käme sonst bei einem Ausfall alle 5 Minuten eine Meldung. Der Lauf um 19:10 meldet immer, damit eine fehlende Zusammenfassung nicht wie „nichts abgenommen“ aussieht.
  - **Chart startet inaktiv** bis `scripts/seal-isc-abzeichen-bot.sh` gelaufen ist.
- **ISC-Anwesenheit-Bot** (Bot `argocd/apps/tech/isc-anwesenheit-bot`, Workflow `isc-anwesenheit-melden.json`, [02009_IscAnwesenheitBot](../02000_Tech/02100_Isc/02102_IscAnwesenheitBot/index.md)):
  - **Eigener Dienst statt Endpunkt im Abzeichen-Bot.** Gleiche Technik, aber anderer Zweck, eigener Token und eigenes Deployment. Ein Ausfall des einen Bots trifft den anderen nicht.
  - **Zwei Service-Aufrufe statt Filter und Reiterwechsel.** Die Seite filtert und zählt nur in der Oberfläche. Der Bot ruft `loadTeilnehmerListe` (enthält die `managerId`) und `gruppenAnwesenheiten` (alle Gruppen, ein Jahr Anwesenheiten) direkt auf und verbindet sie über die `personUid`. Das ist schneller und bricht nicht, wenn sich die Tabellenspalten ändern.
  - **Suche über die Nummer, nicht über die Person.** Die Manager-ID kann auf eine andere Person übergehen. Der Bot ermittelt bei jedem Lauf die aktuelle Person, der Flow merkt sich `Manager-ID:Person:Stufe`, damit die neue Person wieder gemeldet wird.
  - **Nur Status `A` zählt, jeder Tag einmal.** Eine Person in zwei Gruppen am selben Tag zählt nicht doppelt.
  - **Doppelt vergebene Nummern werden übersprungen.** Das ist eine Datenpflege-Frage im ISC, keine Aufgabe des Bots.
  - **Wiederholung um 16:10 und 16:20, aber nach 16:30 nichts mehr.** Ein ISC-Aussetzer kostet so nicht den ganzen Donnerstag, und die Mails kommen nie zu spät.
  - **Spaltenmenü über die Struktur, nicht über die Beschriftung.** Der Bot klickt `.keep-open > button` in der Werkzeugleiste der Teilnehmertabelle. Am 24.12.2026 hieß der Knopf im ISC „Spalten auswählen“ statt wie im Bot erwartet „Spalten“, alle drei Läufe des Tages scheiterten im Schritt `training`.
  - **Ansichtsfehler brechen nicht ab.** Filter und Spalten sind für die Daten unerheblich. Eine umgebaute Werkzeugleiste darf die Erinnerungen nicht verhindern.
  - **Chart startet inaktiv** bis `scripts/seal-isc-anwesenheit-bot.sh` gelaufen ist.
- **Selektoren aller ISC-Bots.** Reihenfolge: `id`, `name`, `data-field` oder `onclick`, dann Struktur, zuletzt tolerant verglichener Text (Groß- und Kleinschreibung, Leerzeichen). Sichtbare Beschriftungen ändern sich ohne Ankündigung, und der Anmeldeknopf zeigt je nach Seite „Login“ bei `value="Anmelden"`. Unscharfes Raten gibt es bewusst nicht: Die Bots schreiben Daten und verschicken Mails, im Zweifel sollen sie mit `FORM_CHANGED` abbrechen.
- **ISC-Manager-Bot** (Bot `argocd/apps/tech/isc-manager-bot`, Workflow `isc-manager-bot-sync.json`, [0200a_IscManagerBot](../02000_Tech/02100_Isc/02103_IscManagerBot/index.md)):
  - **Start mit `replicaCount: 0` und `secrets.enabled: false`.** SealedSecrets sind an Namespace und Name gebunden, ein Pod ohne die sechs Werte stünde im `CreateContainerConfigError`. `scripts/seal-isc-manager-bot.sh` versiegelt die Werte, schaltet das SealedSecret ein und setzt eine Replica.
  - **Eigenes TOTP statt Mensch oder Schlüsselbund.** Der Bot braucht den zweiten Faktor bei jedem Lauf, also liegt das Base32-Secret im SealedSecret und `otpauth` erzeugt den Code. Unter 5 Sekunden Restzeit wird auf das nächste 30-Sekunden-Fenster gewartet, sonst läuft der Code beim Absenden ab. Ein abgelehnter Code wird einmal mit dem Code des nächsten Fensters wiederholt, ein Code geht nie zweimal raus.
  - **Klick auf „Anmelden“ in SEWOBE navigiert verzögert.** Der Button ist `type="button"` mit JavaScript-Handler. Playwright wartet daher nicht auf die Navigation, und das alte Formular war noch sichtbar, als der Bot prüfte (Fehlalarm `LOGIN_FAILED`). `clickAndSettle` in `src/pw.ts` wartet auf `framenavigated` der Hauptseite. Dasselbe gilt für den Abmelde-Klick: Ohne Warten schloss der Kontext die Anfrage ab, bevor sie den Server erreichte.
  - **SEWOBE-Abmeldung über die Startseite.** Die Personenseite hat keinen Abmeldeknopf, `#logout` liegt nur auf der Hauptseite. Der Bot lädt sie vor dem Klick.
  - **Zwei verschachtelte Frames in SEWOBE.** Suchergebnisse stehen in `iframe#iframemain` > `iframe#SEARCHCONTENT`, die Person in `iframe#DETAIL`. Fertig ist die Suche erst, wenn der Frame „Suchbegriff: <Begriff>“ zeigt, dann entweder Karten (`div.card.contacts`) oder `div.emptyresponse`. Der leere Ausgangszustand zeigt denselben Leertext wie „kein Treffer“, deshalb wird zuerst auf den Suchbegriff gewartet. Die Suche dauert rund 20 s (`SEARCH_TIMEOUT_MS` 90 s).
  - **Aktiv heißt `status_aktiv`.** Das Symbol im Kartenstatus trägt die Klasse `status_aktiv`, andere Status (Vorerfassung, Passiv, Gekündigt, Nur Zahler, Externer Kunde …) nicht. Nur aktive Personen werden übertragen, der Rest ist `skipped`.
  - **Abgleich im ISC über die Personenliste, nicht über die Suche.** `POST /apps/personen?page=ajax&action=loadpersonlist&minimal=1&format=json&noheader=1` mit `limit=20000` liefert alle Personen mit `uid`, `name`, `vorname`, `gebDate` und `dlrgManagerId`. Die Seitensuche findet die Id nicht zuverlässig. Gefiltert wird im Browser (`page.evaluate`), damit nur Treffer den Seitenkontext verlassen.
  - **Speichern der Grunddaten per AJAX, Erfolg erst nach über 2,5 s.** `#grunddatensubmit` zeigt zuerst einen Spinner, `alert-success` erscheint später (Timeout 45 s). Ist ein Feld nach Parsley ungültig, passiert gar nichts: kein Indikator. Der Bot erkennt `.parsley-error` und meldet nur Feldnamen (`FORM_INVALID`). Nach jedem Speichern wird die Seite neu geladen und zurückgelesen (`SAVE_UNCONFIRMED` bei Abweichung).
  - **Doppelte IDs im ISC-HTML** (`#personUid`, `#gldId` …). Alle Selektoren sind auf das jeweilige Formular eingeschränkt (`#persongrunddatenform #vorname`).
  - **Neue Person erzeugt weder Weiterleitung noch Meldung.** Nach dem POST steht wieder das leere Formular unter derselben URL. Der Bot findet die neue `uid` danach über die Personenliste (Id). Die Mitgliedschaft legt das ISC aus der im Formular gewählten Gliederung selbst an, der Bot prüft das und ergänzt sie nur bei Bedarf.
  - **Gliederungsfeld braucht echtes Tippen.** Ein per Skript ausgelöstes `input`-Ereignis öffnet das Vorschlagsmenü nicht. Der Bot tippt mit `pressSequentially`, klickt den Vorschlag und prüft das versteckte `#newedvnummer` (bei Mitgliedschaft `#gliederungedvnummer`) auf die EDV.
  - **Adresse an Ort und Stelle ändern.** Das ISC nutzt je Typ nur den neuesten Eintrag. Der Bot bearbeitet die neueste „Private Anschrift“ (höchste Zeilen-Id) und legt nur an, wenn keine existiert. Das Land ist ein bootstrap-select und wird über `selectpicker('val', …)` gesetzt, die Zuordnung läuft über den Anzeigenamen gegen die Optionsliste des ISC.
  - **Keine Namen in Fehlern und Logs.** Playwright-Fehlertexte enthalten Locator-Beschreibungen (zum Beispiel den Suchbegriff). Sie werden nie weitergereicht, die Antwort nennt Schritt und Code. Der Logger verwirft Felder mit Personenbezug. Ein Test prüft Logs und Antworten auf Namen, Nummern, Passwörter und TOTP-Codes.
  - **Bot-Neustart jederzeit.** Der Bot hält keinen Zustand, die Idempotenz kommt aus der DLRG-Manager-Id beim Anlegen.
  - **Neue SEWOBE-Mitglieder stehen oft schon im ISC (2026-12-02).** Die sieben Nummern `…700783` bis `…700789` meldete der Workflow „Neue Mitglieder“ am 02.12.2026, im ISC gab es alle Personen schon seit 01.09.2025 bis 19.11.2026: angelegt über das Anmeldeformular, mit Adresse und Kontakten, aber ohne DLRG-Manager-Id und bei zwei Personen mit einer Mitgliedschaft ohne Mitgliedsnummer und ohne Eintritt (eine Person war doppelt vorhanden, das ergibt `ISC_AMBIGUOUS`). Der Bot hatte sie nie angefasst: Der Workflow meldete damals nur, `/sync` lief in n8n nicht. Seitdem überträgt der Workflow jedes aktive neue Mitglied selbst per `/sync`. Der Bot ergänzt dabei eine vorhandene Person, statt eine zweite anzulegen.
  - **Die Mitgliedschaft hat eigene Felder.** Das Formular `#personmembershipform` hat `mitgliedsnummer`, `familiennummer`, `eintritt` und `austritt`. Ältere, von Hand angelegte Mitgliedschaften tragen den Eintritt (immer der Monatserste), selten die Nummer. Der Bot trägt beides aus SEWOBE nach. Die Zeile wird wie die Adresse über den Bearbeiten-Knopf (`mergeDataAndMembershipForm`) geöffnet, die Felder werden erst nach dem Befüllen von `mitgliedschaftsId` gelesen.
  - **Eintritt steht in SEWOBE in einem Widget-Frame.** Der Kasten „Mitgliedsdaten“ (Gliederungsebene, Mitgliedsnummer, Eintritt, Status) lädt als `iframe[src*="widget_finanzdaten"]` in `iframe#DETAIL` und ist erst nach dem Laden der Personenseite da. Der Bot wartet auf die Tabelle `table.sgm_maskeform` und liest die Zeile „Eintritt:“ nur kurz. Fehlt der Eintritt, bleibt der ISC-Wert unverändert.
  - **Kontakte liegen im ISC hinter dem Tab „Kontakt“.** `#personcontactform` hat je Eintrag Typ (`0` Festnetz privat, `2` Handy, `3` E-Mail) und Wert, `addRow` **klont die letzte Zeile samt Typ und Wert**. Der Bot setzt deshalb nach dem Hinzufügen Typ und Wert immer neu. Gespeichert wird mit dem ersten Knopf (`editPersonElement`), ohne Seitenwechsel. Ob der Erfolgsbalken erscheint, ist unsicher, deshalb zählt nur die Gegenprüfung nach dem Neuladen. Das Anlegeformular hat dafür die Felder `tel_pri`, `tel_mobil` und `email`.
  - **Nacharbeit statt Vertrauen ins Anlegeformular.** Nach dem Anlegen liest der Bot die Person zurück und gleicht sie erneut ab. Der Mock bildet das Anlegeformular so nach, wie es sich im echten ISC zeigt. Ob es Id, Gliederung und Kontakte auch wirklich übernimmt, ist an echten Daten nicht geprüft, die Nacharbeit fängt es ab. Das Anlegen akzeptiert deshalb auch einen Treffer über Name und Geburtsdatum.
  - **Mitgliedschaft bearbeiten öffnet ein Modal, das offen bleibt (2026-12-02).** Der erste Dry-Run über das Test-Formular endete bei Hoffmann mit `TIMEOUT` im Schritt `isc-read`. Ein Klick auf den Bearbeiten-Knopf der Mitgliedschaft öffnet `#membershipModal` (Formular, Schließen-Knopf `button[data-dismiss="modal"]`). Es überdeckt die Seite, der Klick auf die Adresse danach lief 30 s in den Timeout. Die übrigen sechs Personen endeten mit `BUSY`, weil der Lauf die Sperre länger als die 60 s Wartezeit hielt. Der Bot schließt das Modal nach dem Lesen (`closeOpenModal`) und vor dem Abmelden, denn auch der Abmelde-Knopf ist bei offenem Modal nicht erreichbar. Der Mock bildet das Modal mit Overlay nach, sonst fiel der Fehler in den Tests nicht auf. Das Schließen von Kontext und Browser hat ein Zeitlimit von 10 s, damit ein hängender Chromium die Sperre nicht festhält.
  - **Der HTTP-Node schickt alle Personen gleichzeitig, auch mit Batching (2026-12-02).** Im Testlauf endeten fünf von sieben Personen mit `BUSY`, obwohl der Bot nichts hing: „Person abgleichen“ feuert alle Anfragen auf einmal, der Bot lässt nur einen Lauf zu und gibt Wartenden nach `LOCK_WAIT_MS` (60 s) `BUSY`. `durationMs` zählt die Wartezeit auf die Sperre mit. Die Option Batching (Items per Batch 1) half nicht: Sie verzögert nur den **Start** der Anfragen, der Node wartet nicht auf deren Ende (acht Personen brauchten zusammen 99 s, sechs davon `BUSY`). Hintereinander laufen sie nur in einer Schleife: „Je Person“ (Loop Over Items, Größe 1) vor „Person abgleichen“, dessen Ausgang zurück in die Schleife führt. „Abgleich auswerten“ hängt am Ausgang „done“ und ordnet die Antworten nach Reihenfolge den Personen zu.
  - **Mitgliedschaft wird aus der Personenliste gelesen, nicht über das Modal (2026-12-02).** Auch nach dem Modal-Fix endete Hoffmann im Testlauf mit `TIMEOUT` im Schritt `isc-read`, mit Pod und Image nachweislich auf dem neuen Stand. Im echten ISC ließ sich der Ablauf Schritt für Schritt fehlerfrei nachspielen, die Ursache blieb offen. Die Personenliste (`loadpersonlist`) liefert je Person `mitgliedschaften` mit `id`, `gliederung.edvnummer`, `mitgliedsnummer` und `eintrittFormatiert`. Der Bot liest die Mitgliedschaft deshalb daraus (Gliederung über die EDV-Nummer, bei mehreren die höchste Id), der Dry-Run klickt gar nicht mehr in das Modal. Geöffnet wird es nur noch beim echten Ändern, dort mit beschrifteten Schritten (`FORM_CHANGED: Zeitüberschreitung bei: …`). Auch das Lesen der Adresse nennt jetzt den Schritt.
  - **Kontakte werden mit dem SEWOBE-Stand überschrieben (2026-12-02).** Zwischenzeitlich ergänzte der Bot nur fehlende Kontakte. Das ISC enthielt aber abweichende Werte, etwa die Ortsgruppen-Adresse `info@…` als E-Mail eines Mitglieds. Entscheidung: SEWOBE ist die Quelle, der Stand dort soll im ISC stehen. Telefonnummern vergleicht der Bot nur nach Ziffern, sonst galt dieselbe Nummer mit anderer Leerzeichen-Gruppierung als Abweichung und wurde unnötig neu geschrieben. Leere SEWOBE-Felder löschen im ISC nichts.
  - **Kontakte speichern: Antwort auslesen, `googlemail.com` wird zu `gmail.com` (2026-12-02).** Der erste echte Lauf für Griese endete mit `SAVE_UNCONFIRMED` im Schritt `isc-contacts`: Das ISC hatte die E-Mail mit `@gmail.com` statt `@googlemail.com` gespeichert und das Festnetz-Telefon nicht. Die Gegenprüfung verglich Wert gegen Wert und schlug an. Der Bot behandelt beide Domains seitdem als gleich. Das Speichern ist ein AJAX-Aufruf (`action=editpersoncontact`), die Erfolgsmeldung hängt als Klasse am Container `#personcontactformindicatordiv` selbst, nicht an einem Kind. Der alte Selektor griff nie und der Bot wartete jedes Mal 10 s. Der Bot liest jetzt die JSON-Antwort (`status`, `mess`) und nennt die Meldung des ISC im Fehler. Bleibt die Antwort aus, prüft er die Pflichtfelder (`FORM_INVALID`). Die Mitgliedschaft wird vor den Kontakten gespeichert, damit ein Kontaktfehler sie nicht blockiert. Das Festnetz fehlte weiterhin, siehe nächster Punkt.
  - **Das ISC verwirft Kontakte vom Typ „Festnetz (privat)“ beim Speichern (2026-12-02).** Der Bot-Lauf für Griese endete mit `SAVE_UNCONFIRMED` (`details: Antwort des ISC: ok, telefon`): Das ISC bestätigt das Speichern mit `{"status": true}`, die Zeile fehlt danach. Ein Test von Hand im Kontakt-Tab mit derselben Anfrage (Zeile hinzufügen, Typ „Festnetz (privat)“, Nummer, Speichern) lieferte dasselbe Ergebnis, es ist also kein Fehler des Bots. Handy (`2`) und E-Mail (`3`) werden gespeichert. Der Verdacht ist, dass der Typ-Wert `0` serverseitig als leer gilt. Der Bot schreibt deshalb keinen Festnetz-Kontakt mehr (weder über den Kontakt-Tab noch über das Feld `tel_pri` im Anlegeformular). Entscheidung: Hat SEWOBE kein Mobil und die Person im ISC noch kein Handy, wird die Festnetznummer als Handy eingetragen. Ein vorhandenes Handy ersetzt sie nie, ein Mobil aus SEWOBE hat Vorrang.
  - **Nur der erste Lauf mit echten Daten zählt.** Speichern der Kontakte und Mitgliedschaftsänderungen wurden nur gegen die Mocks getestet. Vor dem ersten echten Lauf das Test-Formular mit Testlauf „Ja“ benutzen und die Felder im Diff prüfen.
- **ISC-News-Mail kommt aus Power Automate** (Workflow `isc-news-veroeffentlichen.json`, Node „Mail lesen“, [0200b_IscNewsBot](../02000_Tech/02100_Isc/02104_IscNewsBot/index.md#n8n-workflow-einrichten)):
  - **Base64-JSON wird akzeptiert.** Der Anhang `homepage.json` kam beim ersten echten Lauf (11.10.2026) Base64-kodiert an (`eyJ0aXRlbCI6…`), vermutlich doppelt kodiert.
    `JSON.parse` scheiterte und der Lauf endete mit „JSON-Anhang ist nicht lesbar“. Der Node versucht erst Klartext-JSON, dann Base64. So funktionieren beide Absenderseiten, auch
    wenn der Flow in Power Automate später korrigiert wird.
  - **Deutsche Feldnamen `titel`, `untertitel`, `kategorien`.** Der Power-Automate-Flow liefert sie klein und deutsch. Ohne die zusätzlichen Namen fehlte nach der Dekodierung die
    Überschrift. Weitere Felder aus dem Flow (`autor`, `freigegebenVon`, `datum`, `bilder`) werden ignoriert, der Autor kommt aus `DEFAULT_AUTHOR` des Dienstes.
  - **HTML wird bereinigt.** Outlook hängt `<attachment id="…"></attachment>` an und füllt leere Zeilen mit `<p>&nbsp;</p>`. Beides fliegt raus, bevor der Text in den
    ISC-Editor geht. Der Mail-Text selbst taugt nicht als Quelle: Er enthält dasselbe JSON mit rohen Zeilenumbrüchen in einem String und ist damit ungültig.
  - **Schlagwort-Feld im ISC ist jQuery tokenInput mit Theme `facebook`.** Der erste echte Lauf (11.10.2026) scheiterte im Bot mit `FORM_CHANGED` am Selektor `input.token-input-input-token`, der nur im Mock
    existierte. Im echten HTML heißt das sichtbare Feld `#token-input-mainUploadUploadKeywordTk` (Klassen tragen das Suffix `-facebook`), der Wert landet im versteckten `#mainUploadUploadKeywordTk`.
    Der Mock bildet das jetzt so nach. Der Dropzone-Datei-Input (`input.dz-hidden-input`) hängt Dropzone an `body`, nicht in `#mainUpload`: Der Bot nimmt deshalb den Fallback über den Dateidialog (Klick auf die Dropzone).
  - **Mail ohne `mode` veröffentlicht.** Der Power-Automate-Flow liefert kein `mode`, schickt die Mail aber erst nach der Freigabe (`freigegebenVon`). Mit Standard `draft` blieb die News nach dem ersten echten Lauf (11.10.2026, News 142386) gesperrt.
    Für Mails gilt deshalb `publish`, außer das JSON sagt `draft` oder `entwurf`. Formular und Webhook behalten `draft`.
  - **Die Mail wird nach dem ersten Lesen nicht wiederholt.** Der IMAP-Trigger filtert auf `UNSEEN` und markiert gelesen. Nach einem Fehlschlag muss die Mail neu gesendet werden.
- **ELWIS-Lage fürs Rhein-Dashboard** (Workflow `elwis-sperrungen-melden.json`, [02012_N8n](../02000_Tech/02700_Automatisierung/02701_N8n/index.md#beispiel-workflow-elwis-sperrungen--meldung)):
  - **ELWIS hat keine Schnittstelle.** Die NfB-Suche ist ein Webformular mit Sicherheits-Token, ohne JSON oder RSS. Einziger maschinenlesbarer Weg ist das Mail-Abo, deshalb speichert n8n die Lage und Grafana fragt n8n.
  - **Speicher sind die statischen Workflow-Daten.** Abo-Auswertung und Webhook liegen im selben Workflow, weil nur so beide dieselben Daten sehen. Eine Data Table hätte eine Tabellen-Id gebraucht, die vor dem Import existieren muss. Statische Daten speichert n8n nur bei Produktivläufen (Trigger, Webhook), ein manueller Testlauf im Editor schreibt nichts.
  - **Nur Absender `abo@elwis.de`.** Der Ordner `ELWIS` allein reicht nicht, eine falsch einsortierte oder gefälschte Mail würde sonst eine Sperrung ins Dashboard schreiben.
  - **Grafana fragt clusterintern.** `http://n8n.n8n.svc.cluster.local` ist in `allowedHosts` der Infinity-Datasource eingetragen, die NetworkPolicy `tier-default-ingress` im Namespace `n8n` lässt `monitoring` zu. Der Webhook ist über `n8n-tech.pkr-lab.de` auch öffentlich lesbar, er liefert aber nur öffentliche ELWIS-Meldungen.
  - **Jeder Dashboard-Abruf ist eine n8n-Ausführung.** Bei 15 Minuten Aktualisierung sind das rund 100 Ausführungen am Tag je offenem Dashboard, die Execution-Bereinigung von n8n räumt sie ab.
- **SQLite gehört nicht auf NFS (2026-10-19).** Das Datenvolumen lag auf `nas` (NFSv3). Die Datenbank (rund 110 MB, WAL-Modus) lieferte dort wiederholt `Database ping failed (…): Database connection timed out` und `LockAcquireTimeoutError … SqliteWriteConnectionMutex`, rund 15-mal in 48 Stunden, jedes Mal mit `Database connection recovered` danach. Ursache ist das WAL: Es braucht Shared Memory (`-shm`) und verlässliches Locking, beides ist über NFS nicht zugesichert. Das Volume liegt jetzt auf `local-path` mit `nodeSelector` auf `homeserver`, wie bei Uptime Kuma und Vaultwarden, und das PVC trägt `Delete=false` (ein Abräumen durch ArgoCD würde sonst die Daten löschen). Wer dort eine SQLite-Datenbank auf `nas` legt, bekommt dasselbe Problem.
- **Umzug eines PVC auf eine andere StorageClass.** `storageClassName` ist unveränderlich, das PVC muss gelöscht und neu angelegt werden. Fallstricke dabei: (1) Der ApplicationSet-Controller setzt jede Änderung an `syncPolicy` der Application und die Annotation `argocd.argoproj.io/skip-reconcile` sofort zurück, Auto-Sync lässt sich nur über `argocd-application-controller` auf 0 Replicas anhalten (danach wieder auf 1). (2) `local-path` bindet erst beim ersten Pod (`WaitForFirstConsumer`). Ein Hilfs-Pod mit `nodeName` umgeht den Scheduler, das PVC bleibt dann `Pending`; `nodeSelector` auf den Node verwenden. (3) Den alten Export nicht als zweites PVC mounten, solange das alte PVC `Terminating` ist: ein Pod, der denselben Namen auf das alte PVC auflöst, kopiert das Verzeichnis auf sich selbst. Sicherer ist, die alte Freigabe als `nfs:`-Volume (schreibgeschützt) neben dem neuen PVC einzuhängen. (4) Auf `local-path` läuft `chown` als root, auf `nas` scheitert es wegen `all_squash`. Der PV der `nas`-Klasse hat `Retain`, die Daten bleiben nach dem Löschen des PVC auf dem NAS liegen und sind so das Sicherheitsnetz.
- **Backup-Job (restic, [00002_NasBackup](../00000_Hardware/00002_NasBackup.md#restic-für-n8n-im-cluster)).** Die Pod-Labels des Jobs dürfen nicht `n8n.selectorLabels` sein: Der Service `n8n` wählt Pods über `app.kubernetes.io/name: n8n` aus und würde sonst für die Laufzeit des Jobs auf den Backup-Pod zeigen. Das Datenverzeichnis ist schreibbar eingehängt, weil ein lesender SQLite-Zugriff im WAL-Modus `-shm` öffnen können muss. Ausgeschlossen sind nur Dinge, die der Dienst selbst neu erzeugt (Chromium-Caches, `binaryData`, Logs). Nicht ausschließen: `config` (Schlüssel der verschlüsselten Credentials in der Datenbank) und `whatsapp-session`.
- **Speicherlimit des Backup-Jobs 1 GiB (2026-12-09).** restic kommt per `apk add` aus dem Alpine-Image, ein Bump des Images zieht deshalb unbemerkt eine neue restic-Version mit. Nach Alpine 3.24 → 3.25 (restic 0.18.1 → 0.20.0) wurde der erste Lauf am 2026-12-09 dreimal beim alten Limit von 256 MiB per OOM beendet, jeweils direkt nach `using parent snapshot`. Ein von Hand ausgelöster Lauf (`create job --from=cronjob/…`) übernimmt das Limit des CronJobs und scheiterte genauso. Die Kernel-Meldungen dazu erscheinen auf der Konsole von `homeserver`. Der Node hat 61 GB RAM, 1 GiB Limit bei 64 MiB Request ist unkritisch.
- **`restic unlock` vor dem Backup (2026-12-09).** Ein per OOM beendeter restic-Prozess lässt seine Sperre im Repository liegen. Der Testlauf mit 1 GiB sicherte danach zwar (Snapshot gespeichert), scheiterte aber bei `forget --prune` mit `repository is already locked` (Exit 11), weil `forget` eine exklusive Sperre braucht. `restic unlock` entfernt nur Sperren, die seit 30 Minuten nicht erneuert wurden, die eines laufenden Prozesses bleiben. Scheitert ein Lauf innerhalb einer Nacht mehrfach kurz hintereinander, sind die Sperren der vorigen Versuche noch nicht alt genug, das räumt erst der nächste Lauf ab.
- **Workflow-Watchdog speichert erfolgreiche Läufe nicht (2026-12-09).** Der Node `Workflows laden` holt die komplette Workflow-Liste mit allen Nodes, rund 1,2 MB pro Lauf, bei 288 Läufen am Tag. Am 2026-12-09 waren das 1,2 GB der 1,8 GB großen Datenbank, obwohl der Watchdog nur ein Zehntel der Ausführungen stellte. Die Bereinigung zählt Ausführungen und nicht Bytes, deshalb half sie nicht. Fehler des Watchdogs gehen weiterhin an den Fehler-Handler und werden gespeichert. Der zweitgrößte Posten, `DLRG Zammad - Ticket` (rund 1,9 MB pro Lauf, 300 MB), behält seine erfolgreichen Läufe: Nodes mit `continueErrorOutput` lassen Fehler als Erfolg durchgehen, sie sind nur in den gespeicherten Node-Daten sichtbar.
- **Watchdog-Schlüssel ohne Ablaufdatum (2026-12-09).** Bis dahin nutzte der Watchdog einen befristeten Schlüssel, der auch für Deployments per API gedacht war (Register: `max_age_days: 30`). Am 2026-12-09 war dieser Schlüssel nach dem Anlegen eines neuen Schlüssels für ein Deployment nicht mehr gültig, der nächste Lauf scheiterte mit `401 Unauthorized`. Seitdem hat der Watchdog einen eigenen Schlüssel ohne Ablaufdatum, Deployment-Schlüssel sind befristet und werden nirgends gespeichert. Ablauf oder Wechsel eines Deployment-Schlüssels treffen den Watchdog so nicht mehr. Die Notiz im Workflow verlangte schon vorher einen Schlüssel ohne Ablaufdatum.
- **Ticketliste per HTTP Request statt Zammad-Node (2026-12-16).** In der Nacht zum 2026-12-16 scheiterten 28 Läufe von `DLRG Zammad - Ticket` am Node `Offene Tickets suchen`, jeweils mit `Cannot read properties of undefined (reading 'error')`. Der Zammad-Node liest im Fehlerfall `error.response.body`, ohne zu prüfen, ob es eine Antwort gab. Bei Verbindungsfehlern verdeckt das die Ursache, sie ließ sich nachträglich nicht mehr feststellen. Der HTTP-Request-Node meldet den Fehler unverändert. Er blättert in 100er-Seiten bis zur ersten leeren Seite, wird bis zu 5-mal versucht und meldet sich mit dem API-Token an, weil das Basic-Auth-Credential im HTTP-Request-Node nicht wählbar ist. Am 2026-12-16 lieferte er dieselben 1606 Tickets in 15 statt 90 Sekunden. Längere Ausfälle der externen Zammad-Instanz überbrückt das nicht.
- **Retry auf Code-Nodes gegen Task-Runner-Timeout (2026-12-17).** Am 2026-12-14 um 11:17 UTC scheiterten ein Testaufruf des ALAMOS-Webhooks am Node `Einsatzdaten aufbereiten` und direkt danach der Fehler-Handler am Node `Meldung bauen` mit `Task request timed out`: Der Task-Runner für Code-Nodes stand nicht bereit, vermutlich während eines Starts von n8n. Ein echter Alarm wäre so ohne Ticket und ohne Meldung verloren gegangen. Beide Nodes werden deshalb bis zu 5-mal im Abstand von 5 Sekunden versucht. Im Live-Workflow wird das in den Node-Einstellungen gesetzt und nicht per Import, weil `ALAMOS-Einsatzalarm -> Zammad-Ticket` dort eine andere Zammad-Gruppe und einen anderen Kunden hat als die Repo-Datei.
- **Ausgefallene Trigger bleiben veröffentlicht (2026-12-13)** ([02012_N8n](../02000_Tech/02700_Automatisierung/02701_N8n/index.md#workflow-watchdog)):
  - **Was passiert ist.** Am 2026-12-11 um 01:52 meldete der Fehler-Handler sechs Workflows mit IMAP-Trigger als „Workflow fehlgeschlagen … Fehler: unbekannt“, während eines Netzausfalls von etwa 01:50 bis 02:22 (DNS-Fehler, Statusseite nicht erreichbar). Die Workflows blieben in der API `active: true`, im Editor stand beim Workflow ein Aktivierungsfehler („veröffentlicht, aber fehlgeschlagen“). Der Watchdog prüfte nur `active` und sah deshalb nichts.
  - **Ablauf in n8n 3.2.2.** Der IMAP-Client versucht nach einem Abbruch 6-mal neu zu verbinden (rund 30 Sekunden). Danach meldet der Trigger `IMAP connection closed unexpectedly`. n8n meldet den Trigger ab, setzt den Aktivierungsfehler, startet den Fehler-Workflow und versucht die Aktivierung 5-mal (Abstand 1 bis 8 Sekunden). Zusätzlich veröffentlicht der Reconciler (alle 10 Sekunden) den Workflow neu, solange der Trigger als `activated` vermerkt ist, aber nicht läuft. Scheitert diese Veröffentlichung, steht der Trigger als `failed` in `workflow_publication_trigger_status`, und der Reconciler fasst ihn nicht mehr an. Scheitern alle Trigger der Veröffentlichung, sperrt n8n zusätzlich weitere automatische Versuche (`workflow_publication_retry_state`). Beides gilt, bis jemand ausdrücklich veröffentlicht. Der Workflow bleibt die ganze Zeit veröffentlicht. Das ist der Weg über den Publication-Service (`N8N_USE_WORKFLOW_PUBLICATION_SERVICE`, in 3.2.2 Standard `true`). Ohne ihn versucht n8n den Trigger mit wachsendem Abstand bis zu einem Tag weiter.
  - **„Fehler: unbekannt“.** Bei einem Trigger-Ausfall liefert der Error Trigger kein `execution`, sondern `trigger.error` (mit `cause`). Der Fehler-Handler las nur `execution.error`.
  - **Erneut veröffentlichen ist unschädlich.** Veröffentlicht man dieselbe Version noch einmal, lässt n8n laufende, unveränderte Trigger stehen (kein Neuverbinden), meldet nur fehlende Trigger neu an und hebt die Sperre auf. Jeder Aufruf schreibt aber zwei Einträge in den Veröffentlichungsverlauf (`deactivated` und `activated`). Deshalb veröffentlicht der Watchdog nur betroffene Workflows und nicht jeden Workflow bei jedem Lauf.
  - **Immer mit `versionId`.** Ohne `versionId` nimmt `POST /publish` (wie das veraltete `/activate`) die zuletzt gespeicherte Version, also auch einen Entwurf, der nie live gehen sollte. Der Watchdog merkt sich deshalb je Workflow die `activeVersionId` und schickt sie mit.
  - **Kein Erfolgsnachweis.** `POST /publish` antwortet `200`, sobald die Veröffentlichung in der Warteschlange steht, nicht erst wenn die Trigger laufen. Die Public API von 3.2.2 zeigt den Zustand der Trigger nicht, die internen `/rest`-Routen brauchen eine Anmeldung. Der Watchdog wiederholt deshalb nach festem Takt (12 Stunden, erst alle 10 Minuten, dann stündlich), statt auf ein Ergebnis zu warten. Den Endpunkt `GET /api/v1/workflows/{id}/publication-status` gibt es erst ab n8n-PR [#46693](https://github.com/n8n-io/n8n/pull/46693), in 3.6.1 ist er noch nicht enthalten. Sobald er in einem Release ist, sollte der Watchdog den Erfolg dort prüfen.
  - **Neustart ohne Fehler-Workflow.** Scheitert ein Trigger beim Start von n8n (Mailserver oder DNS noch nicht erreichbar), läuft kein Fehler-Workflow. Der Watchdog erkennt den Neustart an der Startzeit von PID 1 im Container (`/proc/1/stat`, Feld 22) zusammen mit `/proc/sys/kernel/random/boot_id`. Der Code-Node darf `fs` laden (`NODE_FUNCTION_ALLOW_BUILTIN`). Ist `/proc` nicht lesbar, entfällt nur dieser Fall. Nach dem Einspielen sieht der erste Lauf keine gespeicherte Kennung und behandelt das wie einen Neustart. So werden auch Trigger wieder gestartet, die schon vorher ausgefallen waren.
  - **Warum der Fehler-Handler den Ausfall vermerkt.** Nur der Error Trigger erfährt von einem Laufzeit-Ausfall. Der Fehler-Handler schreibt ihn in seine statischen Daten (`triggerAusfaelle`, auch wenn die Meldung wegen der 10-Minuten-Sperre unterdrückt wird). Der Watchdog liest sie aus der Workflow-Liste, die er ohnehin lädt (`staticData` gehört zur Antwort). Statische Daten speichert n8n auch bei Läufen des Fehler-Workflows.
- **Keine Auswertungen im n8n-Container.** Am 2026-12-09 hat eine `GROUP BY`-Abfrage über `execution_data` per `node` im n8n-Pod rund 1,5 GB belegt, das Container-Limit von 2 GiB gerissen und n8n mit neu gestartet (etwa 30 Sekunden Ausfall). Abfragen auf die Datenbank in einem eigenen Pod laufen lassen, der die PVC `n8n-data` schreibgeschützt einhängt, oder auf einer Kopie.
- **Publish und Morgenbericht-Mail.** Publish setzt in der Mail nur maskierten Klartext ein. Eine Markdown-Umwandlung dort würde die Mails aller anderen Aufrufer verändern, deshalb nimmt Publish optional fertiges `mailHtml` und der Morgenbericht baut es im Node `Bericht bauen`. Die Hilfsvariablen dort tragen das Präfix `mh`, weil der Code-Node einen gemeinsamen Gültigkeitsbereich hat: Ein `const liste` kollidierte mit der vorhandenen Funktion `liste` (`Identifier 'liste' has already been declared`). Der Wert `mail: "false"` im Node `Morgenbericht vorbereiten` hatte die Mail zuvor abgeschaltet.
- **Publish: `sig` des Teams-Webhooks nur live (2026-12-22).** Der Power-Automate-Flow für die getrennten Teams-Chats hat eine neue URL, das `sig` steckt in der URL des Nodes `An Teams senden` statt in der Credential `Teams Webhook News`. Das `token` kommt aus der neuen Credential `Teams Webhook Chats`. Fehlt es, antwortet der Flow mit `202` und läuft nicht (Trigger-Bedingung), am 2026-12-22 kam so keine Karte an. Die Repo-Datei `publish-benachrichtigung.json` enthält `SIG_PLATZHALTER`. Ein Import oder `PUT` der Repo-Datei würde das `sig` überschreiben, wie bei den ICS-Links des Morgenberichts.
- **Live-Workflow und Repo-Datei laufen auseinander.** `morgenbericht-news.json` im Repo enthält Platzhalter statt der geheimen ICS-Links, der Live-Workflow hat zusätzlich Nodes (Wetter, HiOrg-Kalender, Updates, Backups). Ein Import oder `PUT` der Repo-Datei würde die echten Links überschreiben. Änderungen werden deshalb gezielt in den betroffenen Nodes des Live-Workflows gemacht und in der Repo-Datei nachgezogen. Der n8n-API-Key dafür kommt aus der n8n-Oberfläche (Einstellungen, n8n API), läuft ab und gehört nicht ins Repo.

**DLRG-Entwürfe, Mail säubern und überspringen** (`zammad-tickets-verarbeiten.json`):

- Der Filter „keine Antwort nötig“ ist bewusst eng: Ein übersprungenes Ticket meldet sich nicht, ein überflüssiger Entwurf schadet weniger. Ein Dank zählt deshalb nur ohne Frage, ohne Anliegen-Wörter und ohne Anhang. Massenmails ohne erkennbares Merkmal (z. B. vom Sportbund) bekommen weiter einen Entwurf.
- Zitate bleiben ohne frühere Team-Mail erhalten, weil Upload-Link und Fristen oft nur in einer Mail stehen, die nicht über Zammad verschickt wurde.
- Nachweise, die per E-Mail kommen, übernimmt der Verein nicht: Die Person lädt sie selbst über ihren Upload-Link hoch. Der Entwurf setzt den Link deshalb erneut (`[KURSLINK: …]`), auch wenn er schon in einer früheren Mail steht, und bestätigt den Eingang nicht.
- Upload-Link lieber einmal zu oft als zu wenig (Vorgabe 2026-12-27), auch bei Kurs-Warteliste. Kurse haben eigene Wartelisten, die nichts mit der Warteliste fürs Schwimmtraining zu tun haben.
- Fall-Fakten und Link-Ergänzung liegen im Code (`lib/fakten.js`), weil das Modell Regeln aus dem Wissen im Test unzuverlässig befolgte: Beim Kraulkurs-Fall mit Warteliste setzte sich die Regel „Nachweise per E-Mail“ auch mit geladener Wartelisten-Datei durch, ein Lauf erfand einen früher erhaltenen Link.
- Die Prüfung meldet nur (`[INTERN: …]`) und lässt nicht neu erzeugen: Im Test gab es Fehlalarme, und die Nachbesserung strich dabei nützliche Angaben.
- Die Notizen „Nachweise kamen per E-Mail“ und „Upload-Status prüfen“ setzt der Node „Antwortentwurf extrahieren“ selbst, sobald die Mail einen Anhang hat und Nachweis, Zertifikat, Urkunde, Erste Hilfe, Selbsterklärung oder E-Learning nennt. Das Modell hat sie nur unzuverlässig gesetzt.
- Der Buchungsstand vor dem Schreiben nutzt nur Treffer mit passender E-Mail-Adresse, ein bloßer Namenstreffer könnte eine fremde Person sein. Die Weiche „ISC vorab nötig?“ wird per Merge wieder zusammengeführt, damit die folgenden Knoten nur einmal laufen.
- Das Wissen wird per Stichwort ausgewählt statt per Embedding-Suche: nachvollziehbar, ohne zweites Modell und ohne Index. Die Muster sind absichtlich breit, eine Datei zu viel schadet weniger als eine fehlende. `themen.json` liegt in `knowledge-refs/`, weil das Chart aus `knowledge/` nur `*.md` in die ConfigMap nimmt.
- Die Rücktrittsbedingungen im Firmenwissen stammen aus den [Teilnahmebedingungen](https://andernach.dlrg.de/kurse-und-sicherheit/anmeldung/teilnahmebedingungen/) (Stand 2026-12-26). Die Entwürfe dürfen Stornofristen und -beträge daraus nennen (Vorgabe 2026-12-27). Ändert sich die Seite, `12_absage_krankheit_umbuchung.md` nachziehen.
- Kurstermine, Meldeschluss, freie Plätze und Gebühren kommen vor jedem Entwurf von der [Lehrgangsseite](https://andernach.dlrg.de/kurse-und-sicherheit/anmeldung/) und den Kursausschreibungen (`lib/kurse.js`). Ins Modell geht nur ein kurzer Block zu höchstens drei Kursen, die zur Mail passen (rund 200 bis 300 Token). Die Adresse lässt sich mit `OLLAMA_KURSE_URL` ändern. Ist die Seite nicht erreichbar oder ändert sie ihren Aufbau, fehlt der Block, und der Entwurf verweist auf die Seite.
- „Crashkurs“ geht vor „Bronze“ und „Silber“: Sonst wurde ein Crashkurs als Prüfungskurs erkannt und bekam dessen Link und Fristregel (2026-12-29).
- Der Crashkurs der Uni Koblenz steht als eigene Kursart `CrashKurs-Uni` ohne Meldeschluss in `14_links_kurse`, damit sein Link nie bei einem anderen Crashkurs landet. Termine stehen in `03_crashkurs_rettungsschwimmen.md`, die Upload-Frist ist offen.
- Theorie-Zertifikate: immer alle 11 fordern, auch wenn eine Mail eine kleinere Zahl nennt (Vorgabe 2026-12-29).
- Kurscodes werden auch erkannt, wenn der Titel direkt anklebt (`2027-KK01Titel:…`, 2026-12-31).
- `14_links_kurse`: ein Link pro Zeile. Fehlte der Zeilenumbruch, verschmolzen zwei Einträge und einer ging verloren (CK07, 2026-12-29). Der Parser lehnt solche Zeilen jetzt ab.
- Token-Budget (gemessen 2026-12-27): `num_ctx` 16384, Prompt 6100 bis 8900 Token ohne Kursdaten, 2048 für die Antwort reserviert. Frei bleiben rund 5400 bis 8200 Token, unter anderem für längere Mailverläufe.
- Die Wartezeit fürs Schwimmtraining (etwa 4 Jahre) dürfen Entwürfe nennen (Vorgabe 2026-12-27).
- Stornobetrag in Entwürfen: 10 € Kostenpauschale wie in den Teilnahmebedingungen (Entscheidung 2026-12-27), auch wenn einzelne Kursausschreibungen 5 € Bearbeitungsgebühr nennen.
- Vom ISC-Anmeldestand geht nur der Kursname in die Auswahl: Die festen Beschriftungen („Status der Anmeldung“, „Voraussetzungen“) haben sonst bei jedem Treffer Warteliste und Prüfungsinhalte mitgeladen.
- Ergänzungswissen (`nurBeiTreffer`) zählt nicht zum Rückfall „alles laden“, weil der Kontext mit allen Dateien und langem Verlauf schon nahe am Limit liegt.
- Einsatzwissen (`eigenesThema`) lädt nie ohne Treffer und grenzt bei Treffer ein: Mit allen Dateien plus Beispiel-Antworten waren nur noch rund 500 Token frei, die beiden Dateien hätten das überschritten. Treffen alle Muster zugleich, fallen die Beispiel-Antworten weg (`passendeVorlagen`).
- Anfahrt, Erste Hilfe und Schnuppertraining stammen von [andernach.dlrg.de](https://andernach.dlrg.de/) (Stand 2026-12-27). Beträge und Wartezeiten fehlen bewusst, die Website nennt 2–3, 3 und 4 Jahre.
- Crashkurs und Erwachsenenschwimmkurs folgen den Kursausschreibungen im [Lehrgangsportal](https://andernach.dlrg.de/kurse-und-sicherheit/anmeldung/) (Stand 2026-12-27), nicht den Übersichtsseiten: Upload-Frist 7 Tage vor dem Crashkurs statt „zu Beginn der Präsenzveranstaltung“.
- Die Rücktrittsbedingungen im Firmenwissen stammen aus den [Teilnahmebedingungen](https://andernach.dlrg.de/kurse-und-sicherheit/anmeldung/teilnahmebedingungen/) (Stand 2026-12-26). Ändert sich die Seite, `12_absage_krankheit_umbuchung.md` nachziehen.

### isc-bots (gemeinsame Basis)

Gilt für `libs/isc-common`, `libs/isc-chart` und alle `argocd/apps/tech/isc-*-bot`, Aufbau: [02109_GemeinsameBasis](../02000_Tech/02100_Isc/02109_GemeinsameBasis/index.md).

- **Code unter `libs/`, nicht unter `argocd/apps/tech/`.** Das ApplicationSet macht aus jedem Ordner dort eine App.
- **`tsconfig.json`: `paths` muss auf die Typdatei zeigen.** Die Basis hat kein eigenes `node_modules`. Die Umleitung auf den Paketordner (`./node_modules/playwright`) greift in TypeScript 7 nicht, nur die auf `./node_modules/playwright/index.d.ts`. Fehlt sie, meldet die CI `TS2307 Cannot find module 'playwright'`.
- **`libs/isc-common/package.json` muss `"type": "module"` behalten.** Ohne sie übersetzt TypeScript die Basis als CommonJS und der Start scheitert. Im Image reicht die `package.json` des Bots.
- **Docker-Kontext ist die Repo-Wurzel.** `Dockerfile.dockerignore` ist eine Allowlist und wirkt nur mit BuildKit.
- **`sealedsecret.yaml` bleibt je Bot.** `scripts/reseal-for-prod.sh` überschreibt genau diese Datei und `ops/token-register.yaml` verweist auf ihren Pfad.
- **Library statt kopierter Templates.** Die Renderings waren beim Umbau bis auf `SCREENSHOT_BEI_FEHLER` und die Config-Prüfsumme gleich. Selector-Labels sind in Kubernetes unveränderlich, Namen und Labels in `libs/isc-chart` deshalb nicht umbauen.
- **Screenshots sind aus.** Die Seiten zeigen Personendaten, auch Minderjähriger. Die Schwärzung erfasst Felder und Tabellen, keine Überschriften.
- **Selbsttest im Bot, nicht in der CI.** Ein Test gegen das echte ISC braucht Zugangsdaten und sieht Personendaten. Beides bleibt so im Cluster. Jeder Bot prüft mit seinem eigenen Konto, weil sich die Berechtigungen unterscheiden.
- **Selbsttest schreibt nicht.** Er ruft nur Lesefunktionen auf, nach der Anmeldung bricht der Browser alle anderen Zugriffe ab.
- **Token-Vergleich ohne Hash (`src/auth.ts`).** Verglichen wird direkt mit `timingSafeEqual` nach einem Längenvergleich. Der frühere HMAC-SHA256 über beide Werte war sicher, CodeQL hielt ihn aber für ein zu schwaches Passwort-Hashing (`js/insufficient-password-hash`). Über die Laufzeit ist damit nur die Länge des Tokens erkennbar; die Tokens sind zufällig erzeugt, die Länge hilft nicht beim Erraten.
- **Keine mehrdeutigen regulären Ausdrücke auf Eingaben.** Der E-Mail-Prüfausdruck in `src/abgleich.ts` trennt die Domain-Abschnitte ohne Punkt in den Zeichenklassen, und `src/env.ts` entfernt Schrägstriche am Ende in einer Schleife. Die früheren Muster konnten bei langen Eingaben sehr langsam werden (CodeQL `js/polynomial-redos`).
- **„gesperrt“ im Seitentext.** Der News-Bot erkennt die Sperre nach dem Veröffentlichen am Schloss-Symbol und am Wort „gesperrt“. Titel, Untertitel und Editoren zählen nicht mit, sonst scheitert jede News über eine Sperrung.

### isc-rechnungs-bot

Doku: [0200c_IscRechnungsBot](../02000_Tech/02100_Isc/02105_IscRechnungsBot/index.md). Warum es so gebaut ist:

- **Keine zweite Kopie der ISC-Basis.** Die gemeinsame Basis liegt in `libs/isc-common`, `src/basis.ts` ist in jedem Bot die einzige Importstelle.
- **Ein Schalter, nur im Chart.** `config.modus` (`dry`/`active`, Vorgabe vom 2026-12-25) liegt bewusst nicht in der API oder in n8n: Umschalten geht nur per PR. Im Modus `dry` bricht der Browser nach Login und Gliederungswechsel alles außer `GET`/`HEAD` ab. Das geht, weil Seminarliste, Teilnehmerliste und Teilnehmerseite nur per `GET` laden. `actionMain` ist zusätzlich gesperrt, weil das ISC damit auch per `GET` kopiert. Erinnerung und Mahnung sind entfernt, der alte Stand liegt in der Git-Historie.
- **Seminarliste über die REST-Adresse der Tabelle.** `#LehrgangUebersicht` nennt sie in `data-url` (mit CSRF). Sie antwortet nur mit dem Header `X-Requested-With: XMLHttpRequest`, sonst leer. Der Jahresfilter ist das Jahr des Seminarbeginns, das Zeitfenster braucht daher je nach Datum zwei Jahre. Seminare ohne Anmeldung werden nicht geöffnet: Eine leere Teilnehmerliste kostet sonst zweimal `STEP_TIMEOUT_MS`.
- **Teilnehmerliste lädt nach.** Die Tabelle `#seminarTeilnehmerEventsTable` zeigt zuerst einen Platzhalter `no-records-found` („von 0 Zeile“), die Zeilen kommen rund 1,5 Sekunden später per Ajax. Der erste Dry-Run gegen das echte ISC las deshalb 0 Teilnehmer und meldete einen sauberen Lauf, der Mock hatte sofort geliefert. Der Bot wartet jetzt auf Zeilen mit Auswahl-Checkbox. Kommen nach dem Timeout keine, lädt er die Seite einmal neu und akzeptiert den Platzhalter erst bei einer zweiten leeren Antwort. Ein einmaliger Timeout bei langsamem ISC meldete mit dem RPA-Account am 2026-11-29 sonst „0 Teilnehmer“ ohne Fehler (Dauer 142 s statt 30 s). Der Mock lädt verzögert, damit der Fehler nicht wiederkommt. Ob Zeilen fehlen, prüft der Bot an „von N Zeilen“ in der Fußzeile und bricht lieber mit `FORM_CHANGED` ab, als mit einer unvollständigen Liste zu arbeiten.
- **Sofortige Zahlung ist das Zahlungsziel des Seminars.** Eine Option an Person oder Rechnung gibt es nicht, das Zahlungsziel (`fin_zahlungsziel`) gilt seminarweit und wirkt beim Anlegen. Für Nachrücker gilt deshalb 0 Tage: Der Bot setzt den Wert vor dem Anlegen und am Ende des Seminars zurück. Das Feld speichert das ISC per Ajax beim Ändern, der Bot wartet auf die Antwort und liest neu.
- **Secret und Pod starten nicht gleichzeitig.** Bei der Token-Rotation am 2026-11-29 startete der Pod des `isc-manager-bot` um 17:45:30, das Secret wurde um 17:45:33 vom SealedSecrets-Controller aktualisiert. Der Pod hatte den alten Token in der Umgebung, n8n bekam 401, obwohl das Secret stimmte. Abhilfe: `rollout restart`. Prüfen per Hash-Vergleich (Secret gegen `printenv` im Pod), siehe [0200c_IscRechnungsBot](../02000_Tech/02100_Isc/02105_IscRechnungsBot/index.md#secrets-anlegen-und-versiegeln).
- **n8n-API kann Credentials nicht ändern.** Eine Rotation legt ein neues Credential an, hängt die Nodes per `PUT /workflows/<id>` um (nur `name`, `nodes`, `connections` und erlaubte `settings`), veröffentlicht aktive Workflows erneut (`POST …/activate`, n8n 2.x trennt Entwurf und veröffentlichte Version) und löscht das alte Credential erst nach einem erfolgreichen Lauf. Ein Löschen davor bricht jeden Workflow, der daran hängt, und die alten Token sind nirgends mehr lesbar.
- **AppProject kommt per Ansible.** Der Namespace steht erst im Cluster, wenn `argocd/bootstrap/projects.yaml` angewendet ist, sonst bleibt die Application auf `Sync Unknown` (`InvalidSpecError`). Beobachtet am 2026-11-29, Begründung und Ablauf in [09003_ArgocdUndBootstrap](09003_ArgocdUndBootstrap.md#generierte-bootstrap-dateien).
- **Chart startet inaktiv.** `replicaCount: 0` und `secrets.enabled: false`, bis `scripts/seal-isc-rechnungs-bot.sh` die Werte eingetragen hat. Ein leeres SealedSecret würde sonst einen Pod in `CreateContainerConfigError` erzeugen.

### mattermost

- **Postgres-Major-Upgrade 18 → 19 am 2026-12-15** per Dump/Restore ([00005_PostgresMajorUpgrade](../00000_Hardware/00005_PostgresMajorUpgrade.md)). Das Deployment hat `strategy: Recreate`, die PVC `mattermost-postgresql-data` (`local-path`, `Delete=false`) bleibt dieselbe. `PGDATA` zeigt auf den neuen, leeren Unterordner `pgdata_pg19`, der alte Ordner `pgdata` liegt unverändert als Rollback-Fallback auf der PVC und kann frühestens 14 Tage nach dem Upgrade aufgeräumt werden.
- **Mount bleibt `/var/lib/postgresql/data`**, `PGDATA` ist ausdrücklich gesetzt. Das Image ab Postgres 18 erwartet den Mount sonst unter `/var/lib/postgresql`, mit gesetztem `PGDATA` ist der Mountpunkt egal.
- **Mattermost-Support:** Die Mattermost-Doku nennt nur ein Minimum (PostgreSQL 15), keine Obergrenze. Die Freigabe für 19 ist nicht ausdrücklich bestätigt, die Verifikation nach dem Upgrade prüft deshalb Login, Kanäle, Dateien und Schreiben.
- **Fallstrick beim Upgrade:** Ein manuelles `kubectl scale --replicas=0` hält nicht. ArgoCD setzt `replicas` binnen einer Sekunde auf 1 zurück (zweimal beobachtet: beim Stopp vor dem Dump und beim Stopp nach dem Podtausch). Mattermost lief deshalb während Dump, Podtausch und Restore. Die Zeilenzahlen vor Dump und nach Restore stimmten bis auf drei Matviews überein, offen blieb nur das Fenster von etwa einer Minute zwischen Dump und Podtausch. Beim nächsten Upgrade setzt der PR `replicaCount: 0` zusammen mit der Postgres-Änderung und ein Folge-PR stellt ihn zurück.
- **Matviews:** `bot_posts_by_team_day`, `posts_by_team_day` und `poststats` sind Materialized Views. `pg_restore` berechnet sie neu, ihre Zeilenzahl weicht deshalb um die Tageszeile nach oben ab. Das ist kein Datenverlust.
- **Backup:** Das `Backup` `mattermost` nutzt das `pg_dump`-Image des [capulus-operator](0900c_CapulusOperator.md). Dessen Image muss vor dem Server-Upgrade mindestens die neue Hauptversion haben.

### ollama

Der Cluster-Chart `argocd/apps/tech/ollama/` ist seit 2026-10-31 entfernt. Ollama läuft auf dem Desktop-PC, der Code liegt im n8n-Chart unter `argocd/apps/tech/n8n/ollama-pc/` ([02016_Ollama](../02000_Tech/02700_Automatisierung/02702_Ollama/index.md)). Warum es so gebaut ist:

- **Warum nicht mehr im Cluster:** `worker-0` (Pentium G5400T, kein AVX2) schaffte rund 1 Token/s, ein 8B-Modell scheiterte am Speicher (`model requires more system memory (6.1 GiB) than is available (6.0 GiB)`, das Pod-Limit war nicht der Hebel). Ein 27B-Modell in Q8 braucht eine GPU und viel RAM. Dazu kamen Betriebsprobleme des Scale-to-Zero-Modells: Der Pod blieb zwölf Tage `Pending` (2026-10-06 bis 2026-10-18), weil `worker-0` nach einem manuellen Einschalten noch per `power-agent` mit `kubectl cordon` gesperrt war und niemand die Sperre aufhob.
- **Warum ein Skript im n8n-Pod und kein Code-Node.** Die Logik (Wake, Polling, Vorladen, Prompt, Kürzen) soll identisch in n8n, im Benchmark und im Test laufen und sich ohne n8n testen lassen. Ein Node-Skript mit `node --test` und Fake-Ollama erfüllt das, Code-Nodes nicht. n8n 2.x blockiert zudem `$env` in Code-Nodes und Ausdrücken (`N8N_BLOCK_ENV_ACCESS_IN_NODE`), der Execute-Command-Node erbt dagegen die Umgebung des Pods. `child_process` und `NODES_EXCLUDE: "[]"` sind ohnehin gesetzt ([Sicherheit](../02000_Tech/02700_Automatisierung/02701_N8n/index.md#sicherheit)).
- **Warum der Wake ein eigener Node ist und `probe` und `chat` getrennt sind.** Das Magic Packet muss vom Host des Homeservers kommen (power-agent), der Token für carplay-api liegt als n8n-Credential. Ein Skript im Pod könnte beides nur mit einem zusätzlichen versiegelten Secret im Pod. Deshalb im Pod `OLLAMA_WAKE_MODE=none`: `probe` prüft, ein HTTP-Node weckt, `chat` wartet.
- **Warum Node-`http` statt `fetch`.** Mit `stream: false` schickt Ollama die Antwort-Header erst nach der vollständigen Generierung. Der eingebaute `fetch` (undici) bricht nach 300 s ohne Header ab (`headersTimeout`), das reicht für Antworten bis zu 20 Minuten nicht. `lib/http.js` nutzt `http.request` mit einem eigenen Gesamt-Timeout.
- **Warum vorladen, und mit demselben `num_ctx`.** Das Laden eines 29–43 GB großen Modells dauert Minuten und soll nicht in den Antwort-Timeout fallen. Ollama lädt ein Modell neu, wenn sich `num_ctx` ändert, deshalb gehen Vorladen und Anfrage mit identischen `options`.
- **Warum der Payload auf 90 000 Byte begrenzt ist.** `cli.js chat` bekommt die Eingabe als Base64 über `printf … | base64 -d | node …`. Der Befehl ist ein einzelnes Argument von `sh -c`, Linux begrenzt ein Argument auf 128 KiB. 90 000 Byte JSON ergeben 120 000 Zeichen Base64. Die Grenze zählt Bytes, nicht Zeichen, weil Umlaute zwei Byte brauchen.
- **Warum Token geschätzt werden.** Das Skript ruft keinen Tokenizer auf, sondern schätzt aus der Zeichenzahl. `OLLAMA_CHARS_PER_TOKEN=3` ist bewusst konservativ für Deutsch. Meldet Ollama danach mehr `prompt_eval_count`, als das Budget zulässt, wird einmal mit dem gemessenen Verhältnis neu gekürzt. Ollama würde sonst beim Überschreiten von `num_ctx` still die ältesten Teile des Prompts abschneiden.
- **Warum das Firmenwissen in der System-Nachricht steht und nicht im Mail-Verlauf.** Es ist für jede Anfrage gleich. Steht es am Anfang des Prompts, kann Ollama bei geladenem Modell den schon ausgewerteten Anfang wiederverwenden, statt jedes Mal alles neu zu berechnen. Ändert sich der Anfang (Wissen geändert), wird einmal neu ausgewertet. Das hängt von Ollamas Prompt-Cache ab und ist nicht gemessen, die Reihenfolge schadet aber nicht.
- **Warum Zeilen mit `[PLATZHALTER` aus dem Firmenwissen entfallen, statt die ganze Datei zu ignorieren.** Ein Modell übernimmt Platzhalter-Text gern als „Fakt“ in die Antwort. Je Zeile zu filtern lässt eine halb ausgefüllte Datei sofort wirken, ein Dateiausschluss würde einen einzigen vergessenen Platzhalter mit der ganzen Datei bestrafen. Anders bei den Beispiel-Antworten: Dort hängen Frage und Antwort zusammen, deshalb wird die Datei als Ganzes ignoriert.
- **Warum die 40-%-Warnung nur warnt.** Das Modell soll weiter antworten, wenn das Wissen wächst. Der harte Schutz ist `PROMPT_TOO_LARGE`, und der Mail-Verlauf wird vor dem Wissen gekürzt. Ein Abschneiden des Wissens würde stillschweigend Preise oder Regeln entfernen.
- **Warum nur interne Notizen mit `Kontext:` als Zusatzkontext zählen.** Der KI-Entwurf selbst wird als interne Notiz gespeichert. Ohne Präfix-Filter käme er beim nächsten Lauf als „Kontext“ zurück.
- **Warum zwischen den Absätzen des Entwurfs `<p><br></p>` steht (2026-12-13).** Bis dahin bestand `entwurfHtml` nur aus `<p>…</p><p>…</p>`. In der Vorschau des Shared Drafts war der Entwurf richtig gegliedert, nach „Übernehmen“ stand er im Antwortfeld und in der versendeten Mail als ein Block. Zammad setzt den Abstand von `<p>` im Editor (`.richtext-content[contenteditable] p { margin: 0 }`) und in der Mailvorlage (`p { margin: 0 }` in `app/views/mailer/application_wrapper.html.erb`) auf null, nur die Vorschau nutzt den globalen Wert `p { margin: 12px 0 }`. Eine Leerzeile muss deshalb als eigenes leeres Element im HTML stehen, so wie Zammad sie beim Tippen selbst schreibt. Die Trennung zur Signatur (`abstand`) nutzte das schon. Der Zammad ist eine externe Instanz (`ticket.emue365.de`), sein CSS liegt nicht in diesem Repo.
- **Warum keine Egress-NetworkPolicy für n8n.** Der Namespace `n8n` hat keine Egress-Regeln (nur `tier-default-ingress`, siehe [09003_ArgocdUndBootstrap](09003_ArgocdUndBootstrap.md)). Kubernetes-NetworkPolicies sind Allow-Listen: Sobald eine Egress-Policy die n8n-Pods auswählt, ist jeder nicht ausdrücklich erlaubte Egress gesperrt (Zammad, ntfy, DNS). Der Zugriff auf den PC funktioniert ohne Änderung, die Beschränkung liegt in UFW auf dem PC.
- **Der ArgoCD-Sonderfall `ignoreDifferences` für `ollama` und der Eintrag in `argocd_network_policy_excluded_apps` sind entfernt**, ebenso das Scale-RBAC. Die Aufnahme in die AppProject-Ziele entfällt mit dem Namespace.

### pihole

DNS ist ein **NodePort**, damit der Host-dnsmasq (`capulus-ansible/roles/dnsmasq`) über `<network_static_ip>:<nodePort>` dorthin weiterleiten kann,
ohne den Router anzufassen. Der Port muss `pihole_dns_nodeport` in `capulus-ansible/group_vars/all.yml` entsprechen. Pi-hole v6/FTL braucht
kein separates dnsmasq im Container. Die Fritz!Box bleibt der eigentliche Resolver und ist DHCP-Server, Pi-hole filtert nur. Zu Root und Capabilities
siehe oben.

Update-Strategie und Readiness (seit dem Vorfall [08003_PiholeUpdateDnsDeadlock](../08000_Incidents/08003_PiholeUpdateDnsDeadlock.md)):

- **`RollingUpdate` mit `maxSurge: 1` / `maxUnavailable: 0`** statt `Recreate`. Pi-hole ist der einzige Upstream von dnsmasq, und darüber
  lösen auch der homeserver selbst (containerd/Image-Pulls, ArgoCD) und die PROD-VM auf. Mit `Recreate` war bei jedem Update das DNS weg,
  bevor das neue Image gezogen war, und der Pull scheiterte genau daran. Jetzt läuft der alte Pod weiter, bis der neue bereit ist.
- **Gemeinsame PVC während des Überlappens:** Die `local-path`-PVC ist `ReadWriteOnce`. RWO erlaubt mehrere Pods auf demselben Node, und
  ein `local-path`-PV ist per Node-Affinity an genau diesen Node gebunden, also landet der neue Pod immer neben dem alten. Für die
  wenigen Sekunden, in denen beide laufen, greifen zwei FTL-Instanzen auf dieselben SQLite-Dateien zu. SQLite regelt das über
  Dateisperren auf demselben Kernel. Die PID-Datei liegt unter `/run` und ist nicht geteilt.
- **Readiness-Probe per `dig @127.0.0.1 pi.hole`** statt TCP-Check auf Port 53. Das ist derselbe Befehl wie der `HEALTHCHECK` im
  Upstream-Image (`bind-tools` ist enthalten). `pi.hole` beantwortet FTL lokal, die Probe hängt also nicht an der Fritz!Box. Ein offener
  TCP-Port hieße nur, dass FTL lauscht, nicht dass es antwortet. Erst wenn diese Probe grün ist und `minReadySeconds: 10` abgelaufen sind,
  beendet Kubernetes den alten Pod.
- `replicaCount` bleibt `1`. Zwei dauerhaft laufende Instanzen auf derselben PVC wären nicht sauber (Query-Log, Gravity-Updates),
  zwei getrennte PVCs bräuchten eine Synchronisation der Listen.

### semaphore

- Das Image ist auf ein Release gepinnt, um überraschende API-Brüche beim ArgoCD-Sync zu vermeiden: Upgrade = Release prüfen, Tag hier
  anheben, committen und pushen.
- `SEMAPHORE_SCHEDULE_TIMEZONE=Europe/Berlin`: Semaphore wertet Cron-Schedules standardmäßig in UTC aus, `0 6 * * *` feuert so um 06:00 Ortszeit
  (Sommerzeit-sicher). Die PVC hält die eingebettete BoltDB und die `config.json`.
- Das Secret `semaphore-bootstrap` füllt die Ansible-Rolle `semaphore_secrets`. Der Pod startet erst, wenn es existiert, das ist in Ordnung, weil die
  Rolle **vor** dem ArgoCD-Reconcile dieser Application läuft. Es wird als **Verzeichnis ohne `subPath`** gemountet (nur so greift `fsGroup`, mit
  `subPath` wäre die Datei `root:root` und für UID 1001 unlesbar). Es projiziert `ansible_vault_password` dorthin, und
  `ANSIBLE_VAULT_PASSWORD_FILE` zeigt auf die Datei, damit jeder Playbook-Lauf verschlüsselte Variablen entschlüsseln kann.
- Der zweite Ingress `semaphore-api.tech.homeserver` ist der Zugang für `semaphore_bootstrap` (siehe oben).

### uptime-kuma

- Zusätzlich zu den Root-Hinweisen: `NODE_EXTRA_CA_CERTS` bindet die interne Root-CA ein und ist nötig, damit HTTP(S)-Monitore gegen
  `*.homeserver` nicht mit `UNABLE_TO_VERIFY_LEAF_SIGNATURE` scheitern (Node.js vertraut sonst nur seinem eingebauten Root-Store).
- Der interne Haupt-Host hängt nicht mehr hinter Authentik-SSO (im Oktober 2026 entfernt), es gilt der eigene Login von Uptime Kuma. Der
  **externe Status-Host** hat einen eigenen Ingress: Öffentlich erreichbar über die bestehende
  `*.pkr-lab.de`-Wildcard-Route (kein Cloudflare-Umbau nötig, „Neuen Dienst freigeben“ in [05009_CloudflareDeploy](../05000_Netzwerk/05009_CloudflareDeploy.md)),
  mit „status“ statt „uptime-kuma“ im Namen. Nur die öffentliche Status-Page-API (`/api/status-page/…`) wird von der „Updates“-Seite der Firmenwebsite per
  Hintergrund-Request abgefragt (keine direkte Verlinkung, kein iframe), der Rest des Dashboards bleibt hinter dem Admin-Login.

### vaultwarden

- **Storage bewusst auf `local-path`** (Homeserver-System-SSD) belassen: Ein Umzug auf die NFS-Klasse `nas` wurde erwogen und verworfen, weil das
  NAS `all_squash` erzwingt und `chmod`/`chown`-lastige Container darunter leiden. Stattdessen spiegelt eine **tägliche Sicherung**
  (`backup-cronjob.yaml`) die Daten auf die NAS: schnelle lokale SSD im Betrieb, Redundanz auf dem NAS (und von dort per restic auf die
  externe USB-Platte, [00002_NasBackup](../00000_Hardware/00002_NasBackup.md)).
- **Das restic-Backup ist eine `Backup`-Ressource** (`restic-backup.yaml`) und kein CronJob mehr: Der capulus-operator erzeugt daraus den CronJob `vaultwarden`. Name, Host und Tag bleiben `vaultwarden`, damit die vorhandenen Snapshots weiter ausgedünnt werden ([0900c_CapulusOperator](0900c_CapulusOperator.md)). Der Operator muss laufen, bevor der alte CronJob entfällt.
- Die Sicherung läuft **vor** dem täglichen restic-Lauf des NAS (02:00 Uhr), damit dieser eine frische Kopie snapshotet. `db.sqlite3` läuft im
  WAL-Modus, eine einfache Dateikopie wäre inkonsistent, deshalb `sqlite3 .backup` (SQLites Online-Backup-API, sicher gegen einen parallel
  schreibenden Prozess). Die übrigen Dateien (`rsa_key.pem`, Attachments, Sends) gehen per `rsync`. Ziel ist eine eigene, kleine PVC.
- **`/admin` ist auf dem öffentlichen Host gesperrt** (`adminRestriction`, Ingress `vaultwarden-admin` plus Middleware `vaultwarden-admin-nur-intern`). Der Admin-Token ist der einzige Schutz
  der Oberfläche, und Vaultwarden hat für `/admin` kein eigenes Lockout. Der Pfad `/admin` am Host `vault-tech.pkr-lab.de` ist länger als `/` und gewinnt deshalb die Router-Priorität, der
  interne Host `vault.tech.homeserver` bleibt unverändert. Traefik matcht `Prefix` als reinen String-Präfix, gesperrt ist also alles unter `/admin…` (auch `/administrator`), in Vaultwarden liegt dort keine Route. Die Middleware nutzt die Quelladresse des Verbindungsaufbaus (kein `ipStrategy.depth`): `X-Forwarded-For` kann der Client selbst setzen
  und würde die Sperre aushebeln. Anfragen durch den Cloudflare-Tunnel kommen von der cloudflared-Pod-IP und sind damit nie im erlaubten Bereich. **Fehlerbild:** Fehlt die Middleware oder stimmt
  der Name in der Annotation nicht, verwirft Traefik den Router stillschweigend, und `/admin` ist wieder offen (fail-open), nach jeder Änderung deshalb von außen testen.
- `domain` ist die öffentliche Basis-URL und wird für Links (E-Mails, Icons) und den U2F/WebAuthn-Origin-Check genutzt, sie muss zur
  extern erreichbaren Domain passen. Seit Vaultwarden 1.30 läuft der Websocket auf demselben Port wie die HTTP-API. Die Registrierung steht
  fest auf `false` (Anlage bleibt über `/admin` möglich, der Server ist im Internet nicht dauerhaft offen für neue Nutzer), die öffentliche
  Organisations-Registrierung ist deaktiviert. SMTP für Passwort-Reset- und Einladungsmails nutzt ein Postfach beim Hoster, das SMTP-Passwort kommt aus
  dem SealedSecret.

### zammad

- **Secrets:** `postgresql-pass` (App-Container) und `postgresql-password` (Postgres-Sub-Chart, `postgres.auth.secretKeys.adminPasswordKey`) müssen **dasselbe** Passwort enthalten,
  `redis-password` gilt für den App-Container und den CloudPirates-Redis-Sub-Chart gemeinsam. **Redis ohne Passwort ist mit diesem Chart nicht
  nutzbar**: `REDIS_URL` wird immer als `redis://:$(REDIS_PASSWORD)@…` gebaut. Ohne definierte Variable landet der wörtliche String
  `$(REDIS_PASSWORD)` im Passwortfeld, und Zammad sendet ein `AUTH` an ein Redis ohne Auth.
- **Init-Container `zammad-volume-permissions` ohne `privileged`.** Der Chart-Default startet ihn mit `privileged: true`, dabei ruft er nur `chmod 770 /opt/zammad/tmp` auf (die `emptyDir` ist von Haus aus für alle beschreibbar, Rubys `Tempfile.create` verlangt anderes). Der Container gehört root und braucht dafür keine Capability, weil der Eigentümer sein Verzeichnis immer ändern darf. `values.yaml` setzt deshalb `privileged: false` und `allowPrivilegeEscalation: false` (`drop: ALL` und `runAsUser: 0` bleiben). Der Befehl wurde lokal unter `--cap-drop ALL`, `--read-only` und einer `tmpfs` mit Modus `1777` geprüft. Achtung: `initContainers` steht in den Zammad-Values nur **einmal**, weitere Schlüssel gehören unter denselben Eintrag, ein zweiter überschreibt den ersten stillschweigend.
- **Init-Job als ArgoCD-Sync-Hook** (`zammadConfig.initJob.annotations`, `argocd.argoproj.io/hook: Sync`). Bis Chart 16 stand hier `randomName: false`:
  ohne festen Namen erzeugte jeder Render einen neuen Job-Namen und die Application blieb `OutOfSync`. Der feste Name allein reichte aber nicht:
  `ttlSecondsAfterFinished: 300` löschte den fertigen Job, `selfHeal` vermisste ihn und legte ihn neu an, sodass Migrationen und
  `Locale.sync`/`Translation.sync` rund alle sechs Minuten liefen (beobachtet am 2026-11-15). Chart 18 hat `randomName` entfernt, der Job heißt
  unter ArgoCD immer `zammad-init-1`. Als Hook gehört er nicht mehr zum Soll-Zustand und läuft nur bei einem echten Sync, wie im Chart-README
  empfohlen. Selektive Syncs führen keine Hooks aus, das nutzt der Umstieg in [0a00b_ZammadChart20PostgresMigration](../0a000_Planung/0a00b_ZammadChart20PostgresMigration.md).
- **Elasticsearch ist deaktiviert** (Ressourcenersparnis): Zammad 7.x nutzt die PostgreSQL-Volltextsuche als Fallback, bei großem Ticketvolumen wäre ES
  zu aktivieren. `initialisation` ist standardmäßig `true`, **unabhängig von `enabled`**: Ohne diese Zeile versucht der `zammad-init`-Job trotzdem, ein
  nicht vorhandenes Elasticsearch zu initialisieren, und scheitert.
- **Dateiablage** liegt in der Datenbank (Attachments in PostgreSQL). Ein separates Volume bräuchte `ReadWriteMany`, auf Single-Node-k3s nicht Standard.
- **Speicher-Limits:** railsserver, scheduler und die Init-Jobs führen die volle Rails-App aus. Beim Scheduler reichten 512Mi bei Backlog-Verarbeitung nicht
  (viele `SearchIndexJob`s nach einem Neustart → OOMKilled), angeglichen auf 1Gi reichte ebenfalls nicht dauerhaft: Der Pod lief in eine OOM-Crash-Loop
  (529 Restarts in 18 Tagen), dabei gingen u. a. Mail-Jobs (Agent-Einladungsmails) mitten in der Verarbeitung verloren. Deshalb 1,5Gi. `postgresql-init`/`-post`
  haben dasselbe Limit wie railsserver (DB-Migrationen, Locale-Sync).
- **Postgres** lag auf `nas`, bis das NAS `all_squash` erzwang und der Bitnami-Entrypoint (`chmod` auf das Datenverzeichnis) dauerhaft mit „Operation not
  permitted“ scheiterte. Seitdem `local-path` mit `nodeSelector` auf `homeserver`. Seit Chart 17 kommt Postgres aus der CloudPirates-Subchart `postgres`
  (offizielles Image, PG 18, StatefulSet `zammad-postgres`), `volumePermissions` gibt es dort nicht mehr. Der Benutzer `zammad` ist in dieser Subchart
  **Superuser** (`POSTGRES_USER`). Das ist hingenommen, weil die Instanz nur Zammad dient; ein unprivilegierter Benutzer über `customUser` bräuchte ein
  zweites versiegeltes Superuser-Passwort. Ein Wechsel der Subchart braucht immer Dump/Restore, weil die neue Subchart ein eigenes, leeres Volume anlegt
  ([0a00b_ZammadChart20PostgresMigration](../0a000_Planung/0a00b_ZammadChart20PostgresMigration.md)). **Redis** liegt bewusst auf der NAS, damit kein Persistenzspeicher auf der
  Homeserver-SSD landet. Zum Feature-Gate-Problem `MaxUnavailableStatefulSet` siehe [09003_ArgocdUndBootstrap](09003_ArgocdUndBootstrap.md#ignoredifferences-im-applicationset-template).
- Der externe Host heißt bewusst `support`, nicht `zammad` (so lautet der öffentliche Hostname in cloudflared).

- **Öffentliche Formular-Pfade gesperrt (`formSperre`).** `/api/v1/form_submit` und `/api/v1/form_config` sind auf `support-tech.pkr-lab.de` per eigenem Ingress mit einer `ipAllowList`-Middleware (`127.0.0.1/32`) gesperrt. Grund: Die E-Mail-Bestätigung des Kontaktformulars ([0201a_TicketGate](../02000_Tech/02500_Support/02502_TicketGate/index.md)) ist nur wirksam, wenn man Zammad nicht direkt anfunken kann. Der spezifischere Pfad gewinnt in Traefik gegen den `/`-Ingress des Subcharts, deshalb braucht es keine Änderung an dessen Ingress. Der Chat-WebSocket `/ws` lässt sich so nicht sperren, er wird in der Zammad-Administration deaktiviert.

### ticket-gate

- **Warum ein eigener Dienst, nicht n8n oder Zammad-Bordmittel.** Zammad hat keine Bestätigung der Absenderadresse im Formular, jede Prüfung im Browser wäre mit einem direkten Request an `form_submit` zu umgehen. n8n ist bewusst nicht aus dem Internet erreichbar ([02003_AlamosRelay](../02000_Tech/02200_Alarmierung/02203_AlamosRelay/index.md)), ein weiterer öffentlicher Webhook-Pfad dort wäre das Gegenteil. Ein Go-Dienst mit nur Standardbibliothek braucht kein Redis-Zugriff, keine Bibliothek für Mail und keine Updates von Abhängigkeiten.
- **Zustand im Arbeitsspeicher, genau ein Pod.** Codes und Token leben 10 bis 30 Minuten, Sessions 2 Stunden. Ein Neustart kostet Nutzer höchstens einen neuen Code. Mehrere Replikas würden den Zustand teilen müssen (Redis), das lohnt bei diesem Volumen nicht. `strategy: Recreate`, damit beim Ausrollen keine zwei Pods mit getrenntem Zustand laufen. Wer skaliert, ersetzt `internal/store` und `internal/limiter` durch eine geteilte Ablage.
- **Session per Header statt Cookie.** Website (`edv-kretzer.de`) und Dienst (`pkr-lab.de`) sind verschiedene Sites. Ein Cookie wäre ein Third-Party-Cookie und wird von Safari und Firefox blockiert. Das Session-Token liegt deshalb nur im Speicher der Seite und geht als `Authorization: Bearer`. Kein Cookie bedeutet kein CSRF.
- **Hash über Code, Adresse und Session.** Der HMAC bindet den Code an beide, ein Code aus einer anderen Session oder für eine andere Adresse scheitert schon beim Vergleich. Der Server speichert die Adresse nur im Datensatz der Session, `verify/confirm` bekommt sie nie vom Client.
- **Antworten verraten keine Adresse.** `verify/request` antwortet für jede gültige Adresse gleich, die Mail geht in einer Goroutine raus. Würde der Handler auf den SMTP-Fehler warten, ließe sich an abgelehnten Empfängern (`550`) ablesen, ob eine Adresse existiert.
- **Token wird auch bei `ticket_failed` verbraucht.** Ein erneuter Versuch mit demselben Token könnte sonst nach einem Zammad-Timeout zwei Tickets erzeugen.
- **`customer_id: "guess:<adresse>"`.** Zammad legt den Kunden an, wenn er fehlt, und findet ihn sonst über die Adresse. Das setzt ein Token mit `ticket.agent` voraus.
- **Image baut Tests mit.** `Dockerfile` führt `go test ./...` vor dem Build aus, `.dockerignore` schließt `_test.go` deshalb nicht aus (anders als bei carplay-api).
- **Platzhalter-Tag `sha-0000000`.** Der erste Build nach dem Merge setzt den echten Tag; bis dahin ist das Deployment nicht bereit.
- **`secrets.enabled: false` als Ausgangswert.** Das Chart rendert dann kein SealedSecret ohne Inhalt. `scripts/seal-ticket-gate.sh` setzt den Schalter beim Versiegeln auf `true`.

### headlamp

- **Anmeldung nur mit kurzlebigem Lese-Token.** Früher hing an `headlamp` ein ServiceAccount mit `cluster-admin` (zwei ClusterRoleBindings, eines aus dem Subchart `headlamp-admin`, eines aus dem Wrapper) samt Secret vom Typ `kubernetes.io/service-account-token`, das nie abläuft. Wer es einmal gesehen hatte (Shell-Verlauf, Backup, Screenshot), hatte dauerhaft cluster-admin. Headlamp reicht im Token-Modus das eingegebene Token an die Kubernetes-API weiter, der Pod selbst braucht deshalb keine Rechte. Das Subchart legt sein Binding nicht mehr an (`clusterRoleBinding.create: false`), das Wrapper-Chart enthält nur den ServiceAccount `headlamp-viewer` mit der Rolle `view` ohne Secret. `scripts/show-headlamp-token.sh` erzeugt per `kubectl create token` ein Token mit einer Stunde Gültigkeit.
- **Kein Schreibzugriff über die Oberfläche.** `view` enthält weder Secrets noch Schreibrechte. Ein Login-Konto mit `cluster-admin` und kurzer Laufzeit wäre möglich, wurde bewusst nicht angelegt. Soll Headlamp Schreibrechte bekommen, gehört dafür eine eigene ClusterRole mit den tatsächlich gebrauchten Verben ins Chart.
- **Altlast `kube-system/headlamp-admin`.** ServiceAccount und Secret `headlamp-admin-token` in `kube-system` stammen aus einer frühen Installation, haben kein Binding und stehen nicht im Chart. Sie werden von Hand entfernt: `kubectl -n kube-system delete secret headlamp-admin-token && kubectl -n kube-system delete sa headlamp-admin`.

### Kleinere Charts

| Chart | Hinweis |
|---|---|
| headlamp | Eigene HPA, siehe „HPA und `replicas: null`“. Anmeldung und Rechte: Abschnitt „headlamp“ oben. |
| kubeseal-webgui | `autoFetchCert` lässt die App den Public Key beim Start selbst holen, statt ein statisches Zertifikat einzubetten. `apiUrl` ist die URL, die der **Browser** für das API-Backend nutzt und muss zum Ingress-Hostnamen passen, sonst funktioniert die UI nicht. Alle Keys liegen unter `kubeseal-webgui:`, weil das der Dependency-Name ist. Der Memory-Request liegt bei 96Mi je Container (`api` und `ui` teilen sich `resources`): gemessen höchstens 65Mi bzw. 19Mi (30 Tage, Stand 2026-12-27), mit 256Mi belegte die App rund 14 % des zuweisbaren Speichers von controlplane-1. Das Limit bleibt bei 256Mi. |
| sealed-secrets | Vorhersagbarer Service-Name, damit die `kubeseal`-CLI und kubeseal-webgui den Controller ohne zusätzliche Flags finden. |
| logging | Der Grafana-Sidecar im Namespace `monitoring` sucht nach ConfigMaps mit dem Datasource-Label (ohne `searchNamespace` nur im eigenen Namespace `monitoring`), darüber findet er die VictoriaLogs-Datasource. Der Collector hängt bei einer URL ohne Pfad automatisch `/insert/native` an. |
| immich-storage, nas-storage | Siehe „Speicher“ oben. |
