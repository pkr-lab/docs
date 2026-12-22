# Rhein-Dashboard — Pegel, Wetter & Schifffahrt Andernach

> **Cluster:** TECH · Ordner `argocd/apps/tech/monitoring/ (Dashboard in Grafana)` · URL `https://grafana.tech.homeserver`. `kubectl`-Befehle in diesem Doc gelten für den TECH-Cluster ([Zugriff je Cluster](../../../../capulus-ansible/04000_Betriebssystem/04002_Overview.md#kubectl-zugriff-je-cluster)).

Das Grafana-Dashboard **"Rhein Andernach — Pegel, Wetter & Warnungen"** zeigt
Echtzeitdaten aus öffentlichen, kostenlosen Datenquellen. Die aktuellen amtlichen Warnmeldungen stehen im eigenen Dashboard [NINA-Warnlage](../../02200_Alarmierung/02204_NinaWarnlage/index.md).

Grafana URL: **https://grafana.tech.homeserver** → Dashboard: *Rhein Andernach*

---

## Datenquellen

| Quelle | Betreiber | Lizenz | Zweck |
|---|---|---|---|
| **Pegelonline** | WSV (Wasser- und Schifffahrtsverwaltung) | öffentlich & kostenlos | Aktueller Rhein-Pegel + Verlauf, Nachbarstationen |
| **Open-Meteo** | Open-Meteo.com | öffentlich & kostenlos, kein Schlüssel | Wettervorhersage heute + 3 Tage |
| **DWD Open Data** | Deutscher Wetterdienst | öffentlich & kostenlos | Unwetter- und Sturmwarnungen |
| **ELWIS** | WSV | öffentlich & kostenlos | Schifffahrtsmeldungen, Sperrungen |
| **Hochwasser RLP** | LUWG RLP | öffentlich & kostenlos | 24–48h Hochwasservorhersage |

---

## Dashboard-Panels

### Pegelonline — Rhein-Pegel Andernach

**API:** `https://www.pegelonline.wsv.de/webservices/rest-api/v2/stations/ANDERNACH/W/measurements.json?start=P2D`

- **Stat-Panel:** Aktueller Wasserstand in cm mit Farbschwellen
- **Zeitreihe:** 48h-Verlauf mit Hochwassermeldestufen-Markierungen
- **Gauge:** Visueller Füllstand mit Schwellenwert-Markierungen
- **Tabelle:** Nachbarstationen am Rhein (km 580–650), gefiltert und nach km sortiert
- **Kacheln oberhalb/unterhalb:** Koblenz (km 591,5) und Neuwied Stadt (km 608,0) flussaufwärts, Oberwinter (km 638,2) und Bonn (km 654,8) flussabwärts
- **Vergleichsverlauf (48 h):** Koblenz, Neuwied Stadt, Andernach, Oberwinter und Bonn. Die Pegelnullpunkte unterscheiden sich je Station, verglichen wird der Verlauf der Welle, nicht der absolute Wert

Hochwassermeldestufen Andernach (Rhein):

| Stufe | Pegel | Bedeutung |
|---|---|---|
| 1 | ≥ 430 cm | Beobachtung |
| 2 | ≥ 570 cm | Kontrollmaßnahmen |
| 3 | ≥ 660 cm | Einsatz |
| 4 | ≥ 800 cm | Katastrophenschutz |

### Wetter Andernach — heute + 3 Tage

**API:** `https://api.open-meteo.com/v1/forecast?latitude=50.4397&longitude=7.4017&daily=…&forecast_days=4`

Tabelle mit Wetterlage (WMO-Code als Text), Höchst- und Tiefsttemperatur, Regenmenge, Regenwahrscheinlichkeit und Wind. Die erste Zeile ist heute.

### DWD Warnungen — Kreis Mayen-Koblenz

> **⚠ API eingestellt:** Der DWD hat die JSON-API (`warnapp_gemeinden/json/`) abgeschaltet (HTTP 404).
> Die Nachfolge-URL (`warnapp/json/warnings.json`) liefert **JSONP**, kein valides JSON — nicht kompatibel
> mit dem Infinity-Plugin. Das Panel zeigt daher statische Links zum DWD-Warnportal.
>
> Live-Warnungen liefert das Dashboard [NINA-Warnlage](../../02200_Alarmierung/02204_NinaWarnlage/index.md).

- Warncell-ID `807137000` = Landkreis Mayen-Koblenz
- Warnstufen: 1 = Gelb, 2 = Orange, 3 = Rot, 4 = Violett

### ELWIS — Schifffahrtsmeldungen

Kein Panel, sondern der Link **ELWIS Schifffahrtsmeldungen** oben im Dashboard. Er führt auf die Nachrichten für die Binnenschifffahrt
(`https://www.elwis.de/DE/dynamisch/Nfb/`) mit Sperrungen, Anordnungen und Einschränkungen. Die Suche ist ein Webformular mit Sicherheits-Token und
bietet keine JSON- oder RSS-Schnittstelle, die Meldungen fürs Einsatzgebiet kommen deshalb über das ELWIS-Abo und n8n ins Dashboard.
Das Feld „Schifffahrt“ im Banner (frei oder Hochwassermarke) rechnet nur aus dem Pegel.

### Hochwasservorhersage RLP

Text-Panel mit Meldestufen-Referenz und Link zum LUWG-Portal
(Hochwasservorhersage 24–48h).

### ELWIS-Meldungen im Dashboard

Die Nachrichten für die Binnenschifffahrt kommen über das ELWIS-Abo per Mail in n8n an. Der Workflow `ELWIS: Sperrungen -> Meldung` wertet sie aus und hält die Meldungen für Rhein-km 595–635 (oder mit Nennung von Andernach) vor ([n8n-Doku](../../02700_Automatisierung/02701_N8n/index.md#beispiel-workflow-elwis-sperrungen--meldung)). Das Dashboard liest sie über `http://n8n.n8n.svc.cluster.local/webhook/elwis-meldungen`:

- **Banner, drittes Feld „ELWIS Rhein-km 595–635“:** Keine Meldung (grün), Einschränkung (gelb), Teilsperrung (orange), Gesperrt (rot). Ist n8n nicht erreichbar, steht dort „ELWIS-Lage nicht abrufbar“.
- **Tabelle „ELWIS — Schifffahrtsmeldungen Rhein-km 595–635“** direkt unter dem Banner: Durchfahrt (farbig), Strecke, Einschränkung, Grund, Gültig ab/bis, Hinweis und NfB-Nummer. Ein Klick auf die NfB-Nummer öffnet die Nachricht in ELWIS. Angekündigte Meldungen stehen grau mit „ab …“ in der Tabelle. Ohne Meldung zeigt die Tabelle „Keine ELWIS-Meldungen für Rhein-km 595–635“.

Die Anzeige gilt immer für das Einsatzgebiet Andernach, auch wenn oben ein anderer Einsatzort gewählt ist. Das Feld „Schifffahrt“ im Banner rechnet weiter nur aus den Hochwassermarken des Pegels.

---

## Technische Umsetzung

### Grafana Infinity Plugin

Das Dashboard nutzt das **Yesoreyeram Infinity Datasource** Plugin, das direkte
HTTP-API-Abfragen aus Grafana-Panels heraus ermöglicht (kein extra Scraper
oder Exporter nötig).

Das Plugin wird automatisch beim Grafana-Start installiert (Eintrag in
`argocd/apps/tech/monitoring/values.yaml` unter `grafana.plugins`).

Die Datasource (`uid: infinity`) wird über den ConfigMap
`datasource-infinity` im Monitoring-Namespace bereitgestellt.

### Erlaubte Hosts

Die Infinity-Datasource erlaubt nur Anfragen an:
```
www.pegelonline.wsv.de
www.dwd.de
www.elwis.de
www.hochwasser-rlp.de
www.hochwasser.rlp.de
opendata.dwd.de
warnung.bund.de
api.open-meteo.com
n8n.n8n.svc.cluster.local   (http, clusterintern, ELWIS-Lage)
```

Weitere Hosts können in `argocd/apps/tech/monitoring/templates/datasource-infinity.yaml`
ergänzt werden.

---

## Erweiterungsmöglichkeiten

### UV-Index (DWD)

```
https://opendata.dwd.de/climate_environment/health/alerts/uvi_latest.json
```

### Sonnenauf-/-untergang

```
https://api.sunrise-sunset.org/json?lat=50.44&lng=7.40&formatted=0
```

---

## Fehlerbehebung

### Panel zeigt "No data"

```bash
# Grafana-Pod logs prüfen:
kubectl -n monitoring logs deploy/monitoring-grafana -c grafana

# Infinity-Plugin installiert?
kubectl -n monitoring exec deploy/monitoring-grafana -c grafana -- \
  grafana-cli plugins ls | grep infinity

# Direkte API-Test:
curl -s "https://www.pegelonline.wsv.de/webservices/rest-api/v2/stations/ANDERNACH/W/measurements.json?start=PT1H" | head -c 500
```

### DWD Warnungen — API eingestellt

Die DWD JSON-API (`warnapp_gemeinden/json/warnungen_gemeinde_map_de.json`) wurde abgeschaltet (HTTP 404).
Die Nachfolge-URL liefert JSONP (kein valides JSON). Das DWD-Panel ist daher auf
statische Links umgestellt. Für Live-Warnungen → [dwd.de Warnkarte](https://www.dwd.de).

### Grafana-Neustart nach Plugin-Installation

Das Infinity-Plugin wird beim ersten ArgoCD-Sync automatisch durch den
Grafana-Init-Container installiert. Falls das Panel dennoch nicht lädt:

```bash
kubectl -n monitoring rollout restart deploy/monitoring-grafana
```
