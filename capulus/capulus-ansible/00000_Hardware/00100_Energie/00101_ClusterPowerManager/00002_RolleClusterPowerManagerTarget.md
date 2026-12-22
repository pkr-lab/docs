# Rolle `cluster_power_manager_target`

autorisiert den Shutdown-Schlüssel, beschränkt auf `poweroff`. Mit `cluster_power_manager_target_enabled: false` entfernt die Rolle Schlüssel und sudoers-Freigabe wieder.

| | |
|---|---|
| Läuft gegen | worker-1 (controlplane-1 mit `cluster_power_manager_target_enabled: false`, nur zum Aufräumen) |
| Tags | `cluster-power-manager-target`, `power-management` |
| Quellcode | [roles/cluster_power_manager_target](https://github.com/pkr-lab/capulus-ansible/tree/main/roles/cluster_power_manager_target) |

## Variablen

Defaults aus `defaults/main.yml`. Überschreiben in `group_vars/` oder `host_vars/`. `cluster_power_manager_ssh_user` (`ubuntu`) und `cluster_power_manager_ssh_key_path` (`/etc/cluster-power-manager/id_ed25519`) stehen in `group_vars/all.yml`, weil `cluster_power_manager`, `cluster_power_manager_target`, `power_agent` und `nightly_worker_wake` sie teilen.

| Variable | Default | Bedeutung |
|---|---|---|
| `cluster_power_manager_target_enabled` | `true` | `false` entfernt den `authorized_keys`-Eintrag (`cluster-power-manager@homeserver`) und `/etc/sudoers.d/cluster-power-manager`. Auf `controlplane-1` gesetzt, damit der Homeserver ihn nicht mehr per SSH abschalten kann |
| `cluster_power_manager_poweroff_bin` | `/usr/sbin/poweroff` | – |

## Ablauf

Bei `cluster_power_manager_target_enabled: true`:

1. Public Key des cluster-power-manager vom Homeserver lesen
2. cluster-power-manager-Key autorisieren (nur für poweroff, forced command)
3. Passwortlosen sudo für poweroff erlauben ({{ cluster_power_manager_ssh_user }})

Bei `false`: Schlüssel aus `authorized_keys` entfernen, sudoers-Freigabe löschen.

---

## Fehlersuche

Allgemeines Vorgehen bei Rollen: `ansible-playbook <playbook>.yml --limit <host> --tags <tag> --check --diff -vvv` zeigt Änderungen ohne sie anzuwenden (`make <ziel>-check` bei den Playbooks mit Dry-Run). Die Rollenübersicht mit Make-Zielen: [Rollen](../../../0b000_Projekt/0b001_Rollen.md#fehlersuche-je-rolle).

```bash
sudo cat /root/.ssh/authorized_keys ~ubuntu/.ssh/authorized_keys | grep cluster-power
sudo cat /etc/sudoers.d/* | grep poweroff
ssh -i /etc/cluster-power-manager/id_ed25519 ubuntu@worker-0     # auf dem Homeserver: führt nur poweroff aus
```

| Symptom | Ursache | Lösung |
|---|---|---|
| Shutdown des Workers schlägt fehl (`Permission denied (publickey)`) | Schlüssel des Power-Managers nicht in `authorized_keys` des Workers | Rolle auf dem Worker erneut ausrollen (`make controlplane-1`/`worker-1`) |
| Befehl wird abgewiesen | der Schlüssel ist per `command=` auf `poweroff` beschränkt, andere Befehle funktionieren nicht | gewollt, nur `poweroff` ausführen |
| `sudo: a password is required` | Sudoers-Eintrag für `poweroff` fehlt | Rolle erneut ausrollen, Datei unter `/etc/sudoers.d/` prüfen |

Allgemeine Fehlersuche: [Host-Troubleshooting](../../../04000_Betriebssystem/04005_Troubleshooting.md), [zentrale Fehlersuche](../../../../capulus-core/00000_Hardware/00004_TroubleshootingZentral.md).

[Alle Rollen](../../../0b000_Projekt/0b001_Rollen.md)
