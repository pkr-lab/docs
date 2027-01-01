# Installation

## Voraussetzungen

| Anforderung | Details |
|------------|---------|
| Windows | Windows 10 oder Windows 11 (Client) |
| PowerShell | 5.1 oder 7.x |
| Rechte | Lokale Administratorrechte für Systemeingriffe |
| Internet | Für Updates und Modul-Installation (PSWindowsUpdate, HPCMSL) |
| OneDrive/SharePoint | Sync-Quelle für den Watchdog (`WatchdogQuelle` in `Konfiguration.psd1`) |

## Setup

1. Den Inhalt von `powershell/` (bzw. des Release-ZIPs) in die Sync-Quelle legen: SharePoint/OneDrive-Ordner `Win11_C`, darin `Software\Scripte\`.
2. Dort `Konfiguration.example.psd1` nach `Konfiguration.psd1` kopieren und ausfüllen ([Konfiguration](00002_Konfiguration.md#lokale-konfiguration-konfigurationpsd1)). Die Datei ist nicht im Repo und nicht im ZIP.
3. Auf dem Client `Win11_C` einmalig nach `C:\Users\Public\10020115_WinScripts\Win11_C` kopieren. Der Watchdog liest seine Quelle aus der Kopie von `Konfiguration.psd1` neben sich.
4. Einmalig als normaler Benutzer den Watchdog einrichten:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\Ausfuehrung\WatchDogInstall.ps1
```

Das Skript legt die geplante Aufgabe `GPO-Watchdog` an und trägt den Run-Key `GPOWatchdogStarter` ein. Ab der nächsten Anmeldung kopiert der Watchdog die Skripte nach `C:\Users\Public\10020115_WinScripts\Win11_C\` und führt sie aus.

Die Erst-Einrichtung eines Clients erledigt `StartUp\10020115_Win_A_Install.ps1`, siehe [startup.md](../01000_Nutzung/01006_Startup.md).


## Schutz des Skriptordners

Die geplanten Aufgaben laufen mit hohen Rechten. Deshalb setzen `StartupTaskInstall.ps1`, der Watchdog (wenn er erhöht läuft) und `WatchDogInstall.ps1` (als Administrator) die Rechte auf `C:\Users\Public\10020115_WinScripts`: Administratoren und SYSTEM schreiben, Benutzer lesen nur. Ausnahme ist `Logs`.

- Reihenfolge: `Win11_C` kopieren, dann `StartupTaskInstall.ps1` als Administrator, dann `WatchDogInstall.ps1`.
- Der angemeldete Benutzer muss lokale Administratorrechte haben. Sonst kann der Watchdog den Ordner nicht mehr neu kopieren.
- Prüfen: `icacls C:\Users\Public\10020115_WinScripts` darf für `Benutzer` nur `(RX)` zeigen.
- Die Sync-Quelle (`WatchdogQuelle`) bleibt vertrauenswürdig zu halten: Wer dort schreibt, bestimmt, was mit hohen Rechten läuft.

## Fehlersuche

| Symptom | Ursache | Lösung |
|---|---|---|
| Watchdog startet nach der Einrichtung nicht | als Administrator eingerichtet (Run-Key im falschen Profil) | `WatchDogInstall.ps1` als normaler Benutzer wiederholen, [Ausführung: Fehlersuche](../01000_Nutzung/01001_Ausfuehrung.md#fehlersuche) |
| Skripte werden blockiert | Execution Policy | `-ExecutionPolicy Bypass` (nur für den Prozess) |
| Nichts wird kopiert | Sync-Quelle nicht vorhanden oder nicht lokal verfügbar | [Debugging](../02000_Entwicklung/02001_Debugging.md#fehlermeldungen) |
| `Abbruch: Konfigurationsdatei fehlt: …` im Watchdog-Log | Schritt 2 oder 3 fehlt | `Konfiguration.psd1` anlegen und ins Ziel kopieren |
