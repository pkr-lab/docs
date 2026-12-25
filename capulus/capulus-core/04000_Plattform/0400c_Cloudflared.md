# cloudflared — Cloudflare Tunnel in den Clustern

> **Cluster:** TECH und PROD (je ein eigener Tunnel) · Ordner `argocd/apps/tech/cloudflared/` und `argocd/apps/prod/cloudflared/`. `kubectl`-Befehle in diesem Doc gelten für den jeweiligen Cluster ([Zugriff je Cluster](../../capulus-ansible/04000_Betriebssystem/04002_Overview.md#kubectl-zugriff-je-cluster)).

cloudflared baut eine ausgehende Verbindung zu Cloudflare auf und macht ausgewählte Dienste öffentlich erreichbar, ohne Portfreigabe am Router und ohne offene Ports in der Firewall. Konzept, Einrichtung des Tunnels, Cloudflare Access und Sicherheitsprinzipien stehen in [05008_CloudflareTunnel](../05000_Netzwerk/05008_CloudflareTunnel.md), Rollout und Rotation in [05009_CloudflareDeploy](../05000_Netzwerk/05009_CloudflareDeploy.md). Diese Seite beschreibt die Chart-Bausteine.

---

## Architektur

```
Internet ──▶ Cloudflare ◀── ausgehende Verbindung ── cloudflared (2–4 Pods) ──▶ Traefik ──▶ App
```

Der Tunnel kommt von Cloudflare, die Zugangsdaten liegen als SealedSecret `cloudflared-credentials` im Chart. Die Weiterleitungsregeln (Hostname → interner Dienst) stehen unter `tunnel.ingress.rules` in der `values.yaml`, alles andere beantwortet die Standardregel.

---

## Konfiguration

| Key | Bedeutung | Wert |
|---|---|---|
| `tunnel.name` | Name des Tunnels | `homeserver` (TECH), `homeserver-prod` (PROD) |
| `tunnel.credentialsSecretName` | Secret mit den Tunnel-Zugangsdaten | `cloudflared-credentials` |
| `tunnel.ingress.rules` | Hostname-Regeln, optional mit `originRequest` | siehe `values.yaml` |
| `tunnel.originCaPem` | Root-CA, damit cloudflared dem internen TLS vertraut | Homeserver-Root-CA |
| `replicaCount` / `autoscaling` | Pods, Schwelle 70 % CPU | 2, Autoscaling 2 bis 4 |
| `securityContext` | läuft ohne Root, Dateisystem schreibgeschützt, alle Capabilities entfernt | Nutzer 65532 |
| `resources` | Anforderung / Limit | 50m CPU, 32 Mi / 250m, 128 Mi |

---

## Troubleshooting

| Symptom | Hinweis |
|---|---|
| Dienst von außen nicht erreichbar | Regel in `tunnel.ingress.rules` und Cloudflare-DNS prüfen: [05008_CloudflareTunnel](../05000_Netzwerk/05008_CloudflareTunnel.md#troubleshooting) |
| Pods starten nicht | `kubectl logs deploy/cloudflared` im Namespace der App, meist ist das SealedSecret für den Cluster nicht entschlüsselbar |
| Zertifikatsfehler zum Ursprung | `originCaPem` stimmt nicht mehr mit der Homeserver-CA überein |
