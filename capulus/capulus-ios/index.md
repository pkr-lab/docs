# Homeserver Dashboard (iOS)

SwiftUI-App für iPhone und iPad. Sie zeigt Alarme, Host-Metriken und Dienststatus des Capulus-Homelabs, steuert Helligkeit und Wake/Shutdown der Server und bietet einen zweiten Modus „Alltag“ mit Wetter, Rhein-Pegel, Tankstellenpreisen und Nachrichten.

Repository: [pkr-lab/capulus-ios](https://github.com/pkr-lab/capulus-ios). Das Backend ist `carplay-api` im TECH-Cluster von [capulus-core](../capulus-core/index.md) ([Dienst](../capulus-core/02000_Tech/02800_Geraete/02802_CarplayApi/index.md), [Hintergründe](../capulus-core/09000_Hintergruende/09008_CarplayApiUndIosApp.md)). Trotz des Namens der API enthält die App kein CarPlay: Szene, Entitlement und `CarPlay.framework` sind entfernt.

---

## Einordnung

```mermaid
flowchart LR
    app["Homeserver Dashboard (iOS)"] -->|"HTTPS + Bearer-Token, Root-CA gepinnt"| api["carplay-api (TECH-Cluster)"]
    app -->|"HTTPS über Tailscale, Root-CA gepinnt"| wol["WoL-Agent auf dem Banana Pi (Vereinsheim)"]
    app -->|"HTTPS, System-Trust"| ext["Open-Meteo, Pegelonline, Tankerkönig, Tagesschau, Heise, WELT"]
    api --> ntfy["ntfy (Alarme)"]
    api --> vm["VictoriaMetrics (Host-Metriken, Traefik-Rate)"]
    api --> kuma["Uptime-Kuma (Dienststatus)"]
    api --> power["power-agent (Homeserver: Helligkeit, Shutdown, WoL)"]
    api --> gh["ConfigMap updates.json (befüllt vom github-release-watcher)"]
```

| Teil | Wo | Doku |
|---|---|---|
| App | dieses Repo | diese Seiten |
| Backend `carplay-api` | [capulus-core](https://github.com/pkr-lab/capulus-core/tree/main/argocd/apps/tech/carplay-api) | [carplay-api](../capulus-core/02000_Tech/02800_Geraete/02802_CarplayApi/index.md) |
| power-agent (Host-Dienst) | [capulus-ansible](https://github.com/pkr-lab/capulus-ansible/tree/main/roles/power_agent) | [Rolle power_agent](../capulus-ansible/00000_Hardware/00100_Energie/00104_PowerAgent/index.md) |
| WoL-Agent auf dem Banana Pi | [capulus-ansible](https://github.com/pkr-lab/capulus-ansible/tree/main/roles/banana_pi_kiosk) | [Vereinsheim-Alarmmonitor](../capulus-ansible/00000_Hardware/00200_Kiosks/00202_VereinsheimAlarmmonitor/index.md), [Rolle banana_pi_kiosk](../capulus-ansible/00000_Hardware/00200_Kiosks/00201_InfotafelKiosk/00001_RolleBananaPiKiosk.md) |
| Root-CA | `Resources/homeserver-root-ca.pem` (Kopie von `pki/homeserver-root-ca.pem` in capulus-core) | [Internes TLS](../capulus-core/06000_Sicherheit/06004_InternalTls.md) |
| Design | Farben und Glas-Karten aus der Website | [EDV-Kretzer](../../EDV-Kretzer/index.md) |

---

## Funktionen

Zwei Modi, umschaltbar mit dem Segmentschalter „PKR-Lab / Alltag“ oben. Die Wahl bleibt gespeichert (`@AppStorage("dashboardMode")`, Standard PKR-Lab).

| Modus | Tab | Inhalt | Seite |
|---|---|---|---|
| PKR-Lab | Übersicht | Hosts, Dienststatus, Dienst-Aktivität, Updates | [Übersicht und Alerts](01000_Nutzung/01004_UebersichtUndAlerts.md) |
| PKR-Lab | Steuerung | Helligkeit, Wake/Shutdown, Vereinsheim-PC | [Steuerung](01000_Nutzung/01003_Steuerung.md) |
| PKR-Lab | Alerts | aktive Alarme aus ntfy | [Übersicht und Alerts](01000_Nutzung/01004_UebersichtUndAlerts.md) |
| Alltag | Dashboard | Wetter heute und morgen, Rhein-Pegel Andernach, Links zu den selbst gehosteten Diensten | [Alltag-Modus](01000_Nutzung/01001_AlltagModus.md) |
| Alltag | Tankstellen | drei feste Stationen plus nächste Station ohne Konzernmarke | [Alltag-Modus](01000_Nutzung/01001_AlltagModus.md) |
| Alltag | News | je eine Top-Meldung von Tagesschau, Heise und WELT | [Alltag-Modus](01000_Nutzung/01001_AlltagModus.md) |
| beide | Einstellungen (Zahnrad auf Steuerung und Tankstellen) | Tokens und API-Key im Keychain | [Konfiguration](00000_Einrichtung/00002_Konfiguration.md) |

Die Verbindung zum Homeserver (TLS-Pinning, Bearer-Token, Erreichbarkeitsanzeige) beschreibt [Verbindung und Sicherheit](01000_Nutzung/01005_VerbindungUndSicherheit.md).

---

## Aufbau des Codes

```
capulus-ios/
├── project.yml                      XcodeGen-Spezifikation (Quelle der Wahrheit)
├── Resources/homeserver-root-ca.pem Root-CA, wird als Bundle-Ressource eingebunden
├── .github/workflows/               ci, codeql, commitlint, release
└── HomeserverDashboard/
    ├── HomeserverDashboardApp.swift @main, öffnet RootTabView
    ├── Views/                       SwiftUI-Ansichten (13 Dateien)
    ├── ViewModels/                  DashboardViewModel, PowerViewModel
    ├── Models/                      Codable-Modelle
    ├── Services/                    API-Clients, Keychain, Standort, Erreichbarkeit
    ├── Utilities/                   Constants, Theme, Formatter, MTLSDelegate
    └── Assets.xcassets/             App-Icon, Akzentfarbe
```

`.xcodeproj` und `Info.plist` werden nicht eingecheckt: `xcodegen generate` erzeugt beide aus `project.yml` und überschreibt Handänderungen.

| Datei | Aufgabe |
|---|---|
| `Views/RootTabView.swift` | Modus-Schalter und Tab-Leiste, dunkles Farbschema erzwungen |
| `Views/HomeView.swift` | Übersicht inklusive `ServiceActivityCard`, `UpdatesCard`, `OfflineBanner` |
| `Views/HostCardsView.swift`, `StatusGridView.swift`, `AlertsGridView.swift`, `AlertsView.swift`, `DetailView.swift` | Karten und Detail-Sheet |
| `Views/PowerView.swift` | Helligkeit, Wake/Shutdown, Homeserver-Bestätigungs-Sheet, Vereinsheim-WoL |
| `Views/AlltagDashboardView.swift`, `TankstellenView.swift`, `NewsView.swift` | Alltag-Modus |
| `Views/SettingsView.swift` | drei Keychain-Einträge |
| `ViewModels/DashboardViewModel.swift` | 30-Sekunden-Schleife für `GET /api/dashboard`, Updates |
| `ViewModels/PowerViewModel.swift` | Aktionen für Helligkeit, Wake, Shutdown, Vereinsheim-WoL |
| `Services/HomeserverAPIClient.swift` | Zugriffe auf `carplay-api` |
| `Services/RemoteWolAgentClient.swift` | Zugriff auf den WoL-Agent |
| `Services/KeychainService.swift` | Keychain-Zugriff |
| `Services/TailscaleConnectivity.swift` | Erreichbarkeitsanzeige |
| `Services/LocationManager.swift` | Standort für die Tankstellen-Suche |
| `Services/WeatherAPIClient.swift`, `PegelAPIClient.swift`, `TankerkoenigAPIClient.swift`, `NewsAPIClient.swift` | externe Datenquellen |
| `Utilities/MTLSDelegate.swift` | Root-CA-Pinning |
| `Utilities/Constants.swift` | alle Adressen und festen Werte |
| `Utilities/Theme.swift`, `ColorHelper.swift`, `FormatterHelper.swift` | Design-Token, Statusfarben, Formatierung |

Alle Dateipfade beziehen sich auf [pkr-lab/capulus-ios](https://github.com/pkr-lab/capulus-ios/tree/main/HomeserverDashboard).

### Design

Farben, Typografie und Glas-Karten stammen aus [EDV-Kretzer](https://github.com/pkr-lab/EDV-Kretzer) (`css/style.css`): Marineblau `#0f3a5d` und Rot `#d32f2f` auf einem fast schwarzen Verlauf `#0a0e27` → `#0d1230`. Die Werte stehen in `Utilities/Theme.swift`. Die App erzwingt den Dark Mode, weil die Marke keine helle Variante hat.

---

## Seiten

| Seite | Inhalt |
|---|---|
| [Installation](00000_Einrichtung/00001_Installation.md) | Voraussetzungen, Projekt erzeugen, Token einrichten, auf Gerät starten |
| [Konfiguration](00000_Einrichtung/00002_Konfiguration.md) | Adressen, Keychain-Einträge, Projekteinstellungen |
| [Nutzung](01000_Nutzung/01002_Nutzung.md) | Bedienung in Kurzform |
| [Übersicht und Alerts](01000_Nutzung/01004_UebersichtUndAlerts.md) | Hosts, Dienste, Aktivität, Updates, Alarme |
| [Steuerung](01000_Nutzung/01003_Steuerung.md) | Helligkeit, Wake, Shutdown, Vereinsheim-PC |
| [Alltag-Modus](01000_Nutzung/01001_AlltagModus.md) | Wetter, Pegel, Dienste-Links, Tankstellen, News |
| [Verbindung und Sicherheit](01000_Nutzung/01005_VerbindungUndSicherheit.md) | TLS-Pinning, Token, Keychain, Erreichbarkeit |
| [Debugging und Fehlersuche](02000_Entwicklung/02001_Debugging.md) | Fehlermeldungen, Checkliste, Debugging in Xcode |
| [Entwicklung](02000_Entwicklung/02002_Entwicklung.md) | Build, CI, Tests, Erweiterung |
| [Releases](03000_Releases/03001_Releases.md) | Release-Prozess |


## Fehlersuche

Fehlermeldungen, Checkliste und Debugging in Xcode: [Debugging und Fehlersuche](02000_Entwicklung/02001_Debugging.md). Funktionsbezogen: [Übersicht und Alerts](01000_Nutzung/01004_UebersichtUndAlerts.md#debugging-und-fehlersuche), [Steuerung](01000_Nutzung/01003_Steuerung.md#debugging-und-fehlersuche), [Alltag-Modus](01000_Nutzung/01001_AlltagModus.md#debugging-und-fehlersuche), [Verbindung und Sicherheit](01000_Nutzung/01005_VerbindungUndSicherheit.md#debugging-und-fehlersuche).
