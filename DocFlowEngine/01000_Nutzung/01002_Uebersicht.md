# DocFlowEngine – Dokumentation

Diese Detail-Dokumentation ergänzt die Kurzanleitung im [Haupt-README](../index.md).
Sie ist nach Themen aufgeteilt:

- [Compatibility-und-Admin-Rechte.md](../02000_Entwicklung/02001_CompatibilityUndAdminRechte.md) - Nachweis: läuft alles mit reinem PowerShell 5.1 und ohne Admin-Rechte?
- [Configuration.md](../00000_Einrichtung/00002_Konfiguration.md) - Alle Optionen von `config/docflow-config.psd1` im Detail
- [Module-Reference.md](../02000_Entwicklung/02006_ModuleReference.md) - Funktionsreferenz der Teilmodule unter `scripts/DocFlowEngine/`
- [Implementation-Notes.md](../02000_Entwicklung/02004_ImplementationNotes.md) - Begründungen für nicht-offensichtliche Implementierungsentscheidungen im Code
- [Logging.md](../02000_Entwicklung/02005_Logging.md) - Log-Level, Log-Format, Verhalten im DryRun
- [Debugging.md](../02000_Entwicklung/02002_Debugging.md) - Fehlermeldungen, Fehlersuche, lokales Debugging
- [Testing.md](../02000_Entwicklung/02008_Testing.md) - Pester-Tests installieren und ausführen

Weiterführende Konzeptdokumente (in Ordner [konzepte/](../02000_Entwicklung/02007_MultiMachineSetup.md), getrennt von der übrigen
Detail-Dokumentation, da sie eigenständige Entscheidungsdokumente sind):

- [Konzepte/MULTI-MACHINE-SETUP.md](../02000_Entwicklung/02007_MultiMachineSetup.md) - Betrieb auf mehreren Rechnern
- [Konzepte/ERWEITERUNGSKONZEPT.md](../02000_Entwicklung/02003_Erweiterungskonzept.md) - Herleitung der Pro-Datei-Hinweise, des "Korrigiert"-Rücklaufs, der Präfix/Suffix-Whitelist und der Modularisierung
