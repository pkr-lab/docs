# Rolle `cpu_power_limit`

Begrenzt Leistungsaufnahme und Taktverhalten der CPU (Intel RAPL, Turbo, Energie-Präferenz), damit die Homelab-Hosts im Dauerbetrieb weniger Strom brauchen und kühler bleiben.

| | |
|---|---|
| Läuft gegen | controlplane-0 (`site.yml`, Gruppe `k3s_primary`) |
| Tags | `cpu-power-limit`, `power-management` |
| Quellcode | [roles/cpu_power_limit](https://github.com/pkr-lab/capulus-ansible/tree/main/roles/cpu_power_limit) |

## Variablen

Defaults aus `defaults/main.yml`. Überschreiben in `group_vars/` oder `host_vars/`. Aktuell setzt kein `group_vars`/`host_vars` einen Wert, es gelten die Defaults.

| Variable | Default | Bedeutung |
|---|---|---|
| `cpu_power_limit_enabled` | `true` | Rolle aktiv. Bei `false` wird die Unit gestoppt und deaktiviert |
| `cpu_power_limit_pl1_watts` | `15` | Dauerlimit (RAPL `long_term`, PL1) in Watt |
| `cpu_power_limit_pl2_watts` | `25` | Kurzzeitlimit (RAPL `short_term`, PL2) in Watt |
| `cpu_power_limit_no_turbo` | `false` | `true` schaltet Turbo (`intel_pstate/no_turbo`) ab |
| `cpu_power_limit_epp` | `balance_power` | Energy Performance Preference für alle CPU-Kerne |

## Ablauf

1. Skript `/usr/local/bin/cpu-power-limit.sh` aus dem Template ablegen
2. systemd-Unit `cpu-power-limit.service` ablegen (`Type=oneshot`, `RemainAfterExit`)
3. Unit aktivieren und starten, bei geändertem Skript oder geänderter Unit neu starten
4. Unit stoppen und deaktivieren, wenn `cpu_power_limit_enabled` aus ist

Das Skript schreibt PL1/PL2 nach `/sys/class/powercap/intel-rapl:0/constraint_*_power_limit_uw`, setzt `no_turbo` und schreibt die EPP in `cpufreq/energy_performance_preference` jedes Kerns. Die Werte gelten bis zum nächsten Neustart, die Unit setzt sie beim Boot erneut.

## Templates

- `cpu-power-limit.sh.j2`
- `cpu-power-limit.service.j2`

---

## Fehlersuche

Allgemeines Vorgehen bei Rollen: `ansible-playbook <playbook>.yml --limit <host> --tags cpu-power-limit --check --diff -vvv`. Die Rollenübersicht: [Rollen](../../../0b000_Projekt/0b001_Rollen.md#fehlersuche-je-rolle).

```bash
sudo systemctl status cpu-power-limit
cat /sys/class/powercap/intel-rapl:0/constraint_0_power_limit_uw /sys/class/powercap/intel-rapl:0/constraint_1_power_limit_uw
cat /sys/devices/system/cpu/intel_pstate/no_turbo
cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_preference
```

| Symptom | Ursache | Lösung |
|---|---|---|
| Unit schlägt fehl, `intel-rapl:0` nicht gefunden | CPU ohne RAPL (z. B. ARM-Kiosk) oder Modul fehlt | Rolle für den Host mit `cpu_power_limit_enabled: false` abschalten |
| Werte nach Neustart wieder Standard | Unit nicht aktiv | `systemctl enable --now cpu-power-limit` bzw. Rolle erneut anwenden |
| Cluster wirkt träge unter Last | PL1/PL2 zu niedrig gesetzt | `cpu_power_limit_pl1_watts` / `_pl2_watts` anheben oder `cpu_power_limit_no_turbo: false` lassen |
