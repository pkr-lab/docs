# Rolle `k3s`

Kubernetes-Server und Helm, je Cluster eigene CIDRs. Seit der Umstellung des TECH-Clusters auf zwei Control-Planes kennt die Rolle drei Modi (`k3s_mode`).

| Modus | Hosts | Bedeutung |
|---|---|---|
| `single` (Standard) | prod-vm, entw-vm | ein Server mit SQLite, wie bisher |
| `init` | controlplane-0 | erster etcd-Server (`cluster-init: true`). Auf einem bestehenden SQLite-Server konvertiert ein Neustart den Datastore zu embedded etcd, **nicht umkehrbar** |
| `join` | controlplane-1 | weiterer Server: `server:` und `token:` (Server-Token wird zur Laufzeit von `k3s_primary` gelesen) |

Im Modus `init` und `join` ist `k3s_version` Pflicht (alle Server brauchen dieselbe Version). Die Rolle schreibt die Config, startet k3s aber nicht neu: Der Neustart, der `cluster-init` oder eine geänderte `tls-san`-Liste wirksam macht, ist ein bewusster manueller Schritt ([Runbook in 0a00a_ControlplaneHaZweiServer](../../../../capulus-core/0a000_Planung/0a00a_ControlplaneHaZweiServer.md#ap3-etcd-und-server-join)).

| | |
|---|---|
| Läuft gegen | controlplane-0, controlplane-1, prod-vm, entw-vm |
| Tags | – |
| Quellcode | [roles/k3s](https://github.com/pkr-lab/capulus-ansible/tree/main/roles/k3s) |

## Variablen

Defaults aus `defaults/main.yml`. Überschreiben in `group_vars/` oder `host_vars/`. `k3s_installer_url` und `k3s_installer_sha256` stehen gemeinsam für `k3s` und `k3s_agent` in `group_vars/all.yml`, `k3s_version` und `k3s_server_host` des TECH-Clusters kommen aus `k3s_cluster_version` und `k3s_cluster_server_host` (ebenfalls `group_vars/all.yml`).

| Variable | Default | Bedeutung |
|---|---|---|
| `k3s_node_name` | `{{ inventory_hostname }}` | Nodename in k3s (`node-name`). `controlplane-0` setzt `homeserver` in den `host_vars`, weil ein Nodename nicht änderbar ist |
| `k3s_mode` | `single` | `single`, `init` oder `join`, siehe oben |
| `k3s_primary_host` | erster Host der Gruppe `k3s_primary` | Quelle von Join-Token und `server:`-URL |
| `k3s_resolv_nameservers` | `[]` (auf den k3s-Servern `network_static_ip`, `1.1.1.1`, `8.8.8.8`) | Nameserver für kubelet und CoreDNS. Nicht leer: Die Rolle schreibt `/etc/rancher/k3s/resolv.conf` und setzt `resolv-conf` darauf. Leer: `/run/systemd/resolve/resolv.conf` wie bisher (prod-vm, entw-vm) |
| `k3s_resolv_search` | `[]` (auf den k3s-Servern `tail532fb5.ts.net`, `andernach.dlrg-jugend.de`) | `search`-Zeile der eigenen `resolv.conf`. Ohne sie verlören Pods die Such-Domains des Hosts, die kubelet sonst aus `systemd-resolved` übernimmt |
| `k3s_resolv_conf_path` | abgeleitet | Pfad, der als `resolv-conf` in die Config kommt |
| `k3s_node_taints` | `[]` | Taints, die der Node bei der Registrierung bekommt (`node-taint`). controlplane-1 setzt `capulus.homeserver/protected=true:PreferNoSchedule`. Ein Taint in der Config wirkt nur bei der Erstregistrierung |
| `k3s_tls_san_extra` | `[]` | zusätzliche Einträge für `tls-san` (später die Tailscale-Adresse von ControlPlane-2). Die Liste enthält sonst IP, Inventarname und Nodename aller Server |
| `k3s_etcd_heartbeat_interval_ms` | `500` | etcd-Heartbeat, muss auf allen Mitgliedern gleich sein (Begründung in [09001_AnsibleRollen](../../../09000_Hintergruende/09001_AnsibleRollen.md#k3s-embedded-etcd)) |
| `k3s_etcd_election_timeout_ms` | `5000` | etcd-Election-Timeout, gleiche Werte auf allen Mitgliedern |
| `k3s_etcd_expose_metrics` | `true` | etcd-Metriken auf Port 2381 |
| `k3s_etcd_snapshot_cron` | `0 */6 * * *` | Zeitplan der lokalen Snapshots |
| `k3s_etcd_snapshot_retention` | `28` | lokale Snapshots **pro Server** (7 Tage) |
| `k3s_etcd_snapshot_compress` | `true` | Snapshots komprimieren |
| `k3s_etcd_min_members` | `2` bei `join`, sonst `1` | Mindestzahl etcd-Mitglieder, auf die die Rolle nach dem Start wartet |
| `k3s_snapshot_copy_enabled` | `false` (auf den k3s-Servern `true`) | richtet Mount und Timer ein, der Snapshots auf die NAS kopiert. Erst aktivieren, wenn das Verzeichnis auf der NAS existiert |
| `k3s_snapshot_nfs_server`, `k3s_snapshot_nfs_export` | leer (auf den k3s-Servern `192.168.178.97`, `/volume1/k8s-storage/k3s-etcd-snapshots`) | NAS und Verzeichnis für die Kopie |
| `k3s_snapshot_mount_point` | `/mnt/k3s-etcd-snapshots` | Mount-Punkt der Freigabe. Das Kopierskript versucht den Mount einmal (`mount <Mount-Punkt>`, 45 s), bevor es „nicht eingebunden“ meldet |
| `k3s_snapshot_copy_calendar` | `*-*-* 00,06,12,18:20:00` | Zeitpunkt der Kopie (20 Minuten nach dem Snapshot) |
| `k3s_snapshot_copy_keep_days` | `14` | Aufbewahrung auf der NAS |
| `k3s_ntfy_host`, `k3s_ntfy_ip`, `k3s_ntfy_topic` | `{{ homelab_ntfy_host }}`, `{{ homelab_ntfy_ip }}`, `{{ homelab_ntfy_topic }}` (Werte in `group_vars/all.yml`) | Ziel der Fehlermeldung des Kopier-Skripts (nutzt Zugangsdaten und CA der Rolle `ntfy_publisher`) |
| `k3s_ufw_enable` | `true` | legt die Server-Regeln an (Modi `init` und `join`) |
| `k3s_ufw_api_sources` | LAN und `100.64.0.0/10` | Quellen für Port 6443 |
| `k3s_ufw_etcd_extra_peers` | `[]` | zusätzliche etcd-Peers (Port 2379–2380), später ControlPlane-2 |
| `k3s_helm_release` | `v3.22.1` | – |
| `k3s_helm_arch` | `{{ 'arm64' if ansible_architecture == 'aarch64' else 'amd64' }}` | – |
| `k3s_kubelet_image_gc_high_threshold`, `k3s_kubelet_image_gc_low_threshold` | `70`, `60` (in `group_vars/all.yml`) | kubelet löscht ungenutzte Images ab 70 % Plattenbelegung, bis 60 % erreicht sind. Gilt auch für die Rolle `k3s_agent`. Wirkt erst nach einem manuellen Neustart von k3s. Unter `kubelet-arg` gehören nur Werte, die kubelet als Kommandozeilen-Flag kennt; `image-maximum-gc-age` ist keins und legt k3s lahm |

## Ablauf (Modus `join`, Ergänzungen)

Vor den bekannten Schritten: Version prüfen, abbrechen wenn noch `k3s-agent.service` existiert, Voraussetzungen aus der Rolle `k3s_agent` (nfs-common, Hostname, Swap aus, Module, sysctl), Server-Firewallregeln (6443 aus den freigegebenen Quellen, 2379–2380 nur von den anderen Servern), dann die Host-Firewall aus `k3s_agent` (löscht erst danach die offene 6443-Regel, damit niemand ausgesperrt wird), Join-Token lesen. Nach dem Start prüft die Rolle `/readyz/etcd`, zählt die etcd-Mitglieder und richtet optional die Snapshot-Kopie ein.

## Ablauf

1. verzeichnis /etc/rancher/k3s anlegen
2. audit-policy für kube-apiserver templaten
3. verzeichnis /var/log/k3s für das audit-log anlegen
4. k3s-server-konfiguration templaten
5. prüfen ob k3s bereits installiert ist
6. aktuelle k3s-version lesen (falls installiert)
7. entscheiden ob der k3s-installer (erneut) laufen muss
8. k3s-installationsskript herunterladen
9. k3s installieren oder aktualisieren (gepinnte version oder neueste im kanal)
10. k3s-installationsskript entfernen
11. dienst k3s aktivieren und starten
12. warten bis der k3s-api-server erreichbar ist (port 6443)
13. warten bis der k3s-node ready ist
14. node-status anzeigen
15. verzeichnis .kube für den benutzer ubuntu anlegen
16. k3s-kubeconfig für den benutzer ubuntu kopieren
17. KUBECONFIG in /etc/environment setzen (systemweit)
18. KUBECONFIG in der .bashrc des benutzers ubuntu setzen
19. kubectl-vervollständigung und alias `k` in der .bashrc des benutzers ubuntu eintragen
20. prüfen ob helm bereits installiert ist
21. installierte helm-version lesen
22. entscheiden ob helm (erneut) installiert werden muss
23. helm-release herunterladen
24. helm-binary installieren
25. rechte des helm-binarys setzen
26. helm-archiv entfernen
27. helm-installation prüfen
28. helm-version anzeigen
29. bereite Nodes ermitteln, dann je Node auf die System-Pods warten (Pods auf ausgeschalteten Nodes zählen nicht)
30. status der system-pods lesen
31. status der system-pods anzeigen

## Templates

- `audit-policy.yaml.j2`
- `k3s-config.yaml.j2`
- `k3s-etcd-snapshot-copy.service.j2`, `k3s-etcd-snapshot-copy.timer.j2`

## Dateien

- `k3s-etcd-snapshot-copy.sh`

---

## Fehlersuche

Allgemeines Vorgehen bei Rollen: `ansible-playbook <playbook>.yml --limit <host> --tags <tag> --check --diff -vvv` zeigt Änderungen ohne sie anzuwenden (`make <ziel>-check` bei den Playbooks mit Dry-Run). Die Rollenübersicht mit Make-Zielen: [Rollen](../../../0b000_Projekt/0b001_Rollen.md#fehlersuche-je-rolle).

```bash
sudo systemctl status k3s
sudo journalctl -u k3s -n 100 --no-pager
sudo k3s check-config
kubectl get nodes; kubectl get pods -A | grep -v -e Running -e Completed
sudo cat /etc/rancher/k3s/config.yaml
```

| Symptom | Ursache | Lösung |
|---|---|---|
| Task „Wait for k3s API server“ läuft ab | k3s startet nicht (Port 6443) | `journalctl -u k3s`, [k3s: Fehlersuche](../../../../capulus-core/04000_Plattform/04001_K3s.md#fehlersuche), [Troubleshooting](../../../04000_Betriebssystem/04005_Troubleshooting.md) |
| Installer-Prüfsumme stimmt nicht | `k3s_installer_sha256` passt nicht zur gepinnten URL (`k3s_installer_url`) | URL und Prüfsumme gemeinsam aktualisieren ([09001_AnsibleRollen](../../../09000_Hintergruende/09001_AnsibleRollen.md)) |
| Node bleibt nicht `Ready` | CNI, Netzwerk, Kernelmodule | `kubectl describe node`, `k3s check-config` |
| k3s startet nach einem Neustart in einer Schleife neu, im Journal `failed to parse kubelet flag: unknown flag: --…` und danach `failed to create crd 'addons.k3s.cattle.io': context canceled` | ungültiger Eintrag unter `kubelet-arg` in `/etc/rancher/k3s/config.yaml` | Zeile aus der Config entfernen (vorher sichern), `sudo systemctl restart k3s`, danach die Variable im Repo korrigieren, damit Ansible sie nicht wieder einträgt |
| Audit-Log fehlt | `k3s_audit_log_enabled` aus | [Secrets-Encryption und Audit-Log](../../02200_Sicherheit/02204_SecretsEncryptionAuditLog/index.md#fehlersuche) |
| `kubectl` meldet `permission denied` auf `k3s.yaml` | kubeconfig nicht in `~/.kube/config` kopiert oder `KUBECONFIG` nicht gesetzt | Shell neu starten (`/etc/environment`, `.bashrc`) |
| `k3s_version` ist leer (Modus `init`/`join`) | die Rolle verlangt eine festgeschriebene Version | `k3s_version` in `group_vars/k3s_servers.yml` und `group_vars/k3s_agents.yml` setzen |
| Beitritt bricht ab: „k3s-agent noch installiert“ | der Node war vorher Agent | `/usr/local/bin/k3s-agent-uninstall.sh`, `kubectl delete node <name>`, dann erneut |
| Upgrade ändert nichts | Version unverändert: der Installer läuft nur bei abweichender Version | `k3s --version`, Variable für die Zielversion prüfen |

Allgemeine Fehlersuche: [Host-Troubleshooting](../../../04000_Betriebssystem/04005_Troubleshooting.md), [zentrale Fehlersuche](../../../../capulus-core/00000_Hardware/00004_TroubleshootingZentral.md).

[Alle Rollen](../../../0b000_Projekt/0b001_Rollen.md)
