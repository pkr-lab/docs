# nas-storage — StorageClass `nas` per NFS

> **Cluster:** TECH und PROD (identisch) · Ordner `argocd/apps/tech/nas-storage/` und `argocd/apps/prod/nas-storage/` · Namespace `nas-storage`. `kubectl`-Befehle in diesem Doc gelten für den jeweiligen Cluster ([Zugriff je Cluster](../../capulus-ansible/04000_Betriebssystem/04002_Overview.md#kubectl-zugriff-je-cluster)).

Der Ordner liefert die StorageClass `nas`: Ein NFS-Provisioner legt für jedes PersistentVolumeClaim ein Unterverzeichnis auf der UGREEN NAS an. Viele Apps (u. a. Nextcloud, Immich, Paperless-ngx, Wiki.js, n8n, Vaultwarden, Mattermost) nutzen sie statt `local-path`. Hardware, NFS-Export, Migration von `local-path`, Monitoring und Backups stehen in [00001_NasStorage](../00000_Hardware/00001_NasStorage.md).

---

## Bestandteile

| Objekt | Name | Zweck |
|---|---|---|
| `Deployment` | `nas-nfs-subdir-external-provisioner` | ein Pod, Strategie `Recreate`, darf auch auf Control-Planes laufen |
| `StorageClass` | `nas` | Provisioner `k8s-sigs.io/nfs-subdir-external-provisioner`, nicht Standard |
| RBAC, Namespace | `rbac.yaml`, `namespace.yaml` | Rechte des Provisioners |

---

## Konfiguration

| Wert | Bedeutung | Einstellung |
|---|---|---|
| `NFS_SERVER` / `NFS_PATH` | Export der NAS | NAS-IP im Heimnetz, `/volume1/k8s-storage` |
| `reclaimPolicy` | Verhalten beim Löschen des PVC | `Retain`, Daten bleiben auf der NAS |
| `archiveOnDelete` | Archivieren statt Löschen | `false` |
| `allowVolumeExpansion` | Größe nachträglich ändern | `false` |
| `volumeBindingMode` | Zeitpunkt der Bindung | `Immediate` |

---

## Troubleshooting

| Symptom | Hinweis |
|---|---|
| PVC bleibt `Pending` | Provisioner-Pod und NFS-Export prüfen: [00001_NasStorage](../00000_Hardware/00001_NasStorage.md#fehlerbehebung) |
| Pod hängt beim Einhängen | NAS erreichbar, Export für die Node-IPs freigegeben |
| Daten nach PVC-Löschen noch da | gewollt (`Retain`), Verzeichnis auf der NAS von Hand aufräumen |
