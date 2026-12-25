# Zentrale Fehlersuche — von Symptom zur richtigen Anleitung

Einstiegsseite für Störungen im gesamten Capulus-Umfeld: Cluster, Apps, Hosts, CI/CD, iOS-App, Werkzeuge und Website. Sie führt vom Symptom über eine feste Reihenfolge zur passenden Detailseite. Jede Detailseite hat einen eigenen Abschnitt „Fehlersuche“ (je nach Seite auch „Troubleshooting“ oder „Fehlerbehebung“) mit Meldungen, Ursachen und Lösungen.

---

## Die ersten fünf Minuten

Vor dem Suchen in einzelnen Docs lohnt dieser Ablauf. Er grenzt die Ebene ein, auf der der Fehler liegt (von außen nach innen).

| Schritt | Frage | Befehl oder Ort |
|---|---|---|
| 1 | Läuft der Cluster, und sind die Nodes bereit? | `kubectl get nodes` (Zugriff je Cluster: [04002_Overview](../../capulus-ansible/04000_Betriebssystem/04002_Overview.md#kubectl-zugriff-je-cluster)), [k3s: Fehlersuche](../04000_Plattform/04001_K3s.md#fehlersuche) |
| 2 | Ist ArgoCD grün? Welche App ist rot? | `cubi argocd` ([cubi: ArgoCD](../../../cubi/01000_Nutzung/01002_Argocd.md)) oder `kubectl -n argocd get applications` |
| 3 | Läuft der Pod? | `cubi kubernetes` ([cubi: Kubernetes](../../../cubi/01000_Nutzung/01008_Kubernetes.md)), `kubectl -n <ns> get pods`, `describe`, `logs` |
| 4 | Ist der Name auflösbar und der Port erreichbar? | `dig +short <host>`, `curl -vk https://<host>/`, [DNS](../05000_Netzwerk/05001_DnsArchitecture.md#fehlersuche), [Ports](../05000_Netzwerk/05005_PortUebersicht.md#fehlersuche) |
| 5 | Stimmen Zertifikat und Secrets? | [Internes TLS](../06000_Sicherheit/06004_InternalTls.md#fehlersuche), [Sealed Secrets](../04000_Plattform/04006_SealedSecrets.md#fehlersuche) |
| 6 | Hat sich vor kurzem etwas geändert? | letzte Merges und Promotions: `cubi github` ([GitHub](../../../cubi/01000_Nutzung/01006_Github.md)), [Promotion-Kette](../07000_CiCd/0700a_PromotionChain.md#fehlersuche) |
| 7 | Hilft ein Blick in Logs und Alarme? | VictoriaLogs und Grafana ([Logging](../02000_Tech/02400_Monitoring/02402_Logging/index.md#fehlerbehebung)), ntfy-Alarme ([ntfy](../02000_Tech/02300_Benachrichtigung/02301_Ntfy/index.md)) |

Nützliche Dauerbefehle (im Cluster mit dem Problem):

```bash
kubectl get pods -A | grep -v -e Running -e Completed          # alles, was nicht läuft
kubectl get events -A --sort-by=.lastTimestamp | tail -30       # letzte Ereignisse
kubectl -n <ns> describe pod <pod>                              # Events unten lesen
kubectl -n <ns> logs <pod> --previous --tail=100                # Log des vorherigen Starts
kubectl -n argocd get applications.argoproj.io | grep -v 'Synced.*Healthy'
```

---

## Symptom → Anleitung

### Cluster, GitOps und Netzwerk

| Symptom | Mögliche Ursache | Weiter |
|---|---|---|
| `kubectl` verbindet nicht | k3s aus, falscher Kontext, kubeconfig | [k3s](../04000_Plattform/04001_K3s.md#fehlersuche) |
| Worker `NotReady` oder fehlt | Worker ist aus (nachts gewollt), Netz, `k3s-agent` | [k3s](../04000_Plattform/04001_K3s.md#fehlersuche), [Cluster Power Manager](../../capulus-ansible/00000_Hardware/00100_Energie/00101_ClusterPowerManager/index.md#fehlerbehebung), [Nightly Update](../../capulus-ansible/00000_Hardware/00100_Energie/00103_NightlyWorkerUpdate/index.md#fehlerbehebung) |
| Neue App erscheint nicht in ArgoCD | Ordner, ApplicationSet, AppProject | [ArgoCD](../04000_Plattform/04002_Argocd.md#fehlersuche), [AppProjects](../04000_Plattform/04003_ArgocdProjects.md#fehlersuche) |
| App `OutOfSync`, `Degraded`, `Unknown` | Manifeste, Controller-Änderungen, Pod-Fehler | [ArgoCD](../04000_Plattform/04002_Argocd.md#fehlersuche), [cubi: ArgoCD](../../../cubi/01000_Nutzung/01002_Argocd.md#debugging-und-fehlersuche) |
| Änderung wird zurückgesetzt | Self-Heal, ApplicationSet, übergeordnete App | [cubi: Features](../../../cubi/01000_Nutzung/01001_ArgocdFeatures.md#debugging-und-fehlersuche) |
| PROD-Apps fehlen oder Cluster `prod` nicht erreichbar | Cluster-Registrierung im Hub | [PROD im TECH-Hub](../04000_Plattform/0400a_BootstrapProd.md#fehlersuche) |
| App-Umzug nach PROD hakt | Kopier-Job, Daten, DNS | [App-Umzug](../04000_Plattform/04009_BootstrapProdMigrations.md#fehlersuche) |
| ENTW-App oder ENTW-ArgoCD | eigene Instanz, Branch `entw` | [ENTW-ArgoCD](../03000_Entw/03001_EntwArgocd.md#troubleshooting) |
| Pod `Pending` oder PVC `Pending` | Ressourcen, StorageClass, NAS | [k3s](../04000_Plattform/04001_K3s.md#fehlersuche), [NAS-Speicher](00001_NasStorage.md#fehlerbehebung) |
| HPA zeigt `<unknown>` oder skaliert nicht | Metrics-Server, Requests | [HPA](../04000_Plattform/04004_HpaAutoscaling.md#fehlersuche) |
| `SealedSecret` wird nicht entschlüsselt, Pod `CreateContainerConfigError` | falscher Cluster oder Name, Schlüssel fehlt | [Sealed Secrets](../04000_Plattform/04006_SealedSecrets.md#fehlersuche) |
| Host nicht auflösbar (`*.homeserver`) | DNS-Weg, dnsmasq, Tailscale-Split-DNS | [DNS](../05000_Netzwerk/05001_DnsArchitecture.md#fehlersuche), [Tailscale](../05000_Netzwerk/05002_Tailscale.md#troubleshooting) |
| Pods lösen `*.homeserver` nicht auf | CoreDNS-Erweiterung | [CoreDNS](../02000_Tech/02b00_Netzdienste/02b02_CorednsCustom/index.md#fehlersuche) |
| Zertifikatswarnung im Browser | Root-CA nicht installiert, Host nicht in SAN, Zertifikat abgelaufen | [Internes TLS](../06000_Sicherheit/06004_InternalTls.md#fehlersuche), [Traefik](../04000_Plattform/04007_TraefikConfig.md#fehlersuche) |
| `404 page not found` oder Redirect-Schleife | Ingress, Traefik-Konfiguration | [Traefik](../04000_Plattform/04007_TraefikConfig.md#fehlersuche) |
| `192.168.178.200` antwortet nicht | MetalLB | [MetalLB](../04000_Plattform/04005_Metallb.md#fehlersuche) |
| Dienst von außen (Internet) nicht erreichbar | Cloudflare Tunnel | [Tunnel](../05000_Netzwerk/05008_CloudflareTunnel.md#troubleshooting), [Deploy](../05000_Netzwerk/05009_CloudflareDeploy.md#troubleshooting) |
| Pod erreicht anderen Namespace nicht (Timeout) | NetworkPolicy | [Network Policies](../06000_Sicherheit/06003_NetworkPolicies.md#fehlersuche) |
| VPN, Subnet-Routen, Tailscale-Login | Auth-Key, ACL, Dienst | [Tailscale](../05000_Netzwerk/05002_Tailscale.md#troubleshooting), [WireGuard-Backup](../05000_Netzwerk/05003_WireguardBackup.md#troubleshooting) |
| Ports, wer lauscht wo | Port-Übersicht | [Ports](../05000_Netzwerk/05005_PortUebersicht.md#fehlersuche) |
| Werbung blockiert oder DNS-Probleme durch Pi-hole | Blocklisten, Update | [Pi-hole](../02000_Tech/02b00_Netzdienste/02b01_Pihole/index.md#5-troubleshooting), [Incident 50020](../08000_Incidents/08003_PiholeUpdateDnsDeadlock.md) |

### Alarme, Monitoring und Logs

| Symptom | Mögliche Ursache | Weiter |
|---|---|---|
| Alarm kommt nicht aufs Telefon | Alertmanager-Route, ntfy-bridge, ntfy-Token, iOS-App | [ntfy-bridge](../02000_Tech/02300_Benachrichtigung/02302_NtfyBridge/index.md#fehlersuche), [ntfy](../02000_Tech/02300_Benachrichtigung/02301_Ntfy/index.md#troubleshooting) |
| Kein Anruf bei schweren Ausfällen | alert-caller, SIP | [Telefon-Alarm](../02000_Tech/02300_Benachrichtigung/02303_TelefonAlarm/index.md#fehlersuche) |
| Keine Alarme zu ArgoCD oder Backups | Regeln, Routing | [GitOps- und Backup-Alerts](00003_GitopsUndBackupAlerts.md#fehlersuche) |
| Metriken oder Dashboards leer | VictoriaMetrics, Scrapes | [Monitoring](../02000_Tech/02400_Monitoring/02401_Monitoring/index.md#fehlersuche), [Monitoring: Hintergründe](../09000_Hintergruende/09006_MonitoringUndAlerting.md), [Hardware-Monitoring](../../capulus-ansible/00000_Hardware/00300_Server/00302_HardwareMonitoring/index.md#bekannte-einschränkungen--fehlersuche) |
| Logs fehlen in Grafana | `journal_upload`, Collector | [Logging](../02000_Tech/02400_Monitoring/02402_Logging/index.md#fehlerbehebung), [Rolle journal_upload](../../capulus-ansible/02000_Tech/02400_Monitoring/02403_JournalUpload/index.md) |
| Status-Page oder Uptime-Kuma-Monitore falsch | Monitore, Slug, CORS | [Uptime Kuma](../02000_Tech/02400_Monitoring/02403_UptimeKuma/index.md#fehlersuche) |
| NAS-Platte rot, Homeserver nicht erreichbar | RAID, NFS | [NAS-Speicher](00001_NasStorage.md#fehlerbehebung), [Incident 50000](../08000_Incidents/08001_NasDiskRedHomeserverUnreachable.md) |
| Backup fehlt oder zu alt | CronJob, restic, NAS | [NAS-Backup](00002_NasBackup.md#fehlerbehebung), [GitOps- und Backup-Alerts](00003_GitopsUndBackupAlerts.md#fehlersuche) |

### CI/CD, Releases und Secrets

| Symptom | Mögliche Ursache | Weiter |
|---|---|---|
| CI rot (lint, kubeconform, go, token register, gitleaks) | Code, Schema, Register | [CI-Lint](../07000_CiCd/07007_CiLint.md#fehlersuche), [Skripte und Workflows](../07000_CiCd/0700b_SkripteUndWorkflowsReferenz.md) |
| Push auf `main` abgelehnt, PR nicht mergebar | Branch-Schutz | [Branch-Schutz](../07000_CiCd/07008_BranchSchutzMain.md#fehlersuche) |
| Kein PR aus ENTW | Promotion, CI auf `entw`, Konflikt | [ENTW-Promotion](../03000_Entw/03003_EntwPromotion.md#fehlersuche) |
| Versionen wandern nicht von ENTW nach TECH und PROD | Gate, ArgoCD-Token, Tailnet | [Promotion-Kette](../07000_CiCd/0700a_PromotionChain.md#fehlersuche), [Tailscale-Runner](../07000_CiCd/07009_TailscaleRunnerPoc.md#troubleshooting) |
| Image wird nicht gebaut oder nicht ausgerollt | Pfadfilter, Registry, Bump-PR | [Images bauen](../07000_CiCd/07006_BuildImages.md#fehlersuche) |
| Kein Release, Changelog fehlt | Commit-Format, Rechte | [Release-Automatisierung](../07000_CiCd/07003_ReleaseAutomation.md#troubleshooting), [github-workflows](../../../github-workflows/index.md) |
| Renovate-PRs fehlen | Zeitplan, Token | [Renovate](../07000_CiCd/07002_Renovate.md#troubleshooting) |
| GitLab-Spiegel veraltet | Mirror-Token | [GitLab-Mirror](../07000_CiCd/07005_GitlabMirror.md#troubleshooting) |
| Neue Version eines Fremdprojekts wird nicht gemeldet | Release-Watcher | [GitHub Release Watcher](../07000_CiCd/07004_GithubReleaseWatcher.md#troubleshooting) |
| Argo-Workflow-Lauf scheitert | Artefaktspeicher, Rechte | [Argo Workflows](../07000_CiCd/07001_ArgoWorkflows.md#4-troubleshooting), [Garage](../02000_Tech/02900_Admin/02904_Garage/index.md#fehlersuche) |
| Security-Issue oder CodeQL-Befund | Alerts | [CodeQL und Dependabot](../06000_Sicherheit/06007_CodeqlDependabot.md#troubleshooting) |
| Token läuft ab, Rotation | Token-Register | [Secrets-Rotation](../06000_Sicherheit/06005_SecretsRotation.md#fehlersuche), [cubi: Tokens](../../../cubi/01000_Nutzung/0100d_Tokens.md#debugging-und-fehlersuche) |
| Docs im Wiki nicht aktuell | wiki-docs-sync | [wiki-sync](../0b000_Projekt/0b006_WikiSync.md#fehlersuche) |

### Apps und Dienste

| App | Detailseite (Fehlersuche) |
|---|---|
| Zammad | [0201d_Zammad](../02000_Tech/02500_Support/02501_Zammad/index.md#troubleshooting) |
| Alarmmonitor-Kiosks (ALAMOS) | [02001_AlamosApager](../02000_Tech/02200_Alarmierung/02201_AlamosApager/index.md#fehlerbehebung), [Vereinsheim-Alarmmonitor](../../capulus-ansible/00000_Hardware/00200_Kiosks/00202_VereinsheimAlarmmonitor/index.md#fehlerbehebung), [Windows-PC](00006_VereinsheimWindowsPcSteuerung.md#fehlersuche) |
| Infotafel-Kiosk | [Infotafel](../../capulus-ansible/00000_Hardware/00200_Kiosks/00201_InfotafelKiosk/index.md#fehlerbehebung) |
| Wiki.js | [01005_Wikijs](../01000_Prod/01200_Information/01201_Wikijs/index.md#troubleshooting) |
| MediaMTX | [02010_Mediamtx](../02000_Tech/02600_Kommunikation/02603_Mediamtx/index.md#troubleshooting) |
| Paperless-ngx | [01003_PaperlessNgx](../01000_Prod/01100_Dateien/01103_PaperlessNgx/index.md#fehlersuche) |
| n8n | [02012_N8n](../02000_Tech/02700_Automatisierung/02701_N8n/index.md#fehlerbehebung) |
| Uptime Kuma | [0201b_UptimeKuma](../02000_Tech/02400_Monitoring/02403_UptimeKuma/index.md#fehlersuche) |
| Monitoring (VictoriaMetrics, Grafana, Alertmanager) | [02011_Monitoring](../02000_Tech/02400_Monitoring/02401_Monitoring/index.md#fehlersuche) |
| Rhein-Dashboard | [02018_RheinDashboard](../02000_Tech/02400_Monitoring/02404_RheinDashboard/index.md#fehlerbehebung) |
| Vaultwarden | [0201c_Vaultwarden](../02000_Tech/02900_Admin/02903_Vaultwarden/index.md#9-troubleshooting) |
| Nextcloud | [01002_Nextcloud](../01000_Prod/01100_Dateien/01101_Nextcloud/index.md#troubleshooting) |
| Immich | [01001_Immich](../01000_Prod/01100_Dateien/01102_Immich/index.md#troubleshooting) |
| carplay-api | [02004_CarplayApi](../02000_Tech/02800_Geraete/02802_CarplayApi/index.md#fehlerbehebung), [Komponente](../02000_Tech/02800_Geraete/02802_CarplayApi/00001_Komponente.md#fehlersuche) |
| Xibo Signage | [01006_Xibosignage](../01000_Prod/01200_Information/01202_Xibosignage/index.md#fehlerbehebung) |
| pacman | [02017_Pacman](../02000_Tech/02a00_Entfernt/02a01_Pacman/index.md#fehlersuche), [Komponente](../02000_Tech/02a00_Entfernt/02a01_Pacman/00001_Komponente.md#fehlersuche) |
| Ollama | [02016_Ollama](../02000_Tech/02700_Automatisierung/02702_Ollama/index.md#troubleshooting) |
| ALAMOS-Einsatz nach Zammad | [02002_AlamosEinsatzZammad](../02000_Tech/02200_Alarmierung/02202_AlamosEinsatzZammad/index.md#fehlerbehebung) |
| alamos-relay | [02003_AlamosRelay](../02000_Tech/02200_Alarmierung/02203_AlamosRelay/index.md#fehlerbehebung) |
| Logging | [0200e_Logging](../02000_Tech/02400_Monitoring/02402_Logging/index.md#fehlerbehebung) |
| isc-news-bot | [0200b_IscNewsBot](../02000_Tech/02100_Isc/02104_IscNewsBot/index.md#troubleshooting) |
| isc-rechnungs-bot | [0200c_IscRechnungsBot](../02000_Tech/02100_Isc/02105_IscRechnungsBot/index.md#troubleshooting) |
| Instagram-Post per Mail | [02007_InstagramPostPerMail](../02000_Tech/02600_Kommunikation/02602_InstagramPostPerMail/index.md#fehlerbehebung) |
| ISC-Abzeichen-Bot | [02008_IscAbzeichenBot](../02000_Tech/02100_Isc/02101_IscAbzeichenBot/index.md#troubleshooting) |
| ISC-Anwesenheit-Bot | [02009_IscAnwesenheitBot](../02000_Tech/02100_Isc/02102_IscAnwesenheitBot/index.md#troubleshooting) |
| Headlamp | [02006_Headlamp](../02000_Tech/02900_Admin/02901_Headlamp/index.md#fehlersuche) |
| kubeseal-webgui | [0200d_KubesealWebgui](../02000_Tech/02900_Admin/02902_KubesealWebgui/index.md#fehlersuche) |
| Garage | [02005_Garage](../02000_Tech/02900_Admin/02904_Garage/index.md#fehlersuche) |
| ntfy | [02014_Ntfy](../02000_Tech/02300_Benachrichtigung/02301_Ntfy/index.md#troubleshooting) |
| ntfy-bridge | [02015_NtfyBridge](../02000_Tech/02300_Benachrichtigung/02302_NtfyBridge/index.md#fehlersuche) |
| lldap | [02906_Lldap](../02000_Tech/02900_Admin/02906_Lldap/index.md#troubleshooting) |
| Beispiel-Apps (demo-app, whoami) | [04008_BeispielApps](../04000_Plattform/04008_BeispielApps.md#fehlersuche) |

### Hosts und Provisionierung (capulus-ansible)

| Symptom | Weiter |
|---|---|
| Playbook scheitert, Erstinstallation | [Troubleshooting](../../capulus-ansible/04000_Betriebssystem/04005_Troubleshooting.md), [Rollen: Fehlersuche](../../capulus-ansible/0b000_Projekt/0b001_Rollen.md#fehlersuche-je-rolle) |
| Semaphore läuft nicht | [Semaphore](../../capulus-ansible/02000_Tech/02100_Cluster/02103_Semaphore/index.md#troubleshooting) |
| Brute-Force-Schutz, CrowdSec | [CrowdSec](../../capulus-ansible/02000_Tech/02200_Sicherheit/02201_Crowdsec/index.md#troubleshooting) |
| Drucker (CUPS) | [Drucker](../../capulus-ansible/00000_Hardware/00300_Server/00305_Printer/index.md#fehlerbehebung) |
| Secrets-at-Rest und Audit-Log | [Secrets-Encryption](../../capulus-ansible/02000_Tech/02200_Sicherheit/02204_SecretsEncryptionAuditLog/index.md#fehlersuche) |
| Kiosk-Geräte (Banana Pi, Xibo, ALAMOS) | [Rollen](../../capulus-ansible/0b000_Projekt/0b001_Rollen.md#fehlersuche-je-rolle), [Vereinsheim-Alarmmonitor](../../capulus-ansible/00000_Hardware/00200_Kiosks/00202_VereinsheimAlarmmonitor/index.md#fehlerbehebung) |

### Weitere Projekte

| Projekt | Detailseite |
|---|---|
| [cubi](../../../cubi/index.md) | [Debugging und Fehlersuche](../../../cubi/02000_Entwicklung/02001_Debugging.md) |
| [capulus-ios](../../capulus-ios/index.md) | [Debugging und Fehlersuche](../../capulus-ios/02000_Entwicklung/02001_Debugging.md) |
| [EDV-Kretzer (Website)](../../../EDV-Kretzer/index.md) | [Debugging und Fehlersuche](../../../EDV-Kretzer/02000_Entwicklung/02001_Debugging.md) |
| [ui-terminal-config](../../../ui-terminal-config/index.md) | [Debugging und Fehlersuche](../../../ui-terminal-config/02000_Entwicklung/02001_Debugging.md) |
| [DocFlowEngine](../../../DocFlowEngine/index.md) | [Debugging und Fehlersuche](../../../DocFlowEngine/02000_Entwicklung/02002_Debugging.md) |
| [PowerShell-Skripte](../../../PowerShell/index.md) | [Debugging und Fehlersuche](../../../PowerShell/02000_Entwicklung/02001_Debugging.md), [git-pull-push](../../../PowerShell/01000_Nutzung/01002_BashGitPullPush.md#debugging-und-fehlersuche) |
| [github-workflows](../../../github-workflows/index.md) | [Nutzung](../../../github-workflows/01000_Nutzung/01001_Nutzung.md) |

---

## Vorgehen bei Vorfällen

1. **Eingrenzen**: Welche Ebene? (Netz, DNS, Ingress, Pod, Daten, Secret, Abhängigkeit). Von außen nach innen prüfen.
2. **Nichts zerstören**: erst lesen (`get`, `describe`, `logs`), dann ändern. Bei GitOps-Apps Änderungen über Git machen, weil Self-Heal manuelle Änderungen zurücksetzt. Für Tests Auto-Sync kontrolliert abschalten ([cubi: Auto-Sync](../../../cubi/01000_Nutzung/01001_ArgocdFeatures.md)).
3. **Dokumentieren**: bei größeren Vorfällen einen Bericht nach Typ C ([TEMPLATE](../0b000_Projekt/0b001_TEMPLATE.md)) unter [5-incidents](../08000_Incidents/08001_NasDiskRedHomeserverUnreachable.md) bzw. für Sicherheitsvorfälle unter `08100_Security/` anlegen.
4. **Regel ableiten**: Erkenntnisse gehören als Begründung in die Hintergründe ([09001_Uebersicht](../09000_Hintergruende/09001_Uebersicht.md)).

Beispiele für ausgewertete Vorfälle: [Incident 12.08.2026](../06000_Sicherheit/06001_Incident20260812.md), [NAS-Platte rot](../08000_Incidents/08001_NasDiskRedHomeserverUnreachable.md), [PROD-VM-Basis-Image ersetzt](../08000_Incidents/08002_ProdVmBasisImageErsetzt.md), [Pi-hole-Update und DNS-Deadlock](../08000_Incidents/08003_PiholeUpdateDnsDeadlock.md).
