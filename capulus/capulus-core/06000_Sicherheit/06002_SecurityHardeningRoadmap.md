# Security-Härtung — Roadmap

Laufende, mehrteilige Security-Härtung des Homeservers. Diese Seite ist die
Übersicht über alle Phasen — erledigte mit Verweis auf die jeweilige
Detail-Doku, offene mit dem, was konkret noch zu tun ist. Reihenfolge ist
absichtlich so gewählt, dass jede Phase auf der vorherigen aufbaut.

---

## Erledigt

| Phase | Inhalt | Doku |
|---|---|---|
| 0 | Quick Wins: Vaultwarden `SIGNUPS_ALLOWED: false`, ArgoCD-NodePort 30080 (HTTP) aus UFW entfernt, nur noch HTTPS (30443) — *Stand 2026-09-24 korrigiert: 30443 sprach wegen `server.insecure` nie TLS; die Web-UI läuft jetzt per HTTPS über Traefik (`argocd.tech.homeserver`), 30080 (Klartext) ist nur aus LAN, Tailnet und WireGuard erreichbar und steht als Regel im Repo* | [capulus-core/04000_Plattform/04002_Argocd.md](../04000_Plattform/04002_Argocd.md), [capulus-core/05000_Netzwerk/05005_PortUebersicht.md](../05000_Netzwerk/05005_PortUebersicht.md) |
| 1 | CrowdSec — Brute-Force-Schutz SSH + Traefik | [capulus-ansible/02000_Tech/02200_Sicherheit/02201_Crowdsec/index.md](../../capulus-ansible/02000_Tech/02200_Sicherheit/02201_Crowdsec/index.md) |
| 2 | ArgoCD AppProject-Trennung Platform/Workloads + Namespace-Tier-Label | [capulus-core/04000_Plattform/04003_ArgocdProjects.md](../04000_Plattform/04003_ArgocdProjects.md) — **inkl. eines Incidents beim Rollout**, siehe [capulus-core/06000_Sicherheit/06001_Incident20260812.md](06001_Incident20260812.md) |
| 9 | Renovate (automatische Update-PRs) + semantic-release (GitHub Release bei jedem Merge auf `main`) | [capulus-core/07000_CiCd/07002_Renovate.md](../07000_CiCd/07002_Renovate.md), [capulus-core/07000_CiCd/07003_ReleaseAutomation.md](../07000_CiCd/07003_ReleaseAutomation.md) |
| 3 | Cluster-NetworkPolicies — grobe Tier-Policy + vollständige Verfeinerung auf alle 36 App-Namespaces (nur noch eigener Namespace + kube-system + monitoring + cloudflared + gezielte Ausnahmen) | [capulus-core/06000_Sicherheit/06003_NetworkPolicies.md](06003_NetworkPolicies.md) — **inkl. eines Beinahe-Incidents (Cloudflare-Tunnel-Ausfall während des Rollouts)** |
| 4 | k3s Secrets-Encryption-at-Rest (AES-CBC, per Byte-Dump verifiziert) + Audit-Log (Metadata-Level, 14 Tage Retention) | [capulus-ansible/02000_Tech/02200_Sicherheit/02204_SecretsEncryptionAuditLog/index.md](../../capulus-ansible/02000_Tech/02200_Sicherheit/02204_SecretsEncryptionAuditLog/index.md) |
| 10 | Code-Scanning (CodeQL für Go, JS, Python, Swift, Workflows) + Dependabot (Alerts und Fix-PRs für verwundbare Abhängigkeiten) + automatische Security-Issues; einmalig die Repo-Einstellungen aktivieren | [capulus-core/06000_Sicherheit/06007_CodeqlDependabot.md](06007_CodeqlDependabot.md) |

---

## Offen

### Phase 5 — Internes TLS für `*.homeserver`

**Status (16.08.2026): auf cert-manager umgestellt.** Der ursprüngliche
manuelle openssl/mkcert-Ablauf ist abgelöst durch cert-manager, das
Zertifikate automatisch aus derselben Homeserver-Root-CA signiert und vor
Ablauf selbstständig erneuert — Auslöser war ein stillschweigend
veraltetes Zertifikat nach der Domain-Tier-Migration
([capulus-core/05000_Netzwerk/05006_DomainTiers.md](../05000_Netzwerk/05006_DomainTiers.md)), das sich ohne laufenden
Signier-Dienst nicht per Commit reparieren ließ. Vollständige Detail-Doku,
Design-Entscheidungen und Anleitung pro Geräte-Typ
(Linux/Windows/macOS/iOS/Android): [capulus-core/06000_Sicherheit/06004_InternalTls.md](06004_InternalTls.md).

**Ziel:** Aktuell laufen alle `*.homeserver`-Adressen über Klartext-`http://`
(Traefik hat keine TLS-Zertifikate für das interne LAN).

**Ansatz:**
1. Eigene kleine CA (openssl statt mkcert). **[Erledigt]**
2. Zertifikat (SAN-Liste statt Wildcard, siehe capulus-core/06000_Sicherheit/06004_InternalTls.md), als
   Traefik-Default-TLS-Cert (`TLSStore`) hinterlegt, jetzt automatisch von
   cert-manager ausgestellt/erneuert statt manuell signiert. **[Erledigt,
   Umstellung auf cert-manager siehe capulus-core/06000_Sicherheit/06004_InternalTls.md]**
3. Root-CA-Zertifikat auf allen Client-Geräten im Trust-Store installieren
   — das ist der aufwendigste Teil (pro Gerät manuell), unverändert durch
   die cert-manager-Umstellung, da dieselbe CA weiterverwendet wird.
   **[Teilweise — Haupt-Dev-Rechner erledigt, weitere Geräte offen, bewusst
   nicht blockierend für Schritt 4]**
4. `http://` → `https://` in Docs/README nachziehen, sobald verifiziert.
   **[Erledigt]**

**Risiko:** gering für den Cluster selbst, Aufwand liegt beim Verteilen des
CA-Zertifikats auf alle Geräte.

### Phase 6 — NAS/UGOS-Härtung

**Ziel:** Das UGREEN-NAS wird bewusst nicht per Ansible verwaltet — kein
automatisches Patch-Management, keine dokumentierte Firewall-/2FA-Härtung
für das Admin-Panel des NAS selbst.

**Ansatz:** Checkliste als neue Doku (`docs/NN-nas-hardening.md`): Auto-Update
im UGOS-Panel aktivieren, Admin-2FA einschalten, Web-Admin-UI nicht
LAN-weit ohne Not exponieren, unnötige UGOS-Dienste deaktivieren. Rein
manuell, kein Ansible (bewusste bestehende Design-Entscheidung, siehe
[capulus-core/00000_Hardware/00001_NasStorage.md](../00000_Hardware/00001_NasStorage.md)).

**Risiko:** keins — reine Doku + manuelle Klicks im NAS-Panel.

### Phase 7 — Secrets-Rotation & Security-Alerting

**Status (13.08.2026): Punkt 1 umgesetzt (auf Nutzerwunsch vor Phase 6
vorgezogen), verifiziert bis auf den finalen n8n-Import.** Statt einer
reinen Doku-Checkliste: ein n8n-Workflow, der einmal jährlich automatisch
ein Zammad-Ticket eröffnet. Vollständige Doku, Rotations-Checkliste je
Secret und Import-Anleitung: [capulus-core/06000_Sicherheit/06005_SecretsRotation.md](06005_SecretsRotation.md).

**Ziel:** Keine dokumentierte Rotationskadenz für Ansible-Vault-Passwort,
restic-Passwort, ArgoCD-Admin-PW, Sealed-Secrets-Key. Kein Alerting auf
sicherheitsrelevante Events (UFW-Denies, CrowdSec-Bans, gehäufte
Login-Fehlschläge auf den geschützten Diensten).

**Ansatz:**
1. **[Erledigt]** Rotations-Checkliste mit empfohlenem Turnus je Secret
   (capulus-core/06000_Sicherheit/06005_SecretsRotation.md) — plus aktive jährliche Erinnerung statt nur passiver Doku:
   n8n-Workflow (`yearly-secrets-rotation-reminder.json`, nativer
   Zammad-Node) eröffnet automatisch ein Ticket in `Support::Administration`.
   Muss noch manuell in n8n importiert + aktiviert werden (siehe capulus-core/06000_Sicherheit/06005_SecretsRotation.md).
2. **[Offen]** CrowdSec-Ban-Events (aus Phase 1) über den bestehenden
   ntfy-Bridge-Mechanismus ausliefern — keine neue Infrastruktur
   nötig, nur eine weitere Alert-Quelle an den bestehenden Stack anhängen.

**Risiko:** gering, additiv zum bestehenden Monitoring.

### Phase 8 — Authentik SSO vor allen Apps mit Login

**Status: umgesetzt (Authentik seit 06.09.2026 live), im Oktober 2026 wieder aus dem Repo entfernt.** Authelia lief als Zwischenlösung
(SQLite, kein Postgres/Redis wie beim ursprünglichen Authentik-Setup),
schützte Uptime Kuma und Mealie per Traefik-ForwardAuth und wurde
vollständig durch Authentik ersetzt.
Historischer Kontext zu Authelia: [capulus-core/0a000_Planung/0a001_AutheliaSso.md](../0a000_Planung/0a001_AutheliaSso.md).
Es gibt aktuell kein zentrales SSO, jede App nutzt ihren eigenen Login.

**Ziel:** Eine zentrale Anmeldung (+2FA für Admin-Tools) statt pro App
eigener, unabhängiger Zugangsdaten — inkl. der Möglichkeit, bei Verdacht auf
ein kompromittiertes Passwort zentral zu reagieren.

**Risiko:** gering pro Batch (gestaffelter Rollout mit Verifikation
dazwischen, analog Phase 3). Vaultwarden, Pacman und MediaMTX bleiben
bewusst ausgenommen (native Clients bzw. öffentlicher Zweck).

---

## Reihenfolge-Empfehlung

Phase 3 → 4 → 5 → 6 → 7 → (8 optional). Phase 6 kann jederzeit
zwischengeschoben werden (rein manuell, keine Abhängigkeiten). Vor Phase 3
und 4 jeweils sicherstellen, dass der Cluster in einem stabilen,
vollständig verifizierten Zustand ist — siehe die offenen Punkte in
[capulus-core/06000_Sicherheit/06001_Incident20260812.md](06001_Incident20260812.md), die vor
weiteren strukturellen Cluster-Änderungen abgeschlossen sein sollten.
