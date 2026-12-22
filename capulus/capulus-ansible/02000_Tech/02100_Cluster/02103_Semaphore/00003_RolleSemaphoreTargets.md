# Rolle `semaphore_targets`

SSH-Pubkey von Semaphore in `authorized_keys`.

| | |
|---|---|
| Läuft gegen | alle verwalteten Hosts |
| Tags | – |
| Quellcode | [roles/semaphore_targets](https://github.com/pkr-lab/capulus-ansible/tree/main/roles/semaphore_targets) |

## Variablen

Defaults aus `defaults/main.yml`. Überschreiben in `group_vars/` oder `host_vars/`.

| Variable | Default | Bedeutung |
|---|---|---|
| `semaphore_public_key_path` | `/etc/semaphore-secrets/id_ed25519.pub` | – |
| `semaphore_authorize_user` | `{{ ansible_user }}` | – |

## Ablauf

1. öffentlichen schlüssel von semaphore vom home-server holen
2. semaphore-schlüssel für {{ semaphore_authorize_user }} autorisieren

---

## Fehlersuche

Allgemeines Vorgehen bei Rollen: `ansible-playbook <playbook>.yml --limit <host> --tags <tag> --check --diff -vvv` zeigt Änderungen ohne sie anzuwenden (`make <ziel>-check` bei den Playbooks mit Dry-Run). Die Rollenübersicht mit Make-Zielen: [Rollen](../../../0b000_Projekt/0b001_Rollen.md#fehlersuche-je-rolle).

```bash
sudo cat ~/.ssh/authorized_keys | grep -i semaphore
ssh -i <semaphore-key> ubuntu@<host> true     # vom Homeserver, Schlüssel unter /etc/semaphore-secrets
```

| Symptom | Ursache | Lösung |
|---|---|---|
| Semaphore kann sich nicht per SSH verbinden | Public Key nicht in `authorized_keys` des Ziels | `make semaphore-targets` ausführen (holt den Schlüssel vom Homeserver und trägt ihn ein) |
| `Fetch Semaphore public key` scheitert | `/etc/semaphore-secrets/id_ed25519.pub` fehlt | Rolle [semaphore_secrets](00002_RolleSemaphoreSecrets.md) zuerst ausrollen |

Allgemeine Fehlersuche: [Host-Troubleshooting](../../../04000_Betriebssystem/04005_Troubleshooting.md), [zentrale Fehlersuche](../../../../capulus-core/00000_Hardware/00004_TroubleshootingZentral.md).

[Alle Rollen](../../../0b000_Projekt/0b001_Rollen.md)
