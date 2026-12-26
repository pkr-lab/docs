# Installation

Ein Repo bekommt Releases und Commit-Prüfung mit zwei Aufruferdateien und einem optionalen Hook.

## Voraussetzungen

- Das Repo ist öffentlich oder das Repo `pkr-lab/.github` erlaubt den Zugriff (öffentlich: kein Schritt nötig).
- Der Standardbranch heißt `main` (sonst `branches` setzen).
- Die Commits des Repos folgen Conventional Commits, damit semantic-release eine Version berechnen kann.
- Unter Settings → Actions → General dürfen Workflows `GITHUB_TOKEN` mit Schreibrechten bekommen („Read and write permissions“), und der Branch `main` erlaubt dem Release-Commit das Pushen (kein Ruleset, das Pushes ohne Pull Request verbietet, oder mit Ausnahme für GitHub Actions).

## Setup

`.github/workflows/release.yml`:

```yaml
name: Release

on:
  push:
    branches: [main]
  workflow_dispatch: {}

permissions:
  contents: write
  issues: write
  pull-requests: write
  packages: write

concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: false

jobs:
  release:
    uses: pkr-lab/.github/.github/workflows/release.yml@<commit-sha> # vX.Y.Z
```

`.github/workflows/commitlint.yml`:

```yaml
name: Commitlint

on:
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  commitlint:
    uses: pkr-lab/.github/.github/workflows/commitlint.yml@<commit-sha> # vX.Y.Z
```

`.github/workflows/docs-links.yml` (nur in Repos, die auf pkr-lab/docs verweisen):

```yaml
name: Docs-Links

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  schedule:
    - cron: "17 5 * * 1"
  workflow_dispatch: {}

permissions:
  contents: read

jobs:
  docs-links:
    uses: pkr-lab/.github/.github/workflows/docs-links.yml@<commit-sha> # vX.Y.Z
```

Der wöchentliche Lauf ist nötig, weil ein Umbau in pkr-lab/docs Links bricht, ohne dass sich im Code-Repo etwas ändert.

Den SHA liefert `git rev-parse vX.Y.Z^{commit}` im Repo `.github`. Ein vorhandenes `.releaserc.json` im Code-Repo löschen, der Workflow erzeugt die Konfiguration selbst.

## Lokaler Hook

```bash
mkdir -p .githooks
cp /pfad/zu/.github/hooks/commit-msg .githooks/commit-msg
chmod +x .githooks/commit-msg
git config core.hooksPath .githooks
```

Bei Repos mit Makefile (capulus-core, capulus-ansible) erledigt `make hooks` den letzten Schritt.


## Fehlersuche

| Symptom | Ursache | Lösung |
|---|---|---|
| Workflow-Aufruf meldet „workflow was not found“ | SHA oder Pfad im `uses:` falsch | [Nutzung: Fehlersuche](../01000_Nutzung/01001_Nutzung.md#fehlersuche) |
| Kein Release nach dem Merge | Commit-Format, nach dem letzten Tag keine Commits mit `feat`/`fix` | [Nutzung: Fehlersuche](../01000_Nutzung/01001_Nutzung.md#fehlersuche) |
| `commit-msg`-Hook lehnt ab | Kopfzeile verletzt das Format, endet mit Punkt oder ist länger als 120 Zeichen | `<typ>(<scope>): <beschreibung>` ([Lokaler Hook](#lokaler-hook)) |
| Hook wird nicht ausgeführt | Datei nach dem Kopieren nicht ausführbar | `chmod +x .githooks/commit-msg` |
| Push auf `main` abgelehnt | Branch-Schutz | PR verwenden, [Branch-Schutz (capulus-core)](../../capulus/capulus-core/07000_CiCd/07008_BranchSchutzMain.md#fehlersuche) |
