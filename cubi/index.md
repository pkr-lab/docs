# cubi

Interaktives Terminal-Werkzeug für den Kubernetes-Alltag. cubi bündelt Werkzeuge, die schon installiert sind (`kubectl`, `argocd`, `gh`, `tailscale`, `helm`, `ssh`), in einem Menü, das man mit den Pfeiltasten bedient. Alles wird inline im normalen Terminal gezeichnet, der Verlauf bleibt sichtbar.

```bash
cubi
```

<img src="04000_Bilder/04005_Menu.png" alt="cubi Hauptmenü" width="600">

Repository: [pkr-lab/cubi](https://github.com/pkr-lab/cubi)

---

## Bereiche

| Bereich | Aufruf (Alias) | Inhalt | Doku |
|---|---|---|---|
| Connect | `cubi connect` | SSH zu VMs und Hosts, gruppiert wie in der Konfiguration | [connect.md](01000_Nutzung/01004_Connect.md) |
| ArgoCD | `cubi argocd` (`argo`) | Tabelle aller Apps mit Sync- und Health-Status, Filter, Sync (auch mehrere Apps), Diff, Refresh, Link zur GitHub-Quelle | [argocd.md](01000_Nutzung/01002_Argocd.md) |
| Auto-Sync | `cubi autosync` (`sync`) | Auto-Sync mehrerer Apps aus- und wieder einschalten, prune und selfHeal werden gemerkt | [argocd-features.md](01000_Nutzung/01001_ArgocdFeatures.md) |
| Feature-Testing | `cubi feature-testing` (`branch`, `ft`) | Ziel-Branch mehrerer ArgoCD-Apps umstellen oder auf `main` zurücksetzen | [argocd-features.md](01000_Nutzung/01001_ArgocdFeatures.md) |
| Pods skalieren | `cubi scale` | Workloads mehrerer Apps auf 0 oder eine eigene Anzahl stellen und später wiederherstellen | [argocd-features.md](01000_Nutzung/01001_ArgocdFeatures.md) |
| Tailscale | `cubi tailscale` (`ts`) | Geräteliste mit Status, Ping, SSH, `up` und `down` | [tailscale.md](01000_Nutzung/0100c_Tailscale.md) |
| GitHub | `cubi github` (`gh`) | Workflow-Läufe, Pull Requests, Issues (auch bearbeiten), Commits, Kanban-Board | [github.md](01000_Nutzung/01006_Github.md) |
| Kubernetes | `cubi kubernetes` (`k8s`, `kubectl`) | Pods mit Logs und Shell, Nodes, Warnungen, Namespace und Kontext wechseln | [kubernetes.md](01000_Nutzung/01008_Kubernetes.md) |
| Helm | `cubi helm` | Releases mit Status, Values und Historie | [helm.md](01000_Nutzung/01007_Helm.md) |
| Tokens | `cubi tokens` (`token`) | Alter, Ablauf und Rotation der Tokens aus dem Token-Register von capulus-core | [tokens.md](01000_Nutzung/0100d_Tokens.md) |
| Login | `cubi login` (`auth`) | Login-Status für ArgoCD, GitHub und Tailscale samt Login-Befehlen | [login.md](01000_Nutzung/01009_Login.md) |

Zusätzlich gibt es [cubi-desktop](01000_Nutzung/01005_Desktop.md), eine Desktop-Oberfläche in Rust mit allen Bereichen von cubi. Dazu kommen lokale CI-Checks vor dem `git push`, nach denen Push oder PR per Button möglich sind.

Jeder Bereich lässt sich direkt öffnen, zum Beispiel `cubi argocd` oder `cubi login`. Ohne Argument startet das Hauptmenü, `cubi --help` listet die Bereiche. Ein unbekannter Bereich beendet cubi mit Exit-Code 2.

Die ArgoCD-Ansicht sortiert Apps mit Problemen nach oben und lädt die Tabelle automatisch neu:

<img src="04000_Bilder/04001_Argocd.png" alt="ArgoCD-Tabelle mit Sync- und Health-Status" width="500">

---

## Architektur

cubi ist ein Python-3-Programm ohne Server und ohne eigenen Zustand auf dem Rechner. `bin/cubi` startet `cubi.main`, das einen Bereich (Modul) auswählt. Jedes Modul ruft die vorhandenen Werkzeuge als Unterprozess auf und stellt die Ausgabe mit [rich](https://github.com/Textualize/rich) als Tabelle oder Menü dar. cubi speichert weder Passwörter noch Tokens.

```mermaid
flowchart LR
    U[Terminal] --> B[bin/cubi]
    B --> M[main.py: Bereich wählen]
    M --> MOD[modules/*.py]
    MOD --> UI[ui.py / choice.py / term.py]
    MOD --> SH[shell.py]
    SH --> K[kubectl]
    SH --> A[argocd]
    SH --> G[gh]
    SH --> T[tailscale]
    SH --> H[helm]
    SH --> S[ssh]
    MOD --> CFG[config.py: targets.yaml]
    MOD --> TR[token_register.py: capulus-core]
```

| Datei (`src/cubi/`) | Aufgabe |
|---|---|
| `main.py` | Argumente, Bereichsmenü, Aliase, Exit-Codes |
| `modules/*.py` | ein Modul je Bereich, Einstieg `run()` |
| `ui.py` | Fassade: Auswahl, Eingabe, Bestätigung, Ausgabe, `guard()` fängt `CubiError` |
| `choice.py`, `term.py` | inline gezeichnete Auswahl und Tastaturlesen, siehe [Select-Komponente](01000_Nutzung/0100b_SelectKomponente.md) |
| `shell.py` | Unterprozesse mit Timeout, Fehlertext-Aufbereitung |
| `config.py` | `targets.yaml` suchen und laden |
| `argocd_config.py` | ArgoCD-Kontexte aus Config und `~/.config/argocd/config` |
| `argocd_apps.py` | ArgoCD-Applications lesen und patchen, `cubi-state`-ConfigMap, ApplicationSet-Regeln |
| `token_register.py` | Token-Register lesen und Datumsfelder fortschreiben |
| `errors.py` | `CubiError` (Meldung an den Nutzer) und `Finished` (Programmende nach Änderung) |
| `timeutil.py` | Zeitstempel parsen, Alter als `3d`, `5h`, `2m` |

Alle Code-Pfade beziehen sich auf [pkr-lab/cubi](https://github.com/pkr-lab/cubi/tree/main/src/cubi).

### Beziehung zu anderen Repos

- [capulus-core](../capulus/capulus-core/index.md): `cubi tokens` liest `ops/token-register.yaml` und führt `scripts/check-token-register.py` aus dem Checkout aus. `cubi argocd`, `autosync`, `scale` und `feature-testing` ändern die ArgoCD-Applications des Clusters, die dort per GitOps definiert sind ([ArgoCD](../capulus/capulus-core/04000_Plattform/04002_Argocd.md)).
- [pkr-lab-docs](../README.md): Runbooks mit dem Präfix `pkr-lab-docs:` im Token-Register öffnet `cubi tokens` aus dem Checkout dieses Repos.
- [capulus-ansible](../capulus/capulus-ansible/index.md): Die SSH-Ziele in `connect` entsprechen den dort provisionierten Hosts.

### Terminal-Verhalten

cubi bleibt immer in der normalen Terminal-Ansicht: kein Vollbild, kein Löschen des Terminals, kein Pager, Editor oder Browser. Details unter [Bedienung](01000_Nutzung/01003_Bedienung.md). Ohne interaktives Terminal (Pipe, Cron) weigert sich cubi zu starten.

---

## Seiten

| Seite | Inhalt |
|---|---|
| [Installation](00000_Einrichtung/00001_Installation.md) | Voraussetzungen, `install.sh`, Prüfung, Deinstallation |
| [Konfiguration](00000_Einrichtung/00002_Konfiguration.md) | `targets.yaml`, Suchreihenfolge, alle Schlüssel |
| [Nutzung](01000_Nutzung/0100a_Nutzung.md) | Aufruf, Tasten, typische Abläufe |
| [Bedienung](01000_Nutzung/01003_Bedienung.md) | Tasten, Einfach- und Mehrfachauswahl, Inline-Verhalten |
| [ArgoCD](01000_Nutzung/01002_Argocd.md) | App-Tabelle, Filter, Sync, Diff, Refresh |
| [ArgoCD-Features](01000_Nutzung/01001_ArgocdFeatures.md) | Auto-Sync, Feature-Testing, Pods skalieren |
| [Connect](01000_Nutzung/01004_Connect.md), [Tailscale](01000_Nutzung/0100c_Tailscale.md), [GitHub](01000_Nutzung/01006_Github.md), [Kubernetes](01000_Nutzung/01008_Kubernetes.md), [Helm](01000_Nutzung/01007_Helm.md), [Tokens](01000_Nutzung/0100d_Tokens.md), [Login](01000_Nutzung/01009_Login.md) | je ein Bereich |
| [Select-Komponente](01000_Nutzung/0100b_SelectKomponente.md) | Aufbau der Auswahl im Code |
| [Debugging und Fehlersuche](02000_Entwicklung/02001_Debugging.md) | Fehlermeldungen, Checkliste, lokales Debugging |
| [Entwicklung](02000_Entwicklung/02002_Entwicklung.md) | Tests, neuen Bereich ergänzen |
| [Releases](03000_Releases/03001_Releases.md) | Release-Prozess |
| [cubi-desktop](01000_Nutzung/01005_Desktop.md) | Desktop-Oberfläche: alle Bereiche plus CI-Checks vor dem Push |


## Fehlersuche

Meldungen, Checkliste und lokales Debugging: [Debugging und Fehlersuche](02000_Entwicklung/02001_Debugging.md). Jeder Bereich hat auf seiner Seite einen Abschnitt „Debugging und Fehlersuche“.
