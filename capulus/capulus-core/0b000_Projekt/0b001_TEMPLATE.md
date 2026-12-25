# Doc-Template — wie ein neues Dokument aufgebaut wird

Diese Seite ist selbst kein Doc, sondern die Vorlage für neue Dateien unter
`docs/`. Sie beschreibt das Namensschema, die Ordnerstruktur und drei
Doc-Typen, die sich im bestehenden Bestand als sinnvoll erwiesen haben — je
nachdem, was das neue Doc eigentlich ist, kopiert man das passende Skelett
weiter unten.

---

## 1. Namensschema

Alle Ordner und Dateien unterhalb des Repo-Ordners heißen `<hex>_<Name>` mit einer
5-stelligen Hex-Kennung `AABBB` und einem CamelCase-Namen (ohne Umlaute und Leerzeichen).

```
02000_Tech/                      Bereich (AA = 02, BBB = 000)
└── 02100_Isc/                   Gruppe im Bereich (BBB = G00, G = 1)
    ├── index.md                 Erklärung der Gruppe
    └── 02104_IscNewsBot/        Eintrag in der Gruppe (BBB = G + zweistellig)
        ├── index.md             Hauptseite des Eintrags
        └── 00001_Komponente.md  Weitere Seiten, lokal ab 00001 gezählt
```

- `AA` ist der **Bereich**, `BBB` der **Unterbereich**. Das Bereichsverzeichnis trägt `…000`, seine Einträge zählen ab `…001` hoch. Höchster Wert ist `fffff`.
- Große Bereiche (Prod, Tech, Hardware in capulus-ansible) sind in **Gruppen** gegliedert: Die Gruppe heißt `AAG00_Name` (`G` = 1…f), ihre Einträge `AAGnn_Name`. Jede Gruppe hat eine `index.md`, die erklärt, was dazugehört (z. B. was der ISC ist).
- Neue Einträge bekommen die nächste freie Nummer im Bereich bzw. in der Gruppe (`+1`).
- `index.md` ist Hauptseite eines Ordners und bleibt immer so benannt, weil der Wiki-Sync daraus die Ordnerseite macht. Sie hat keine Nummer.
- Ausnahme: Security-Incidents und Audit-Funde behalten ihre feste Kennung im Namen (`00001_001-…`, `00001_INC-001-…`), weil auf sie in Texten verwiesen wird.

### Bereiche in capulus-core

| Bereich | Ordner | Inhalt |
|---|---|---|
| `00` | `00000_Hardware/` | NAS, Backup, Hardware-Betrieb, zentrale Fehlersuche |
| `01` | `01000_Prod/` | Apps des PROD-Clusters (`argocd/apps/prod`), je App ein Ordner |
| `02` | `02000_Tech/` | Apps und Dienste des TECH-Clusters (`argocd/apps/tech`), je App ein Ordner |
| `03` | `03000_Entw/` | ENTW-Cluster und Promotion (`argocd/apps/entw`) |
| `04` | `04000_Plattform/` | k3s, ArgoCD, Sealed Secrets, MetalLB, Traefik, cert-manager, cloudflared, nas-storage, Bootstrap |
| `05` | `05000_Netzwerk/` | DNS, Tailscale, Domain-Tiers, Cloudflare-Tunnel |
| `06` | `06000_Sicherheit/` | Härtung, NetworkPolicies, TLS, Secrets-Rotation |
| `07` | `07000_CiCd/` | Workflows, Renovate, Releases, Builds |
| `08` | `08000_Incidents/` | Vorfälle, Security-Incidents unter `08100_Security/` |
| `09` | `09000_Hintergruende/` | Begründungen und Fallstricke zum Code |
| `0a` | `0a000_Planung/` | Pläne, die nicht den Ist-Zustand beschreiben |
| `0b` | `0b000_Projekt/` | Installation, Konfiguration, Nutzung, Releases, dieses Template |
| `0c` | `0c000_Archiv/` | abgeschlossene Pläne und Specs, vom Wiki-Sync ausgeschlossen |
| `0d` | `0d000_Assets/` | Bilder |

Gemeinsam genutzte Charts (cert-manager, cloudflared, nas-storage, sealed-secrets, traefik-config) gehören nicht zu Prod oder Tech, sondern nach `04000_Plattform/`.

`0a000_Planung/` ist der einzige Bereich, der nicht den aktuellen Ist-Zustand beschreibt:
Pläne, bis sie umgesetzt sind (dann wandert das Ergebnis als eigenes Doc in den passenden
Bereich) oder verworfen werden. `09000_Hintergruende/` hält die Begründungen zum Code, der
selbst kommentarfrei bleibt. Einstieg: [09001_Uebersicht](../09000_Hintergruende/09001_Uebersicht.md).

Passt ein neues Thema in keinen Bereich, einen neuen Bereich mit der nächsten freien
`AA`-Nummer anlegen.

### Andere Repos

capulus-ansible nutzt `00000_Hardware/`, `02000_Tech/`, `04000_Betriebssystem/`, `09000_Hintergruende/`, `0b000_Projekt/`. Jede Rolle ist ein Ordner, Docs zur gleichen Sache liegen im selben Ordner (z. B. Rolle `k3s_agent` als `RolleK3sAgent` im Ordner `K3s`). Alle übrigen Projekte nutzen `00000_Einrichtung/`, `01000_Nutzung/`, `02000_Entwicklung/`, `03000_Releases/`, `04000_Bilder/`. Die `index.md` liegt im Repo-Ordner.

### Cross-Referenzen

Innerhalb dieses Repos immer **relativ** verlinken, nicht mit Repo-Präfix.
Außerhalb (README, Skripte, ArgoCD-`values.yaml`, …) den vollen Pfad ab Repo-Wurzel, z. B.
`capulus/capulus-core/05000_Netzwerk/05001_DnsArchitecture.md`.

---

## 2. Doc-Typen

Der bestehende Bestand fällt in drei wiederkehrende Formen. Kein Doc muss
alle Abschnitte eines Typs haben — das Skelett ist ein Ausgangspunkt, kein
Zwang.

### Typ A — Setup/Runbook

Für App- und Komponenten-Dokus mit einem konkreten Einrichtungsablauf
(Beispiele: `02000_Tech/02900_Admin/02903_Vaultwarden/index.md`, `02000_Tech/02400_Monitoring/02403_UptimeKuma/index.md`, `01000_Prod/01100_Dateien/01101_Nextcloud/index.md`).

```markdown
# <Titel> — <Kurzbeschreibung>

<1–3 Sätze: was es ist, warum es im Stack steckt.>

> **Cluster:** <TECH | PROD | ENTW> · Ordner `argocd/apps/<cluster>/<app>/` · URL `https://<app>.<tier>.homeserver`
> `kubectl`-Befehle in diesem Doc gelten für diesen Cluster
> (Zugriff je Cluster: `a0010`).

---

## Architektur

<Diagramm/Text: wie die Komponente mit dem Rest verdrahtet ist.>

---

## 1. <Erster Schritt>

<Anleitung, Befehle, Screenshots-Beschreibung.>

## 2. <Zweiter Schritt>

...

---

## Konfiguration

| Key | Bedeutung | Default |
|---|---|---|
| `values.yaml`-Pfad | ... | ... |

---

## Troubleshooting

| Symptom | Hinweis |
|---|---|
| ... | ... |
```

### Typ B — Konzept/Referenz

Für Docs, die eine Konvention oder Architekturentscheidung erklären, ohne ein
lineares Runbook zu sein (Beispiele: `05006_DomainTiers.md`,
`05001_DnsArchitecture.md`).

```markdown
# <Titel>

<Intro: welches Problem/welche Konvention dieses Doc beschreibt.>

---

## <Thematischer Abschnitt 1>

<Erklärung, Tabellen, Diagramme nach Bedarf.>

## <Thematischer Abschnitt 2>

...

---

## <Faustregel/Zusammenfassung, falls sinnvoll>
```

### Typ C — Incident/Log

Für punktuelle Vorfallsberichte, datiert im Dateinamen mitgeführt (Beispiel:
`06001_Incident20260812.md`).

```markdown
# Incident-Report — <Datum>: <Kurzbeschreibung>

| Zeit | Ereignis |
|---|---|
| ... | ... |

---

## Ursache

...

## Behebung

...

## Lessons Learned

...
```

---

## 3. Konventionen (typübergreifend)

- `---` als Trenner zwischen größeren Abschnitten, keine tieferen
  Heading-Ebenen als `##`/`###`.
- Tabellen für Konfigurationswerte und Troubleshooting-Einträge (Spalte 1 =
  Symptom/Key, Spalte 2 = Erklärung/Wert) statt Fließtext-Aufzählungen.
- Cross-Referenzen direkt im Fließtext an der Stelle, wo sie relevant sind
  (siehe [Abschnitt 1](#cross-referenzen)) — keine gesammelte Link-Fußzeile.
- Deutsch als Sprache, konsistent mit dem restlichen Bestand.
- **Ist-Zustand vs. Plan:** Docs außerhalb von `0a000_Planung/` beschreiben, was heute läuft. Ändert sich der
  Zustand (App zieht in einen anderen Cluster, Host wird umbenannt, Komponente wird ersetzt), das Doc
  im **selben** PR mitziehen. Planungs-Docs tragen oben eine Statuszeile (geplant / teilweise umgesetzt /
  umgesetzt und wohin der Ist-Zustand gewandert ist).
- **Hostnamen** immer im Tier-Schema (`<app>.tech.homeserver`, `<app>.prod.homeserver`), nie flach
  (`<app>.homeserver`), siehe [05006_DomainTiers](../05000_Netzwerk/05006_DomainTiers.md).
- **Repo-Pfade** mit Cluster-Ordner (`argocd/apps/tech/…`, `argocd/apps/prod/…`, `argocd/apps/entw/…`).
- **Keine Kommentare im Code:** Wer eine Begründung, einen Fallstrick oder eine Vorfall-Regel festhalten will, trägt sie im selben PR in das passende Doc unter
  [09000_Hintergruende/](../09000_Hintergruende/09001_Uebersicht.md) ein, nicht als Kommentar neben den Code.
- **Verlinkung prüfen:** `python3 scripts/check-doc-links.py` findet kaputte relative Links und Anker
  (läuft auch in der CI, siehe [07007_CiLint](../07000_CiCd/07007_CiLint.md)).
