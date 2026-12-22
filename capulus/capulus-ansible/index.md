# capulus-ansible

Ansible-Playbooks und Rollen, die das Capulus-Homelab provisionieren: gehärtete Ubuntu-Hosts, drei k3s-Cluster (TECH, PROD, ENTW), KVM-VMs, Kiosk-Geräte (Raspberry Pi, Banana Pi) und die Host-Dienste (Tailscale, DNS, Power-Management, Watchdogs, Drucker). Die Workloads im Cluster rollt ArgoCD aus [capulus-core](../capulus-core/index.md) aus.

Repository: [pkr-lab/capulus-ansible](https://github.com/pkr-lab/capulus-ansible)

## Überblick

| Bereich | Inhalt |
|---|---|
| Playbooks | `site.yml` (Homeserver/TECH), `controlplane-1.yml`, `worker-1.yml`, `prod.yml`, `entw.yml`, Kiosk-Playbooks, `alert-caller.yml`, `vaultwarden-restore.yml`, `render-bootstrap.yml` |
| Rollen | 33 Rollen nach dem Prinzip „eine Rolle pro Aufgabe“, siehe [Rollen](0b000_Projekt/0b001_Rollen.md) |
| Inventory | `inventory/hosts.yml` mit den Gruppen `homeservers`, `k3s_agents`, `prod`, `entw`, `semaphore_targets`, `xibo_displays`, `banana_pis`, `alert_callers`, `alert_caller_pi` |
| Variablen | `group_vars/` und `host_vars/<host>/{vars,vault}.yml`; Secrets als `!vault`-Werte |
| Bedienung | `Makefile` mit einem Target je Rolle bzw. Playbook (`make help`) |

## Architektur

```mermaid
flowchart TD
  op["Betreiber: make install"] --> site["site.yml"]
  site --> tech["homeserver: OS, k3s, ArgoCD-Hub, Dienste"]
  w["controlplane-1.yml / worker-1.yml"] --> agents["Worker: k3s-Agent, Watchdogs"]
  prod["prod.yml"] --> pvm["prod-vm: k3s"]
  entw["entw.yml"] --> evm["entw-vm: k3s + ArgoCD"]
  kiosk["Kiosk-Playbooks"] --> pis["Raspberry Pi, Banana Pi, Xibo-Display"]
  tech --> hub["ArgoCD-Hub liest capulus-core"]
  evm --> eargo["ArgoCD ENTW liest Branch entw"]
  sem["Semaphore (im Cluster)"] -->|"git pull + ansible-playbook"| site
```

Zwei Wege führen Änderungen auf die Systeme: Ansible für alles auf den Hosts (Betriebssystem, k3s, Dienste außerhalb Kubernetes), GitOps über ArgoCD für alles in den Clustern. Die Rolle `argocd` verbindet beides: Sie installiert ArgoCD und legt das Bootstrap-ApplicationSet an, das capulus-core liest.

Der Gesamtüberblick über Hardware, Cluster und Schichten steht in [04002_Overview Architektur-Überblick](04000_Betriebssystem/04002_Overview.md).

## Beziehung zu den anderen Repos

| Richtung | Was | Wie gepinnt |
|---|---|---|
| capulus-ansible → capulus-core | `make render-bootstrap CORE_DIR=…` schreibt `argocd/bootstrap/root-applicationset.yaml` und `projects.yaml` aus den Templates der Rolle `argocd` | explizit per Parameter |
| capulus-core → capulus-ansible | Rolle `alert_caller` lädt `caller.py` und zwei Patches aus einem capulus-core-Tag | `alert_caller_core_ref` plus SHA-256 je Datei |
| capulus-core → capulus-ansible | Root-CA für vier Rollen | Kopie in `files/homeserver-root-ca.pem`, CI vergleicht mit `pki/` in capulus-core |

## Seiten

- [Installation](0b000_Projekt/0b002_Installation.md)
- [Konfiguration](0b000_Projekt/0b003_Konfiguration.md)
- [Nutzung](0b000_Projekt/0b004_Nutzung.md)
- [Releases](0b000_Projekt/0b005_Releases.md)
- [Rollen](0b000_Projekt/0b001_Rollen.md) (je Rolle mit Fehlersuche, [Übersicht](0b000_Projekt/0b001_Rollen.md#fehlersuche-je-rolle))
- [Zentrale Fehlersuche](../capulus-core/00000_Hardware/00004_TroubleshootingZentral.md)
- Bestehende Fachdokumentation: [a-betriebssystem](04000_Betriebssystem/04002_Overview.md), [Rollen-Hintergründe](09000_Hintergruende/09001_AnsibleRollen.md), [Semaphore](02000_Tech/02100_Cluster/02103_Semaphore/index.md), [Power-Manager](00000_Hardware/00100_Energie/00101_ClusterPowerManager/index.md), [nächtliches Worker-Update](00000_Hardware/00100_Energie/00103_NightlyWorkerUpdate/index.md), [Drucker](00000_Hardware/00300_Server/00305_Printer/index.md), [Hardware-Monitoring](00000_Hardware/00300_Server/00302_HardwareMonitoring/index.md), [Vereinsheim-Alarmmonitor](00000_Hardware/00200_Kiosks/00202_VereinsheimAlarmmonitor/index.md), [CrowdSec](02000_Tech/02200_Sicherheit/02201_Crowdsec/index.md), [Secrets-Verschlüsselung und Audit-Log](02000_Tech/02200_Sicherheit/02204_SecretsEncryptionAuditLog/index.md)
