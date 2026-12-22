# Ansible-Rollen

Übersicht aller Rollen von capulus-ansible. Je Rolle gibt es eine Seite mit Variablen, Ablauf, Handlern, Templates und Dateien. Die Seiten werden aus `defaults/main.yml` und `tasks/` erzeugt und beschreiben den Stand des Repos.

| Rolle | Läuft gegen | Zweck |
|---|---|---|
| [`alert_caller`](../02000_Tech/02400_Monitoring/02405_AlertCaller/index.md) | externe VM `alert-caller-vm`, Vereinsheim-Pi | Telefon-Alarm: Webhook-Server, Piper-Ansage, baresip-Anruf |
| [`argocd`](../02000_Tech/02100_Cluster/02102_Argocd/index.md) | controlplane-0 (Hub), entw-vm | ArgoCD per Helm, Bootstrap-ApplicationSet und -Projects, Namespace-Labels, NetworkPolicies |
| [`banana_pi_kiosk`](../00000_Hardware/00200_Kiosks/00201_InfotafelKiosk/00001_RolleBananaPiKiosk.md) | Banana Pi | Chromium-Kiosk, Heartbeat-Timer und WoL-Agent |
| [`cluster_power_manager`](../00000_Hardware/00100_Energie/00101_ClusterPowerManager/00001_RolleClusterPowerManager.md) | controlplane-0 | weckt Worker per WoL, fährt sie per SSH wieder herunter |
| [`cluster_power_manager_target`](../00000_Hardware/00100_Energie/00101_ClusterPowerManager/00002_RolleClusterPowerManagerTarget.md) | controlplane-1, worker-1 | autorisiert den Shutdown-Schlüssel, beschränkt auf `poweroff` |
| [`common`](../02000_Tech/02500_Betrieb/02501_Common/index.md) | controlplane-0, prod-vm, entw-vm | Basis-OS, UFW, Pakete, sysctl, chrony, Swap aus, optional statische IP |
| [`crowdsec`](../02000_Tech/02200_Sicherheit/02201_Crowdsec/00001_Rolle.md) | controlplane-0 | Brute-Force-Schutz für SSH und Traefik-Logs |
| [`cpu_power_limit`](../00000_Hardware/00100_Energie/00102_CpuPowerLimit/index.md) | controlplane-0 | begrenzt CPU-Leistung (RAPL PL1/PL2), Turbo und Energie-Präferenz |
| [`cups_print_server`](../00000_Hardware/00300_Server/00305_Printer/00001_RolleCupsPrintServer.md) | controlplane-0 | Druckserver, QPDL-Treiber-Build, zweite Warteschlange |
| [`disable_eee`](../00000_Hardware/00300_Server/00301_DisableEee/index.md) | controlplane-0, controlplane-1, worker-1 | Energy Efficient Ethernet dauerhaft deaktivieren (Realtek-NIC-Link-Drops) |
| [`homeserver_ca`](../02000_Tech/02200_Sicherheit/02203_HomeserverCa/index.md) | Banana Pi, alle Hosts mit `journal_upload` über HTTPS | legt die Homeserver-Root-CA in den System-Vertrauensspeicher |
| [`dnsmasq`](../02000_Tech/02300_Netzwerk/02301_Dnsmasq/index.md) | controlplane-0 | Split-DNS `*.homeserver` (inkl. `*.dev.homeserver` → ENTW und PROD-Einzelhosts), Weiterleitung an Pi-hole |
| [`journal_upload`](../02000_Tech/02400_Monitoring/02403_JournalUpload/index.md) | alle Ansible-Hosts | journald → VictoriaLogs |
| [`k3s`](../02000_Tech/02100_Cluster/02101_K3s/index.md) | controlplane-0, prod-vm, entw-vm | Kubernetes-Server und Helm, je Cluster eigene CIDRs |
| [`k3s_agent`](../02000_Tech/02100_Cluster/02101_K3s/00001_RolleK3sAgent.md) | worker-1 (Voraussetzungen und Firewall auch für controlplane-1) | Cluster-Beitritt (TECH) per Join-Token vom Control-Plane |
| [`k3s_reboot_guard`](../02000_Tech/02100_Cluster/02101_K3s/00002_RolleK3sRebootGuard.md) | controlplane-0, controlplane-1 | gibt Neustarts und Upgrades der k3s-Server nur bei gesundem Peer und etcd frei |
| [`libvirt_host`](../00000_Hardware/00300_Server/00303_LibvirtHost/index.md) | controlplane-0, worker-1 | KVM/libvirt, Bridge `br0`, legt `prod-vm` bzw. `entw-vm` an |
| [`nightly_worker_wake`](../00000_Hardware/00100_Energie/00103_NightlyWorkerUpdate/00001_RolleNightlyWorkerWake.md) | controlplane-0 | 01:00-Timer: Worker wecken, Update anstoßen, wieder herunterfahren |
| [`node_exporter`](../02000_Tech/02400_Monitoring/02401_NodeExporter/index.md) | prod-vm, entw-vm, Banana Pi, Kiosks | Host-Metriken für Nicht-k3s-Hosts bzw. VMs |
| [`ntfy_publisher`](../02000_Tech/02400_Monitoring/02404_NtfyPublisher/index.md) | alle Knoten und Kiosks | Meldungen der Watchdogs und Host-Skripte per HTTPS an ntfy, mit Root-CA und Publisher-Token |
| [`ollama_pc`](../00000_Hardware/00300_Server/00304_OllamaPc/index.md) | ollama-pc | Ollama auf dem Desktop-PC: Installation, systemd-Override, WoL über NetworkManager, Resume-Hook, GPU-Dienste, UFW |
| [`infotafel_poweroff`](../00000_Hardware/00200_Kiosks/00201_InfotafelKiosk/00002_RolleInfotafelPoweroff.md) | Infotafel (`xibo_displays`) | Erlaubt n8n, den Pi per SSH (forced command) herunterzufahren |
| [`power_agent`](../00000_Hardware/00100_Energie/00104_PowerAgent/index.md) | controlplane-0 | HTTP-API für Helligkeit, Wake und Shutdown aus der iOS-App |
| [`resource_watchdog`](../00000_Hardware/00300_Server/00302_HardwareMonitoring/00001_RolleResourceWatchdog.md) | alle Knoten und Kiosks | Selbst-Abschaltung bei Dauerlast |
| [`restic_backup`](../02000_Tech/02500_Betrieb/02502_ResticBackup/index.md) | ollama-pc | Tägliches Restic-Backup des Home-Verzeichnisses mit Aufbewahrung und Integritätsprüfung (aus, bis aktiviert) |
| [`semaphore_bootstrap`](../02000_Tech/02100_Cluster/02103_Semaphore/00001_RolleSemaphoreBootstrap.md) | controlplane-0 | Projekte, Inventories, Templates und Zeitpläne in Semaphore per REST-API |
| [`semaphore_secrets`](../02000_Tech/02100_Cluster/02103_Semaphore/00002_RolleSemaphoreSecrets.md) | controlplane-0 | Bootstrap-Secret für den Semaphore-Pod |
| [`semaphore_targets`](../02000_Tech/02100_Cluster/02103_Semaphore/00003_RolleSemaphoreTargets.md) | alle verwalteten Hosts | SSH-Pubkey von Semaphore in `authorized_keys` |
| [`smartctl_exporter`](../00000_Hardware/00300_Server/00302_HardwareMonitoring/00002_RolleSmartctlExporter.md) | controlplane-0, controlplane-1, worker-1 | S.M.A.R.T.-Werte der physischen Platten |
| [`ssh_hardening`](../02000_Tech/02200_Sicherheit/02202_SshHardening/index.md) | alle verwalteten Hosts | Schlüsselbasierter SSH-Zugang (Passwort-Login aus) |
| [`tailscale`](../02000_Tech/02300_Netzwerk/02302_Tailscale/index.md) | controlplane-0, controlplane-1, worker-1, xibosignage-Displays, Banana Pi, alert-caller-VM | WireGuard-Mesh-VPN, Auth-Key aus Ansible Vault; nur der homeserver ist Subnet-Router |
| [`thermal_watchdog`](../00000_Hardware/00300_Server/00302_HardwareMonitoring/00003_RolleThermalWatchdog.md) | alle Knoten und Kiosks | Selbst-Abschaltung bei Übertemperatur |
| [`vaultwarden_restore`](../02000_Tech/02500_Betrieb/02503_VaultwardenRestore/index.md) | controlplane-0 | Wiederherstellung der Vaultwarden-Daten aus dem NAS-Backup |
| [`vmagent`](../02000_Tech/02400_Monitoring/02402_Vmagent/index.md) | Tailscale-only-Hosts (Banana Pi) | Metriken-Push per remote-write |
| [`wake_on_lan`](../00000_Hardware/00100_Energie/00105_WakeOnLan/index.md) | controlplane-1, worker-1 | `ethtool wol g` bei jedem Boot |
| [`wireguard_backup`](../02000_Tech/02300_Netzwerk/02303_WireguardBackup/index.md) | controlplane-0 | Notfall-Tunnel, falls die Tailscale-Control-Plane ausfällt |
| [`worker_apt_update`](../00000_Hardware/00100_Energie/00103_NightlyWorkerUpdate/00002_RolleWorkerAptUpdate.md) | controlplane-1, worker-1 | apt-Update der Worker (haben keine `common`-Rolle) |
| [`xibo_kiosk`](../00000_Hardware/00200_Kiosks/00201_InfotafelKiosk/00003_RolleXiboKiosk.md) | xibosignage-Displays | Sync-Timer mit lokalem Bilder-Cache, Chromium-Slideshow-Kiosk in eigener X11-Sitzung |

Hintergründe und Fallstricke: [60020 Ansible-Rollen](../09000_Hintergruende/09001_AnsibleRollen.md).

---

## Fehlersuche je Rolle

Jede Rollenseite hat am Ende einen Abschnitt „Fehlersuche“ mit den Diagnosebefehlen (Dienst, Log, Konfiguration), den Fehlermeldungen aus den `assert`- und `fail`-Aufgaben der Rolle und typischen Symptomen. Das übergeordnete Kapitel ist die [zentrale Fehlersuche](../../capulus-core/00000_Hardware/00004_TroubleshootingZentral.md), die Host-Probleme der Erstinstallation stehen im [Troubleshooting](../04000_Betriebssystem/04005_Troubleshooting.md).

### Allgemeines Vorgehen

```bash
cd capulus-ansible
make ping                                   # erreicht Ansible den Host?
make <ziel>-check                           # Dry-Run (zum Beispiel controlplane-1-check, prod-check, entw-check)
ansible-playbook <playbook>.yml --limit <host> --tags <tag> --check --diff -vvv
ansible-playbook <playbook>.yml --limit <host> --start-at-task "<Aufgabenname>"
make lint                                   # yamllint und ansible-lint
```

| Schritt | Prüfung |
|---|---|
| 1 | Fehlermeldung der Aufgabe lesen: Bei `assert`/`fail` steht die Ursache im Text (Tabellen auf den Rollenseiten) |
| 2 | Variablen: `ansible-inventory --host <host> --yaml` zeigt die wirksamen Werte inklusive `group_vars` und `host_vars` (verschlüsselte Werte bleiben verschlüsselt) |
| 3 | Vault: `ansible-vault view group_vars/all.yml` (Passwort nötig). Fehlt es, scheitern Aufgaben mit verschlüsselten Variablen |
| 4 | Verbindung: `ssh <host>`, `host_key_checking = True` meldet geänderte Host-Schlüssel |
| 5 | Auf dem Host: `systemctl status <dienst>`, `journalctl -u <dienst>` (Dienste je Rolle siehe unten) |
| 6 | Fakten-Cache zurücksetzen, wenn alte Werte stören: `rm -rf ~/.cache/ansible-facts` (Cache 1 Stunde) |

### Rollen, Make-Ziele und Dienste

| Rolle | Make-Ziel (in capulus-ansible) | Dienst oder Prüfpunkt |
|---|---|---|
| [`common`](../02000_Tech/02500_Betrieb/02501_Common/index.md) | `make common` | `ufw`, `chrony`, `unattended-upgrades` |
| [`ssh_hardening`](../02000_Tech/02200_Sicherheit/02202_SshHardening/index.md) | `make ssh-hardening` | `sshd -t`, `/etc/ssh/sshd_config.d/` |
| [`tailscale`](../02000_Tech/02300_Netzwerk/02302_Tailscale/index.md) | `make tailscale` | `tailscaled` |
| [`dnsmasq`](../02000_Tech/02300_Netzwerk/02301_Dnsmasq/index.md) | `make dnsmasq` | `dnsmasq` |
| [`crowdsec`](../02000_Tech/02200_Sicherheit/02201_Crowdsec/00001_Rolle.md) | `make crowdsec` | `crowdsec`, `crowdsec-firewall-bouncer` |
| [`k3s`](../02000_Tech/02100_Cluster/02101_K3s/index.md) | `make k3s`, `make prod`, `make entw` | `k3s` |
| [`k3s_agent`](../02000_Tech/02100_Cluster/02101_K3s/00001_RolleK3sAgent.md) | `make k3s-agent`, `make worker-1` | `k3s-agent` |
| [`argocd`](../02000_Tech/02100_Cluster/02102_Argocd/index.md) | `make argocd`, `make render-bootstrap CORE_DIR=…` | Namespace `argocd` |
| [`libvirt_host`](../00000_Hardware/00300_Server/00303_LibvirtHost/index.md) | `make libvirt-host`, `make worker-1-libvirt-host`, `make libvirt-bridge` (riskant) | `libvirtd`, `libvirt-guests` |
| [`semaphore_secrets`](../02000_Tech/02100_Cluster/02103_Semaphore/00002_RolleSemaphoreSecrets.md), [`semaphore_targets`](../02000_Tech/02100_Cluster/02103_Semaphore/00003_RolleSemaphoreTargets.md), [`semaphore_bootstrap`](../02000_Tech/02100_Cluster/02103_Semaphore/00001_RolleSemaphoreBootstrap.md) | `make semaphore`, `make semaphore-targets`, `make semaphore-bootstrap` | Namespace `semaphore` |
| [`cluster_power_manager`](../00000_Hardware/00100_Energie/00101_ClusterPowerManager/00001_RolleClusterPowerManager.md), [`cluster_power_manager_target`](../00000_Hardware/00100_Energie/00101_ClusterPowerManager/00002_RolleClusterPowerManagerTarget.md) | `make cluster-power-manager`, `make controlplane-1`/`worker-1` | `cluster-power-manager` |
| [`nightly_worker_wake`](../00000_Hardware/00100_Energie/00103_NightlyWorkerUpdate/00001_RolleNightlyWorkerWake.md), [`worker_apt_update`](../00000_Hardware/00100_Energie/00103_NightlyWorkerUpdate/00002_RolleWorkerAptUpdate.md) | `make nightly-worker-wake`, `make worker-apt-update` | `nightly-worker-wake.timer` |
| [`power_agent`](../00000_Hardware/00100_Energie/00104_PowerAgent/index.md) | `make power-agent` | `power-agent` |
| [`wake_on_lan`](../00000_Hardware/00100_Energie/00105_WakeOnLan/index.md), [`disable_eee`](../00000_Hardware/00300_Server/00301_DisableEee/index.md) | in den Worker-Playbooks | `enable-wol`, `disable-eee` |
| [`thermal_watchdog`](../00000_Hardware/00300_Server/00302_HardwareMonitoring/00003_RolleThermalWatchdog.md), [`resource_watchdog`](../00000_Hardware/00300_Server/00302_HardwareMonitoring/00001_RolleResourceWatchdog.md), [`ntfy_publisher`](../02000_Tech/02400_Monitoring/02404_NtfyPublisher/index.md) | in den Host-Playbooks | `thermal-watchdog`, `resource-watchdog@*`, `/etc/ntfy-publisher/` |
| [`node_exporter`](../02000_Tech/02400_Monitoring/02401_NodeExporter/index.md), [`smartctl_exporter`](../00000_Hardware/00300_Server/00302_HardwareMonitoring/00002_RolleSmartctlExporter.md), [`vmagent`](../02000_Tech/02400_Monitoring/02402_Vmagent/index.md), [`journal_upload`](../02000_Tech/02400_Monitoring/02403_JournalUpload/index.md) | in den Host-Playbooks | `prometheus-node-exporter`, `prometheus-smartctl-exporter`, `vmagent`, `systemd-journal-upload` |
| [`cups_print_server`](../00000_Hardware/00300_Server/00305_Printer/00001_RolleCupsPrintServer.md) | `make cups-print-server` | `cups`, `avahi-daemon` |
| [`banana_pi_kiosk`](../00000_Hardware/00200_Kiosks/00201_InfotafelKiosk/00001_RolleBananaPiKiosk.md), [`xibo_kiosk`](../00000_Hardware/00200_Kiosks/00201_InfotafelKiosk/00003_RolleXiboKiosk.md) | `make banana-pi-kiosks`, `make xibo-kiosks` | `banana-pi-wol-agent`, `xibosignage-kiosk` |
| [`alert_caller`](../02000_Tech/02400_Monitoring/02405_AlertCaller/index.md) | `make alert-caller`, `make alert-caller-pi` | `alert-caller` |
| [`wireguard_backup`](../02000_Tech/02300_Netzwerk/02303_WireguardBackup/index.md) | in `site.yml` | `wg-quick@wg-backup` |
| [`vaultwarden_restore`](../02000_Tech/02500_Betrieb/02503_VaultwardenRestore/index.md) | `make vaultwarden-restore FORCE_RESTORE=true` (überschreibt Live-Daten) | Namespace `vaultwarden` |
