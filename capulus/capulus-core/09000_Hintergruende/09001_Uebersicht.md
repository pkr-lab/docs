# Hintergründe zum Code — Übersicht

Der Code in diesem Repo (Ansible, Helm-Charts, Skripte, Workflows, iOS-App) enthält keine Kommentare. Alles, was früher als Kommentar neben dem Code stand — **warum** etwas so gebaut ist,
welcher Vorfall eine Regel ausgelöst hat, welche Fallstricke es gibt und was man beim Ändern beachten muss —, steht stattdessen in dieser Kategorie.

Die Fach-Kategorien (`a`–`f`, `1`–`3`) beschreiben, **was läuft und wie man es bedient**. Diese Kategorie beschreibt, **warum es so ist**. Die Zeitachse eines Vorfalls steht in
[`08000_Incidents/`](../08000_Incidents/08002_ProdVmBasisImageErsetzt.md) oder [06001_Incident20260812](../06000_Sicherheit/06001_Incident20260812.md), hier steht die Regel, die daraus folgt.

---

## Die Docs

| Doc | Inhalt |
|---|---|
| [60010 Ansible: Hosts, VMs und Playbooks](09002_AnsibleHostsUndPlaybooks.md) | ENTW- und PROD-VM, Rolle `libvirt_host` (Bridge, dnsmasq-Snippet, Basis-Image), DNS der VMs, Worker-Playbooks und ihre Reihenfolge, Tailscale-Auth-Keys, WireGuard-Notzugang |
| [60020 Ansible: Rollen](../../capulus-ansible/09000_Hintergruende/09001_AnsibleRollen.md) | Kiosk-Geräte (alamos, Banana Pi, Xibo), Energie-Rollen, Watchdogs, vmagent und Exporter, `journal_upload`, Semaphore-Rollen, `wireguard_backup`, `alert_caller` (Telefon-Alarm), `vaultwarden_restore` |
| [60030 ArgoCD, Bootstrap und SealedSecrets](09003_ArgocdUndBootstrap.md) | Generierte Bootstrap-Dateien, `ignoreDifferences`, Rolle `argocd`, PROD im Hub, Daten-Migrationen, Promotion-Konfiguration, Fallstricke beim Versiegeln |
| [60040 Helm-Charts im TECH-Cluster](09004_HelmChartsTech.md) | Gemeinsame Muster (HPA, Speicher, Root-Container), Zertifikate und TLS, Traefik-Metriken, cloudflared, alle TECH-Apps von alamos bis zammad |
| [60050 Helm-Charts im PROD-Cluster](09005_HelmChartsProd.md) | Regeln für PROD-Kopien, Nextcloud, Immich, Wiki.js und wiki-docs-sync, Xibo, Paperless-ngx |
| [60060 Monitoring und Alerting](09006_MonitoringUndAlerting.md) | Alertmanager-Routing, alle VMRules, Telefon-Alarm (Routen und Paging-Regeln), Scrapes und Labels, VictoriaMetrics, Grafana-Ordner, Logging |
| [60070 lldap](09007_Lldap.md) | Chart-Entscheidungen und Secrets |
| [60080 carplay-api und iOS-App](09008_CarplayApiUndIosApp.md) | Verträge, Absicherung, Datenquellen, Transport und Tailscale in der App, Modelle und Bedienung |
| [60090 pacman (Schulungsobjekt)](09009_PacmanSchulungsobjekt.md) | Server, Bestenliste, Zugriffslog, Trainingsmodus, Frontend-Skripte |
| [0900a_CiWorkflowsUndSkripte CI-Workflows, Skripte und Lint](0900a_CiWorkflowsUndSkripte.md) | Alle Workflows (inkl. CodeQL und Security-Issues), Promotions- und Sync-Skripte, Ruleset, Dependabot und Renovate, `.ansible-lint`, `.yamllint` |
| [0900b_NachpruefungRepoAufspaltung Nachprüfung nach der Repo-Aufspaltung](0900b_NachpruefungRepoAufspaltung.md) | Befunde und Fixes nach dem Split, Renovate (wiki-sync, Zeitplan, Repos ohne Config), Rulesets und Release-Commit, Testmatrix, Live-Tests, offene Entscheidungen |
| [0900c_CapulusOperator capulus-operator](0900c_CapulusOperator.md) | Entscheidungen, Backup-Controller (Spec-Hash, restic-Gruppierung, Skript-Argumente), Alerts, Chart und CI, Reihenfolge der Umstellung |
| [0900d_Mdm MDM](0900d_Mdm.md) | Cloudflare und Geräte-Authentifizierung, SCEP-Image, Datenbank, NanoMDM-/NanoDEP-Fallstricke, n8n-Workflows |
| [0900e_MailRouter Mail-Router](0900e_MailRouter.md) | Warum der Posteingang per n8n-Workflow verteilt wird, Absender-, Token- und Ort-Prüfung, Regelreihenfolge, Fallstricke, Rückweg |

## Fehlersuche statt Begründung

Wer eine Störung sucht, startet bei der [zentralen Fehlersuche](../00000_Hardware/00004_TroubleshootingZentral.md). Meldungen und Fehlerbilder der Skripte und Workflows stehen in [0700b_SkripteUndWorkflowsReferenz](../07000_CiCd/0700b_SkripteUndWorkflowsReferenz.md), die der Ansible-Rollen auf den [Rollen-Seiten](../../capulus-ansible/0b000_Projekt/0b001_Rollen.md#fehlersuche-je-rolle). Diese Kategorie hält dagegen fest, warum eine Regel existiert.

## So ist ein Eintrag aufgebaut

- Eine Aussage hat eine **Fundstelle** (Pfad, Datei oder Rolle in Backticks) und eine **Begründung**. Wo es einen Vorfall gab, steht sein Datum dabei.
- Wer den Code an einer solchen Stelle ändern will, prüft **zuerst** den Eintrag: Die meisten Regeln existieren, weil ein naheliegender Ansatz schon einmal gescheitert ist.
- Ein Eintrag beschreibt den **Grund**, nicht den Inhalt des Codes. Was der Code tut, steht im Code und in den Fach-Docs.

## Neue Begründungen eintragen

Kommentare **nicht** wieder in den Code schreiben. Eine neue Begründung, einen neuen Fallstrick oder eine neue Entscheidung trägt man im **selben PR** wie die Codeänderung in das Doc der passenden Fläche ein
(Tabelle unten), unter der Komponente, zu der sie gehört. Passt ein Thema in kein bestehendes Doc, entsteht ein neues Doc mit der nächsten freien ID (`6xxxx`, in `0x10`-Schritten,
siehe [TEMPLATE](../0b000_Projekt/0b001_TEMPLATE.md)).

## Von der Datei zum Eintrag

| Pfad | Doc |
|---|---|
| `capulus-ansible/host_vars/`, `capulus-ansible/group_vars/`, `capulus-ansible/inventory/`, `ansible/*.yml`, `capulus-ansible/roles/libvirt_host`, `capulus-ansible/roles/dnsmasq`, `capulus-ansible/roles/disable_eee` | [09002_AnsibleHostsUndPlaybooks](09002_AnsibleHostsUndPlaybooks.md) |
| `capulus-ansible/roles/*` (übrige Rollen) | [09001_AnsibleRollen](../../capulus-ansible/09000_Hintergruende/09001_AnsibleRollen.md) |
| `capulus-ansible/roles/argocd`, `argocd/bootstrap/`, `argocd/bootstrap-prod/`, `argocd/promotion.yaml`, SealedSecrets | [09003_ArgocdUndBootstrap](09003_ArgocdUndBootstrap.md) |
| `argocd/apps/tech/*` (ohne monitoring, lldap, carplay-api, pacman, capulus-operator, mdm) | [09004_HelmChartsTech](09004_HelmChartsTech.md) |
| `libs/isc-common`, `libs/isc-chart` | [09004_HelmChartsTech](09004_HelmChartsTech.md#isc-bots-gemeinsame-basis) |
| `argocd/apps/prod/*`, `argocd/apps/entw/*` | [09005_HelmChartsProd](09005_HelmChartsProd.md) |
| `argocd/apps/tech/monitoring`, `argocd/apps/tech/logging` | [09006_MonitoringUndAlerting](09006_MonitoringUndAlerting.md) |
| `argocd/apps/tech/lldap` | [09007_Lldap](09007_Lldap.md) |
| `argocd/apps/tech/carplay-api`, `ios/` | [09008_CarplayApiUndIosApp](09008_CarplayApiUndIosApp.md) |
| `argocd/apps/tech/pacman` | [09009_PacmanSchulungsobjekt](09009_PacmanSchulungsobjekt.md) |
| `argocd/apps/tech/capulus-operator`, `capulus-operator` (Repo) | [0900c_CapulusOperator](0900c_CapulusOperator.md) |
| `argocd/apps/tech/mdm`, `argocd/apps/tech/n8n/workflows/mdm-*.json` | [0900d_Mdm](0900d_Mdm.md) |
| `argocd/apps/tech/n8n/workflows/mail-router.json` | [0900e_MailRouter](0900e_MailRouter.md) |
| `argocd/apps/tech/n8n/workflows/nachweise-erkennen.json` | [09004_HelmChartsTech](09004_HelmChartsTech.md#n8n) |
| `argocd/apps/tech/n8n/workflows/postfach-aufraeumen.json` | [09004_HelmChartsTech](09004_HelmChartsTech.md#n8n) |
| `.github/workflows/`, `.github/actions/`, `.github/dependabot.yml`, `renovate.json`, `images/`, `scripts/`, `Makefile`, `.ansible-lint`, `.yamllint`, `ops/`, `CLAUDE.md`, `.gitignore` | [0900a_CiWorkflowsUndSkripte](0900a_CiWorkflowsUndSkripte.md) |

## Sync ins Wiki

Die Docs werden von `wiki-docs-sync` nach Wiki.js gespiegelt, die ganze Ordnerstruktur von pkr-lab/docs bleibt als Seitenbaum erhalten. Aufbau und Betrieb: [wiki-sync](../0b000_Projekt/0b006_WikiSync.md), Hintergründe in
[09005_HelmChartsProd](09005_HelmChartsProd.md#wikijs-und-wiki-docs-sync).
