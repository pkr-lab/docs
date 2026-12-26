# github-workflows (pkr-lab/.github)

Zentrale, wiederverwendbare GitHub-Workflows für alle Repos von pkr-lab: automatische Releases aus Conventional Commits eine Prüfung der Commit-Nachrichten auf Pull Requests und eine Prüfung der Verweise auf pkr-lab/docs, außerdem der GitLab-Mirror. Dazu ein lokaler `commit-msg`-Hook.

Repository: [pkr-lab/.github](https://github.com/pkr-lab/.github)

## Überblick

| Datei | Aufgabe |
|---|---|
| `.github/workflows/release.yml` | wiederverwendbar: semantic-release mit CHANGELOG, Tag, GitHub-Release, optionalem Artefakt-Skript und Container-Image |
| `.github/workflows/commitlint.yml` | wiederverwendbar: prüft alle Commits eines Pull Requests |
| `.github/workflows/docs-links.yml` | wiederverwendbar: prüft, ob alle Verweise eines Code-Repos auf pkr-lab/docs noch auf Dateien und Überschriften zeigen |
| `.github/workflows/mirror-gitlab.yml` | wiederverwendbar: spiegelt Branches und Tags nach GitLab |
| `hooks/commit-msg` | lokaler Hook mit denselben Regeln, ohne Abhängigkeiten |
| `.github/workflows/self-release.yml`, `self-commitlint.yml`, `ci.yml` | das Repo nutzt seine Workflows selbst; `ci.yml` prüft sie mit actionlint, testet den Hook und die Docs-Link-Prüfung und vergleicht Hook und commitlint an denselben Nachrichten |
| `renovate.json` | hält Actions (per SHA) und die per `npx -p <paket>@<version>` geladenen npm-Pakete aktuell |

## Architektur

```mermaid
flowchart LR
  subgraph repo["Code-Repo (z. B. cubi)"]
    caller["release.yml<br/>(Aufrufer)"]
    clcaller["commitlint.yml<br/>(Aufrufer)"]
    build[".github/release/build.sh<br/>(optional)"]
  end
  subgraph central["pkr-lab/.github"]
    rel["release.yml<br/>(wiederverwendbar)"]
    cl["commitlint.yml<br/>(wiederverwendbar)"]
  end
  caller -->|"uses @SHA"| rel
  clcaller -->|"uses @SHA"| cl
  rel -->|"prepareCmd"| build
  rel --> out["Tag, CHANGELOG.md,<br/>GitHub-Release, Artefakte, Image"]
```

Die Aufrufer in den Repos binden die Workflows mit dem Commit-SHA ein (`uses: pkr-lab/.github/.github/workflows/release.yml@<sha> # vX.Y.Z`). Renovate hebt die Version an. Die Konfiguration von semantic-release liegt nur zentral; Repos haben keine eigene `.releaserc.json`. Findet der Workflow trotzdem eine eigene Release-Konfiguration, meldet er eine Warnung und ersetzt sie für den Lauf.

## Wer nutzt sie

capulus-core, capulus-ansible, capulus-ios, capulus-wiki-sync, cubi, ui-terminal-config, DocFlowEngine, PowerShell, ps-data-fixtures, EDV-Kretzer, pkr-lab und pkr-lab-docs. Ebenso chatbot, platform-foundations, AP1-Vorbereitung-IHK-Fachinformatiker und Java_Repo (nur `release.yml`, ohne Commitlint).

`docs-links.yml` nutzen capulus-core, capulus-ansible, capulus-ios, capulus-wiki-sync, cubi, ui-terminal-config, DocFlowEngine, PowerShell (Repo Scripts) und EDV-Kretzer (Repo website).

## Seiten

- [Installation](00000_Einrichtung/00001_Installation.md)
- [Konfiguration](00000_Einrichtung/00002_Konfiguration.md)
- [Nutzung](01000_Nutzung/01001_Nutzung.md)
- [Releases](03000_Releases/03001_Releases.md)


## Fehlersuche

Fehlerbilder der Release- und Commitlint-Workflows: [Nutzung: Fehlersuche](01000_Nutzung/01001_Nutzung.md#fehlersuche). Je Repo, das die Workflows nutzt, gibt es zusätzlich die Fehlerbilder der Aufrufer (zum Beispiel [capulus-core: Skripte und Workflows](../capulus/capulus-core/07000_CiCd/0700b_SkripteUndWorkflowsReferenz.md#workflows)). Stand der Prüfung (2026-11-15): Die Angaben sind gegen das Repo `pkr-lab/.github` selbst geprüft.
