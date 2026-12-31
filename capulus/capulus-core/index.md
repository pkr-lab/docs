<p align="center">
  <img src="0d000_Assets/0d001_Banner.svg" alt="capulus-core — GitOps Home Lab on k3s, ArgoCD, Tailscale" width="100%" />
</p>

<p align="center">
  <a href="https://ubuntu.com/server"><img alt="Ubuntu" src="https://img.shields.io/badge/Ubuntu-26.04_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white"></a>&nbsp;
  <a href="https://k3s.io"><img alt="k3s" src="https://img.shields.io/badge/k3s-stable-FFC61C?style=for-the-badge&logo=kubernetes&logoColor=black"></a>&nbsp;
  <a href="https://argo-cd.readthedocs.io"><img alt="ArgoCD" src="https://img.shields.io/badge/ArgoCD-GitOps-EF7B4D?style=for-the-badge&logo=argo&logoColor=white"></a>&nbsp;
  <a href="https://tailscale.com"><img alt="Tailscale" src="https://img.shields.io/badge/Tailscale-VPN-246FDB?style=for-the-badge&logo=tailscale&logoColor=white"></a>&nbsp;
  <a href="https://www.cloudflare.com/products/tunnel/"><img alt="Cloudflare Tunnel" src="https://img.shields.io/badge/Cloudflare-Tunnel-F38020?style=for-the-badge&logo=cloudflare&logoColor=white"></a>&nbsp;
  <a href="https://www.ansible.com"><img alt="Ansible" src="https://img.shields.io/badge/Ansible-IaC-EE0000?style=for-the-badge&logo=ansible&logoColor=white"></a>
</p>

<p align="center">
  <img alt="Lizenz" src="https://img.shields.io/badge/Lizenz-MIT-22D3EE?style=flat-square">&nbsp;
  <img alt="GitOps" src="https://img.shields.io/badge/GitOps-driven-A78BFA?style=flat-square">&nbsp;
  <img alt="Self-hosted" src="https://img.shields.io/badge/Self--hosted-100%25-34D399?style=flat-square">&nbsp;
  <img alt="Multi-Cluster" src="https://img.shields.io/badge/Multi--Cluster-ENTW_%C2%B7_TECH_%C2%B7_PROD-F59E0B?style=flat-square">
</p>

<br/>

<p align="center">
  <strong>Vollständig automatisierter, GitOps-getriebener Home-Server mit drei getrennten Clustern.</strong><br/>
  Ansible liefert gehärtete Ubuntu-Hosts, drei schlanke Kubernetes-Cluster (<a href="https://k3s.io">k3s</a>: <b>TECH</b>, <b>PROD</b>, <b>ENTW</b>), Continuous Delivery aus Git (<a href="https://argo-cd.readthedocs.io">ArgoCD</a>) und Zero-Config-Remote-Access (<a href="https://tailscale.com">Tailscale</a>). Neue Versionen laufen erst auf ENTW und wandern nach bestandenem Gesundheits-Gate automatisch als PR nach TECH und PROD.
</p>

<br/>

---

## Zweck

capulus-core ist das GitOps-Repository des Capulus-Homelabs: Es enthält alle ArgoCD-Applications (Helm-Charts und Manifeste) für die Cluster TECH, PROD und ENTW, die Bootstrap-Konfiguration von ArgoCD, die Promotion-Kette ENTW → TECH → PROD, das Token-Register und die Hilfsskripte (Versiegeln, Promotion, Checks). Ein Merge nach `main` rollt auf TECH und PROD aus.

Die Hosts und Cluster selbst provisioniert [capulus-ansible](../capulus-ansible/index.md), die iOS-App liegt in [capulus-ios](../capulus-ios/index.md). Beide Repos werden von capulus-core aus nur über Tags und veröffentlichte Dateien referenziert, nie über relative Pfade.

---

## Was du bekommst

<table>
<thead>
<tr>
<th>Schicht</th>
<th>Komponente</th>
<th>Hinweis</th>
</tr>
</thead>
<tbody>
<tr><td>Betriebssystem</td><td><strong>Ubuntu Server 26.04 LTS</strong></td><td>Gehärtet, UFW-Firewall, CrowdSec, NTP-synced, Swap off</td></tr>
<tr><td>Kubernetes</td><td><strong>k3s</strong> (Kanal <code>stable</code>)</td><td><b>Drei Cluster</b>: TECH (bare metal), PROD und ENTW (KVM-VMs); Traefik, CoreDNS, local-path, metrics-server</td></tr>
<tr><td>Virtualisierung</td><td><strong>KVM/libvirt</strong></td><td>PROD-VM auf dem Homeserver, ENTW-VM auf worker-1, Bridge-Netz direkt im LAN</td></tr>
<tr><td>GitOps</td><td><strong>ArgoCD</strong> + ApplicationSets</td><td>Ein Hub für TECH + PROD, eine eigene Instanz für ENTW. Ordner unter <code>argocd/apps/&lt;cluster&gt;/</code> anlegen → mergen → deployed</td></tr>
<tr><td>Promotion</td><td><strong>GitHub Actions</strong></td><td>Version läuft erst auf ENTW (24 h), dann TECH (2 h), dann PROD — jeweils als PR mit Gesundheits-Gate</td></tr>
<tr><td>Identität</td><td><strong>lldap</strong></td><td>Nutzer im LDAP-Verzeichnis</td></tr>
<tr><td>Split-DNS</td><td><strong>dnsmasq</strong> auf <code>tailscale0</code></td><td><code>*.homeserver</code> aus LAN und Tailnet auflösbar, verteilt auf TECH, PROD und ENTW</td></tr>
<tr><td>Werbeblocking</td><td><strong>Pi-hole</strong></td><td>Filtert DNS-Anfragen für alle Geräte, die dnsmasq bereits als DNS nutzen — kein Router-Eingriff nötig</td></tr>
<tr><td>Web-Ansible</td><td><strong>Semaphore UI</strong></td><td>Ein-Klick-<code>git pull &amp;&amp; ansible-playbook</code> gegen das eigene LAN</td></tr>
<tr><td>Monitoring &amp; Logs</td><td><strong>VictoriaMetrics + Grafana + VictoriaLogs</strong></td><td>Single-Node TSDB, vmagent, vmalert, Alertmanager, Hardware-Dashboards, zentrale Logs</td></tr>
<tr><td>Kubernetes-UI</td><td><strong>Headlamp</strong></td><td>Browser-Dashboard für den TECH-Cluster</td></tr>
<tr><td>Secrets</td><td><strong>Sealed Secrets + kubeseal-webgui</strong></td><td>Verschlüsselte Secrets in Git, je Cluster nur dort entschlüsselbar</td></tr>
<tr><td>Internes TLS</td><td><strong>cert-manager</strong></td><td>Eigene Root-CA, HTTPS auf <code>*.tech</code>/<code>*.prod.homeserver</code></td></tr>
<tr><td>Notifications</td><td><strong>ntfy</strong></td><td>Self-hosted Push — ntfy (iOS + Android)</td></tr>
<tr><td>Live-Streaming</td><td><strong>MediaMTX</strong></td><td>RTMP/RTSP-Ingest → HLS-Playback; Publish/Zuschauer per interner mediamtx-Auth (Nutzername/Passwort)</td></tr>
<tr><td>Speicher</td><td><strong>UGREEN NAS (NFS)</strong></td><td>RAID1, StorageClasses <code>nas</code> und <code>immich-nas</code> für alle Cluster, restic-Backup auf USB-Platte</td></tr>
<tr><td>Remote-Access</td><td><strong>Tailscale</strong></td><td>WireGuard-Mesh-VPN — keine Portfreigaben, keine öffentliche IP</td></tr>
<tr><td>Externe Erreichbarkeit</td><td><strong>Cloudflare Tunnel</strong></td><td>Je Cluster ein Tunnel: ausgewählte Dienste öffentlich erreichbar, ohne VPN und ohne offene Ports</td></tr>
<tr><td>CI/CD intern</td><td><strong>Argo Workflows + Garage</strong></td><td>Private CI/CD-Pipeline + S3-Artifact-Store im Cluster</td></tr>
<tr><td>Ingress</td><td><strong>Traefik</strong> (k3s bundled)</td><td>HTTP/HTTPS-Routing, je Cluster eine eigene Instanz</td></tr>
<tr><td>Provisioning</td><td><strong>Ansible</strong> (≥ 2.14)</td><td>Vollständig idempotent, Role-per-Concern, Vault für Secrets</td></tr>
</tbody>
</table>

> **Ziel-Hardware (nur TECH):** kleine Box mit ≥ 4 GB RAM und ≥ 20 GB Disk.
> **Referenz-Build:** HP ProBook 450 G9 (12 vCPU, ~61 GB RAM) als 24/7-Homeserver und Hypervisor, zwei per Wake-on-LAN
> geweckte Worker (Lenovo M90q, MSI Tower), ein UGREEN NAS. Die Größen der VMs stehen unter [Drei Cluster](#drei-cluster).

<details>
<summary><strong>Auto-Upgrade-Details</strong></summary>

`auto_upgrade: true` (Default) hält bei jedem Playbook-Run den gesamten Stack aktuell:

| Komponente | Mechanismus |
|---|---|
| **APT-Pakete** | `apt dist-upgrade` + `unattended-upgrades` für tägliche Sicherheits-Patches |
| **Tailscale** | `state: latest` für das `tailscale`-Paket |
| **k3s** | Folgt `k3s_channel` (Default `stable`), pin via `k3s_version` |
| **Helm** | Re-Run des offiziellen Installers bei neuem Release |
| **ArgoCD** | `helm upgrade --install` ohne `--version`, pin via `argocd_version` |
| **Reboot** | Auto-Reboot wenn APT `/var/run/reboot-required` setzt (togglebar via `auto_reboot_if_required`) |

Für reproduzierbare Builds: `auto_upgrade: false` in `ansible/group_vars/all.yml`.

</details>

---

## Drei Cluster

<p align="center">
  <img src="0d000_Assets/0d002_ClusterView.png" alt="Kartenansicht der Cluster-Standorte" width="480" /><br/>
  <sub>Standortübersicht der Cluster-Knoten — wird später um das Standby-HA-Paar mit den Pis erweitert (siehe <a href="0a000_Planung/0a009_StandbyClusterHaPaar.md">40090</a>).</sub>
</p>

Der Stack besteht seit September 2026 aus **drei getrennten k3s-Clustern**
([Architektur und Begründung](0a000_Planung/0a008_MultiClusterEntwProdTech.md),
[Überblick](../capulus-ansible/04000_Betriebssystem/04002_Overview.md#1-drei-cluster-im-überblick)):

| Cluster | Läuft auf | IP | Für | ArgoCD | Ordner |
|---|---|---|---|---|---|
| **TECH** | `homeserver` (bare metal, 24/7) + Worker `worker-0`/`worker-1` | `192.168.178.94` | Infrastruktur und Betriebsdienste: Identität, Secrets, Monitoring, CI/CD, DNS, Zammad, Vaultwarden, n8n | **Hub**, verwaltet TECH **und** PROD | `argocd/apps/tech/` |
| **PROD** | KVM-VM `prod-vm` auf dem Homeserver (6 vCPU / 24 GiB) | `192.168.178.99` | Apps mit echtem Nutzerkreis: Nextcloud, Immich, Paperless-ngx, Wiki.js, Xibo | — (vom Hub verwaltet) | `argocd/apps/prod/` |
| **ENTW** | KVM-VM `entw-vm` auf `worker-1` (3 vCPU / 12 GiB) | `192.168.178.100` | Entwicklung und Tests, absichtlich verwundbare Trainingsumgebung | eigene, isolierte Instanz (Branch `entw`) | `argocd/apps/entw/` |

```
Branch entw ──► ArgoCD ENTW ──► ENTW-Cluster
                    │  (24 h gesund, Smoke-Checks)
                    ▼
Branch main ──► ArgoCD-Hub ──► TECH-Cluster   (Promotion-PR, Auto-Merge optional)
                    │  (2 h gesund)
                    ▼
                 ArgoCD-Hub ──► PROD-Cluster  (Promotion-PR, du bestätigst)
```

> Ein Hostname wie `n8n.prod.homeserver` sagt nur etwas über das **Tier**, nicht über den Cluster: welcher
> Cluster antwortet, entscheidet das DNS ([05006_DomainTiers](05000_Netzwerk/05006_DomainTiers.md#dns-tier-und-cluster-sind-zwei-verschiedene-dinge)).
> `kubectl`-Befehle in den App-Docs gelten für den Cluster, in dem die App läuft
> ([Zugriff je Cluster](../capulus-ansible/04000_Betriebssystem/04002_Overview.md#kubectl-zugriff-je-cluster)).

Der Aufbau der Cluster steht in [installation.md](0b000_Projekt/0b002_Installation.md#cluster-aufbauen).

---

## Repository-Landschaft

```mermaid
flowchart LR
  subgraph Quellen
    ansible["capulus-ansible<br/>Hosts, k3s, Kiosks"]
    core["capulus-core<br/>ArgoCD-Apps, Promotion"]
    ios["capulus-ios<br/>SwiftUI-App"]
    docs["pkr-lab/docs<br/>Dokumentation"]
    sync["capulus-wiki-sync<br/>Docs → Wiki.js"]
  end
  docs -->|"Tarball"| sync
  sync -->|"Image, Tag per Renovate"| core
  ansible -->|"rendert argocd/bootstrap/"| core
  core -->|"Tag + SHA-256: alert-caller"| ansible
  core -->|"pki/ Root-CA"| ansible
  core -->|"pki/ Root-CA"| ios
  ios -->|"HTTPS-API"| carplay["carplay-api in capulus-core"]
  ansible -->|"provisioniert"| cluster["Hosts und k3s-Cluster"]
  core -->|"ArgoCD synct"| cluster
```

| Repo | Inhalt | Verbindung zu capulus-core |
|---|---|---|
| [capulus-core](https://github.com/pkr-lab/capulus-core) | ArgoCD-Apps, Bootstrap, Promotion, Skripte, Token-Register, Root-CA unter `pki/` | – |
| [capulus-ansible](https://github.com/pkr-lab/capulus-ansible) | Playbooks und Rollen für Hosts, k3s, Kiosks | rendert `argocd/bootstrap/` (`make render-bootstrap CORE_DIR=…`), lädt alert-caller-Quellen aus einem core-Tag |
| [capulus-ios](https://github.com/pkr-lab/capulus-ios) | SwiftUI-App „Homeserver Dashboard“ | spricht die API von `carplay-api` an, trägt eine Kopie der Root-CA |
| [docs](https://github.com/pkr-lab/docs) | diese Dokumentation | – |
| [capulus-wiki-sync](https://github.com/pkr-lab/capulus-wiki-sync) | Code des Wiki-Syncs (Docs → Wiki.js) | läuft als Image im Chart `argocd/apps/prod/wiki-docs-sync`, siehe [wiki-sync](0b000_Projekt/0b006_WikiSync.md) |

---

## Repository-Layout

```
capulus-core/
├── README.md                         # Kurzfassung mit Link zur Doku
├── CLAUDE.md                         # Arbeitsregeln für KI-Assistenten
├── Makefile                          # help, lint
├── renovate.json                     # Renovate-Konfiguration
├── CHANGELOG.md                      # von semantic-release geschrieben
├── .github/
│   ├── dependabot.yml
│   └── workflows/                    # ci, codeql, build-images, release, renovate, promote-*, sync-entw, mirror-gitlab, …
├── pki/                              # homeserver-root-ca.pem
├── ops/token-register.yaml           # Register aller Tokens und Passwörter
├── scripts/                          # promote-chain.py, sync-entw.sh, reseal-for-prod.sh, seal-*.sh, token-watch.py, …
└── argocd/
    ├── promotion.yaml                # Gates und Smoke-Checks der Promotion-Kette
    ├── bootstrap/                    # TECH-Hub (GENERIERT durch capulus-ansible)
    ├── bootstrap-prod/               # PROD im Hub (handgeschrieben)
    ├── pending/                      # vorbereitete, noch nicht ausgerollte Apps
    └── apps/
        ├── tech/                     # Projekt "tech"
        ├── prod/                     # Projekt "prod", vom TECH-Hub synchronisiert
        └── entw/                     # Projekt "entw", ENTW-ArgoCD liest den Branch entw
```

Die Apps je Cluster stehen in [capulus-core/04000_Plattform/04003_ArgocdProjects.md](04000_Plattform/04003_ArgocdProjects.md), die Ansible-Rollen in [capulus-ansible](../capulus-ansible/index.md).

---

## Dokumentation

Alle Docs von capulus-core liegen in diesem Ordner, gegliedert nach Bereichen (`AA000_Name`, `AA` = Bereich), große Bereiche zusätzlich in Gruppen (`AAG00_Name`). Docs, die vor allem Host-Provisionierung betreffen, liegen unter [capulus-ansible](../capulus-ansible/index.md) und stehen am Ende dieser Liste. Namensschema und Konventionen für neue Docs: **[0b001_TEMPLATE](0b000_Projekt/0b001_TEMPLATE.md)**. Neu hier? Der beste Einstieg ist der **[Architektur-Überblick](../capulus-ansible/04000_Betriebssystem/04002_Overview.md)**.

### 00 — Hardware und Betrieb (`00000_Hardware/`)

| Dokument | Inhalt |
|---|---|
| [NAS-Storage](00000_Hardware/00001_NasStorage.md) | NFS-StorageClass gegen die UGREEN NAS (RAID1), Migration einzelner Apps von local-path |
| [NAS-Backup](00000_Hardware/00002_NasBackup.md) | Externe USB-Platte am NAS: regelmäßige restic-Backups von volume1 + volume2 |
| [GitOps- und Backup-Alerts](00000_Hardware/00003_GitopsUndBackupAlerts.md) | Alerts auf ArgoCD-Gesundheit (Degraded, OutOfSync, hängender Sync) und auf CronJobs/Backups ohne Erfolg der letzten 30–36 h |
| [Zentrale Fehlersuche](00000_Hardware/00004_TroubleshootingZentral.md) | Einstieg für alle Störungen: Symptom → richtige Anleitung, die ersten fünf Minuten, Übersicht aller Fehlersuche-Abschnitte |
| [Postgres-Major-Upgrade](00000_Hardware/00005_PostgresMajorUpgrade.md) | Allgemeine Anleitung: Dump/Restore, Reihenfolge, Restore-Test, Rückweg |
| [Vereinsheim-Windows-PC](00000_Hardware/00006_VereinsheimWindowsPcSteuerung.md) | Windows-PC am Standort: Online-Check und Herunterfahren |

### 01 — Prod — Apps des PROD-Clusters (`01000_Prod/`)

Der PROD-Cluster (`argocd/apps/prod`) betreibt die Anwendungen, die das Vereinsteam im Alltag nutzt. Betriebsdienste liegen in Tech, Tests und Vorabprüfung in Entw.
Übersicht: [01000_Prod/index.md](01000_Prod/index.md).

#### 01100 — Dateien

Anwendungen, in denen Vereinsdaten liegen: Dateiablage und Kalender (Nextcloud), Fotos (Immich) und das Dokumentenarchiv (Paperless-ngx). Sie hängen alle an NAS-Speicher und Backup, siehe Hardware. Übersicht: [01100_Dateien/index.md](01000_Prod/01100_Dateien/index.md).

| Dokument | Cluster | Inhalt |
|---|---|---|
| [Nextcloud](01000_Prod/01100_Dateien/01101_Nextcloud/index.md) | PROD | Datei-Sync, Kalender, Kontakte |
| [Immich](01000_Prod/01100_Dateien/01102_Immich/index.md) | PROD | Foto-/Video-Backup vom Handy inkl. Gesichtserkennung, eigener NAS-Storage-Export |
| [Paperless-ngx](01000_Prod/01100_Dateien/01103_PaperlessNgx/index.md) | PROD | Dokumentenmanagement mit OCR — Briefe, Rechnungen, Verträge scannen und durchsuchen |

#### 01200 — Information

Anwendungen, die Wissen und Informationen bereitstellen: das Wiki (Wiki.js, wird aus diesem Repo gespiegelt) und das Digital-Signage-System (Xibo) für die Infotafel im Vereinsheim. Übersicht: [01200_Information/index.md](01000_Prod/01200_Information/index.md).

| Dokument | Cluster | Inhalt |
|---|---|---|
| [Wiki.js](01000_Prod/01200_Information/01201_Wikijs/index.md) | PROD | Team-Wiki, die Doku wird per [wiki-docs-sync](0b000_Projekt/0b006_WikiSync.md) automatisch gespiegelt |
| [xibosignage](01000_Prod/01200_Information/01202_Xibosignage/index.md) | PROD | Xibo CMS + Bilder-Slideshow auf Raspberry Pi 3B+, n8n-Workflow für automatisches Einspielen |

#### 01300 — Assistenz

Der Chatbot Plaudi als eigenständige Anwendung. Entwicklerdoku liegt im Repo `chatbot`, hier steht nur der Betrieb im Cluster. Übersicht: [01300_Assistenz/index.md](01000_Prod/01300_Assistenz/index.md).

| Dokument | Cluster | Inhalt |
|---|---|---|
| [Plaudi](01000_Prod/01300_Assistenz/01301_Plaudi/index.md) | PROD | Selbst gehosteter Chat mit Claude oder Ollama, Anmeldung per Passwort und Mail-Code, Mailversand über ticket-gate |

### 02 — Tech — Apps des TECH-Clusters (`02000_Tech/`)

Der TECH-Cluster (`argocd/apps/tech`) hält alles, was den Betrieb und die Vereinsorganisation automatisiert: Alarmierung, Benachrichtigung, Monitoring, Ticketsystem, Automatisierung (n8n), Geräteverwaltung und die.
Übersicht: [02000_Tech/index.md](02000_Tech/index.md).

#### 02100 — ISC

Was ist der ISC? Das ISC ist das Online-Portal der DLRG (`https://dlrg.net`). Es ist in Apps gegliedert, z. B. „Personen“, „Seminar“, „News“ und die Urkunden-App für Abzeichen. Übersicht: [02100_Isc/index.md](02000_Tech/02100_Isc/index.md).

| Dokument | Cluster | Inhalt |
|---|---|---|
| [ISC-Abzeichen-Bot](02000_Tech/02100_Isc/02101_IscAbzeichenBot/index.md) | TECH | Donnerstags 17:00–19:10 die am Tag abgenommenen Abzeichen per Mail melden (Playwright-RPA + n8n). Weitere Seiten: [isc-abzeichen-bot](02000_Tech/02100_Isc/02101_IscAbzeichenBot/00001_Komponente.md). |
| [ISC-Anwesenheit-Bot](02000_Tech/02100_Isc/02102_IscAnwesenheitBot/index.md) | TECH | Donnerstags 16:00 Anwesenheiten je DLRG-Manager-ID zählen und an die Mitgliedschaft erinnern (Playwright-RPA + n8n). Weitere Seiten: [isc-anwesenheit-bot](02000_Tech/02100_Isc/02102_IscAnwesenheitBot/00001_Komponente.md). |
| [ISC-Manager-Bot](02000_Tech/02100_Isc/02103_IscManagerBot/index.md) | TECH | Person aus SEWOBE ins ISC übertragen (Playwright-RPA mit eigenem TOTP), aufgerufen aus n8n, cluster-intern. Weitere Seiten: [isc-manager-bot](02000_Tech/02100_Isc/02103_IscManagerBot/00001_Komponente.md). |
| [ISC-News-Bot](02000_Tech/02100_Isc/02104_IscNewsBot/index.md) | TECH | News im DLRG ISC per API anlegen (Playwright-RPA), aufgerufen aus n8n, cluster-intern. Weitere Seiten: [isc-news-bot](02000_Tech/02100_Isc/02104_IscNewsBot/00001_Komponente.md). |
| [ISC-Rechnungs-Bot](02000_Tech/02100_Isc/02105_IscRechnungsBot/index.md) | TECH | Meldet offene Rechnungen kommender ISC-Seminare nach Teams, legt sie im Modus `active` an (Playwright, n8n). Weitere Seiten: [isc-rechnungs-bot](02000_Tech/02100_Isc/02105_IscRechnungsBot/00001_Komponente.md). |
| [ISC-Auskunft-Bot](02000_Tech/02100_Isc/02106_IscAuskunftBot/index.md) | TECH | Schlägt zu Statusfragen aus Zammad den Anmeldestand im ISC nach, nur lesend (Playwright, n8n) |
| [ISC-Duplikate-Bot](02000_Tech/02100_Isc/02107_IscDuplikateBot/index.md) | TECH | Meldet doppelte Personen im ISC und führt sichere Paare monatlich zusammen (Playwright, n8n) |
| [Nachweis-Erkennung](02000_Tech/02100_Isc/02108_NachweisErkennung/index.md) | TECH | Liest hochgeladene Kursnachweise (PDF, Foto) mit dem Ollama-PC und meldet sie nach Teams (n8n) |
| [Gemeinsame Basis der ISC-Bots](02000_Tech/02100_Isc/02109_GemeinsameBasis/index.md) | TECH | Gemeinsamer Code, Helm-Vorlage, Fehlercodes und Screenshots |

#### 02200 — Alarmierung

Alles rund um Einsatzalarme der Ortsgruppe: Alarmmonitor-Kiosks (ALAMOS AMweb), der öffentliche Relay-Proxy für die ALAMOS-Webhooks, die Umsetzung eines Einsatzalarms in ein Zammad-Ticket und das NINA-Dashboard für. Übersicht: [02200_Alarmierung/index.md](02000_Tech/02200_Alarmierung/index.md).

| Dokument | Cluster | Inhalt |
|---|---|---|
| [Alarmmonitor-Kiosks](02000_Tech/02200_Alarmierung/02201_AlamosApager/index.md) | TECH | Raspberry-Pi-Kiosks für ALAMOS AMweb, zentral verwaltet |
| [ALAMOS-Einsatzalarm → Zammad](02000_Tech/02200_Alarmierung/02202_AlamosEinsatzZammad/index.md) | TECH | n8n-Workflow: Einsatzalarm wird zum Zammad-Ticket |
| [ALAMOS-Webhook-Relay](02000_Tech/02200_Alarmierung/02203_AlamosRelay/index.md) | TECH | Öffentlicher Mini-Proxy vor n8n, damit ALAMOS den Einsatzalarm-Webhook erreicht, ohne n8n selbst öffentlich zu machen |
| [NINA-Warnlage](02000_Tech/02200_Alarmierung/02204_NinaWarnlage/index.md) | TECH | Grafana: aktive NINA-Warnmeldungen (MoWaS, Katwarn, DWD, Hochwasser) je Landkreis für DLRG und Katastrophenschutz |

#### 02300 — Benachrichtigung

Wie der Cluster Menschen erreicht, wenn etwas kaputt ist: ntfy für Push-Nachrichten, die Bridge vom Alertmanager nach ntfy und der Telefon-Alarm (Anruf mit Sprachansage) bei schweren Ausfällen. Übersicht: [02300_Benachrichtigung/index.md](02000_Tech/02300_Benachrichtigung/index.md).

| Dokument | Cluster | Inhalt |
|---|---|---|
| [ntfy iOS-Push](02000_Tech/02300_Benachrichtigung/02301_Ntfy/index.md) | TECH | Self-hosted ntfy mit iOS APNs-Relay |
| [ntfy-bridge](02000_Tech/02300_Benachrichtigung/02302_NtfyBridge/index.md) | TECH | Alertmanager-Webhook → ntfy: Ablauf, Prioritäten, Fehlersuche |
| [Telefon-Alarm](02000_Tech/02300_Benachrichtigung/02303_TelefonAlarm/index.md) | TECH | Anruf mit deutscher Sprachansage bei schweren Ausfällen (SIP über Linphone, baresip, Piper). Läuft als Pod in TECH, eine externe VM (Ansible-Rolle) ist vorbereitet |

#### 02400 — Monitoring

Überwachung des Clusters und der Geräte: VictoriaMetrics, Grafana und Alertmanager, zentrales Logging (VictoriaLogs), die Status-Seite Uptime Kuma sowie das Rhein-Dashboard (Pegel, Wetter, Schifffahrt) als. Übersicht: [02400_Monitoring/index.md](02000_Tech/02400_Monitoring/index.md).

| Dokument | Cluster | Inhalt |
|---|---|---|
| [Monitoring](02000_Tech/02400_Monitoring/02401_Monitoring/index.md) | TECH | VictoriaMetrics, Grafana, Alertmanager, Regeln, Fehlersuche |
| [Zentrales Logging](02000_Tech/02400_Monitoring/02402_Logging/index.md) | TECH | VictoriaLogs: journald aller Hosts und Pod-Logs an einem Ort |
| [Uptime Kuma](02000_Tech/02400_Monitoring/02403_UptimeKuma/index.md) | TECH | Status-Seite und Alerting für alle Dienste |
| [Rhein-Dashboard](02000_Tech/02400_Monitoring/02404_RheinDashboard/index.md) | TECH | Grafana: Pegelonline mit Nachbarstationen, Wettervorschau, ELWIS, Hochwasservorhersage RLP |

#### 02500 — Support

Hilfe für Vereinsmitglieder und Nutzer: das Ticketsystem Zammad und das Gate davor, das eine E-Mail-Bestätigung verlangt, bevor das Ticketformular erreichbar ist. Übersicht: [02500_Support/index.md](02000_Tech/02500_Support/index.md).

| Dokument | Cluster | Inhalt |
|---|---|---|
| [Zammad](02000_Tech/02500_Support/02501_Zammad/index.md) | TECH | Helpdesk-/Ticket-System, u. a. Ziel für github-release-watcher-Benachrichtigungen |
| [ticket-gate](02000_Tech/02500_Support/02502_TicketGate/index.md) | TECH | E-Mail-Bestätigung (6-stelliger Code) vor dem Ticketformular der Website, legt das Ticket erst danach in Zammad an |

#### 02600 — Kommunikation

Kommunikationskanäle des Vereins: Team-Chat (Mattermost), Instagram-Beiträge per Mail (n8n-Workflow) und Live-Streaming (MediaMTX). Übersicht: [02600_Kommunikation/index.md](02000_Tech/02600_Kommunikation/index.md).

| Dokument | Cluster | Inhalt |
|---|---|---|
| [Mattermost — Team-Chat für das Vereinsteam](02000_Tech/02600_Kommunikation/02601_Mattermost/index.md) | TECH | Mattermost Team Edition für ein kleines Team (bis 20 Nutzer) im TECH-Cluster. Eigenes Chart mit eigenem PostgreSQL-Deployment. Dient als Chat und als Ziel für Benachrichtigungen aus n8n und Alertmanager. |
| [Instagram-Post per Mail](02000_Tech/02600_Kommunikation/02602_InstagramPostPerMail/index.md) | TECH | n8n-Workflow: Mail mit JSON und Bildern wird zum Instagram-Beitrag (Graph API), Bilder kurz über einen einzelnen öffentlichen Pfad für Meta |
| [MediaMTX Live-Streaming](02000_Tech/02600_Kommunikation/02603_Mediamtx/index.md) | TECH | RTMP/RTSP-Ingest → HLS, Publish- und Zuschauer-Autorisierung über mediamtx' eingebaute interne Benutzerverwaltung (HTTP Basic Auth) |

#### 02700 — Automatisierung

n8n ist die zentrale Automatisierung, die fast alle anderen Dienste miteinander verbindet. Ollama liefert dafür ein lokales Sprachmodell auf dem Desktop-PC, der per Wake-on-LAN geweckt wird. Übersicht: [02700_Automatisierung/index.md](02000_Tech/02700_Automatisierung/index.md).

| Dokument | Cluster | Inhalt |
|---|---|---|
| [n8n](02000_Tech/02700_Automatisierung/02701_N8n/index.md) | TECH | Low-Code-Automatisierung — Dienste verknüpfen ohne Programmieren |
| [Ollama](02000_Tech/02700_Automatisierung/02702_Ollama/index.md) | Desktop-PC | LLM auf dem Desktop-PC, per Wake-on-LAN geweckt (Aufruf aus n8n) |

#### 02800 — Geräte

Dienste für Endgeräte: die Geräteverwaltung (MDM) der Vereins-iPads und die API, die die iOS-App „Homeserver Dashboard“ speist (siehe capulus-ios). Übersicht: [02800_Geraete/index.md](02000_Tech/02800_Geraete/index.md).

| Dokument | Cluster | Inhalt |
|---|---|---|
| [MDM für iPads](02000_Tech/02800_Geraete/02801_Mdm/index.md) | TECH | Eigener Apple-MDM-Server (NanoMDM, NanoDEP, SCEP) mit n8n-Automatisierung: Überblick, [Installation](02000_Tech/02800_Geraete/02801_Mdm/00001_Installation.md), [Apple-Setup](02000_Tech/02800_Geraete/02801_Mdm/00002_AppleSetup.md), [Automatisierung](02000_Tech/02800_Geraete/02801_Mdm/00003_Automatisierung.md), [Betrieb](02000_Tech/02800_Geraete/02801_Mdm/00004_Betrieb.md), [Sicherheit](02000_Tech/02800_Geraete/02801_Mdm/00005_Sicherheit.md). Weitere Seiten: [MDM — Installation und Deployment](02000_Tech/02800_Geraete/02801_Mdm/00001_Installation.md), [MDM — Apple-Setup (manuelle Checkliste)](02000_Tech/02800_Geraete/02801_Mdm/00002_AppleSetup.md), [MDM — Automatisierung mit n8n](02000_Tech/02800_Geraete/02801_Mdm/00003_Automatisierung.md), [MDM — Betrieb](02000_Tech/02800_Geraete/02801_Mdm/00004_Betrieb.md), [MDM — Sicherheit](02000_Tech/02800_Geraete/02801_Mdm/00005_Sicherheit.md). |
| [Homeserver-Dashboard-API](02000_Tech/02800_Geraete/02802_CarplayApi/index.md) | TECH | Go/Gin-API + power-agent für die reine iOS-App Homeserver Dashboard (Metriken, Alerts, Status, Helligkeit, Wake/Shutdown). Weitere Seiten: [carplay-api](02000_Tech/02800_Geraete/02802_CarplayApi/00001_Komponente.md). |

#### 02900 — Admin

Werkzeuge für die Administration: Kubernetes-Dashboard (Headlamp), Secrets im Browser versiegeln (kubeseal-webgui), Passwort-Manager (Vaultwarden), der S3-Speicher (Garage) für Argo Workflows, die Web-Oberfläche für. Übersicht: [02900_Admin/index.md](02000_Tech/02900_Admin/index.md).

| Dokument | Cluster | Inhalt |
|---|---|---|
| [Headlamp](02000_Tech/02900_Admin/02901_Headlamp/index.md) | TECH | Kubernetes-Dashboard im Browser, Anmeldung mit kurzlebigem Lese-Token |
| [kubeseal-webgui](02000_Tech/02900_Admin/02902_KubesealWebgui/index.md) | TECH | Secrets im Browser versiegeln (Zertifikat des TECH-Controllers) |
| [Vaultwarden](02000_Tech/02900_Admin/02903_Vaultwarden/index.md) | TECH | Bitwarden-kompatibler Passwort-Manager für Browser/Mobile-Clients |
| [Garage](02000_Tech/02900_Admin/02904_Garage/index.md) | TECH | S3-Speicher für Argo Workflows (Bucket `argo-artifacts`) |
| [Semaphore UI — Ansible-Playbooks per Klick im Browser](02000_Tech/02900_Admin/02905_Semaphore/index.md) | TECH | Semaphore ist eine Web-Oberfläche, die das Ansible-Repo klont, ein Playbook gegen ein Inventory ausführt und das Live-Log im Browser zeigt. |
| [lldap](02000_Tech/02900_Admin/02906_Lldap/index.md) | TECH | Nutzer- und Gruppenverwaltung (LDAP) |

#### 02a00 — Entfernt

Dienste, die aus dem Repo gelöscht wurden. Ihre Doku bleibt als Historie erhalten und ist nicht mehr Ist-Zustand. Übersicht: [02a00_Entfernt/index.md](02000_Tech/02a00_Entfernt/index.md).

| Dokument | Cluster | Inhalt |
|---|---|---|
| [pacman — Besuchertracking](02000_Tech/02a00_Entfernt/02a01_Pacman/index.md) | TECH | IP/GeoIP-Besucher-Tracking-Demo für die IT-Security-Schulung. Weitere Seiten: [pacman](02000_Tech/02a00_Entfernt/02a01_Pacman/00001_Komponente.md). |

#### 02b00 — Netzdienste

Dienste rund um die Namensauflösung: Pi-hole filtert Werbung und Tracking auf DNS-Ebene, die CoreDNS-Erweiterung macht die interne Zone `*.homeserver` für Pods auflösbar. Übersicht: [02b00_Netzdienste/index.md](02000_Tech/02b00_Netzdienste/index.md).

| Dokument | Cluster | Inhalt |
|---|---|---|
| [Pi-hole](02000_Tech/02b00_Netzdienste/02b01_Pihole/index.md) | TECH | Netzwerkweites Werbeblocking als DNS-Filter vor der Fritz!Box — kein Router-Eingriff nötig |
| [CoreDNS-Erweiterung](02000_Tech/02b00_Netzdienste/02b02_CorednsCustom/index.md) | TECH | `*.homeserver` im Cluster auflösen: Weiterleitung an dnsmasq |

### 03 — Entw — ENTW-Cluster und Promotion (`03000_Entw/`)

| Dokument | Inhalt |
|---|---|
| [ENTW-ArgoCD](03000_Entw/03001_EntwArgocd.md) | Eigene ArgoCD-Instanz für ENTW, liest nur `argocd/apps/entw/`; neue App deployen, Rollout, Zugriff |
| [argocd/apps/entw — Apps für den ENTW-Cluster](03000_Entw/03002_EntwApps.md) | Nur die ArgoCD-Instanz auf ENTW (`entw-vm`, 192.168.178.100) liest diesen Ordner, und zwar auf dem Branch `entw`. |
| [ENTW → main Promotion](03000_Entw/03003_EntwPromotion.md) | Neue `entw`-Commits als PR an `main`, `main` → `entw` per Sync-Workflow, Rulesets |

### 04 — Plattform (`04000_Plattform/`)

| Dokument | Inhalt |
|---|---|
| [k3s-Referenz](04000_Plattform/04001_K3s.md) | Config, kubectl-Cheatsheet, Upgrades |
| [ArgoCD-GitOps](04000_Plattform/04002_Argocd.md) | Hub und ENTW-Instanz, App-Workflow je Cluster, CLI, Sync-Policies |
| [ArgoCD-Projects](04000_Plattform/04003_ArgocdProjects.md) | Ein Projekt je Cluster (`tech`/`prod`/`entw`), ApplicationSets, neue App hinzufügen |
| [Autoskalierung (HPA)](04000_Plattform/04004_HpaAutoscaling.md) | Welche Apps per HorizontalPodAutoscaler mitskalieren, welche bewusst nicht, und mit welchen Schwellenwerten |
| [MetalLB](04000_Plattform/04005_Metallb.md) | LoadBalancer-Adresse `192.168.178.200` für Traefik: von Hand installiert, Ist-Zustand, Neuaufbau, Auffälligkeiten |
| [Sealed Secrets](04000_Plattform/04006_SealedSecrets.md) | Controller, Secrets versiegeln, Schlüssel sichern, Fehlersuche |
| [Traefik-Konfiguration](04000_Plattform/04007_TraefikConfig.md) | HTTP→HTTPS-Weiterleitung, Metriken, Standard-Zertifikat (`TLSStore`) |
| [Beispiel-Apps](04000_Plattform/04008_BeispielApps.md) | `demo-app` (Self-Heal-Demo) und `example-whoami` auf ENTW und PROD |
| [App-Umzug mit Daten nach PROD](04000_Plattform/04009_BootstrapProdMigrations.md) | Runbook und Vorlage fuer den Umzug einer App samt Daten von TECH nach PROD. Stand 21.09.2026: die Apps paperless-ngx, wikijs, nextcloud, immich und xibosignage sind umgezogen, ihre TECH-Ordner sind entfernt. |
| [PROD-Cluster im TECH-Hub](04000_Plattform/0400a_BootstrapProd.md) | Der PROD-Cluster (`prod-vm`, 192.168.178.99) hat keine eigene ArgoCD-Instanz: der ArgoCD-Hub auf TECH (`homeserver`) verwaltet ihn als registrierten Cluster `prod`. |
| [cert-manager — Internes TLS-Zertifikat für `*.homeserver`](04000_Plattform/0400b_CertManager.md) | Stellt das interne `*.homeserver`-Zertifikat aus und erneuert es: ClusterIssuer, Certificate, Konfiguration |
| [cloudflared — Cloudflare Tunnel in den Clustern](04000_Plattform/0400c_Cloudflared.md) | Cloudflare Tunnel je Cluster: Architektur, Konfiguration, Fehlersuche |
| [nas-storage — StorageClass `nas` per NFS](04000_Plattform/0400d_NasStorage.md) | StorageClass `nas` (NFS-Provisioner gegen die UGREEN NAS): Bestandteile, Konfiguration, Fehlersuche |

### 05 — Netzwerk (`05000_Netzwerk/`)

| Dokument | Inhalt |
|---|---|
| [DNS-Architektur](05000_Netzwerk/05001_DnsArchitecture.md) | Warum der Home-Server NICHT dein LAN-DNS ist |
| [Tailscale-VPN](05000_Netzwerk/05002_Tailscale.md) | Auth-Keys, MagicDNS, Subnet-Routes |
| [WireGuard-Backup](05000_Netzwerk/05003_WireguardBackup.md) | Notfall-Tunnel für den Fall, dass die Tailscale-Control-Plane ausfällt |
| [Port-Übersicht](05000_Netzwerk/05005_PortUebersicht.md) | Interner Service-Port, LAN- und externe Erreichbarkeit für jede App |
| [Domain-Tiers](05000_Netzwerk/05006_DomainTiers.md) | dev/tech/prod-URL-Konvention (`app.tier.homeserver`), Tier vs. Cluster im DNS, externe Hosts, Cross-App-Referenzen |
| [Cloudflare Tunnel — Setup](05000_Netzwerk/05008_CloudflareTunnel.md) | Externe Erreichbarkeit ohne VPN: Konzept, zwei Tunnel (TECH/PROD), Tunnel-Einrichtung, Absicherung |
| [Cloudflare Tunnel — Deploy](05000_Netzwerk/05009_CloudflareDeploy.md) | Rollout, neuen Dienst freigeben, Rotation, Troubleshooting |

### 06 — Sicherheit (`06000_Sicherheit/`)

| Dokument | Inhalt |
|---|---|
| [Incident-Report 12.08.2026](06000_Sicherheit/06001_Incident20260812.md) | Postmortem: ApplicationSet-Migration löschte versehentlich 32 Apps, Ursache + Gegenmaßnahmen |
| [Security-Härtung — Roadmap](06000_Sicherheit/06002_SecurityHardeningRoadmap.md) | Phasenplan der Security-Härtung nach dem Incident vom 12.08.2026 |
| [Cluster-NetworkPolicies](06000_Sicherheit/06003_NetworkPolicies.md) | NetworkPolicies je Namespace, Default-Deny + explizite Ausnahmen (Härtung Phase 3) |
| [Internes TLS](06000_Sicherheit/06004_InternalTls.md) | cert-manager + eigene CA für HTTPS auf `*.homeserver`, PROD mit eigener Intermediate-CA (Härtung Phase 5) |
| [Secrets-Rotation-Checkliste](06000_Sicherheit/06005_SecretsRotation.md) | Checkliste zur regelmäßigen Rotation aller Cluster-Secrets (Härtung Phase 7) |
| [CodeQL, Dependabot, Security-Issues](06000_Sicherheit/06007_CodeqlDependabot.md) | Code-Scanning, Fix-PRs für verwundbare Abhängigkeiten, automatische Security-Issues, Vergleich mit Open-Source-Alternativen (Härtung Phase 10) |

### 07 — CI/CD (`07000_CiCd/`)

| Dokument | Inhalt |
|---|---|
| [Argo Workflows](07000_CiCd/07001_ArgoWorkflows.md) | Private CI/CD-Pipeline mit Garage-Artifact-Store |
| [Renovate](07000_CiCd/07002_Renovate.md) | Automatische Update-PRs für Helm-Chart-Versionen und Image-Tags (Sicherheits-PRs kommen von Dependabot) |
| [Release-Automatisierung](07000_CiCd/07003_ReleaseAutomation.md) | GitHub Release + Changelog bei jedem Merge auf `main` via semantic-release |
| [GitHub Release Watcher](07000_CiCd/07004_GithubReleaseWatcher.md) | Neue GitHub-Releases erkennen und per Zammad-Ticket eine E-Mail-Benachrichtigung auslösen |
| [GitLab-Mirror](07000_CiCd/07005_GitlabMirror.md) | Vollspiegelung (alle Branches + Tags) zu GitLab als Redundanz für den Fall eines GitHub-Ausfalls |
| [Workload-Images bauen](07000_CiCd/07006_BuildImages.md) | Eigene Workload-Images per GitHub Actions nach GHCR bauen (auf PRs als Probebuild) |
| [CI-Pflicht-Gate](07000_CiCd/07007_CiLint.md) | `make lint`, kubeconform (Charts, Manifeste, Bootstrap), Go-Check und gitleaks auf jedem PR |
| [Branch-Schutz `main`](07000_CiCd/07008_BranchSchutzMain.md) | Ruleset: `main` nur per Pull Request, vier CI-Jobs als Pflicht-Checks, Admin-Notausgang |
| [Tailscale-Runner-PoC](07000_CiCd/07009_TailscaleRunnerPoc.md) | Diagnose: GitHub-Runner erreicht Hub- und ENTW-ArgoCD über Tailscale |
| [Promotion-Kette](07000_CiCd/0700a_PromotionChain.md) | Versionen ENTW → TECH → PROD als PRs nach bestandenem Gesundheits-Gate (24 h ENTW, 2 h TECH), Smoke-Checks |
| [Skripte und Workflows: Referenz](07000_CiCd/0700b_SkripteUndWorkflowsReferenz.md) | alle 20 Skripte und 15 Workflows mit Aufruf, Umgebung, Meldungen und Fehlerbildern |

### 08 — Incidents (`08000_Incidents/`)

| Dokument | Inhalt |
|---|---|
| [NAS-Platte rot, homeserver unerreichbar](08000_Incidents/08001_NasDiskRedHomeserverUnreachable.md) | Vorfall vom 02.09.2026: Hypothese und Prüfschritte |
| [PROD-VM startet nicht mehr, Basis-Image ausgetauscht](08000_Incidents/08002_ProdVmBasisImageErsetzt.md) | Vorfall vom 23.09.2026: Ursache, Behebung und Lehren |
| [Pi-hole-Update legt DNS und Tunnel lahm](08000_Incidents/08003_PiholeUpdateDnsDeadlock.md) | Vorfall vom 05.10.2026: DNS-Deadlock beim Image-Pull, Notfall-Ablauf und Umstellung auf RollingUpdate |
| [Infotafel: altes Bildformat, keine neuen Bilder, Slides zu schnell übersprungen](08000_Incidents/08004_InfotafelAltesBildformatUndNasSync.md) | Vorfall vom 22.10.2026: fehlendes EDID, Tailscale-Routing zum NAS, Race Condition beim Bilder-Sync |
| [Kernel 7.0.0-42 verweigert Signale in Containern, Zammad-Datenbank startet nicht](08000_Incidents/08005_Kernel7042ApparmorSignale.md) | Vorfall vom 05.11.2026: AppArmor verweigert Signale zwischen Prozessen eines Containers, Rollback auf Kernel 7.0.0-38, Prüfbefehle |

Security-Befunde und Audit: [08100_Security](08000_Incidents/08100_Security/index.md).

### 09 — Hintergründe (`09000_Hintergruende/`)

Warum der Code so gebaut ist: Begründungen, Fallstricke und Vorfall-Regeln. Der Code selbst enthält keine Kommentare. Einstieg und Zuordnung von Dateien zu Docs: [09001_Uebersicht](09000_Hintergruende/09001_Uebersicht.md).

| Dokument | Inhalt |
|---|---|
| [Hintergründe zum Code — Übersicht](09000_Hintergruende/09001_Uebersicht.md) | Der Code in diesem Repo (Ansible, Helm-Charts, Skripte, Workflows, iOS-App) enthält keine Kommentare. |
| [Ansible: Hosts, VMs und Playbooks](09000_Hintergruende/09002_AnsibleHostsUndPlaybooks.md) | ENTW-/PROD-VM, `libvirt_host` (Bridge, dnsmasq-Snippet, Basis-Image), DNS der VMs, Worker-Playbooks, WireGuard-Notzugang |
| [ArgoCD, Bootstrap und SealedSecrets](09000_Hintergruende/09003_ArgocdUndBootstrap.md) | Bootstrap-Dateien, `ignoreDifferences`, PROD im Hub, Migrationen, Promotion-Konfiguration, Fallstricke beim Versiegeln |
| [Helm-Charts im TECH-Cluster](09000_Hintergruende/09004_HelmChartsTech.md) | Gemeinsame Muster, Zertifikate und TLS, Traefik-Metriken, alle TECH-Apps |
| [Helm-Charts im PROD-Cluster](09000_Hintergruende/09005_HelmChartsProd.md) | PROD-Kopien, Nextcloud, Immich, Wiki.js und wiki-docs-sync, Xibo, Paperless-ngx |
| [Monitoring und Alerting](09000_Hintergruende/09006_MonitoringUndAlerting.md) | Alertmanager-Routing, VMRules, Scrapes und Labels, Grafana-Ordner, Logging |
| [lldap](09000_Hintergruende/09007_Lldap.md) | Chart-Entscheidungen und Secrets |
| [carplay-api und iOS-App](09000_Hintergruende/09008_CarplayApiUndIosApp.md) | Verträge, Absicherung, Datenquellen, Transport über Tailscale |
| [pacman (Schulungsobjekt)](09000_Hintergruende/09009_PacmanSchulungsobjekt.md) | Server, Bestenliste, Trainingsmodus, Frontend-Skripte |
| [CI-Workflows, Skripte und Lint](09000_Hintergruende/0900a_CiWorkflowsUndSkripte.md) | Workflows, Promotions- und Sync-Skripte, Ruleset, Dependabot/Renovate, Lint-Konfiguration |
| [Nachprüfung nach der Repo-Aufspaltung](09000_Hintergruende/0900b_NachpruefungRepoAufspaltung.md) | Befunde, Fixes, Testmatrix, Renovate und Rulesets, offene Entscheidungen |
| [capulus-operator](09000_Hintergruende/0900c_CapulusOperator.md) | Entscheidungen, Backup-Controller, Alerts, Chart und CI |
| [MDM](09000_Hintergruende/0900d_Mdm.md) | Cloudflare und Geräte-Authentifizierung, SCEP-Image, Datenbank, NanoMDM-/NanoDEP-Fallstricke, n8n-Workflows |
| [Mail-Router](09000_Hintergruende/0900e_MailRouter.md) | Verteilung des Posteingangs per n8n, Absender-, Token- und Ort-Prüfung, Regelreihenfolge, Rückweg |

### 0a — Planung (`0a000_Planung/`)

Pläne und Analysen. Jedes Doc trägt in seiner Statuszeile, wie weit es umgesetzt ist.

| Dokument | Inhalt |
|---|---|
| [Authelia-SSO](0a000_Planung/0a001_AutheliaSso.md) | Ursprünglicher SSO-Plan mit Authelia, wieder abgelöst |
| [Öffentliches Teilen ohne Gast-Accounts](0a000_Planung/0a002_OeffentlichesTeilenOhneAuthelia.md) | Immich/Nextcloud: Teilen von Inhalten ohne Gast-Accounts |
| [Vereinsheim WoL + Router-VPN](0a000_Planung/0a003_VereinsheimWolRouterVpn.md) | Wake-on-LAN am Standort Vereinsheim, Router-VPN als Fallback |
| [GitLab + Proxmox — Prüfung](0a000_Planung/0a004_GitlabHostingProxmoxPruefung.md) | Analyse: GitLab self-hosted und Proxmox als Hypervisor |
| [Zammad-Kalender → Nextcloud](0a000_Planung/0a005_ZammadKalenderN8nNextcloudIosSync.md) | Kalendereinladung aus Zammad über n8n nach Nextcloud und iOS |
| [GitHub-Repos versionieren](0a000_Planung/0a006_GithubReposVersionierung.md) | Versionierung für alle GitHub-Repos |
| [Einsatz-Alarm per E-Mail](0a000_Planung/0a007_AlamosEinsatzEmailBenachrichtigung.md) | E-Mail mit den wichtigsten Einsatzdaten |
| [Multi-Cluster ENTW/PROD/TECH](0a000_Planung/0a008_MultiClusterEntwProdTech.md) | Architektur und Umsetzungsplan der Drei-Cluster-Umstellung, Phasen und offene Punkte |
| [Standby-Cluster (HA-Paar) — automatische Ausfallübernahme und Token-Management](0a000_Planung/0a009_StandbyClusterHaPaar.md) | Architektur- und Rollout-Plan für einen zweiten, externen k3s-Cluster (Standby), der bei einem Ausfall des Hauptstandorts automatisch Vaultwarden, n8n, ntfy und Gotify samt Cloudflare-Tunnel und Tailscale übernimmt —. |
| [Zwei Control-Planes im TECH-Cluster](0a000_Planung/0a00a_ControlplaneHaZweiServer.md) | Umstellung auf embedded etcd mit ControlPlane-0 und -1, ControlPlane-2 vorbereitet, Namensschema, Runbooks |
| [Zammad-Chart 20 und neues Postgres](0a000_Planung/0a00b_ZammadChart20PostgresMigration.md) | Upgrade 16.4 → 20.0.2, Dump/Restore von Bitnami-PG 17 nach PG 18, Auto-Sync-Pause, Rollback |
| [Ideas to Deploy at a Later Point](0a000_Planung/0a00c_IdeasToDeploy.md) | Ideensammlung für spätere Apps und Vorhaben. |
| [Node homeserver in controlplane-0 umbenennen](0a000_Planung/0a00d_ControlplaneNodeUmbenennen.md) | Runbook mit Sicherung und Rückweg, ausgeführt am 2026-12-26. |
| [Secrets-Rotationsrunde](0a000_Planung/0a00e_SecretsRotationsrunde.md) | Plan, alle Secrets einmal zu rotieren und mit Ablaufdatum ins Token-Register einzutragen. |

### 0b — Projekt (`0b000_Projekt/`)

| Dokument | Inhalt |
|---|---|
| [Doc-Template — wie ein neues Dokument aufgebaut wird](0b000_Projekt/0b001_TEMPLATE.md) | Diese Seite ist selbst kein Doc, sondern die Vorlage für neue Dateien unter `docs/`. |
| [Installation](0b000_Projekt/0b002_Installation.md) | Diese Seite beschreibt, wie der Stack aus capulus-ansible und capulus-core von null aufgebaut wird. Die Voraussetzungen und der Host-Teil stehen ausführlich in der Doku von capulus-ansible. |
| [Konfiguration](0b000_Projekt/0b003_Konfiguration.md) | Wo was konfiguriert wird, aufgeteilt nach Repo. Die Hostkonfiguration (Inventory, Variablen, Rollen) liegt in capulus-ansible, die Cluster-Konfiguration hier. |
| [Nutzung](0b000_Projekt/0b004_Nutzung.md) | Typische Abläufe im Betrieb. Befehle für Hosts (Playbooks, `make …`) laufen im Verzeichnis von capulus-ansible. |
| [Releases](0b000_Projekt/0b005_Releases.md) | Releases entstehen automatisch aus den Commit-Nachrichten. Der Prozess ist in allen Repos von pkr-lab gleich und läuft über die wiederverwendbaren Workflows im Repo pkr-lab/.github, beschrieben unter github-workflows. |
| [Wiki-Sync (wiki-docs-sync)](0b000_Projekt/0b006_WikiSync.md) | Der Wiki-Sync spiegelt dieses Docs-Repo (`pkr-lab/docs`) nach Wiki.js im PROD-Cluster. Er läuft als CronJob alle 15 Minuten. Der Code liegt im Repo capulus-wiki-sync, das Helm-Chart in capulus-core. |

### Host-Provisionierung (`../capulus-ansible/`)

Rollen, Playbooks und Betriebssystem-Docs liegen im Projekt [capulus-ansible](../capulus-ansible/index.md).

| Dokument | Inhalt |
|---|---|
| [Cluster Power Manager](../capulus-ansible/00000_Hardware/00100_Energie/00101_ClusterPowerManager/index.md) | worker-0/worker-1 per Wake-on-LAN je nach Homeserver-Last automatisch dazu- und wieder abschalten |
| [Nightly Worker Update](../capulus-ansible/00000_Hardware/00100_Energie/00103_NightlyWorkerUpdate/index.md) | worker-0/worker-1 nachts um 01:00 Uhr per Wake-on-LAN wecken, apt-Update fahren (max. 20 Min.), wieder herunterfahren |
| [Infotafel-Kiosk](../capulus-ansible/00000_Hardware/00200_Kiosks/00201_InfotafelKiosk/index.md) | Raspberry-Pi-3-B+-Kiosk der Infotafel: Startablauf, Mauszeiger, lokaler Bilder-Cache |
| [Vereinsheim-Alarmmonitor](../capulus-ansible/00000_Hardware/00200_Kiosks/00202_VereinsheimAlarmmonitor/index.md) | Banana-Pi-Kiosk fürs Vereinsheim, Alarmstatus-Anzeige + Heartbeat-Monitoring |
| [Hardware-Monitoring](../capulus-ansible/00000_Hardware/00300_Server/00302_HardwareMonitoring/index.md) | Grafana-Ordner "Hardware": Waben-Übersicht aller Server/VMs/NAS, Server-Detail (CPU, RAM, Netzwerk, Disk, Temp), Füllstand + S.M.A.R.T. |
| [Drucker (CUPS)](../capulus-ansible/00000_Hardware/00300_Server/00305_Printer/index.md) | Samsung Xpress M2026 per USB am Homeserver, Freigabe im Heimnetz + Tailnet via IPP/AirPrint |
| [Semaphore-UI](../capulus-ansible/02000_Tech/02100_Cluster/02103_Semaphore/index.md) | Web-UI zum Ausführen von Playbooks |
| [CrowdSec](../capulus-ansible/02000_Tech/02200_Sicherheit/02201_Crowdsec/index.md) | Brute-Force-Schutz für SSH und Traefik, Firewall-Bouncer, Whitelist für LAN/Tailnet |
| [Secrets-Encryption + Audit-Log](../capulus-ansible/02000_Tech/02200_Sicherheit/02204_SecretsEncryptionAuditLog/index.md) | k3s Secrets-at-Rest-Verschlüsselung + API-Audit-Log (Härtung Phase 4) |
| [Ubuntu-Server-Installation](../capulus-ansible/04000_Betriebssystem/04001_UbuntuServerInstall.md) | ISO, USB-Stick, Installer, erster Boot |
| [Architektur-Überblick](../capulus-ansible/04000_Betriebssystem/04002_Overview.md) | Drei Cluster, Schichten, Traffic-Flows, App-Matrix, Ansible-Rollen |
| [Voraussetzungen](../capulus-ansible/04000_Betriebssystem/04003_Prerequisites.md) | Was vor dem Ansible-Run nötig ist |
| [Installationsleitfaden](../capulus-ansible/04000_Betriebssystem/04004_Installation.md) | Vollständiger Step-by-Step-Walkthrough |
| [Troubleshooting](../capulus-ansible/04000_Betriebssystem/04005_Troubleshooting.md) | Diagnose-Playbook für häufige Probleme |
| [Ansible: Rollen](../capulus-ansible/09000_Hintergruende/09001_AnsibleRollen.md) | Kiosk-Geräte, Energie-Rollen, Watchdogs, vmagent, `journal_upload`, Semaphore-Rollen |

---

<p align="center">
  MIT — siehe <a href="https://github.com/pkr-lab/capulus-core/blob/main/LICENSE">LICENSE</a>
  &nbsp;·&nbsp;
  Made with ☕ &amp; GitOps
</p>


## Fehlersuche

Einstieg bei Störungen: **[Zentrale Fehlersuche](00000_Hardware/00004_TroubleshootingZentral.md)**. Jede App und jede Komponente hat in ihrer Doku einen Abschnitt „Fehlersuche“ (Meldungen, Ursachen, Lösungen). Skripte und Workflows: [Referenz](07000_CiCd/0700b_SkripteUndWorkflowsReferenz.md).
