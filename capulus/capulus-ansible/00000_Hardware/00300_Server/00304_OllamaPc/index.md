# Rolle `ollama_pc`

Ollama auf dem Desktop-PC: Installation, systemd-Override, Wake-on-LAN über NetworkManager, Resume-Hook, GPU-Dienste, Sperre der Onboard-Grafik, UFW und Modelle.

| | |
|---|---|
| Läuft gegen | ollama-pc (Gruppe `ollama_pcs`) |
| Playbook | `ollama-pc.yml` (`make ollama-pc-local`, `make ollama-pc-local-check` ohne SSH, `make ollama-pc`, `make ollama-pc-check` per SSH) |
| Tags | `ollama-pc`, `llm`, `hardening` (nur die Härtungs-Tasks) |
| Quellcode | [roles/ollama_pc](https://github.com/pkr-lab/capulus-ansible/tree/main/roles/ollama_pc) |

Das Playbook führt außerdem [`ssh_hardening`](../../../02000_Tech/02200_Sicherheit/02202_SshHardening/index.md) und [`restic_backup`](../../../02000_Tech/02500_Betrieb/02502_ResticBackup/index.md) aus.

Bedienung, BIOS und Betrieb: [02016_Ollama](../../../../capulus-core/02000_Tech/02700_Automatisierung/02702_Ollama/index.md).

## Variablen

Defaults aus `defaults/main.yml`. Überschreiben in `host_vars/ollama-pc/vars.yml`.

| Variable | Default | Bedeutung |
|---|---|---|
| `ollama_pc_version` | `0.40.16` | gepinnte Ollama-Version (`OLLAMA_VERSION` für das Skript und Tag der Skript-URL) |
| `ollama_pc_install_script_url` | `https://raw.githubusercontent.com/ollama/ollama/v{{ ollama_pc_version }}/scripts/install.sh` | Installationsskript am Release-Tag |
| `ollama_pc_install_script_sha256` | `25f64b81…` | SHA-256 des Skripts, mit der Version zusammen erneuern |
| `ollama_pc_listen` | `0.0.0.0:11434` | `OLLAMA_HOST` |
| `ollama_pc_port` | `11434` | Port für UFW und Health-Check |
| `ollama_pc_keep_alive` | `5m` | `OLLAMA_KEEP_ALIVE` |
| `ollama_pc_flash_attention` | `1` | `OLLAMA_FLASH_ATTENTION` |
| `ollama_pc_kv_cache_type` | `q8_0` | `OLLAMA_KV_CACHE_TYPE` |
| `ollama_pc_context_length` | `16384` | `OLLAMA_CONTEXT_LENGTH` |
| `ollama_pc_models` | `[gemma3:27b-it-q8_0, gemma3:12b-it-qat]` | Modelle, die fehlende per `ollama pull` geladen werden |
| `ollama_pc_pull_timeout_seconds` | `7200` | Zeitlimit für das Laden eines Modells |
| `ollama_pc_interface` | `{{ ansible_default_ipv4.interface }}` | physische Schnittstelle (nicht die Bridge) |
| `ollama_pc_nm_connection` | `` | NetworkManager-Verbindung, leer = aus der Schnittstelle ermittelt |
| `ollama_pc_gpu_power_limit_watts` | `280` | `nvidia-smi -pl` |
| `ollama_pc_amdgpu_disabled` | `false` | Onboard-Grafik sperren: `/etc/modprobe.d/61-disable-amdgpu.conf` und initramfs neu bauen |
| `ollama_pc_idle_suspend_enabled` | `true` | Ausschalten bei Leerlauf einrichten ([02016_Ollama](../../../../capulus-core/02000_Tech/02700_Automatisierung/02702_Ollama/index.md#auto-suspend)) |
| `ollama_pc_idle_suspend_minutes` | `1` | Leerlauf in Minuten bis zum Ausschalten |
| `ollama_pc_idle_suspend_max_load` | `1.0` | Lastwert (5 min), ab dem der PC als beschäftigt gilt |
| `ollama_pc_ufw_enabled` | `true` | UFW einrichten und aktivieren |
| `ollama_pc_ufw_allowed_sources` | `[<Homeserver-IP>]` | Quellen, die Port 11434 erreichen |
| `ollama_pc_priority_proxy_port` / `ollama_pc_priority_proxy_quiet_seconds` | `11435` / `30` | Vorrang-Proxy für Plaudi und Ruhezeit nach dem letzten anderen Aufrufer |
| `ollama_pc_priority_proxy_sources` | `[<prod-vm-IP>]` | Quellen, die den Vorrang-Proxy erreichen |
| `ollama_pc_ufw_ssh_sources` | `[<local_subnet>]` | Quellen, die SSH erreichen (verhindert den Selbstausschluss) |
| `ollama_pc_hardening_enabled` | `true` | Härtung des Arbeitsplatzes (`tasks/hardening.yml`, Tag `hardening`) |
| `ollama_pc_ssh_dir` | `/home/<ansible_user>/.ssh` | Verzeichnis der SSH-Schlüssel (Modus `0700`) |
| `ollama_pc_ssh_private_key_files` | `[id_ed25519, prod_vm_ed25519, netcup-deploy, client-private.key]` | Dateien, die (soweit vorhanden) auf `0600` gesetzt werden |
| `ollama_pc_ssh_public_key_files` | `[client-public.key]` | Dateien, die (soweit vorhanden) auf `0644` gesetzt werden |
| `ollama_pc_stale_sudoers_files` | `[010-pela-nopasswd]` | Dateien in `/etc/sudoers.d`, die entfernt werden, **wenn sie leer sind** |
| `ollama_pc_rpcbind_disabled` | `true` | `rpcbind` stoppen und deaktivieren, solange kein NFS eingebunden ist |
| `ollama_pc_disabled_services` | `[]` | weitere Dienste, die gestoppt und deaktiviert werden (z. B. `teamviewerd.service`) |
| `ollama_pc_security_tools_enabled` | `true` | Prüfwerkzeuge installieren und `auditd` aktivieren |
| `ollama_pc_security_packages` | `[smartmontools, lm-sensors, tpm2-tools, lynis, rkhunter, chkrootkit, clamav, auditd, debsums]` | Pakete (ohne empfohlene Zusatzpakete) |
| `ollama_pc_blocked_modules` | `[dccp, sctp, rds, tipc]` | Kernelmodule, die per `install <modul> /bin/false` gesperrt werden |

`host_vars/ollama-pc/vars.yml` setzt `ollama_pc_amdgpu_disabled: true`, `ollama_pc_interface: enp7s0`, `ollama_pc_nm_connection: netplan-enp7s0` und `wake_on_lan_mac_address` (liest auch die Rolle `power_agent`).

## Ablauf

1. nvidia-treiber prüfen (`nvidia-smi -L`)
2. Paketlisten aktualisieren (ein Fehler bricht nicht ab, nur eine Warnung), benötigte pakete installieren
3. Härtung (Tag `hardening`): SSH-Verzeichnis und Schlüsseldateien absichern, leere sudoers-Datei entfernen, Prüfwerkzeuge installieren, `auditd` starten, Modul-Sperrliste ablegen, `rpcbind` ohne NFS abschalten, `ollama_pc_disabled_services` abschalten
4. Onboard-Grafik sperren, wenn `ollama_pc_amdgpu_disabled` gesetzt ist, sonst die Sperre entfernen (Handler: `update-initramfs -u -k all`, wirkt ab dem nächsten Start)
5. prüfen, ob ollama installiert ist, sonst Skript laden und ausführen
6. systemd-override mit den umgebungsvariablen deployen (Handler: `daemon-reload`, Neustart von `ollama.service`)
7. nvidia-persistenced beim boot einhängen (Symlink in `multi-user.target.wants`) und starten
8. `nvidia-power-limit.service` deployen, aktivieren, anwenden
9. NetworkManager-Verbindung ermitteln, `802-3-ethernet.wake-on-lan magic` setzen, sofort mit `ethtool -s … wol g` aktivieren, `Wake-on: g` prüfen
10. Resume-Hook `/usr/lib/systemd/system-sleep/ollama-resume` deployen
11. Leerlauf-Skript und Timer `ollama-idle-suspend` deployen, aktivieren (oder deaktivieren)
12. `ollama-priority-proxy.py` und seinen Dienst deployen, UFW-Regeln für SSH, Ollama-API und Proxy anlegen, UFW mit `deny incoming` aktivieren
13. ollama.service aktivieren und starten, auf `/api/tags` warten, fehlende Modelle laden

## Handler

- `ollama_pc_daemon_reload`
- `ollama_pc_restart_ollama`
- `ollama_pc_rebuild_initramfs`
- `ollama_pc_restart_priority_proxy`

## Templates und Dateien

- `ollama-override.conf.j2`
- `nvidia-power-limit.service.j2`
- `blocked-modules.conf.j2`
- `ollama-idle-suspend.service.j2`, `ollama-idle-suspend.timer.j2`
- `ollama-priority-proxy.service.j2`
- `files/ollama-resume.sh`, `files/ollama-idle-suspend.sh`, `files/ollama-priority-proxy.py`

---

## Fehlersuche

Allgemeines Vorgehen bei Rollen: `ansible-playbook ollama-pc.yml --limit ollama-pc --tags ollama-pc --check --diff -vvv` (`make ollama-pc-local-check`). Die Rollenübersicht: [Rollen](../../../0b000_Projekt/0b001_Rollen.md#fehlersuche-je-rolle).

```bash
systemctl status ollama nvidia-persistenced nvidia-power-limit ollama-idle-suspend.timer
sudo systemctl cat ollama
sudo ethtool enp7s0 | grep Wake-on
nmcli -g 802-3-ethernet.wake-on-lan connection show netplan-enp7s0
sudo ufw status verbose
journalctl -u ollama -b
```

| Symptom | Ursache | Lösung |
|---|---|---|
| Ausschalten hängt, Konsole meldet `amdgpu … SMU: No response` | Onboard-Grafik des Ryzen antwortet nicht mehr | `ollama_pc_amdgpu_disabled: true`, Rolle laufen lassen, neu starten; Kontrolle: `lsmod \| grep amdgpu` bleibt leer |
| Rolle bricht bei „nvidia-treiber prüfen“ ab | Treiber fehlt oder `nvidia-smi` kennt keine GPU | Treiber installieren (`ubuntu-drivers`), neu starten |
| „Keine NetworkManager-Verbindung für … gefunden“ | Schnittstelle gehört nicht zu NetworkManager | `ollama_pc_nm_connection` setzen oder `nmcli connection show` prüfen |
| „ethtool meldet … nicht 'Wake-on: g'“ | NIC oder Treiber unterstützt Magic Packet nicht, oder falsche Schnittstelle | `ollama_pc_interface` auf die physische NIC setzen (nicht Bridge, nicht `tailscale0`) |
| Nach dem Reboot `Wake-on: d` | Netplan überschreibt die NetworkManager-Einstellung | in der Netplan-Datei der Schnittstelle `wakeonlan: true` setzen, `sudo netplan apply` |
| SSH nach dem Lauf nicht mehr erreichbar | `ollama_pc_ufw_ssh_sources` deckt die Quelle nicht ab | Variable erweitern, Rolle lokal mit `make ollama-pc-local` neu laufen lassen |
| `Timed out waiting for become success or become password prompt` | Ubuntu 26.04 nutzt `sudo-rs`, dessen Passwort-Prompt Ansible nicht erkennt | `host_vars/ollama-pc` setzt `ansible_become_exe: /usr/bin/sudo.ws` (klassisches sudo, Paket `sudo`); fehlt es: `sudo apt install sudo` |
| Warnung „apt update ist fehlgeschlagen“, vorher Abbruch bei „Failed to update apt cache“ | Eine Fremdquelle in `/etc/apt/sources.list.d` ist kaputt (abgelaufener Signaturschlüssel, Zertifikatsfehler). `apt update` zeigt die Quelle. Die Rolle fährt mit dem vorhandenen Cache fort und installiert nur fehlende Pakete daraus | Die Quelle reparieren oder deaktivieren, die Rolle muss dafür nichts ändern |
| Playbook per SSH nicht ausführbar | Auf dem PC läuft kein SSH-Server | `sudo apt install openssh-server`, oder `make ollama-pc-local` |
| `ollama pull` läuft ins Zeitlimit | Download von bis zu 43 GB | `ollama_pc_pull_timeout_seconds` erhöhen |

Allgemeine Fehlersuche: [Host-Troubleshooting](../../../04000_Betriebssystem/04005_Troubleshooting.md), [zentrale Fehlersuche](../../../../capulus-core/00000_Hardware/00004_TroubleshootingZentral.md).

[Alle Rollen](../../../0b000_Projekt/0b001_Rollen.md)
