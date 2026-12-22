# pkr-lab-docs

Zentrale Dokumentation aller Projekte von pkr-lab. Jedes Projekt hat einen eigenen Ordner, dessen Name dem Repo entspricht. Die Code-Repos selbst enthalten nur eine kurze README mit Zweck, Quickstart und einem Link hierher.

## Projekte

| Projekt | Zweck | Repo | Doku |
|---|---|---|---|
| capulus-core | GitOps-Homelab: ArgoCD-Apps, Promotion ENTW → TECH → PROD, Token-Register | [GitHub](https://github.com/pkr-lab/capulus-core) | [capulus-core/](capulus/capulus-core/index.md) |
| capulus-ansible | Ansible-Playbooks und Rollen für Hosts, k3s-Cluster und Kiosks | [GitHub](https://github.com/pkr-lab/capulus-ansible) | [capulus-ansible/](capulus/capulus-ansible/index.md) |
| capulus-ios | SwiftUI-App „Homeserver Dashboard“ | [GitHub](https://github.com/pkr-lab/capulus-ios) | [capulus-ios/](capulus/capulus-ios/index.md) |
| capulus-operator | Kubernetes-Operator: Backups, Datenbanken, Zertifikate, Secret-Rotation | [GitHub](https://github.com/pkr-lab/capulus-operator) | [capulus-operator/](capulus/capulus-operator/index.md) |
| cubi | Terminal-Werkzeug für den Kubernetes-Alltag | [GitHub](https://github.com/pkr-lab/cubi) | [cubi/](cubi/index.md) |
| ui-terminal-config | Starship, Nerd Font und KI-CLIs für Ubuntu Desktop | [GitHub](https://github.com/pkr-lab/ui-terminal-config) | [ui-terminal-config/](ui-terminal-config/index.md) |
| DocFlowEngine | PowerShell-Modul: Dokumente erkennen, umbenennen, sortieren | [GitHub](https://github.com/pkr-lab/DocFlowEngine) | [DocFlowEngine/](DocFlowEngine/index.md) |
| PowerShell | Skriptsammlung für Windows-Administration | [GitHub](https://github.com/pkr-lab/PowerShell) | [PowerShell/](PowerShell/index.md) |
| ps-data-fixtures | Testdaten für PowerShell-Skripte | [GitHub](https://github.com/pkr-lab/ps-data-fixtures) | [ps-data-fixtures/](ps-data-fixtures/index.md) |
| EDV-Kretzer | Statische Website von EDV-Kretzer | [GitHub](https://github.com/pkr-lab/EDV-Kretzer) | [EDV-Kretzer/](EDV-Kretzer/index.md) |
| .github | wiederverwendbare Workflows für Releases und Commitlint | [GitHub](https://github.com/pkr-lab/.github) | [github-workflows/](github-workflows/index.md) |
| pkr-lab | GitHub-Profilseite | [GitHub](https://github.com/pkr-lab/pkr-lab) | [pkr-lab/](pkr-lab/index.md) |

## Fehlersuche

Einstieg bei Störungen: **[Zentrale Fehlersuche](capulus/capulus-core/00000_Hardware/00004_TroubleshootingZentral.md)** (Symptom → richtige Anleitung). Jedes Projekt hat eine eigene Seite „Debugging und Fehlersuche“ oder einen Abschnitt „Fehlersuche“:

| Projekt | Fehlersuche |
|---|---|
| capulus-core | [Zentrale Fehlersuche](capulus/capulus-core/00000_Hardware/00004_TroubleshootingZentral.md), [Skripte und Workflows](capulus/capulus-core/07000_CiCd/0700b_SkripteUndWorkflowsReferenz.md) |
| capulus-ansible | [Rollen: Fehlersuche je Rolle](capulus/capulus-ansible/0b000_Projekt/0b001_Rollen.md#fehlersuche-je-rolle), [Troubleshooting](capulus/capulus-ansible/04000_Betriebssystem/04005_Troubleshooting.md) |
| capulus-ios | [Debugging](capulus/capulus-ios/02000_Entwicklung/02001_Debugging.md) |
| cubi | [Debugging](cubi/02000_Entwicklung/02001_Debugging.md) |
| ui-terminal-config | [Debugging](ui-terminal-config/02000_Entwicklung/02001_Debugging.md) |
| DocFlowEngine | [Debugging](DocFlowEngine/02000_Entwicklung/02002_Debugging.md) |
| PowerShell | [Debugging](PowerShell/02000_Entwicklung/02001_Debugging.md), [git-pull-push](PowerShell/01000_Nutzung/01002_BashGitPullPush.md) |
| EDV-Kretzer | [Debugging](EDV-Kretzer/02000_Entwicklung/02001_Debugging.md) |

## Aufbau

```
pkr-lab-docs/
├── README.md
├── capulus-core/            Bereiche 00000_Hardware, 01000_Prod, 02000_Tech, 03000_Entw, 04000_Plattform … 0d000_Assets
├── capulus-ansible/         Bereiche 00000_Hardware, 02000_Tech (je Rolle ein Ordner), 04000_Betriebssystem, 0b000_Projekt
├── capulus-ios/
├── cubi/
├── ui-terminal-config/
├── DocFlowEngine/
├── PowerShell/
├── ps-data-fixtures/
├── EDV-Kretzer/
├── github-workflows/
├── pkr-lab/
└── scripts/check-doc-links.py
```

Jedes Projekt hat mindestens `index.md` (Zweck, Überblick, Architektur), Seiten zu Installation, Konfiguration, Nutzung und Releases. Alle Ordner und Dateien darunter heißen `<hex>_<Name>` (5 Hex-Stellen, `AA` Bereich, `BBB` Unterbereich), siehe [Template](capulus/capulus-core/0b000_Projekt/0b001_TEMPLATE.md).

## Mitarbeit

- Commits folgen [Conventional Commits](https://www.conventionalcommits.org/), z. B. `docs(capulus-ansible): Rolle k3s ergänzen`.
- Links zwischen Seiten sind relativ, Links in Code-Repos sind absolute GitHub-URLs.
- Vor dem PR: `python3 scripts/check-doc-links.py`.
- Konventionen für Dateinamen und Aufbau der capulus-core-Docs: [TEMPLATE.md](capulus/capulus-core/0b000_Projekt/0b001_TEMPLATE.md).

## Wiki

Die Seiten werden automatisch in Wiki.js im PROD-Cluster gespiegelt, die Ordnerstruktur bleibt als Seitenbaum erhalten. Änderungen macht man hier, nicht im Wiki. Aufbau und Betrieb: [wiki-sync](capulus/capulus-core/0b000_Projekt/0b006_WikiSync.md).
