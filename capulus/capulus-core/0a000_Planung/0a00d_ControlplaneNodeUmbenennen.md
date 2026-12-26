# k3s-Node `homeserver` in `controlplane-0` umbenennen

Plan und Runbook, um den ersten k3s-Server im TECH-Cluster umzubenennen. Ein Node-Name lässt sich nicht ändern: Der Server verlässt den Cluster und tritt unter neuem Namen wieder bei. controlplane-1 führt den Cluster in der Zwischenzeit allein.

> **Stand (2026-12-26): ausgeführt.** Beide Server `Ready`, 20 Volumes auf `controlplane-0`, alle PVCs `Bound`. Offen: Aufräumen (unten).

### Abweichungen und Erkenntnisse aus dem Lauf

- controlplane-1 (7 GB RAM) vorher mit `kubectl cordon` sperren, sonst wandern Pods von controlplane-0 auf das einzige etcd-Mitglied. Nach dem Lauf `uncordon`.
- Vor Schritt 3 alle Deployments und StatefulSets mit Volume sowie den VictoriaMetrics-Operator auf 0 skalieren und die CronJobs suspendieren. `k3s-killall.sh` beendet sonst laufende Datenbanken hart.
- **Pi-hole nicht länger als nötig anhalten:** `dnsmasq` auf controlplane-0 leitet an Pi-hole weiter. Ohne Pi-hole lösen externe Namen nicht auf, auch Image-Downloads schlagen fehl. Nach Schritt 5 als erstes starten.
- `cluster-power-manager` für die Dauer stoppen.
- Nach dem Löschen des Nodes startet k3s auf controlplane-0 kurz selbst neu und meldet `tombstone file has been detected`, das ist erwartet.
- Die Snapshot-Kopie schlägt fehl, bis der erste Snapshot in der neuen Datenbank liegt (`k3s etcd-snapshot save`).
- Auf `Retain` wurden alle PVs gesetzt, nicht nur die 20. Die ursprünglichen Werte stehen in `/root/umbenennung/pv-vorher.json`.

---

## Ausgangslage (gemessen am 2026-12-26)

| Punkt | Wert |
|---|---|
| Server | `homeserver` (192.168.178.94), `controlplane-1` (192.168.178.95), beide etcd |
| Lokale Volumes an `homeserver` | 20 PVs (`local-path`), 19 davon `Delete`, 1 `Retain` |
| Daten | 12 GB unter `/var/lib/rancher/k3s/storage`, 601 GB frei |
| ArgoCD | 54 Applications, 53 mit `selfHeal` |
| Secrets-Verschlüsselung | aktiv |

Betroffen sind unter anderem Vaultwarden, Zammad, Mattermost, n8n, Semaphore, MDM, lldap und das Monitoring. Während der Umstellung sind alle Dienste mit lokalem Volume aus. Plane ein Wartungsfenster außerhalb des 06:00-Laufs und der nächtlichen Jobs ein.

---

## Was sich nicht ändert

- IP-Adressen und DNS-Namen `*.homeserver`, auch die `dnsNames` in Zertifikaten und `carplay-api`.
- `dc=homeserver` in lldap und das Cluster-Label `homeserver` in Monitoring und Wartungsfenster.
- Die Daten auf der Platte. Nur die PV-Objekte werden neu angelegt.

---

## Vorbereitung (vor dem Fenster)

In beiden Code-Repos liegt der Branch `chore/node-controlplane-0`. Die PRs bleiben bis Schritt 6 **Entwurf**.

> **Nicht früher mergen.** Ein Merge in capulus-core rollt sofort aus, die Pods warten dann auf einen Node, den es nicht gibt. Aus capulus-ansible holt der 06:00-Lauf den Stand von `main`, schreibt den neuen `node-name` in die k3s-Konfiguration und startet k3s ohne Migration neu.

| Repo | Änderung |
|---|---|
| capulus-core | `kubernetes.io/hostname: controlplane-0` in `n8n`, `logging`, `monitoring`, `zammad`, `alert-caller`, `lldap`, `mdm`; Relabel-Regel in `monitoring/values.yaml` |
| capulus-ansible | `k3s_node_name: controlplane-0`; `homeserver` in `k3s_tls_san_extra` (`group_vars/k3s_servers.yml`), damit vorhandene kubeconfigs gültig bleiben; Semaphore-Projekt `controlplane-0` mit Template `Deploy controlplane-0` |

Der Bootstrap löscht beim Umbenennen das Projekt `home-server` samt Lauf-Historie.

---

## Ablauf

`kubectl` läuft ab Schritt 3 auf controlplane-1 (`sudo k3s kubectl`).

### 1. Sichern (controlplane-0)

```bash
sudo k3s etcd-snapshot save --name vor-umbenennung
```

```bash
sudo k3s kubectl get pv,pvc -A -o yaml > ~/pv-pvc-vorher.yaml
```

```bash
sudo k3s kubectl get pv -o json > ~/pv-vorher.json
```

### 2. ArgoCD anhalten (controlplane-0)

```bash
sudo k3s kubectl -n argocd scale statefulset argocd-application-controller --replicas=0
```

```bash
sudo k3s kubectl -n argocd scale deployment argocd-applicationset-controller --replicas=0
```

Alle PVs auf `Retain` setzen, damit nichts gelöscht werden kann:

```bash
for pv in $(sudo k3s kubectl get pv -o name); do sudo k3s kubectl patch $pv -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'; done
```

### 3. Node aus dem Cluster nehmen

Beide Server müssen laufen und `Ready` sein. Auf controlplane-1:

```bash
sudo k3s kubectl delete node homeserver
```

Danach auf controlplane-0 k3s und alle Container stoppen:

```bash
sudo systemctl stop k3s && sudo k3s-killall.sh
```

Daten und Datenbank sichern, solange nichts schreibt:

```bash
sudo tar -C /var/lib/rancher/k3s -czf /root/k3s-vor-umbenennung.tar.gz storage server
```

Das Archiv zusätzlich auf die NAS oder controlplane-1 kopieren. Es enthält Schlüssel und Secrets, also nur root-lesbar ablegen.

### 4. Unter neuem Namen beitreten (controlplane-0)

```bash
sudo mv /var/lib/rancher/k3s/server/db /var/lib/rancher/k3s/server/db.homeserver
```

```bash
sudo cp -a /etc/rancher/k3s/config.yaml /etc/rancher/k3s/config.yaml.homeserver
```

In `/etc/rancher/k3s/config.yaml`:

- `cluster-init: true` entfernen
- `server: "https://192.168.178.95:6443"` und `token: "<TOKEN>"` eintragen (Token aus `/var/lib/rancher/k3s/server/token` von controlplane-1)
- `node-name: "controlplane-0"`
- unter `tls-san` `homeserver` stehen lassen

```bash
sudo systemctl start k3s
```

Weiter erst, wenn beide Server `Ready` mit den Rollen `control-plane,etcd` sind.

### 5. PVs auf den neuen Node zeigen lassen

`nodeAffinity` ist unveränderlich, deshalb wird jedes PV mit gleichem Namen und gleicher `claimRef` neu angelegt. Die PVCs bleiben unangetastet. `pv-vorher.json` nach controlplane-1 kopieren und dort:

```bash
python3 - <<'PY'
import json
out = []
for pv in json.load(open('pv-vorher.json'))['items']:
    if '"homeserver"' not in json.dumps(pv['spec'].get('nodeAffinity', {})):
        continue
    meta = pv['metadata']
    for key in ('uid', 'resourceVersion', 'creationTimestamp', 'finalizers', 'managedFields'):
        meta.pop(key, None)
    pv.pop('status', None)
    pv['spec']['nodeAffinity'] = json.loads(json.dumps(pv['spec']['nodeAffinity']).replace('"homeserver"', '"controlplane-0"'))
    pv['spec']['persistentVolumeReclaimPolicy'] = 'Retain'
    out.append(pv)
json.dump({'apiVersion': 'v1', 'kind': 'List', 'items': out}, open('pv-neu.json', 'w'), indent=2)
print(len(out))
PY
```

Die Ausgabe muss `20` sein. Dann:

```bash
for pv in $(python3 -c "import json;print(*[p['metadata']['name'] for p in json.load(open('pv-neu.json'))['items']])"); do sudo k3s kubectl delete pv $pv --wait=false; sudo k3s kubectl patch pv $pv -p '{"metadata":{"finalizers":null}}'; done
```

```bash
sudo k3s kubectl create -f pv-neu.json
```

Alle PVCs müssen wieder `Bound` sein.

### 6. PRs mergen und ArgoCD starten

Beide PRs mergen, dann:

```bash
sudo k3s kubectl -n argocd scale statefulset argocd-application-controller --replicas=1
```

```bash
sudo k3s kubectl -n argocd scale deployment argocd-applicationset-controller --replicas=1
```

Von der Workstation in capulus-ansible auf `main` erst `make check`, dann `make semaphore-bootstrap` ausführen. `make check` zeigt, dass Ansible in `config.yaml` wieder `cluster-init: true` statt `server` und `token` schreibt. Bei vorhandenem `server/db` ist das unkritisch. Ein Server ohne `server/db` würde damit aber einen neuen Cluster gründen.

Danach die Semaphore-Doku (`capulus-ansible`) auf den neuen Projektnamen anpassen.

---

## Prüfen

- `kubectl get nodes`: `controlplane-0` und `controlplane-1` sind `Ready`.
- `kubectl get pvc -A`: alle `Bound`.
- Keine Pods in `Pending`.
- Anmeldung in Vaultwarden, Zammad und Mattermost, Daten vorhanden.
- Die etcd-Snapshot-Kopie auf der NAS schreibt in den Ordner `controlplane-0`.

Erst nach einigen stabilen Tagen die Reclaim-Policy laut `pv-vorher.json` wiederherstellen und `db.homeserver`, `config.yaml.homeserver` und das Archiv löschen.

---

## Rückweg

| Zeitpunkt | Vorgehen |
|---|---|
| bis Schritt 2 | ArgoCD wieder auf 1 Replica skalieren |
| Schritt 3 bis 5 | auf controlplane-1 k3s stoppen; auf controlplane-0 k3s stoppen, `server/db` und `config.yaml` aus den `.homeserver`-Kopien zurücklegen, `sudo k3s server --cluster-reset`, k3s starten; dann auf controlplane-1 `server/db` umbenennen, den alten Node-Eintrag löschen und k3s starten |
| Volume-Daten beschädigt | `storage` aus dem Archiv zurückspielen |
| nach Schritt 5 | PVs mit `pv-vorher.json` in gleicher Weise wie in Schritt 5 wieder auf `homeserver` anlegen |

Nach dem Rückweg beide PRs nicht mergen bzw. zurücknehmen.

---

## Weniger invasive Alternative

Nur den Linux-Hostnamen und das Semaphore-Projekt umbenennen. `k3s_node_name: homeserver` bleibt, `kubectl get nodes` zeigt dann weiter den alten Namen. Keine Ausfallzeit und kein Eingriff in etcd oder Volumes.
