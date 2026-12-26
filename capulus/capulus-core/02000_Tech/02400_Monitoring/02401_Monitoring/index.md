# Monitoring — VictoriaMetrics, Grafana und Alertmanager

Der Monitoring-Stack sammelt Metriken aller drei Cluster, des NAS und der Kiosk-Geräte, wertet Regeln aus, zeigt sie in Grafana und schickt Alarme an ntfy und das Telefon. Die Begründungen zu Routing, Regeln und Scrapes stehen in [09006_MonitoringUndAlerting](../../../09000_Hintergruende/09006_MonitoringUndAlerting.md), die Logs in [Logging](../02402_Logging/index.md), die Hardware-Dashboards in [Hardware-Monitoring](../../../../capulus-ansible/00000_Hardware/00300_Server/00302_HardwareMonitoring/index.md). Diese Seite beschreibt Betrieb und Fehlersuche.

> **Cluster:** TECH · Ordner `argocd/apps/tech/monitoring/` · Namespace `monitoring` · Grafana `https://grafana.tech.homeserver` (öffentlich über den Tunnel `grafana-tech.pkr-lab.de`). `kubectl`-Befehle in diesem Doc gelten für den TECH-Cluster ([Zugriff je Cluster](../../../../capulus-ansible/04000_Betriebssystem/04002_Overview.md#kubectl-zugriff-je-cluster)).

---

## Architektur

```mermaid
flowchart LR
    subgraph Quellen
        nodes[node-exporter, kube-state-metrics, cAdvisor]
        static[VMStaticScrape: prod-vm, entw-vm, NAS, Infotafel, smartctl]
        push[vmagent auf Banana Pi: remote-write]
        traefik[Traefik-Metriken]
    end
    nodes --> agent[vmagent]
    static --> agent
    traefik --> agent
    push -->|vm-write, Basic-Auth| vm[(VMSingle, 15 Tage, 10 GiB)]
    agent --> vm
    vm --> alert[vmalert: VMRules]
    alert --> am[Alertmanager]
    am -->|critical| bridge[ntfy-bridge] --> ntfy[ntfy]
    am -->|page=true, Watchdog| caller[alert-caller: Telefon]
    am -->|BananaPiAlarmmonitorDown| n8n[n8n: Zammad-Ticket]
    vm --> grafana[Grafana, Dashboards]
```

| Teil | Wert |
|---|---|
| Chart | Wrapper um `victoria-metrics-k8s-stack` (Version `*`, nicht fest gepinnt) von `victoriametrics.github.io/helm-charts` |
| VMSingle | Aufbewahrung `15d`, ein Replika, PVC 10 GiB `local-path`, auf dem Node `homeserver` |
| Grafana | PVC 2 GiB `local-path`, Plugins `victoriametrics-metrics-datasource`, `yesoreyeram-infinity-datasource`, `victoriametrics-logs-datasource`, `grafana-polystat-panel`, Admin aus dem Secret `grafana-admin`, Sidecar liest Dashboards und Datenquellen aus ConfigMaps (Namespace `monitoring`) |
| Alertmanager | ein Replika, Routen siehe [09006_MonitoringUndAlerting](../../../09000_Hintergruende/09006_MonitoringUndAlerting.md#alertmanager-routing) |
| Dashboards | Ordner Hardware (Mainboard, Übersicht, Server-Detail, Speicher & Laufwerke), OG Andernach mit Rhein-Pegel und NINA-Warnlage |
| Schreibzugang | Ingress `vm-write` mit Basic-Auth `vm-writer` (`writeAuth.enabled`, derzeit `false`), für `vmagent` der Pis, siehe [vmagent](../../../../capulus-ansible/02000_Tech/02400_Monitoring/02402_Vmagent/index.md) |
| Secrets | `grafana-admin`, `alert-caller-token`, `n8n-webhook-token`, `vm-write-auth` (SealedSecrets) |

### Regeln (VMRules)

| Datei | Alarme |
|---|---|
| `vmrule-app-availability.yaml` | `DeploymentUnavailable`, `StatefulSetUnavailable` (5 Minuten) |
| `vmrule-argocd.yaml` | `ArgoAppDegraded`, `ArgoAppOutOfSync`, `ArgoAppProgressing`, `ArgoSyncOperationStuck`, `ArgoMetricsMissing` ([00003_GitopsUndBackupAlerts](../../../00000_Hardware/00003_GitopsUndBackupAlerts.md)) |
| `vmrule-cronjobs.yaml` | `BackupJobStale`, `CronJobStale` |
| `vmrule-resources.yaml` | `HostHighCPULoad` (80 %), `HostHighMemoryUsage` (70 %), `HostHighDiskUsage`, je zwei Minuten, `warning` |
| `vmrule-temperature.yaml` | `HostHighTemperature` (95 °C, drei Minuten, `critical`) |
| `vmrule-host-services.yaml` | `JournalUploadFailed` (`systemd-journal-upload` seit 15 Minuten `failed`) |
| `vmrule-banana-pi.yaml`, `vmrule-controlplane-1.yaml`, `vmrule-worker-1.yaml` | `BananaPiAlarmmonitorDown`, `ControlPlane1Down` (und `ControlPlane1MemoryRequestsHigh`), `worker-1Down` |
| `vmrule-etcd.yaml` | etcd-Alarme: `EtcdNoLeader`, `EtcdMemberMissing`, `EtcdPeerLost`, `EtcdLeaderChangesFrequent`, `EtcdWalFsyncSlow`, `EtcdDatabaseSizeHigh` |
| `vmstaticscrape-etcd.yaml` | scrapt die etcd-Metriken (`:2381`) beider Control-Planes, Werte unter `etcd.targets` |
| `vmrule-paging.yaml` | `NodeDownPaging`, `PodCrashLoopPaging`, `DiskFailurePaging`, `KubeApiDownPaging` (Telefon-Anruf, siehe [Telefon-Alarm](../../02300_Benachrichtigung/02303_TelefonAlarm/index.md)) |

Nur `severity=critical` löst einen Push aus, `warning` ist nur in Alertmanager und Grafana sichtbar.

---

## Bedienung

```bash
kubectl -n monitoring get pods,pvc,ingress
kubectl -n monitoring get vmrule,vmservicescrape,vmstaticscrape,vmpodscrape
kubectl -n monitoring get secret grafana-admin -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

- **Grafana-Zugang:** Benutzer `admin`, Passwort aus dem Secret `grafana-admin`. Neu erzeugen: `scripts/regenerate-grafana-admin.sh` ([Skripte-Referenz](../../../07000_CiCd/0700b_SkripteUndWorkflowsReferenz.md#skripte-zum-versiegeln-und-für-tokens)).
- **Neues Dashboard:** ConfigMap mit Label `grafana_dashboard: "1"` und Annotation `grafana_folder` im Namespace `monitoring`.
- **Neuer Host:** `VMStaticScrape` (Label `host` setzen, alle Regeln nutzen `host`), siehe `templates/vmstaticscrape-vms.yaml`.

---

## Fehlersuche

| Symptom | Ursache | Lösung |
|---|---|---|
| Grafana nicht erreichbar | Pod, Ingress, VPN, DNS | `kubectl -n monitoring get pods,ingress`, [DNS](../../../05000_Netzwerk/05001_DnsArchitecture.md#fehlersuche) |
| Grafana-Anmeldung scheitert | Passwort geändert oder Secret ausgetauscht | `scripts/regenerate-grafana-admin.sh` (Passwort erscheint im Terminal) |
| Dashboards fehlen oder zeigen „No data“ | Sidecar findet die ConfigMaps nicht (falscher Namespace, Label), Datenquelle | `kubectl -n monitoring logs deploy/monitoring-grafana -c grafana-sc-dashboard`, Label `grafana_dashboard: "1"` |
| Dashboard-Ordner fehlen | Post-Install-Job `monitoring-dashboard-folders` nicht gelaufen | `kubectl -n monitoring get job`, `helm`-Hook-Log |
| Host fehlt in den Dashboards | Scrape-Ziel (`VMStaticScrape`) nicht erreichbar (Host aus, Port 9100 gesperrt) oder falsches Label `host` | `kubectl -n monitoring get vmstaticscrape`, in VMUI unter *Targets* prüfen, [node_exporter](../../../../capulus-ansible/02000_Tech/02400_Monitoring/02401_NodeExporter/index.md#fehlersuche) |
| Banana-Pi-Metriken fehlen | Push scheitert (Basic-Auth, Netz) | [vmagent](../../../../capulus-ansible/02000_Tech/02400_Monitoring/02402_Vmagent/index.md#fehlersuche) |
| Metriken verschwinden für eine Weile | VMSingle neu gestartet oder PVC voll (15 Tage Aufbewahrung, 10 GiB) | `kubectl -n monitoring get pods,pvc`, Speicher prüfen |
| Alarm feuert nicht, obwohl der Zustand zutrifft | `for`-Dauer nicht erreicht, Ausdruck trifft kein Label (`host`, `job`, `instance` verwechselt) | in VMUI den Ausdruck ausführen ([09006_MonitoringUndAlerting](../../../09000_Hintergruende/09006_MonitoringUndAlerting.md#telefon-alarm)) |
| Alarm feuert, aber kein Push | Route, `severity` nicht `critical`, ntfy-bridge scheitert | Alertmanager-Konfiguration (`amtool config routes test`), [ntfy-bridge](../../02300_Benachrichtigung/02302_NtfyBridge/index.md#fehlersuche) |
| Kein Anruf bei `page=true` | Caller-Token, Pod, SIP | [Telefon-Alarm](../../02300_Benachrichtigung/02303_TelefonAlarm/index.md#fehlersuche), Secret `alert-caller-token` |
| `AlertmanagerFailedToSendAlerts` | Empfänger nicht erreichbar (Bridge, Caller, n8n) | Pods der Empfänger, Webhook-Token ([n8n](../../02700_Automatisierung/02701_N8n/index.md#fehlerbehebung)) |
| Zu viele Meldungen | niedrige Schwellen, mehrere Sensoren | [60060: Lautstärke der ntfy-Meldungen](../../../09000_Hintergruende/09006_MonitoringUndAlerting.md#lautstärke-der-ntfy-meldungen) |
| `Watchdog` feuert nicht, Caller meldet „Wachhund ausgefallen“ | Alertmanager oder vmalert down | Pods im Namespace `monitoring` prüfen |
| ArgoCD-App `monitoring` hängt in `Progressing` | wartet auf einen nie gesund werdenden DaemonSet (node-exporter) | Vorfall: [00003_GitopsUndBackupAlerts](../../../00000_Hardware/00003_GitopsUndBackupAlerts.md), `kubectl -n monitoring get ds` |
| `VMRule`-Fehler beim Sync (`parse error`) | PromQL oder Helm-Escaping der vmalert-Platzhalter (Schreibweise siehe [09006_MonitoringUndAlerting](../../../09000_Hintergruende/09006_MonitoringUndAlerting.md#telefon-alarm), Abschnitt „Helm-Escaping“) | Chart rendern: `helm template argocd/apps/tech/monitoring` |
| Traefik-Metriken fehlen | `VMServiceScrape traefik-metrics` | [Traefik-Konfiguration](../../../04000_Plattform/04007_TraefikConfig.md#fehlersuche) |

Allgemeine Fehlersuche: [zentrale Fehlersuche](../../../00000_Hardware/00004_TroubleshootingZentral.md).
