# StartUp – Skripte für Login-Initialisierung

Skripte in diesem Ordner werden **vom Watchdog-Task ausgeschlossen** und daher **nicht automatisch** bei jedem Login ausgeführt. Sie sind für spezielle Zwecke (Erst-Einrichtung, Login-Meldungen) gedacht.

## Dateien

| Skript | Zweck | Ausführung | Admin? |
|--------|-------|-----------|--------|
| `10020115_Win_A_Install.ps1` | Erst-Einrichtung: Verzeichnisse + Software-Inventur | Einmalig manuell | Nein |
| `10020115_Win_S_MessageWLAN.ps1` | WLAN-Erinnerungs-Popup nach X Tagen ohne WLAN | Per Scheduled Task | Nein |
| `10020115_Win_S_Startup.ps1` | Beim Windows-Start: Hintergrund und Sperrbildschirm setzen, Windows-, Store- und Software-Updates | Per Scheduled Task (Systemstart, SYSTEM) | Ja |
| `10020115_Win_S_Watchdog.ps1` | **Hauptprozess:** Dateien synchronisieren + alle Skripte ausführen | Per Scheduled Task (Login) | Ja |

---

## `10020115_Win_S_Watchdog.ps1`

**Zweck:** Herzstück des Systems. Läuft bei jedem Benutzer-Login.

**Ablauf:**
1. `Logging.psm1` und `Common.psm1` aus dem Ordner über dem Watchdog laden. Die Module bleiben im Speicher, auch wenn Schritt 4 ihre Dateien löscht.
2. Sync-Quelle aus `WatchdogQuelle` in `Konfiguration.psd1` lesen ([Konfiguration](../00000_Einrichtung/00002_Konfiguration.md#lokale-konfiguration-konfigurationpsd1)), ohne Wert Abbruch mit Exit 1
3. Internetverbindung prüfen (5 Versuche, je 10 Sek.), ohne Verbindung `10020115_Win_S_MessageWLAN.ps1` starten und beenden
4. Quelldateien von SharePoint/OneDrive-Sync nach `C:\Users\Public\10020115_WinScripts\Win11_C` kopieren
5. Alle `.ps1`-Skripte in Unterordnern von `Software\Scripte\` ausführen, außer in `StartUp\` und `Ausfuehrung\`. Skripte direkt in `Software\Scripte\` (z. B. `SSH_toMac.ps1`) startet der Watchdog nicht.
6. Exit-Code jedes Kindskripts auswerten: `0` ergibt `Fertig: <Skript>`, alles andere `Fehler in <Skript>: Exit-Code <n>`

Die Skripte liegen als UTF-8 mit BOM im Repo, eine Umwandlung der Kodierung zur Laufzeit gibt es nicht mehr.

**Einrichten:** Über `Ausfuehrung\WatchDogInstall.ps1` (als normaler Benutzer ausführen). Vorher muss `Win11_C` einmal vollständig nach `C:\Users\Public\10020115_WinScripts\Win11_C` kopiert sein, einschließlich `Software\Scripte\Konfiguration.psd1`.

---

## `10020115_Win_S_Startup.ps1`

**Zweck:** Läuft bei jedem Windows-Start als `SYSTEM` und hält das Gerät aktuell: Personalisierung für alle Benutzer und alle Updates in einem Lauf. Der Ordner `StartUp\` ist vom Watchdog ausgeschlossen, das Skript startet deshalb nur über die Aufgabe aus [`StartupTaskInstall.ps1`](01001_Ausfuehrung.md#startuptaskinstallps1).

**Parameter:**

| Parameter | Standard | Wirkung |
|---|---|---|
| `-Hintergrund` | `C:\Users\Public\10020115_WinScripts\Win11_C\Bilder\Hintergrund\Desktop.png` | Desktop-Hintergrundbild |
| `-Sperrbildschirm` | `...\Bilder\Hintergrund\Sperrbildschirm.png` | Sperrbildschirmbild |
| `-Sperren` | aus | Benutzer können Hintergrund und Sperrbildschirm nicht ändern |
| `-KeineUpdates` | aus | überspringt alle Update-Schritte |
| `-KeinePersonalisierung` | aus | überspringt Hintergrund und Sperrbildschirm |

**Ablauf:**
1. `Logging.psm1` und `Common.psm1` aus dem Ordner über dem Skript laden, Log `startup_<datum>_<uhrzeit>.log` beginnen
2. **Hintergrund:** Bild für angemeldete Benutzer direkt in `HKEY_USERS\<SID>` setzen. Alle anderen lokalen Profile und das Standardprofil (`Users\Default`) bekommen es über die temporär geladene `NTUSER.DAT`, damit auch neue Benutzer das Bild erhalten. Mit `-Sperren` setzen zusätzlich die Richtlinien `Wallpaper`, `WallpaperStyle` und `NoChangingWallPaper`, ohne `-Sperren` werden sie entfernt.
3. **Sperrbildschirm:** Richtlinie `LockScreenImage` (Enterprise/Education) und `PersonalizationCSP` (auch Pro) auf `HKLM` setzen, mit `-Sperren` zusätzlich `NoChangingLockScreen`
4. **Internetprüfung** gegen `http://www.msftconnecttest.com/connecttest.txt` (10 Versuche, je 15 Sek.). Ohne Verbindung entfallen die drei Update-Schritte, der Lauf endet mit Fehler.
5. **Windows-Updates** inklusive optionaler Updates und Treiber über PSWindowsUpdate und Microsoft Update (Modul wird bei Bedarf installiert)
6. **Store-Apps:** Update-Suche des Microsoft Stores anstoßen, danach läuft sie im Hintergrund weiter
7. **Software:** `winget upgrade --all` mit `--include-unknown`. Als `SYSTEM` liegt `winget` nicht im PATH, das Skript sucht die neueste Version im App-Installer-Paket unter `Program Files\WindowsApps`.

Hintergrund und Sperrbildschirm wirken ab der nächsten Anmeldung. Windows startet nie von selbst neu, ein nötiger Neustart steht nur im Log. Jeder Schritt läuft für sich: Ein Fehler wird geloggt, die übrigen Schritte laufen weiter. Am Ende steht Exit `1`, wenn mindestens ein Schritt gescheitert ist, sonst `0`.

**Was wird geändert:**
- Registry: `Control Panel\Desktop`, `...\Policies\System`, `...\Policies\ActiveDesktop` je Benutzer-Hive sowie `HKLM\SOFTWARE\Policies\Microsoft\Windows\Personalization` und `...\PersonalizationCSP`
- PSWindowsUpdate (falls fehlend), Windows-, Treiber-, Store- und winget-Updates
- Log: `C:\Users\Public\10020115_WinScripts\Logs\startup_<datum>_<uhrzeit>.log`

```powershell
# Von Hand testen (Administrator-PowerShell)
.\10020115_Win_S_Startup.ps1 -KeineUpdates                  # nur Personalisierung
.\10020115_Win_S_Startup.ps1 -KeinePersonalisierung         # nur Updates
.\10020115_Win_S_Startup.ps1 -Sperren                       # Änderung durch Benutzer verhindern
```

> Die Richtlinien-Variante ([`10020115_Win_R_Personalisierung.ps1`](../02000_Entwicklung/02002_Richtlinien.md)) und `10020115_Win_UpdateScript.ps1` ([Update](01007_Update.md)) bleiben bestehen und laufen weiter über den Watchdog beim Login. Das Startskript ersetzt sie nicht, es erledigt dasselbe zusätzlich beim Systemstart und auch für Benutzer, die sich nie anmelden.

---

## `10020115_Win_S_MessageWLAN.ps1`

**Zweck:** Zeigt eine Erinnerungs-Meldebox an, wenn der PC länger als N Tage nicht im WLAN war.

**Parameter (im Skript änderbar):**

| Variable | Standard | Beschreibung |
|----------|---------|--------------|
| `$threshold` | `20` | Tage ohne WLAN bis zur Meldung |
| `$counterFile` | `...\WLANCounter.txt` | Datei zum Speichern des Tages-Zählers |

**Was wird geändert:**
- Zähldatei: `C:\Users\Public\10020115_WinScripts\10020115_Win_R_WLANCounter.txt`
- Kein Systemeingriff; nach Bestätigung wird Zähler zurückgesetzt

---

## `10020115_Win_A_Install.ps1`

**Zweck:** Erste-Einrichtung eines neuen Geräts.

**Aktionen:**
- Erstellt Basisverzeichnisse (`Logs`, `Win11_C`)
- Erstellt Software-Inventur im Log

```powershell
# Einmalig auf neuem Gerät ausführen
.\10020115_Win_A_Install.ps1
```

---

## Fehlersuche

Die Meldungen aller Skripte sammelt [Debugging und Fehlersuche](../02000_Entwicklung/02001_Debugging.md), die Logdateien liegen unter `C:\Users\Public\10020115_WinScripts\Logs\`. Der Watchdog protokolliert in eine eigene Datei je Lauf (`log_<datum>_<uhrzeit>.log`) und nutzt dafür `Logging.psm1`.

| Skript | Symptom | Ursache und Lösung |
|---|---|---|
| Watchdog | `Keine Internetverbindung nach 5 Versuchen.` | Prüfung gegen `https://www.google.com/generate_204` scheitert (Netz, Proxy, Firewall), Lauf endet mit Exit 1 |
| | `Abbruch: Konfigurationsdatei fehlt: …` / `Abbruch: Konfigurationsdatei … ohne Wert fuer: WatchdogQuelle` | `Konfiguration.psd1` fehlt im Zielordner oder ist unvollständig, siehe [Konfiguration](../00000_Einrichtung/00002_Konfiguration.md#fehlersuche) |
| | `Quellpfad existiert nicht: <pfad>` | `WatchdogQuelle` zeigt ins Leere (OneDrive nicht synchron, anderer Benutzername) |
| | `Loeschen des Zielordners fehlgeschlagen` / `Kopiervorgang fehlgeschlagen` | Dateien gesperrt oder Quelle nicht lokal verfügbar (OneDrive „Dateien bei Bedarf“) |
| | `Message-Script nicht gefunden (…)` | `StartUp\10020115_Win_S_MessageWLAN.ps1` fehlt in Quelle und Ziel |
| | `Fehler in <Skript>: Exit-Code <n>` | Kindskript ist mit Fehler beendet, Details im Log des Kindskripts ([Debugging](../02000_Entwicklung/02001_Debugging.md#wichtige-verhaltensweisen-des-watchdogs)) |
| Startup | `Hintergrundbild nicht gefunden: <pfad>` / `Sperrbildschirmbild nicht gefunden: <pfad>` | Bilddatei fehlt unter `Win11_C\Bilder\Hintergrund`, `-Hintergrund` bzw. `-Sperrbildschirm` setzen oder Bilder synchronisieren |
| | `Hive konnte nicht geladen werden (Profil in Benutzung?): <sid>` | `NTUSER.DAT` ist gesperrt, das Profil wird beim nächsten Start übernommen |
| | `Keine Internetverbindung - Updates uebersprungen.` | Prüfung gegen `msftconnecttest.com` scheitert 10-mal, Lauf endet mit Exit 1 |
| | `Windows-Updates fehlgeschlagen: …` | PSGallery nicht erreichbar oder Dienst `wuauserv` gestört, siehe [Debugging](../02000_Entwicklung/02001_Debugging.md#update-programme-software) |
| | `winget nicht gefunden - Software-Updates werden uebersprungen.` | App Installer fehlt oder noch nicht für `SYSTEM` bereitgestellt |
| | `Ein Neustart ist erforderlich, um die Updates abzuschliessen.` | nur Hinweis, Windows startet nicht selbst neu |
| | Aufgabe läuft, aber nichts passiert | `Get-ScheduledTask -TaskName "Windows-Startskript"`, `Get-ScheduledTaskInfo` (letztes Ergebnis), Log `startup_*.log` lesen |
| MessageWLAN | Box erscheint nie oder sofort | Zählweise: [Debugging](../02000_Entwicklung/02001_Debugging.md#wlan-erinnerung-10020115_win_s_messagewlanps1) |
| Win_A_Install | `Verzeichnis konnte nicht erstellt werden: …` | Rechte unter `C:\Users\Public` |
| | `Registry-Pfad nicht gefunden: …`, `Keine klassischen Programme gefunden.` | Inventur liefert nichts, Registry prüfen |
