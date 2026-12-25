# Semaphore UI — Ansible-Playbooks per Klick im Browser

> **Cluster:** TECH · Ordner `argocd/apps/tech/semaphore/` · URL `https://semaphore.tech.homeserver`, API `https://semaphore-api.tech.homeserver`. `kubectl`-Befehle in diesem Doc gelten für den TECH-Cluster ([Zugriff je Cluster](../../../../capulus-ansible/04000_Betriebssystem/04002_Overview.md#kubectl-zugriff-je-cluster)).

Semaphore ist eine Web-Oberfläche, die das Ansible-Repo klont, ein Playbook gegen ein Inventory ausführt und das Live-Log im Browser zeigt. Im Stack ersetzt sie den Aufruf von `ansible-playbook` auf dem Admin-Rechner für wiederkehrende Aufgaben (Updates, Rollen gegen einzelne Hosts, Kiosks und NAS).

Diese Seite beschreibt die **App im Cluster**. Erst-Setup, Projekte, Templates und Fehlersuche stehen in der Ansible-Doku: [02103_Semaphore](../../../../capulus-ansible/02000_Tech/02100_Cluster/02103_Semaphore/index.md).

---

## Architektur

```
Browser ──▶ Traefik ──▶ semaphore (Pod, Namespace semaphore)
                           │
                           ├─▶ Git-Clone des Ansible-Repos (bei jedem Lauf)
                           └─▶ SSH ──▶ Hosts, Kiosks, NAS (Tailscale-Adressen)
```

Der Pod liest seine Zugangsdaten aus dem Secret `semaphore-bootstrap` und den Vault-Schlüssel aus `/var/run/semaphore-secrets`. Projekte, Inventories und Templates legt die Ansible-Rolle automatisch an: [RolleSemaphoreBootstrap](../../../../capulus-ansible/02000_Tech/02100_Cluster/02103_Semaphore/00001_RolleSemaphoreBootstrap.md), [RolleSemaphoreSecrets](../../../../capulus-ansible/02000_Tech/02100_Cluster/02103_Semaphore/00002_RolleSemaphoreSecrets.md) und [RolleSemaphoreTargets](../../../../capulus-ansible/02000_Tech/02100_Cluster/02103_Semaphore/00003_RolleSemaphoreTargets.md).

---

## Konfiguration

| Key in `values.yaml` | Bedeutung | Wert |
|---|---|---|
| `image.repository` / `image.tag` | Container-Image, per Digest gepinnt | `semaphoreui/semaphore` |
| `scheduleTimezone` | Zeitzone für Zeitpläne | `Europe/Berlin` |
| `persistence` | Datenbank und Projektdaten | 2 Gi, `local-path`, ReadWriteOnce |
| `service.port` | Port im Cluster | `3000` |
| `ingress.hosts[0].host` | Oberfläche | `semaphore.tech.homeserver` |
| `ingressApi.host` | API, wird von der Bootstrap-Rolle genutzt | `semaphore-api.tech.homeserver` |
| `resources` | Anforderung / Limit | 100m CPU, 128 Mi / 1 CPU, 512 Mi |
| `bootstrapSecretName` | Secret mit Admin-Zugang und Schlüsseln | `semaphore-bootstrap` |
| `vaultPasswordMountDir` | Einhängepunkt des Vault-Passworts | `/var/run/semaphore-secrets` |

---

## Troubleshooting

| Symptom | Hinweis |
|---|---|
| `semaphore.tech.homeserver` löst nicht auf | DNS prüfen: [05001_DnsArchitecture](../../../05000_Netzwerk/05001_DnsArchitecture.md) |
| Pod startet nicht (CrashLoopBackOff) | `kubectl -n semaphore logs deploy/semaphore`, meist fehlt das Secret `semaphore-bootstrap` |
| Playbook scheitert mit „Permission denied (publickey)“ | Public Key fehlt auf dem Ziel, siehe [02103_Semaphore](../../../../capulus-ansible/02000_Tech/02100_Cluster/02103_Semaphore/index.md#troubleshooting) |
