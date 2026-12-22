# Traefik-Konfiguration — Weiterleitung, Metriken und Standard-Zertifikat

Traefik wird vom k3s selbst mitgebracht ([k3s](04001_K3s.md#ingress--traefik)). Der Ordner `traefik-config` ergänzt ihn per GitOps um drei Dinge: die globale Weiterleitung von HTTP auf HTTPS, einen Metrik-Endpunkt für das Monitoring und das Standard-Zertifikat. Es sind reine Konfigurationsobjekte ohne eigene Pods.

> **Cluster:** TECH · Ordner `argocd/apps/tech/traefik-config/` · deployt in den Namespace `kube-system` (dort müssen `HelmChartConfig` und `TLSStore` liegen), AppProject-Namespace-Eintrag `traefik-config`. `kubectl`-Befehle in diesem Doc gelten für den TECH-Cluster ([Zugriff je Cluster](../../capulus-ansible/04000_Betriebssystem/04002_Overview.md#kubectl-zugriff-je-cluster)). PROD hat einen eigenen Ordner `argocd/apps/prod/traefik-config/`.

---

## Bestandteile

| Datei | Objekt | Wirkung |
|---|---|---|
| `helmchartconfig.yaml` | `HelmChartConfig/traefik` (k3s-Helm-Controller) | `web` leitet dauerhaft (`permanent: true`) auf `websecure` (HTTPS) um. Metriken: Prometheus-Endpunkt auf Port `9100` des Entrypoints `metrics` (nur im Cluster, `expose.default: false`), mit Labels für Router und Services |
| `tlsstore.yaml` | `TLSStore/default` (`traefik.io/v1alpha1`) | Standard-Zertifikat für alle Hosts ohne eigenen TLS-Block: Secret `homeserver-wildcard-tls` ([Internes TLS](../06000_Sicherheit/06004_InternalTls.md)) |
| `vmservicescrape.yaml` | `VMServiceScrape/traefik-metrics` | VictoriaMetrics scrapt `/metrics` am Port `metrics` des Traefik-Service alle 30 Sekunden (`honorLabels`). Daraus entsteht unter anderem die [Dienst-Aktivität](../../capulus-ios/01000_Nutzung/01004_UebersichtUndAlerts.md) in der iOS-App |

Folge der Weiterleitung: Jeder Aufruf mit `http://` bekommt ein `301`/`308` auf `https://`. Clients, die Weiterleitungen nicht folgen oder Token im ersten Request senden, sind betroffen (Hintergrund: [Security-Incident 018](../08000_Incidents/08100_Security/00012_018-ios-app-klartext-http-mit-bearer-token.md)). Die Bedeutung des Hostnamen-Schemas steht in [Domain-Tiers](../05000_Netzwerk/05006_DomainTiers.md), die LAN-Adresse des Service in [MetalLB](04005_Metallb.md).

---

## Fehlersuche

```bash
kubectl -n kube-system get helmchartconfig traefik -o yaml
kubectl -n kube-system get tlsstore default -o yaml
kubectl -n kube-system get pods -l app.kubernetes.io/name=traefik
kubectl -n kube-system logs deploy/traefik --tail=100
kubectl -n kube-system get certificate homeserver-wildcard-tls
```

| Symptom | Ursache | Lösung |
|---|---|---|
| HTTP-Aufrufe werden nicht umgeleitet | `HelmChartConfig` nicht angewendet oder liegt im falschen Namespace | muss `metadata.namespace: kube-system` haben ([09004_HelmChartsTech](../09000_Hintergruende/09004_HelmChartsTech.md)). Nach einer Änderung startet der k3s-Helm-Controller den Traefik-Redeploy, `kubectl -n kube-system get pods` beobachten |
| Browser zeigt Zertifikatsfehler für `*.homeserver` | `TLSStore` fehlt oder das Secret `homeserver-wildcard-tls` existiert nicht | `kubectl -n kube-system get certificate homeserver-wildcard-tls` muss `READY=True` zeigen, [Internes TLS](../06000_Sicherheit/06004_InternalTls.md) |
| Browser zeigt das Traefik-Standardzertifikat (`TRAEFIK DEFAULT CERT`) | Secret fehlt oder Traefik hat es noch nicht geladen | Secret und `TLSStore` prüfen, Traefik-Pod neu starten |
| Keine Traefik-Metriken in VictoriaMetrics | `VMServiceScrape` nicht angewendet (VM-Operator-CRD fehlt) oder Port `metrics` nicht im Service | `kubectl -n kube-system get vmservicescrape`, `kubectl -n kube-system get svc traefik-metrics` oder `get svc`, [Monitoring](../09000_Hintergruende/09006_MonitoringUndAlerting.md) |
| Dienst-Aktivität in der App ist 0 | Metrik-Labels (`addServicesLabels`) fehlen oder der Service-Name passt nicht zum Filter | [carplay-api: Datenquellen](../09000_Hintergruende/09008_CarplayApiUndIosApp.md#datenquellen-und-ihre-eigenheiten) |
| ArgoCD-App `traefik-config` ist `OutOfSync` | k3s verwaltet `HelmChartConfig` selbst oder CRD fehlt | `kubectl api-resources | grep helmchartconfig`, [ArgoCD](04002_Argocd.md) |
| Nach k3s-Update fehlt die Konfiguration | k3s hat das Traefik-Chart ersetzt, `HelmChartConfig` bleibt aber bestehen | Objekte prüfen, ggf. in ArgoCD einen Sync auslösen |
| Neue Ports (zum Beispiel für TCP-Dienste) erreichbar machen | Entrypoint fehlt | `ports:` in `valuesContent` ergänzen, auch [Port-Übersicht](../05000_Netzwerk/05005_PortUebersicht.md) pflegen |
| `404 page not found` von Traefik | kein Router für Host und Pfad | Ingress des Dienstes prüfen (`kubectl get ingress -A`) |

Allgemeine Fehlersuche: [zentrale Fehlersuche](../00000_Hardware/00004_TroubleshootingZentral.md).
