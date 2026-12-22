# Richtlinien – Windows-Policy- und GPO-Konfiguration

Skripte zur Konfiguration von Windows-Richtlinien via Registry (ADMX-konform).
Werden automatisch vom Watchdog bei jedem Login ausgeführt.

> ⚠️ Die meisten Skripte benötigen **Administratorrechte** (HKLM-Schreibzugriff).

## Dateien

| Skript | Zweck | Admin? |
|--------|-------|--------|
| `10020115_Win_R_Firewall.ps1` | Windows-Firewall: alle Profile an, eingehend blockieren, Ping erlauben, RDP nur mit `RdpErlauben` | Ja |
| `10020115_Win_R_Passwort.ps1` | PIN-Komplexität (Windows Hello) | Ja |
| `10020115_Win_R_Personalisierung.ps1` | Desktop- und Sperrbildschirm-Hintergrund sperren | Ja |
| `10020115_Win_R_SoftwareInstallUninstall.ps1` | Software-Richtlinien zurücksetzen (Rollback) | Ja |
| `10020115_Win_R_SystemHilfe.ps1` | OEM-Branding und Legal Notice | Ja |
| `10020115_Win_R_WinInstallStore.ps1` | Microsoft Store deaktivieren | Ja |

---

## `10020115_Win_R_Firewall.ps1`

**Zweck:** Schaltet die Windows-Firewall für Domain, Private und Public ein und setzt eingehend auf Blockieren, ausgehend auf Erlauben. Aktiviert die Ping-Regeln (`FPS-ICMP4-ERQ-In`, `FPS-ICMP6-ERQ-In`) und härtet das Public-Profil.

**Remotedesktop:** Die Regel `Remotedesktop-UserMode-In-TCP` schaltet das Skript nur ein, wenn in `Konfiguration.psd1` `RdpErlauben = $true` steht ([Konfiguration](../00000_Einrichtung/00002_Konfiguration.md#lokale-konfiguration-konfigurationpsd1)). Der Standard ist aus. Eine früher aktivierte RDP-Regel schaltet das Skript nicht ab, dafür von Hand:

```powershell
Disable-NetFirewallRule -Name "Remotedesktop-UserMode-In-TCP"
```

---

## `10020115_Win_R_Passwort.ps1`

**Zweck:** Setzt PIN-Komplexitätsregeln für Windows Hello via Registry.

**Was wird geändert:**
- `HKLM:\SOFTWARE\Policies\Microsoft\PassportForWork\PINComplexity`
- Mindestlänge: 8 Zeichen
- Ablauf: 180 Tage
- Groß-/Kleinbuchstaben, Ziffern, Sonderzeichen: Pflicht

```powershell
.\10020115_Win_R_Passwort.ps1
```

---

## `10020115_Win_R_Personalisierung.ps1`

**Zweck:** Setzt Organisations-Hintergründe für Desktop und Sperrbildschirm und sperrt Benutzern das Ändern.

**Was wird geändert:**
- `HKCU\...\Policies\Explorer`, `\System`, `\ActiveDesktop`
- `HKLM:\SOFTWARE\Policies\Microsoft\Windows\Personalization`
- Startet Explorer neu (damit Hintergrund sofort sichtbar)

**Bildpfade:** `C:\Users\Public\10020115_WinScripts\Win11_C\Bilder\Hintergrund\`

---

## `10020115_Win_R_SoftwareInstallUninstall.ps1`

**Zweck:** Rollback – entfernt alle Software-Beschränkungsrichtlinien und stellt Windows-Standard wieder her.

**Was wird entfernt:**
- SRP (Software Restriction Policies) aus `HKLM`
- `SettingsPageVisibility`, `BlockRemoval`, `NoAddRemovePrograms`, `DisableProgramsControlPanel` aus `HKCU`

---

## `10020115_Win_R_SystemHilfe.ps1`

**Zweck:** OEM-Branding (Systemeigenschaften → Support-Info) und Legal Notice am Anmeldebildschirm.

**Was wird geändert:**
- `HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\OEMInformation` (Hersteller, Modell, Support)
- `HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon` (Legal Notice)
- `HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters` (Computerbeschreibung)

**Konfiguration:** Die Support-Telefonnummer kommt aus `SupportTelefon` in `Konfiguration.psd1`. Ohne den Wert bricht das Skript ab, ohne etwas zu setzen.

---

## `10020115_Win_R_WinInstallStore.ps1`

**Zweck:** Deaktiviert den Microsoft Store per Gruppenrichtlinie.

**Was wird geändert:**
- `HKLM:\SOFTWARE\Policies\Microsoft\WindowsStore\RemoveWindowsStore = 1`

**Rollback:**
```powershell
Remove-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\WindowsStore" -Name "RemoveWindowsStore"
```

---

## Fehlersuche

Die Meldungen aller Skripte sammelt [Debugging und Fehlersuche](02001_Debugging.md), die Logdateien liegen unter `C:\Users\Public\10020115_WinScripts\Logs\`. Alle Richtlinien-Skripte brechen mit `Administratorrechte erforderlich.` ab, wenn sie nicht erhöht laufen (der Watchdog-Task läuft mit `-RunLevel Highest`). Die vollständige Meldungstabelle steht im Abschnitt [Richtlinien](02001_Debugging.md#richtlinien-administrator-nötig).

| Skript | Meldung | Ursache und Lösung |
|---|---|---|
| Passwort | `Fehler beim Erstellen des Registry-Pfads: …`, `Fehler beim Setzen der PIN-Komplexitaet: …` | HKLM-Schreibzugriff verweigert |
| WinInstallStore | `Fehler beim Deaktivieren des Stores: …` | wie oben |
| SoftwareInstallUninstall | `Fehler beim Entfernen von SRP: …`, `Konnte nicht entfernen: <name> …` | Registry-Schlüssel gesperrt |
| Personalisierung | `Benutzer-Hintergrund nicht gefunden: <pfad>`, `Sperrbildschirmbild nicht gefunden: <pfad>` | Bilddatei fehlt (`$UserWallpaper`, `$LockImageScreen`) |
| | `Fehler beim Setzen der ADMX-Richtlinien: …` | Rechte oder Pfad |
| SystemHilfe | `OEM-Logo nicht gefunden (wird uebersprungen): <pfad>` | `$LogoPath` prüfen, Branding läuft ohne Logo |
| | `Fehler beim OEM-Branding: …`, `Fehler beim Setzen der Legal Notice: …` | Registry-Rechte |
| | `Konfiguration nicht verwendbar: …` | `SupportTelefon` fehlt in `Konfiguration.psd1` |
| Firewall | `Fehler beim Aktivieren der Firewall: …`, `Fehler beim Setzen der Standardregeln: …` | `Set-NetFirewallProfile` abgelehnt, Fremd-Firewall |
| | `Firewall-Regel nicht gefunden (uebersprungen): …` | Regel existiert in dieser Windows-Version nicht, Warnung |
| | `RDP-Regel wird nicht aktiviert (…)` | gewollt, solange `RdpErlauben` nicht `$true` ist |
| alle | Wirkung erst nach Neustart | OEM-Branding und Store-Einstellung brauchen einen Neustart, Rückbau: [Rollback](../01000_Nutzung/01004_Nutzung.md#rollback) |
