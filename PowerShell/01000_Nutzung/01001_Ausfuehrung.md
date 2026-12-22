# Ausführung – Hilfsskripte für Einrichtung & Deployment

Dieser Ordner (`Ausfuehrung/`) enthält Skripte, die **einmalig oder manuell** ausgeführt werden. Der Watchdog schließt den Ordner aus.

## Dateien

| Skript | Zweck | Als Admin? |
|--------|-------|-----------|
| `DateienSendenVM.ps1` | Dateien in Hyper-V-VM kopieren, GPO Export/Import | Ja |
| `StartupTaskInstall.ps1` | Startskript als geplante Aufgabe für jeden Windows-Start registrieren | Ja |
| `WatchDogInstall.ps1` | Watchdog als geplante Aufgabe registrieren | Nein (Benutzerkontext!) |

---

## `DateienSendenVM.ps1`

**Zweck:** Interaktives Hilfsskript für die Arbeit mit der Hyper-V-Testmaschine.

**Funktionen:**
- Datei vom Host in die VM kopieren (Hyper-V Guest Services)
- Hyper-V Local Account Dialog öffnen
- GPO exportieren (Backup)
- GPO importieren (Restore)

**Voraussetzungen:**
- Hyper-V-Feature aktiviert
- RSAT: GroupPolicy-Modul (für GPO-Befehle)
- Administratorrechte

```powershell
# Interaktiv ausführen
.\DateienSendenVM.ps1

# Mit eigenen Parametern
.\DateienSendenVM.ps1 -VMName "MeineVM" -GpoName "MeineGPO" -GpoBackupPath "D:\GPO-Backups"
```

Ohne `-DestinationInVM` bildet Aktion 1 das Ziel aus `VmBenutzer` in `Konfiguration.psd1` (`C:\Users\<VmBenutzer>\Desktop\PowerShell.zip`).

---

## `StartupTaskInstall.ps1`

**Zweck:** Registriert [`10020115_Win_S_Startup.ps1`](01006_Startup.md#10020115_win_s_startupps1) als geplante Aufgabe, die bei jedem Windows-Start als `SYSTEM` läuft.

**Parameter:**

| Parameter | Standard | Wirkung |
|---|---|---|
| `-TaskName` | `Windows-Startskript` | Name der Aufgabe |
| `-ScriptPath` | `C:\Users\Public\10020115_WinScripts\Win11_C\Software\Scripte\StartUp\10020115_Win_S_Startup.ps1` | Pfad zum Startskript |
| `-Sperren` | aus | reicht `-Sperren` an das Startskript weiter (Benutzer können Hintergrund und Sperrbildschirm nicht ändern) |

**Eigenschaften der Aufgabe:**
- Trigger: beim Systemstart, **2 Minuten verzögert** (Zeit für Netzwerk und Dienste)
- Konto: `SYSTEM`, höchste Rechte; Aufruf mit `-NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden`
- läuft auch im Akkubetrieb, holt einen verpassten Start nach, startet keine zweite Instanz parallel, Zeitlimit 3 Stunden
- ein erneuter Aufruf ersetzt eine vorhandene Aufgabe

> ⚠️ **Wichtig:** Im Gegensatz zu `WatchDogInstall.ps1` in einer **PowerShell als Administrator** ausführen (`#Requires -RunAsAdministrator`). Fehlt das Startskript am Zielpfad, legt das Skript die Aufgabe trotzdem an und warnt. Die Datei muss spätestens zum nächsten Start dort liegen.

```powershell
# Administrator-PowerShell
.\Ausfuehrung\StartupTaskInstall.ps1
.\Ausfuehrung\StartupTaskInstall.ps1 -Sperren

# Sofort testen
Start-ScheduledTask -TaskName "Windows-Startskript"
```

**Rollback:**
```powershell
Unregister-ScheduledTask -TaskName "Windows-Startskript" -Confirm:$false
```

---

## `WatchDogInstall.ps1`

**Zweck:** Registriert den Watchdog (`10020115_Win_S_Watchdog.ps1`) als geplante Aufgabe, die bei jedem Benutzer-Login automatisch startet.

> ⚠️ **Wichtig:** Muss im **interaktiven Benutzerkontext** ausgeführt werden – NICHT als Administrator. Der Run-Key und der Task werden im Benutzerprofil angelegt.

**Was wird geändert:**
- Neuer Scheduled Task `GPO-Watchdog` (ohne Trigger, per Run-Key gestartet)
- Registry-Eintrag: `HKCU\...\Run\GPOWatchdogStarter`

```powershell
# Standard-Ausführung (normales PowerShell-Fenster, nicht "Als Administrator")
.\WatchDogInstall.ps1

# Mit abweichendem Skriptpfad
.\WatchDogInstall.ps1 -ScriptPath "C:\MeinPfad\Watchdog.ps1"
```

**Rollback:**
```powershell
Unregister-ScheduledTask -TaskName "GPO-Watchdog" -Confirm:$false
Remove-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" -Name "GPOWatchdogStarter"
```

---

## Fehlersuche

Die Meldungen aller Skripte sammelt [Debugging und Fehlersuche](../02000_Entwicklung/02001_Debugging.md), die Logdateien liegen unter `C:\Users\Public\10020115_WinScripts\Logs\`.

| Skript | Symptom | Ursache und Lösung |
|---|---|---|
| `WatchDogInstall.ps1` | `Kein interaktiver Benutzer erkannt …` (Exit 1) | kein angemeldeter Benutzer (zum Beispiel per Remote-Sitzung ohne Anmeldung), im Benutzerkontext starten |
| | Warnung `Dieses Skript läuft als Administrator …` | als normaler Benutzer starten, sonst landen Run-Key und Task im Admin-Profil |
| | Warnung `Watchdog-Skript nicht gefunden: <pfad>` | Standardpfad existiert noch nicht, Skripte zuerst kopieren oder `-ScriptPath` setzen |
| | `Fehler beim Registrieren der Aufgabe: …` (Exit 2) | fehlende Rechte für die Aufgabenplanung |
| | Watchdog läuft nach dem Login nicht | `Get-ScheduledTask -TaskName GPO-Watchdog`, `Get-ItemProperty HKCU:\Software\Microsoft\Windows\CurrentVersion\Run -Name GPOWatchdogStarter` |
| `StartupTaskInstall.ps1` | Meldung zu `#requires` … Administrator (`#Requires -RunAsAdministrator`) | PowerShell als Administrator starten |
| | Warnung `Startskript nicht gefunden: <pfad>` | Skripte zuerst nach `Win11_C` kopieren oder `-ScriptPath` setzen, die Aufgabe ist trotzdem angelegt |
| | Aufgabe startet nicht | `Get-ScheduledTaskInfo -TaskName "Windows-Startskript"`, Verlauf der Aufgabe, Log `startup_*.log` |
| `DateienSendenVM.ps1` | `Quelldatei nicht gefunden: <pfad>` | `-SourceZip` setzen |
| | `Copy-VMFile` scheitert | Hyper-V-Gastdienste in der VM aktivieren, VM läuft? |
| | `Backup-GPO`/`Import-GPO` nicht gefunden | RSAT: Modul GroupPolicy installieren, als Administrator ausführen |
| | `Ungültige Eingabe.` | gültige Menünummer wählen |
