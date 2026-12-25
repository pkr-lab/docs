# cert-manager — Internes TLS-Zertifikat für `*.homeserver`

> **Cluster:** TECH und PROD (je eine eigene Instanz) · Ordner `argocd/apps/tech/cert-manager/` und `argocd/apps/prod/cert-manager/`. `kubectl`-Befehle in diesem Doc gelten für den jeweiligen Cluster ([Zugriff je Cluster](../../capulus-ansible/04000_Betriebssystem/04002_Overview.md#kubectl-zugriff-je-cluster)).

cert-manager stellt das interne TLS-Zertifikat für die `*.homeserver`-Hostnamen aus und erneuert es selbstständig. Er ersetzt den früheren manuellen `openssl`/`mkcert`-Ablauf. Konzept, CA-Aufbau, Rollout und Vertrauensspeicher der Geräte stehen in [06004_InternalTls](../06000_Sicherheit/06004_InternalTls.md), diese Seite beschreibt die Chart-Bausteine.

---

## Bestandteile

| Objekt | Name | Zweck |
|---|---|---|
| `ClusterIssuer` | `homeserver-ca-issuer` | signiert mit dem Secret `homeserver-ca-keypair` (Homeserver-CA, einmalig von Hand importiert) |
| `Certificate` | `homeserver-wildcard-tls` | Secret `homeserver-wildcard-tls` im Namespace `kube-system`, wird von Traefik als Standard-Zertifikat genutzt ([04007_TraefikConfig](04007_TraefikConfig.md)) |

TECH und PROD unterscheiden sich im Zertifikat: Der Common Name ist `homeserver` (TECH) bzw. `prod.homeserver` (PROD), die SAN-Liste enthält jeweils die Hostnamen der Apps des Clusters. PROD hat zusätzlich eine eigene Intermediate-CA.

---

## Konfiguration

| Key | Bedeutung | Wert |
|---|---|---|
| `cert-manager.crds.enabled` / `keep` | CRDs mit installieren und beim Löschen behalten | `true` / `true` |
| `cert-manager.replicaCount` | Controller-Replikate | `1` |
| `cert-manager.startupapicheck.enabled` | Start-Check der API | `false` |
| `duration` / `renewBefore` (Certificate) | Laufzeit und Erneuerung davor | 2160 h (90 Tage) / 720 h (30 Tage) |
| `privateKey` | Schlüsselart | RSA 2048 |
| `resources` | Controller, Webhook und CA-Injector sind klein dimensioniert | siehe `values.yaml` |

---

## Neuen Host hinzufügen

Den Hostnamen in `dnsNames` des `Certificate` eintragen, ArgoCD synchronisieren, cert-manager stellt das Zertifikat neu aus. Ablauf und Prüfung: [06004_InternalTls](../06000_Sicherheit/06004_InternalTls.md#neuen-host-hinzufügen--zertifikat-erneuern).

---

## Troubleshooting

| Symptom | Hinweis |
|---|---|
| Zertifikat bleibt `False` | `kubectl describe certificate homeserver-wildcard-tls -n kube-system` und `kubectl get clusterissuer` prüfen, meist fehlt das Secret `homeserver-ca-keypair` |
| Browser meldet unbekannte CA | Root-CA im Vertrauensspeicher des Geräts fehlt: [06004_InternalTls](../06000_Sicherheit/06004_InternalTls.md#client-geräte-vertrauensspeicher) |
| Neuer Host zeigt das Standard-Zertifikat | Hostname fehlt in `dnsNames` |
