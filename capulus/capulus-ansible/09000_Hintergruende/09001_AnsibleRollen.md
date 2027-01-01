# Ansible: Rollen — Hintergründe

Begründungen zu den Rollen unter `capulus-ansible/roles/`, geordnet nach Rolle. Hosts, VMs, Playbook-Reihenfolge und die Rolle
`libvirt_host` stehen in [09002_AnsibleHostsUndPlaybooks](../../capulus-core/09000_Hintergruende/09002_AnsibleHostsUndPlaybooks.md). Die Rolle `argocd` steht in
[09003_ArgocdUndBootstrap](../../capulus-core/09000_Hintergruende/09003_ArgocdUndBootstrap.md). Bedienung der Geräte: [02001_AlamosApager](../../capulus-core/02000_Tech/02200_Alarmierung/02201_AlamosApager/index.md),
[0000a_VereinsheimAlarmmonitor](../00000_Hardware/00200_Kiosks/00202_VereinsheimAlarmmonitor/index.md), [01006_Xibosignage](../../capulus-core/01000_Prod/01200_Information/01202_Xibosignage/index.md).

---

## Kiosk-Geräte

### banana_pi_kiosk (Vereinsheim-Alarmmonitor)

Der Pi ist ein **reines Display**: Chromium zeigt die Redirect-URL des Clusters (`argocd/apps/tech/alamos-apager`), die
Heartbeat-/Alerting-Logik bleibt im Cluster. Chromium startet **bewusst ohne `--incognito`**, damit der einmalige manuelle
AMweb-Login (Passwort plus Verschlüsselungspasswort im Formular) Neustarts übersteht. Bildschirmschoner und Energiesparen sind aus.
Armbian/Debian hat keinen Imager-Schalter für Autologin, die Rolle bildet ihn mit getty-Drop-in, `.bash_profile` und `startx` nach.
Ein lokaler **Failover-Supervisor** schaltet bei Nichterreichbarkeit von alamos-apager auf eine vault-verschlüsselte Fallback-URL um.

Die frühere Raspberry-Pi-Rolle `alamos_kiosk` samt `alarm-kiosks.yml` ist entfernt (die Gruppe `raspberry_pis` war leer, der
Banana Pi hat sie ersetzt).

| Stelle | Begründung |
|---|---|
| Fallback-URL steht in `/etc/banana-pi-kiosk/supervisor.env` (`0640`, `root:<kiosk-user>`), nicht im Skript | Das Skript liegt mit `0755` unter `/usr/local/bin` und wäre für jeden Nutzer lesbar. Der Supervisor läuft als Kiosk-User aus `.xinitrc` (kein systemd-Dienst), daher `source` statt `EnvironmentFile`. Der Task läuft mit `no_log` und `diff: false`. |
| Supervisor startet immer im Normalbetrieb | Die erste Prüfung im Loop korrigiert das innerhalb von `POLL_SECONDS × FAIL_THRESHOLD`, falls der Cluster beim Boot des Pi schon nicht erreichbar ist. |
| Supervisor startet Chromium neu, wenn es abgestürzt ist | Im aktuellen Modus, ohne auf die nächste Zustandsänderung zu warten. |
| Periodischer Neustart (`REFRESH_SECONDS`, `0` deaktiviert) | Sicherheitsnetz gegen eine lautlos hängengebliebene In-Page-Live-Aktualisierung. |
| Heartbeat-Skript: Fehlschlag ohne Folgen | Schlägt der Request fehl (Cluster/DNS kurz weg), passiert nichts weiter: Der lokale Supervisor kümmert sich unabhängig um die Browser-Umschaltung, der Timer steuert **nur** den zentralen ntfy-Ausfall-Alarm. |
| Täglicher Neustart startet nur die **tty1-Session** (getty → startx → X/openbox/Chromium), **kein** `reboot` | Auf dem Banana Pi M2 Ultra (Armbian „Community Supported“) ist der Warm-Reset-Pfad unzuverlässig: Der Pi blieb nach einem echten Reboot einmal komplett aus und war nur per physischem Stromzyklus wieder erreichbar. Das Vereinsheim hängt nur per Tailscale dran, ohne LAN-Fallback. Der Session-Neustart räumt Chromium-Zustand und Speicher genauso auf, ohne das Kernel-/Firmware-Risiko. |
| Timer **ohne** `Persistent=true` | Er soll nur zur geplanten Uhrzeit auslösen und nicht nachholen, falls der Pi da gerade aus war (sonst würde er direkt beim nächsten Hochfahren erneut neu starten). |
| `make banana-pi-kiosks-restart-session` | Der Handler „getty@tty1 neu laden“ läuft nur bei Ansible-`changed`. Liegt das Skript schon korrekt auf der Platte (z. B. weil ein früherer Lauf es geschrieben hat, bevor der `notify` existierte), meldet der Task `ok`, und der längst laufende Prozess bleibt mit veralteten Werten (z. B. `BASE_URL`) im Speicher, weil er sich nicht selbst neu einliest. Das Target erzwingt den Neustart unabhängig von einem Playbook-Diff und braucht kein Vault-Passwort, da der Ad-hoc-Befehl keine verschlüsselten Variablen referenziert. |
| Screenshot-Skript nur manuell per SSH, kein Timer/Dienst (kein x11vnc, kein Cron) | Nur für die Sichtprüfung ([0000a_VereinsheimAlarmmonitor](../00000_Hardware/00200_Kiosks/00202_VereinsheimAlarmmonitor/index.md), „Sichtprüfung ohne physischen Zugriff“). Läuft als Kiosk-User (gleicher User wie die X-Session auf `:0`), daher kein `XAUTHORITY`-Handling. |
| Wake-on-LAN-Skript nur manuell per SSH | Der Pi ist per Tailscale erreichbar (Semaphore und n8n haben **keinen** Pfad zu Tailscale-Peers), broadcastet das Magic Packet aber lokal. Das funktioniert nur, wenn Zielgerät und Pi im selben L2-Segment hängen (keine Client-/AP-Isolation im Router oder Repeater). |
| WoL-HTTP-Agent (`banana-pi-wol-agent.py`) direkt am Pi | Dünner HTTP-Wrapper um `banana-pi-wol.sh`, damit die iOS-App ein Magic Packet ins Standort-LAN auslösen kann. Er spiegelt strukturell `power-agent.py`, ist aber sonst unabhängig: Der power-agent läuft im LAN des Homeservers und wird vom carplay-api-Pod gerufen, dieser hier läuft im reinen Tailscale-Netz des Pi und wird **direkt** von der App gerufen, weil der carplay-api-Pod keine Route zu Tailscale-Peers hat ([0a003_VereinsheimWolRouterVpn](../../capulus-core/0a000_Planung/0a003_VereinsheimWolRouterVpn.md)). Er kennt keine MACs, Gültigkeit des Ziels und MAC-Lookup bleiben in `banana-pi-wol.sh` / `banana_pi_kiosk_wol_devices`, er reicht nur den Alias weiter. Er lauscht auf `banana_pi_kiosk_wol_agent_bind_address`: Im Standard `0.0.0.0`, für den Alarmmonitor per `host_vars` auf seine Tailscale-Adresse (`ansible_host`), damit das Vereinsheim-LAN den Port nicht erreicht. Steht `ansible_host` auf einer LAN-Adresse (Ersteinrichtung), lauscht der Agent dort statt am Tailnet. Timeouts, Body-Grenze und systemd-Härtung wie beim [power_agent](#power_agent). **TLS** schaltet `banana_pi_kiosk_wol_agent_tls_enabled` ein (Zertifikat und Schlüssel als Vault-Variablen, die Rolle legt sie mit `0600` ab, der Schlüssel mit `no_log`; fehlt eines, bricht ein `assert` ab). Der Agent aktiviert TLS nur, wenn `TLS_CERT` und `TLS_KEY` gesetzt sind, ohne diese Werte läuft er wie vorher mit HTTP, das ist der Rollback-Schalter. Mindestens TLS 1.2. Der Handshake läuft im Handler-Thread mit dem 10-Sekunden-Timeout und nicht im Accept-Loop, sonst könnte ein Client, der nur verbindet und nichts sendet, den ganzen Agent blockieren. Fehlgeschlagene Handshakes (Klartext-Client, Scanner) landen als eine Logzeile im Journal statt als Traceback. Das Zertifikat ist von Hand ausgestellt (365 Tage, Ablauf im Token-Register), weil cert-manager es nicht auf den Pi verteilen kann: [06004_InternalTls](../../capulus-core/06000_Sicherheit/06004_InternalTls.md#zertifikat-für-den-wol-agent-auf-dem-vereinsheim-pi). |

### xibo_kiosk (Raspberry Pi 3 B+, Bilder-Slideshow)

Kein echter Xibo-Player, denn Xibo unterstützt den Raspberry Pi nicht offiziell ([01006_Xibosignage](../../capulus-core/01000_Prod/01200_Information/01202_Xibosignage/index.md)).
Stattdessen holt der Pi die Bilder aus dem NFS-Ordner `xibosignage-display` in einen lokalen Cache, und Chromium zeigt sie im
Kiosk-Modus per `file://`. Ablauf und Betrieb: [00004_InfotafelKiosk](../00000_Hardware/00200_Kiosks/00201_InfotafelKiosk/index.md).

- Server und Pfad des NFS-Ordners **müssen identisch** zu `argocd/apps/tech/n8n/values.yaml` → `xibosignage.display` sein: n8n
  schreibt dorthin, der Pi liest read-only. `xibo_kiosk_sync_interval_seconds` bestimmt die Verzögerung, mit der ein neues Bild
  im Cache landet, `xibo_kiosk_manifest_reload_seconds` die, mit der die Seite es übernimmt.
- **Ziel ist ein sofort sichtbares Bild nach dem Boot.** Deshalb hängt Chromium an nichts außer dem X-Server: kein `network-online.target`,
  kein Webserver, kein NFS-Mount. Alles, was ein Netzwerk braucht, läuft im Sync-Dienst, der Chromium nicht ausbremsen kann.
- **Kiosk als eigene Dienste statt Login.** Gemessen (Modus `getty`) startete Chromium erst bei Uptime 43 s: `getty@tty1` wartet auf `plymouth-quit-wait`, `systemd-user-sessions` und `remote-fs.target`, und `/run/nologin` blockiert bis dahin jeden Login. `xibosignage-xorg.service` startet daher Xorg als root direkt nach udev (Plymouth wird per `plymouth quit` beendet, sonst hält es den DRM-Master), `xibosignage-kiosk.service` startet Chromium als `xibo_kiosk_user` ohne PAM-Sitzung. Folgen: Der X-Server läuft auf `vt7`, tty1 bleibt die normale Konsole. Der Zugriff auf die GPU geht über die Gruppen `video` und `render` statt über logind-ACLs. Der X-Zugang läuft über ein zufälliges Cookie in `/run/xibosignage/Xauthority` (root:Kiosk-User, `0640`). Beide Units haben `DefaultDependencies=no` und hängen nur an `local-fs.target`, udev und tmpfiles: Hinter `basic.target` begann X erst bei Uptime 21 s (gemessen, erste Fassung). Dafür tragen sie `Conflicts=shutdown.target` und `Before=shutdown.target` selbst. Der Kiosk-Dienst wartet im Start-Skript auf X (`xrandr`-Schleife), der X-Dienst startet bei Fehlern (DRM-Gerät noch nicht da) nach einer Sekunde neu. Im laufenden Betrieb startet die Rolle die Dienste nicht selbst, weil auf dem Pi noch die alte X-Sitzung auf `:0` läuft. Sie sind erst nach dem Neustart aktiv. `xibo_kiosk_start_mode: getty` bleibt als Rückfallebene.
- **Eigene X11-Sitzung statt Desktop.** Auf Raspberry Pi OS Bookworm ist die Desktop-Sitzung Wayland (labwc oder wayfire), das
  frühere Skript setzte aber `DISPLAY=:0` und `xset` voraus. Welche Umgebung wirklich lief, war nicht festgelegt, und `unclutter`
  funktioniert unter Wayland nicht. Mit getty-Autologin und `startx` (wie bei `banana_pi_kiosk`) steht X11 fest, die Desktop-Sitzung
  (lightdm) ist maskiert, der Standard-Target ist `multi-user.target`.
- **NFS-Eintrag mit `noauto`.** Ein Mount beim Boot mit `_netdev` hängt am Netzwerk. Den Mount erledigt stattdessen `xibosignage-sync.py`
  (`mount <Pfad>` mit 30-Sekunden-Timeout) gegen den fstab-Eintrag. Der Pi bootet damit auch bei totem NAS in dieselbe Slideshow.
- **Idempotenz beim NFS-Mount:** War der Mount aus einem früheren (ggf. abgebrochenen) Lauf noch aktiv, blockt der read-only
  NFS-Export `chown`/`chmod` im nächsten Task („Das Dateisystem ist nur lesbar“), weil dann die Attribute des Exports statt des lokalen
  Verzeichnisses gelten. Deshalb wird der Mount vor dem Anlegen des Mountpoints ausgehängt.
- **Atomarer Cache, nie leerer Bildschirm.** Der Sync schreibt nach `media/.partial/`, sichert per `fsync` und ersetzt dann per
  `os.replace`. Er verwirft eine Datei, wenn sich die Quelle währenddessen ändert, und holt Dateien, die jünger als fünf Sekunden sind,
  erst im nächsten Lauf, weil n8n sie evtl. noch schreibt. Eine leere Quelle löscht den Cache **nicht**: Ein fehlgeschlagener
  Workflow darf die Infotafel nicht schwarz schalten.
- **`file://` und `manifest.js`.** `fetch` auf lokale JSON-Dateien blockiert Chromium, daher ist die Bildliste ein Skript
  (`window.XIBO_MANIFEST=[…]`), das die Seite per `<script>` neu lädt. Die Bild-URLs tragen `?v=<mtime>` statt eines Zeitstempels,
  damit der Browser-Cache greift und trotzdem geänderte Dateien erkennt.
- **Chromium-Profil unter `/dev/shm`.** Es wird bei jedem Start gelöscht und neu angelegt. Das verhindert den Dialog „nicht korrekt beendet“
  nach Stromausfall und schont die SD-Karte. Ein Neustart-Loop im Start-Skript ersetzt `Restart=always` der früheren Unit.
- **Bildschirmformat wird erzwungen, nicht mehr erkannt.** Früher suchte `xibosignage-display-mode.sh` den vom EDID
  gemeldeten bevorzugten Modus und fiel sonst auf den ersten Kernel-Modus zurück. Die Infotafel liefert aber **dauerhaft
  kein EDID** (`xrandr` zeigt `0mm x 0mm`, nur die vier VESA-Notfallmodi bis 65 MHz), die Erkennung lief dort also ohnehin
  nie auf etwas anderes als den Fallback hinaus. Das Skript setzt seitdem beim Start immer direkt `xibo_kiosk_display_mode`
  (Default `1920x1080`), ohne Scan und ohne Timeout/Fallback-Logik. Die erzwungene Größe liegt in
  `/dev/shm/xibosignage-screen` und ist die Zielgröße des Sync, begrenzt durch `xibo_kiosk_image_max_*`. Ändert sie sich,
  werden die Bilder aus den Originalen auf dem NAS neu erzeugt (`media/.target`), nie aus bereits skalierten Kopien.
  Das reicht aber nicht allein: Ohne EDID validiert der vc4-KMS-Treiber (`dtoverlay=vc4-kms-v3d`) jede Mode-Konfiguration
  nur gegen seine eingebaute Notfallliste und lehnt `1920x1080` mit `Configure crtc 0 failed` ab, auch mit `cvt`/`--addmode`
  erzeugter Modeline. `xibo_kiosk_edid_force` löst das, indem es dem Treiber per Kernel-Parameter `drm.edid_firmware=`
  eine synthetische, aber spezifikationskonforme EDID-Datei vorlegt ([`scripts/generate-edid.py`](https://github.com/pkr-lab/capulus-ansible/blob/main/scripts/generate-edid.py),
  validiert mit `edid-decode -c`) — der Treiber hält sie für ein echtes Display und akzeptiert den Modus. Zwei scheinbar
  näherliegende Wege greifen bei Full-KMS nicht mehr und wurden verworfen: der Kernel-Parameter `video=…e` erzwingt nur den
  Connector-Status, keinen gültigen Modus; `hdmi_group`/`hdmi_mode`/`hdmi_ignore_edid` in `config.txt` werden von der
  GPU-Firmware bei `dtoverlay=vc4-kms-v3d` gar nicht mehr ausgewertet (`vcgencmd get_config hdmi_mode` → `unknown`). Details
  und die Diagnose-Befehle: [08004_InfotafelAltesBildformatUndNasSync](../../capulus-core/08000_Incidents/08004_InfotafelAltesBildformatUndNasSync.md#problem-1-falsches-bildformat).
- **NAS-Erreichbarkeit hängt von Tailscale-Subnetzrouting ab, sobald der Pi nicht mehr im selben LAN steht.** Das NAS
  (`ugreen-nas`) hat selbst keinen Tailscale-Knoten; erreichbar ist es nur über die vom `homeserver` annoncierte
  Subnetzroute `192.168.178.0/24`. Ein reiner Tailscale-Host muss dafür `tailscale_accept_routes: true` setzen (Rollen-Default
  `false`) — die Route selbst im Tailnet genehmigt zu haben reicht nicht, wenn der Client sie nicht akzeptiert. Ohne eigenen
  Tailscale-Knoten auf dem NAS ist der `homeserver` damit ein unsichtbarer Single Point of Failure für jeden rein per
  Tailscale angebundenen Host, siehe [08004_InfotafelAltesBildformatUndNasSync](../../capulus-core/08000_Incidents/08004_InfotafelAltesBildformatUndNasSync.md#problem-2-keine-neuen-bilder-falsches-routing-zum-nas).
- **Gelöschte Bilder brauchen eine Gnadenfrist vor dem physischen Löschen.** Der NAS-Workflow vergibt bei jeder Änderung
  einen neuen Dateinamen (Versions-Suffix) und der Sync entfernte den alten Namen bisher sofort. `slideshow.js` hält sein
  Manifest aber bis zu `xibo_kiosk_manifest_reload_seconds` (10 s) im Speicher, unabhängig vom Sync-Takt (30 s) — zeigte die
  Rotation in diesem Fenster noch auf den gerade gelöschten Namen, schlug das Laden mit 404 fehl und das Bild wurde komplett
  übersprungen statt die konfigurierte Dauer zu laufen. `xibo_kiosk_orphan_grace_seconds` (Default 30 s, persistiert in
  `media/.orphans.json`) trennt die beiden Schritte: Referenz sofort aus `manifest.js` entfernen, Datei selbst erst nach der
  Gnadenfrist physisch löschen.
- **Pixel-Seitenverhältnis.** Die Infotafel meldet `798mm x 334mm` (21:9), der Pi 3 B+ gibt höchstens 1920×1080 aus. Der Monitor streckt das Bild dann, und die Pixel sind nicht quadratisch. Die Seite gleicht das per `?par=<k>` und `scaleX(1/k)` aus (Faktor aus EDID-Größe und Modus, nur außerhalb 0,92 bis 1,08). `xibo_kiosk_pixel_aspect: off` schaltet es ab, falls der Monitor Balken statt Strecken zeigt. Der Faktor wird nur beim Start berechnet, ein später gewechselter Modus ändert ihn nicht.
- **Skalierung statt WebP.** Bilder über der Zielgröße skaliert der Sync mit ImageMagick (`nice 19`, Speicherlimit). Eine WebP-Umwandlung
  würde den Pi 3 B+ stärker belasten, als sie nützt, und der n8n-Workflow liefert die Bilder ohnehin schon in dieser Größe.
- Das Skript unterstützt die Binärnamen `chromium-browser` **und** `chromium`: Debian Bookworm hat das Binary umbenannt, das
  Paket `chromium-browser` existiert nur noch als Übergangspaket ohne Binary dieses Namens. So läuft es auf Bullseye- wie Bookworm-Pis.
- **GPU-Flags sind nicht vorgesetzt.** Ob die Hardwarebeschleunigung greift, hängt vom Image ab (`chrome://gpu`). Falsche Flags enden
  auf dem Pi in einem schwarzen Bildschirm, deshalb steht nur `xibo_kiosk_chromium_extra_flags` zur Verfügung, leer im Standard.
- `xibosignage-sync.service` hängt an `network-online.target`, der Kiosk bewusst nicht. Die Dienste `ModemManager`, `triggerhappy`,
  `cups`, `cups-browsed`, `e2scrub_reap` (nur für LVM) und `upower` (Akku, auf dem Kiosk sinnlos) deaktiviert die Rolle (`xibo_kiosk_disable_services`), weitere Kandidaten stehen in 00004_InfotafelKiosk. Der apt-Exporter des Monitorings (`prometheus-node-exporter-apt`, 19,7 s CPU im Boot) bekommt per Drop-in niedrige Priorität, damit er X und Chromium nicht ausbremst.

---

## Energie und Schutz der Hardware

### cluster_power_manager, cluster_power_manager_target und wake_on_lan

**Control-Planes sind kein Ziel.** `cluster_power_manager_workers` enthält nur Worker, die per WoL gesteuert werden dürfen (heute `worker-1`). controlplane-0 und controlplane-1 sind etcd-Mitglieder: Ein Poweroff nähme bei zwei Mitgliedern die API mit. Damit auch bereits verteilte Zugänge verschwinden, entfernt `cluster_power_manager_target` mit `cluster_power_manager_target_enabled: false` den Shutdown-Schlüssel und die sudoers-Freigabe (auf controlplane-1 gesetzt). Der Eintrag `cluster-power-manager@homeserver` im Schlüsselkommentar bleibt, er ist ein Name, kein Host.

- `cluster_power_manager` läuft auf dem Homeserver und erzeugt das SSH-Schlüsselpaar, mit dem der Watchdog die Worker
  herunterfährt. Autorisiert wird der Public Key erst durch `cluster_power_manager_target` auf den Workern. Das Playbook mit
  `cluster_power_manager` muss also **vor** den Worker-Playbooks laufen.
- Der Key ist per **forced-command auf `sudo poweroff`** beschränkt. Anders als der Semaphore-Key kann er nichts anderes ausführen,
  selbst wenn das private Schlüsselmaterial je abfließt.
- **Bootstrap im Skript:** Ist ein Worker beim (Neu-)Start des Skripts schon erreichbar (Homeserver-Reboot, manueller Wake,
  State-Datei gelöscht), aber es existiert keine `woke_at`-Datei, wäre das `MIN_UPTIME_SECONDS`-Gate in `shutdown_worker()` nie
  erfüllt (`woke_at=0`), und der Worker würde nie mehr automatisch heruntergefahren. Der Zeitstempel wird deshalb beim Start
  gesetzt, die Mindestlaufzeit zählt ab da.
- Die Worker-Liste (`cluster_power_manager_workers`) gibt die **Weck-Reihenfolge** vor, das Herunterfahren läuft in umgekehrter Reihenfolge. `nightly_worker_wake` führt
  eine identische Liste. Hochskalieren (Homeserver überlastet → Worker wecken) und Herunterskalieren (Last wieder niedrig → Worker ausschalten) haben getrennte Schwellen,
  dazu kommt eine Wartezeit auf „Ready“ nach dem WoL und ein SSH-Zugang für den ferngesteuerten Poweroff.
- **`wake_on_lan_interface` muss die physische Schnittstelle sein, nicht die Bridge.** Der Default ist `ansible_default_ipv4.interface`. Auf worker-1 ist das `br0` (Bridge für die ENTW-VM), `ethtool -s br0 wol g` scheitert dort mit „netlink error: Operation not supported“, `enable-wol.service` stand auf `failed` und die NIC `enp2s0` blieb auf `Wake-on: d`: worker-1 ließ sich nicht per Magic Packet wecken. `host_vars/worker-1` setzt deshalb `wake_on_lan_interface: "enp2s0"`. Prüfen: `sudo ethtool enp2s0 | grep Wake-on` muss `g` zeigen.
- `wake_on_lan` setzt `ethtool wol g` bei **jedem** Boot: Die meisten NIC-Treiber vergessen „Wake-on-LAN: enabled“ nach einem
  Kaltstart. Das BIOS/UEFI sorgt nur dafür, dass die NIC im ausgeschalteten Zustand Strom bekommt, der Magic-Packet-Modus wird vom
  Linux-Treiber beim Boot zurückgesetzt. Voraussetzung ist WoL im BIOS/UEFI (je nach Hersteller „Power On by PCI-E/PCIE“,
  „Wake on LAN“ o. ä.), das kann Ansible nicht setzen und ist einmalig manuell zu prüfen. Das Interface ist im Default das der
  Default-Route, auf worker-0/worker-1 stimmt das, weil nur eine NIC aktiv ist.

### nightly_worker_wake und worker_apt_update

- `nightly_worker_wake` (01:00 Uhr) löst per n8n-Trigger den Zyklus aus und ersetzt einen früheren systemd-Timer. Es weckt den
  Worker per WoL, lässt Semaphore das Template „Deploy worker-*“ laufen (enthält `worker_apt_update`) und fährt den Worker wieder
  herunter. Die Service-Unit hat ein verlängertes Timeout, weil Playbook-Läufe über Semaphore je nach Paketlage mehrere Minuten
  dauern, deutlich über dem systemd-Default von 90 s für `Type=oneshot`.
- `nightly_worker_wake_semaphore_api_base` **muss** zu `semaphore_api_base` der Rolle `semaphore_bootstrap` passen (HTTPS, siehe unten).
- `worker_apt_update` deckt nur das apt-Update ab, weil die Worker reine k3s-Compute-Nodes **ohne** die volle `common`-Rolle sind.
  Der k3s-Node-Name für `cordon`/`drain` muss zu `k3s_agent_hostname` passen (derselbe Node), das kubeconfig stimmt mit dem von
  `cluster_power_manager` überein.
- Der **automatische Reboot** bei Kernel-/libc-Updates läuft im selben Semaphore-Task, den `nightly_worker_wake` ohnehin bis zu
  `nightly_worker_wake_max_runtime_seconds` abwartet, ein eigener Schritt im Orchestrator-Skript ist nicht nötig. `cordon`+`drain`
  laufen **vor** dem Reboot, damit Pods sauber evakuiert werden statt beim harten Neustart abzureißen. Scheitert der Drain (z. B. an
  einem PodDisruptionBudget), gibt die Rolle den Node wieder frei und lässt den Neustart aus; `reboot-required` bleibt stehen und
  der nächste Lauf versucht es erneut. Nur „not found“ (Node nicht im Cluster) gilt als Erfolg. Das Uncordon übernimmt `uncordon-node.yml`,
  das `controlplane-1.yml` und `worker-1.yml` am Ende importieren (Play „Uncordon nach Provisioning“, läuft immer).
- `community.general.yaml` wurde in 12.0.0 entfernt, deshalb setzt `ansible.cfg` `callback_result_format = yaml` am Default-Callback.
  `worker_apt_update_reboot_timeout_seconds` (300) gilt für den Neustart samt erneuter Erreichbarkeit und für die Wartezeit danach, bis
  sich k3s-Agent und Netzwerk gesetzt haben.
- `dns-fallback.yaml.j2` ergänzt nur `nameservers` für `worker_apt_update_dns_fallback_interface`. Netplan führt das mit der bestehenden Subiquity-Konfiguration zusammen, Adresse und Route bleiben dort unverändert ([00006_NightlyWorkerUpdate](../00000_Hardware/00100_Energie/00103_NightlyWorkerUpdate/index.md)).

### power_agent

Privilegierter HTTP-Agent auf dem Homeserver-Host, **nicht** im Cluster. Er erledigt, was der carplay-api-Pod bewusst nicht darf:
Bildschirmhelligkeit (sysfs), manuelles Wake-on-LAN und Poweroff für worker-0/worker-1 sowie den eigenen Poweroff des Homeservers.

- Er steht im Playbook **nach** `cluster_power_manager` und nutzt dessen SSH-Key, kubeconfig, State-Verzeichnis und Worker-Liste. So
  teilen manuelle Aktionen aus der App und der automatische Last-Watchdog dieselbe Buchführung (`woke_at`-Dateien), statt sich zu
  widersprechen.
- UFW braucht **keine** neue Regel: „gesamten verkehr aus dem pod-cidr von k3s erlauben“ (Rolle `common`) deckt Pod → Host ab, unabhängig davon, auf
  welchem Node der carplay-api-Pod läuft (Flannel-Overlay).
- **Der Agent lauscht nur auf der Adresse der Pod-Bridge `cni0` des homeservers** (`power_agent_bind_address: "10.42.2.1"` in `host_vars/controlplane-0`, das Pod-Netz `10.42.2.0/24` ist dem Node fest zugewiesen), `carplay-api` ruft
  `http://10.42.2.1:9101` auf. Er ist damit weder aus dem LAN noch aus dem Tailnet noch von den Workern oder über `127.0.0.1` erreichbar, und der Token läuft nur über die Bridge des eigenen Nodes, nicht über das LAN. Das ersetzt HTTPS und
  die Firewall-Freigabe für diesen Port. **Tests vom Host aus** gehen deshalb nur gegen `10.42.2.1`. **Beim Start nach einem Reboot** gibt es `cni0` erst, wenn die erste Pod-Sandbox angelegt ist: Bis dahin scheitert das Binden, und
  `Restart=always` (`RestartSec=10`) probiert es alle zehn Sekunden erneut. **Ändert sich die Adresse** (Node neu registriert), startet der Agent nicht mehr: `ip -4 addr show cni0` prüfen, `power_agent_bind_address` und `powerAgent.url` in `carplay-api` angleichen.
- **Hostschlüssel der Worker sind festgelegt.** Der Agent ruft `ssh` mit `StrictHostKeyChecking=yes` und `UserKnownHostsFile=/etc/power-agent/known_hosts` auf, nicht mehr mit `accept-new`. Die Rolle schreibt die Datei aus
  den Einträgen in `/root/.ssh/known_hosts` des homeservers (`ssh-keygen -F`), fehlt ein Worker dort, holt sie seinen `ed25519`-Schlüssel einmalig mit `ssh-keyscan` (so war es vorher bei der ersten Verbindung auch). Findet sie gar keine
  Schlüssel, lässt sie die Datei unverändert und warnt. **Fehlerbild:** Hat ein Worker einen neuen Hostschlüssel (Neuinstallation), scheitert der Poweroff über die App mit `Host key verification failed`. Dann den alten Eintrag aus
  `/root/.ssh/known_hosts` und `/etc/power-agent/known_hosts` entfernen und die Rolle neu laufen lassen.
- **Der Poweroff der Worker läuft über einen Schlüssel mit `command=`.** Der SSH-Aufruf des Agents führt auf dem Worker immer `sudo poweroff` aus, egal welcher Befehl übergeben wird ([00001_ClusterPowerManager](../00000_Hardware/00100_Energie/00101_ClusterPowerManager/index.md)). Diesen Schlüssel
  nie zum Testen einer Verbindung benutzen. Den Hostschlüssel-Pfad prüft man gefahrlos mit `-o PreferredAuthentications=none`: Er bricht nach der Hostschlüssel-Prüfung mit `Permission denied (publickey)` ab und führt nichts aus.
- **Zweiter Zugang nur zum Wecken.** Plaudi läuft in PROD und erreicht die Pod-Bridge nicht. Statt den Agent ins LAN zu öffnen, lauscht auf `power_agent_wake_bind_address` ein eigener Handler, der ausschließlich `POST /wake` für `power_agent_wake_only_targets` kennt und ein eigenes Token verlangt. Wer dieses Token aus dem Internet-Dienst Plaudi abgreift, kann nur den Ollama-PC einschalten. Die prod-vm ist in `common_ufw_trusted_hosts`, eine eigene UFW-Regel entfällt. Das Token läuft unverschlüsselt durchs LAN.
- **Anfragen sind begrenzt.** Der Handler schließt Verbindungen nach 10 Sekunden ohne Daten, der Body darf höchstens 4096 Byte haben, eine negative oder unlesbare `Content-Length` ergibt `400` statt eines hängenden Threads.
- **systemd-Härtung** (`NoNewPrivileges`, `PrivateTmp`, `ProtectHome`, `ProtectSystem=full`, `ProtectKernelModules`, `ProtectControlGroups`, `RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX`, `RestrictRealtime`, `RestrictNamespaces`,
  `LockPersonality`, `SystemCallArchitectures=native`, `UMask=0077`). **Bewusst nicht gesetzt:** `ProtectKernelTunables` (würde `/sys` schreibgeschützt machen, die Helligkeit wird über sysfs geschrieben), `DynamicUser` und `User=` (der Agent braucht root für
  `kubectl`, den SSH-Schlüssel, sysfs und `poweroff`), `PrivateDevices`. Die Optionen wurden vor dem Ausrollen mit einer kurzlebigen Einheit gleicher Einstellungen getestet: `kubectl get nodes`, Helligkeit schreiben, `wakeonlan`, `systemctl` und die
  Hostschlüssel-Prüfung funktionieren. Das Ergebnis zeigt `systemd-analyze security power-agent.service`.
- Der Bestätigungscode für den Shutdown des Homeservers wird nur in `carplay-api` geprüft, nicht im Agent. Wer den Token hat, fährt den Homeserver direkt herunter. Eine zweite Prüfung im Agent würde den Vertrag zwischen App, `carplay-api` und Agent ändern.

### ollama_pc

Desktop-PC mit Ollama ([02016_Ollama](../../capulus-core/02000_Tech/02700_Automatisierung/02702_Ollama/index.md)). Der PC ist kein Cluster-Knoten und nicht im Playbook `site.yml`, sondern in der Gruppe `ollama_pcs` mit eigenem Playbook `ollama-pc.yml`.

- **Wake-on-LAN über NetworkManager statt über die Rolle `wake_on_lan`.** Der Desktop nutzt NetworkManager, die Verbindung kommt aus Netplan (`netplan-enp7s0`). `nmcli connection modify … 802-3-ethernet.wake-on-lan magic` hält die Einstellung dort, wo NetworkManager sie bei jeder Aktivierung anwendet. Die Rolle setzt zusätzlich `ethtool -s … wol g`, damit es ohne Neuaktivierung sofort gilt (eine Neuaktivierung würde die Verbindung kurz kappen und einen SSH-Lauf abbrechen). Ob die NetworkManager-Einstellung einen Reboot übersteht, ist für Netplan-Profile nicht vorab geprüft, deshalb steht die Prüfung nach dem ersten Reboot in [02016_Ollama](../../capulus-core/02000_Tech/02700_Automatisierung/02702_Ollama/index.md#setup-desktop-pc). Fallback ist `wakeonlan: true` in Netplan.
- **`ollama_pc_interface` muss die physische NIC sein.** Wie bei worker-1 ([wake_on_lan](#cluster_power_manager-cluster_power_manager_target-und-wake_on_lan)) scheitert `ethtool -s` auf einer Bridge.
- **Resume-Hook startet `ollama.service` und `nvidia-power-limit.service` neu.** Nach einem Suspend verliert Ollama oft die GPU und fällt auf die CPU zurück. Ein Neustart des Dienstes holt sie zurück. Das Power-Limit startet ebenfalls neu, weil es nach dem Aufwachen zurückgesetzt sein kann. Der Hook nutzt `--no-block`, damit das Aufwachen nicht auf die Dienste wartet.
- **`nvidia-persistenced` ist eine `static`-Unit** (kein `[Install]`-Abschnitt), `systemctl enable` geht nicht. Die Rolle legt den Symlink in `multi-user.target.wants` selbst an (das, was `systemctl add-wants` täte). Die Ubuntu-Unit startet den Daemon mit `--no-persistence-mode`, der Persistenzmodus kommt deshalb aus `nvidia-smi -pm 1` in `nvidia-power-limit.service`.
- **UFW erlaubt SSH vor dem Aktivieren.** Mit `deny incoming` ohne SSH-Regel sperrt sich ein per SSH laufendes Playbook aus. `ollama_pc_ufw_ssh_sources` nimmt das lokale Subnetz. Ollama-Port 11434 geht nur an den Homeserver (n8n-Pods erscheinen mit der Node-IP).
- **Ollama kommt aus dem offiziellen Installationsskript, gepinnt auf das Release-Tag.** `ollama_pc_install_script_url` zeigt auf `scripts/install.sh` am Tag `v{{ ollama_pc_version }}` von `ollama/ollama`, `ollama_pc_install_script_sha256` prüft es ([Installer und Prüfsummen](#installer-und-prüfsummen-incident-017)). Das Skript läuft nur, wenn `ollama` fehlt, und lädt das Archiv der gepinnten Version über HTTPS von GitHub; dessen Prüfsumme prüft das Skript nicht.
- **`ansible_become_exe: /usr/bin/sudo.ws` für den PC.** Ubuntu 26.04 liefert `sudo-rs` als `sudo`. Es gibt den Prompt als `[sudo: <Prompt>] Passwort:` aus, Ansible erkennt ihn nur, wenn die Zeile mit dem eigenen Prompt beginnt (`startswith` in `check_password_prompt`). Das Passwort wird dann nie gesendet, der Lauf endet mit „Timed out waiting for become success or become password prompt“. `sudo.ws` ist das klassische sudo aus dem Paket `sudo` und liegt parallel zu `sudo-rs`. Auf anderen Hosts mit sudo-rs derselbe Fehler, dieselbe Abhilfe.
- **Vorrang-Proxy nur vor Plaudi.** Ollama kennt keine Prioritäten. Der Proxy steht nur im Weg von Plaudi, damit ein Fehler darin Zammad und die Nachweiserkennung nicht trifft. Andere Aufrufer liest er aus `/proc/net/tcp`, weil n8n dafür nicht geändert werden muss. Eine hängende Verbindung lässt Plaudi warten, nie n8n. Beim Fortsetzen schickt er die Teilantwort als letzte `assistant`-Nachricht mit.
- **Auto-Suspend prüft mehr als Ollama.** Der PC ist ein Arbeitsrechner. Ein reiner „kein Modell geladen“-Test würde ihn mitten in der Arbeit einschlafen lassen. Deshalb zählen auch eine aktive Desktop-Sitzung (`IdleHint`), blockierende Schlafsperren und die Last. Eine nicht lesbare Prüfung (Ollama aus, `loginctl` ohne Antwort) zählt als „nicht beschäftigt“, der PC schläft also nur dann ein, wenn alle übrigen Prüfungen ebenfalls frei sind. Das Modell bleibt wegen `keep_alive` 30 Minuten geladen, der Auto-Suspend wartet danach noch `ollama_pc_idle_suspend_minutes`.
- **Der Resume-Hook setzt den Leerlauf-Zähler zurück.** Nach dem Magic Packet vergehen einige Sekunden, bis Ollama antwortet und das Modell geladen ist. Ohne das Zurücksetzen sähe der Timer einen alten Zeitstempel und würde den PC sofort wieder einschlafen lassen. Der Zeitstempel liegt in `/run`, nach einem Reboot beginnt der Zähler neu.
- **Onboard-Grafik gesperrt (`ollama_pc_amdgpu_disabled`).** Die iGPU des Ryzen 9 9900X hat sich wiederholt aufgehängt (`amdgpu … SMU: No response`, GPU-Reset schlägt fehl). Das Ausschalten dauerte dann zwischen gut einer Minute und rund 31 Minuten, beobachtet mit Kernel 7.0.0-44 und 7.0.0-56. Die Monitore hängen an der NVIDIA-Karte, die iGPU wird nicht gebraucht. Ein Monitor am Mainboard-Anschluss hat mit der Sperre keine beschleunigte Grafik.
- **`power_agent_wake_only_targets`.** Der PC steht nicht in `cluster_power_manager_workers`: Der Last-Watchdog würde ihn sonst wie einen Worker behandeln (wecken bei Last, herunterfahren). Das Ziel ist nur für `/wake` im power-agent bekannt. Einträge ohne MAC fallen aus `TARGETS` heraus, solange `host_vars/ollama-pc` fehlt.

### thermal_watchdog und resource_watchdog

**Server nur mit Alarm.** `resource_watchdog_action` (`poweroff` oder `notify`) unterscheidet Worker von den k3s-Servern. `group_vars/k3s_servers.yml` setzt `notify`: Bei 90 % CPU/RAM über 300 s kommt eine ntfy-Meldung (Priorität 5, höchstens einmal je `resource_watchdog_alert_repeat_seconds`), der Host bleibt in Betrieb. Der Homeserver hat zuvor selbst abgeschaltet, das hätte bei etcd ein Mitglied entfernt. Schutz vor echtem Ressourcendruck liefern auf den Servern die Kubelet-Reserven und die Eviction-Schwelle (`k3s_kubelet_*`) sowie `thermal_watchdog` bei Überhitzung.

- Der `thermal_watchdog` liest `/sys/class/hwmon` **direkt** (ohne Prometheus/k8s) und fährt den Host herunter, wenn der heißeste
  Sensor `THRESHOLD_C` für `SUSTAIN_SECONDS` erreicht (90 s = Mitte der gewünschten 1–2 Minuten), vorher geht eine ntfy-Meldung raus.
  Er läuft bewusst **unabhängig vom Cluster**, damit der Schutz auch greift, wenn der Cluster wegen der Hitze schon klemmt. Er
  ergänzt den Alert ab 95 °C über 3 Minuten ([09006_MonitoringUndAlerting](../../capulus-core/09000_Hintergruende/09006_MonitoringUndAlerting.md#lautstärke-der-ntfy-meldungen)).
- Die ntfy-Meldung geht per **HTTPS** (`https://ntfy.tech.homeserver/<Topic>`, Port 443) hinaus und wird per `curl --resolve` direkt auf die statische Server-IP aufgelöst, damit sie auch rausgeht, wenn auf dem
  Host kein `*.homeserver`-DNS eingerichtet ist.
- `DRY_RUN=1` (z. B. `systemctl edit --runtime thermal-watchdog`) testet den kompletten Pfad Erkennung → Meldung, ohne auszuschalten.
- Der `resource_watchdog` ist das Gegenstück für CPU/RAM (Schwelle 90 %): Ist `WARN_THRESHOLD` leer, entfällt die Vorwarnstufe.
  Auch diese Schwelle läuft **nicht** über Alertmanager, sondern lokal.
- Die Meldung an ntfy trägt einen Publisher-Token, falls `/etc/ntfy-publisher/auth-header` lesbar ist. Die Skripte (`thermal-watchdog`, `resource-watchdog`,
  `cluster-power-manager`, `nightly-worker-wake`) geben den Header per `curl -H @Datei` mit, nicht als Argument oder Umgebungsvariable: so steht der Token weder in `ps`
  noch in `systemctl show`. Fehlt die Datei, senden sie anonym weiter (sonst hinge die Reihenfolge Rolle → ntfy-Umstellung an einem Zeitpunkt). Die Datei schreibt die Rolle
  `ntfy_publisher` aus der Vault-Variable `ntfy_publisher_token`, sie ist in allen Playbooks mit Watchdogs vor diesen eingetragen (Tag `ntfy-publisher`). Ist die Variable
  nicht gesetzt, überspringt die Rolle den Schreib-Task, ein bestehender Header bleibt liegen.
- **HTTPS ist Pflicht (Vorfall 2026-09-13 bis 2026-10-18).** Der TECH-Traefik leitet HTTP global per `308` um; `curl` folgt dem ohne `-L` nicht, `--fail` greift erst ab Status 400 und `|| true` verschluckte jeden Fehler.
  Alle vier Skripte (`thermal-watchdog`, `resource-watchdog`, `cluster-power-manager`, `nightly-worker-wake`) hatten deshalb seit dem 13.09. keine einzige Meldung zugestellt, ohne dass ein Dienst einen Fehler zeigte.
  Sie nutzen jetzt `--resolve "${NTFY_HOST}:443:${NTFY_IP}"` (weiterhin ohne DNS) und prüfen das Zertifikat mit `--cacert "$NTFY_CA_FILE"` (Standard `/etc/ntfy-publisher/ca.pem`). Die Datei legt die Rolle
  `ntfy_publisher` aus `pki/homeserver-root-ca.pem` ab (`ntfy_publisher_ca_src`), nur diese Datei, nicht der System-Trust-Store: So geht es auch auf worker-0 und worker-1 ohne `update-ca-certificates`.
  Ein Fehlschlag steht jetzt im Journal (`logger -t <skript> "ntfy-Meldung fehlgeschlagen"`), der Dienst läuft weiter (die Abschaltlogik darf nicht an einer Meldung hängen). Der Token verlässt den Host damit verschlüsselt.
- Mehrere Rollen haben einen Kill-Switch (`*_enabled: false`, z. B. in `host_vars`), um sie auf einem Host abzuschalten, ohne die
  Rolle aus dem Playbook zu nehmen: `thermal_watchdog`, `vmagent`, `node_exporter`, `smartctl_exporter`, `wake_on_lan`,
  `worker_apt_update` und `xibo_kiosk`.
- Die Abschalt-Tasks („… deaktivieren, falls `*_enabled` false“) tolerieren nur eine fehlende Unit (`'Could not find'` in der
  Fehlermeldung des systemd-Moduls), nicht jeden Fehler. Vorbild ist der Task „nicht benötigte dienste stoppen und deaktivieren“
  in `common`. Ein pauschales `failed_when: false` hatte z. B. ein fehlgeschlagenes `daemon-reload` verschluckt.

---

## Metriken, Logs und Zugang

### vmagent, node_exporter und smartctl_exporter

- **Metriken-Push für Tailscale-only-Hosts** (Vereinsheim-Pi): Der Cluster kann sie nicht scrapen, weil Pods keinen Pfad zu
  Tailscale-Peers haben (kein Subnet-Router ins Pod-Netz). Deshalb installiert die Rolle `vmagent` als statische Binary (es gibt kein
  Debian-Paket), scrapt lokal `node_exporter` und pusht per `remote_write` an
  `argocd/apps/tech/monitoring/templates/ingress-vm-write.yaml`. `-remoteWrite.tmpDataPath` puffert lokal, falls das Ziel kurz
  nicht erreichbar ist: Nichts geht verloren, es wird nur verzögert zugestellt.
- **`vmagent_remote_write_url` hat keinen Default**, damit ein fehlender Wert laut auffällt, und **muss `https://` sein**: Der
  TECH-Traefik leitet HTTP global per 308 um. Mit `http://` macht vmagent jeden Push in zwei Etappen, und die erste (Port 80) hängt
  bei Bodies ab ~12 KB bis zum Timeout (gemessen vom Pi am 26.09.2026: 20 KB über HTTP 9–40 s oder Timeout, über HTTPS direkt ~1 s;
  die vmagent-Blöcke sind ~20 KB groß). Gleiches Muster wie bei `journal_upload_push_url`.
- **`vmagent_remote_write_queues: 1`**: Der vmagent-Default ist 2× CPU-Kerne (Banana Pi: 8). Im Normalbetrieb sind es nur ~1 KB/s
  (ein `node_exporter`-Scrape alle 30 s). Beim Nachliefern eines Backlogs (Stunden Ausfall) schicken 8 Queues aber gleichzeitig
  Requests, die serverseitig je einen Insert-Slot von VictoriaMetrics halten (Default dort: 2) und so u. a. `vmalert` aussperren.
  Eine Queue reicht für diese Datenmenge (siehe auch `maxConcurrentInserts` in [09006_MonitoringUndAlerting](../../capulus-core/09000_Hintergruende/09006_MonitoringUndAlerting.md)).
- Die Binary kommt aus den GitHub-Releases von VictoriaMetrics, das Asset heißt `vmutils-linux-{arch}-v{version}.tar.gz`.
- Der Banana Pi M2 Ultra (Allwinner R40, Cortex-A7) ist reines ARMv7/32-Bit (kein aarch64), deshalb `vmagent_arch: arm`, nicht
  `arm64`. Der Installationspfad ist versioniert (`/opt/vmagent-<version>`) statt fix unter `/usr/local/bin`: Ein Versions-Bump legt
  ein neues Verzeichnis an, statt eine möglicherweise noch laufende Binary zu überschreiben.
- `node_exporter` gibt es als Rolle nur für Hosts **außerhalb** des k3s-Clusters. Cluster-Mitglieder bekommen ihn per DaemonSet aus
  dem Chart `victoria-metrics-k8s-stack`. Der Port steht nirgends in der Rolle: Exporter und Scrape nutzen den Default `9100`
  (`vmagent_node_exporter_port` für den lokalen Scrape).
- `smartctl_exporter` nur für Hosts **mit** echter Hardware (homeserver, worker-0, worker-1): Die KVM-VMs sehen nur virtuelle
  virtio-Platten ohne SMART, das NAS hat seinen eigenen Docker-Exporter. Der Exporter läuft als root (Zugriff auf `/dev/sd*`,
  `/dev/nvme*`) und scannt alle Platten selbst (`smartctl --scan`). Er lauscht auf dem Default-Port `9633` des Ubuntu-Pakets
  `prometheus-smartctl-exporter`, der Cluster scrapt ihn per `VMStaticScrape`.
- Die Labels `host` und `kind` in `vmagent-scrape.yml.j2` sind die einheitlichen Filter-Labels der Hardware-Dashboards ([00003_HardwareMonitoring](../00000_Hardware/00300_Server/00302_HardwareMonitoring/index.md)).

### Namensschema und Variablenvorrang

Der Inventar-Host und der k3s-Nodename sind getrennt: `k3s_node_name` (Standard `inventory_hostname`) speist `node-name` in der k3s-Config, die Vault-abhängige Variable `hostname` ist dafür nicht mehr zuständig. Ein k3s-Nodename lässt sich nicht ändern, eine Umbenennung wäre ein neuer Node mit verwaisten `local-path`-PVs. Deshalb setzt `controlplane-0` weiter `k3s_node_name: homeserver`.

`k3s_server_host` und `k3s_version` des TECH-Clusters setzen `group_vars/k3s_servers.yml` und `group_vars/k3s_agents.yml`, beide aus `k3s_cluster_server_host` und `k3s_cluster_version` in `group_vars/all.yml` (eine Quelle). Eine Elterngruppe `k3s_cluster` wäre naheliegender, die statischen Inventories in Semaphore kennen sie aber nicht; dort fiele `k3s_version` auf den Leerwert aus `all` zurück und k3s würde auf den neuesten Stand des Kanals gehoben. PROD und ENTW behalten den Leerwert aus `all`. Details: [09002_AnsibleHostsUndPlaybooks](../../capulus-core/09000_Hintergruende/09002_AnsibleHostsUndPlaybooks.md#namensschema-inventar-host-gruppen-und-k3s-nodename).

### k3s_agent: Host-Firewall

`k3s_agent_ufw_enable` (Standard `false`, auf worker-1 `true`) schaltet UFW auf einem Worker scharf: Vollzugriff nur für `k3s_agent_ufw_trusted_hosts` (controlplane-0, controlplane-1), SSH aus dem LAN, Tailscale `41641/udp`, Flannel aus dem LAN, Pod- und Service-Netz, `default deny`. Mit `k3s_agent_ufw_vm_bridge: br0` kommt `ufw route allow in on br0 out on br0` dazu: worker-1 betreibt die ENTW-VM über die Bridge, und weil `net.bridge.bridge-nf-call-iptables=1` gesetzt ist, läuft deren Verkehr durch die iptables-`FORWARD`-Kette; ohne diese Regel (`deny routed`) wäre die VM vom LAN getrennt. Ohne den Schalter legt die Rolle nur die Regeln an, **aktiviert aber UFW nie**; bis zum 2026-10-18 stand worker-1 deshalb mit „inactive“ da, obwohl die Regeln vorgemerkt waren und `ufw` laut systemd `active` meldete. Vor dem Einschalten auf einem Worker: Backup von `/etc/ufw`, Rollback-Timer (`systemd-run --on-active=15min ufw disable`), danach zweite SSH-Session und Prüfung von Node-Status, Exportern und (worker-1) der ENTW-VM. Tailscale-Verkehr läuft über `ts-input` vor UFW und ist von den Regeln nicht betroffen. Auf worker-0 (ohne VM-Bridge, aber mit Docker-Containern) ist der Schalter ebenfalls an; die Rolle entfernt dort die älteren offenen Regeln (LAN mit Vollzugriff, SSH von überall, kubelet aus dem LAN). Dockers veröffentlichte Ports (`3002`, `3003`, `8001`, `18080`) laufen über Dockers eigene NAT-/`FORWARD`-Regeln und sind von den UFW-Eingangsregeln unabhängig.

### journal_upload

- **HTTPS und Port sind Pflicht**, siehe [0200e_Logging](../../capulus-core/02000_Tech/02400_Monitoring/02402_Logging/index.md). Der TECH-Traefik leitet HTTP per 308 um, und
  `systemd-journal-upload` folgt keiner Weiterleitung („Upload … failed with code 308“). Mit der früheren `http://`-URL kam von
  **keinem** Host ein Journal an (Vorfall 2026-09-20). Ohne Port hängt `systemd-journal-upload` selbst `:19532/upload` an (Pfad
  `/insert/journald:19532/upload`, den VictoriaLogs nicht kennt), mit `:443` wird nur `/upload` angehängt.
- Das Server-Zertifikat wird gegen die interne Root-CA geprüft, aber es wird **kein Client-Zertifikat** verwendet. Ohne diese beiden
  Zeilen versucht der Dienst bei HTTPS `/etc/ssl/certs/journal-upload.pem` zu laden und bricht ab („could not load PEM client
  certificate“). Der Hostname muss in der SAN-Liste von `certificate-homeserver-wildcard.yaml` stehen, ein Wildcard-Zertifikat gibt es
  nicht ([09004_HelmChartsTech](../../capulus-core/09000_Hintergruende/09004_HelmChartsTech.md#zertifikate-und-tls)).
- **Namensauflösung ohne DNS-Abhängigkeit:** worker-0/worker-1 lösen `*.homeserver` nicht auf (kein dnsmasq als Resolver), die
  Pis nur über Tailscale-Split-DNS. Ein fester `/etc/hosts`-Eintrag auf die LAN-IP des Homeservers macht den Upload unabhängig davon.
  Nur abschalten, wenn der Host `*.homeserver` zuverlässig per DNS auflöst. **Der Default `127.0.0.1` stimmt nur auf dem Homeserver und den
  k3s-Knoten** (dort leitet ServiceLB Port 443 an Traefik). Auf Hosts außerhalb des Clusters (Pis, Infotafel) zeigt er ins Leere: Der Upload
  scheiterte dort mit „Failed to connect … port 443“. Diese Gruppen setzen deshalb `journal_upload_hosts_entry_ip: "192.168.178.94"` in
  `group_vars/banana_pis.yml` und `xibo_displays.yml`. Auch der DNS-Weg hilft nicht: Der Eintrag `127.0.0.1 logs-write.tech.homeserver` steht
  in `/etc/hosts` des Homeservers, und Pi-hole/dnsmasq liest diese Datei und liefert den Namen allen DNS-Clients mit `127.0.0.1` aus.
- **Neustart-Drop-in (Vorfall 2026-10-16 bis 2026-10-18):** Der Dienst gibt nach fünf schnellen Fehlschlägen auf („Start request repeated too
  quickly“) und bleibt `failed`. Ein Drop-in `restart.conf` (`StartLimitIntervalSec=0`, `Restart=always`, `RestartSec=30`) startet ihn
  dauerhaft neu. Ursache des Ausfalls auf Homeserver und worker-1 war wieder das Backlog: Der Cursor stand auf dem 2026-10-02, danach
  hatten sich 1,29 Millionen Einträge angesammelt, der Upload schickt sie in einem Request und bricht mit „Buffer space is too small to
  write entry“ ab, ohne den Cursor zu bewegen. Jede längere Unterbrechung des Log-Endpunkts kann das auslösen. Behoben wird es durch das Setzen
  von `LAST_CURSOR` in `/var/lib/private/systemd/journal-upload/state` auf das Journal-Ende (`journalctl -q -n 1 --show-cursor`), danach
  `systemctl reset-failed` und `restart`; das Alt-Journal bleibt lokal, geht nur der zentralen Ablage verloren. Der Alarm `JournalUploadFailed`
  ([09006_MonitoringUndAlerting](../../capulus-core/09000_Hintergruende/09006_MonitoringUndAlerting.md)) meldet den Zustand nach 15 Minuten.
- **State-Datei (Vorfall 2026-09-24):** Ohne State-Datei beginnt `systemd-journal-upload` am Journal-**Anfang** und schickt das
  komplette Backlog als einen einzigen Request. Auf dem Homeserver (5 GB Journal) brach das jedes Mal mit „Buffer space is too small
  to write entry“ / „operation aborted by callback“ ab, bevor je ein Cursor gespeichert wurde, eine Endlosschleife bis zum
  Start-Limit, und kein Log kam an. Kleine Nachträge ab einem aktuellen Cursor laufen sauber durch. Deshalb setzt die Rolle bei
  fehlendem State den Startpunkt auf das Journal-Ende. Die State-Datei liegt im `StateDirectory` des Dienstes
  (`journal_upload_state_dir`, wegen `DynamicUser` unter `/var/lib/private/…`), der Besitzer muss der (dynamische) Dienst-User sein
  („Failed to read state file: Permission denied“). Der Kopfzeilen-Text der Datei (`# This is private data. Do not parse.`) ist
  Dateiinhalt und gehört dazu.
- Reihenfolge: Das Zurücksetzen des Start-Limits (`systemctl reset-failed`) und der Restart laufen per `flush_handlers` **vor**
  „aktivieren und starten“, und der Handler zum Zurücksetzen steht in `handlers/main.yml` **vor** „systemd-journal-upload neu starten“
  (Handler laufen in Definitionsreihenfolge, nicht in Notify-Reihenfolge). Ein im Start-Limit hängender Dienst lässt sich sonst nicht
  neu starten.

### semaphore_bootstrap, semaphore_secrets und semaphore_targets

- `semaphore_secrets` erzeugt das Bootstrap-Material idempotent (Access-Key-Verschlüsselungsschlüssel mit 32 Byte Base64, dediziertes
  SSH-Schlüsselpaar für Semaphore → Ziele) und legt es als Secret `semaphore-bootstrap` im Namespace `semaphore` ab. Das von ArgoCD
  verwaltete Deployment konsumiert es. `semaphore_targets` trägt den Public Key auf den Zielhosts ein.
- `semaphore_bootstrap` provisioniert per REST-API idempotent (GET-Liste, POST nur wenn die Ressource fehlt). Stolpersteine:
  - **Umgebung pro Template:** Semaphore ab v2.18 entfernt beim Start von Ansible-Tasks das Container-Environment. Variablen wie
    `ANSIBLE_VAULT_PASSWORD_FILE` erreichen den Playbook-Prozess nur über ein Environment pro Template. Ohne das lassen sich
    verschlüsselte Variablen in Semaphore-Läufen nicht entschlüsseln. Das Feld `env` erwartet die API als **String-JSON**, deshalb
    wird das Dict per `to_json` kodiert.
  - **Typen bleiben nativ:** Body als **ein** Jinja-Dict bauen und per `body_format: raw` + `to_json` senden. `body_format: json`
    serialisiert `"{{ x | int }}"` als JSON-String, und Semaphores strikter Go-Decoder antwortet mit HTTP 400 (z. B. `ssh_key_id`,
    `project_id`).
  - **Repository** (`git_url`, `git_branch`) wird bei Abweichung per PUT nachgezogen. Ohne das behielt ein vorhandenes Repository
    `home-server-git` nach der Aufspaltung die URL von capulus-core, während die Templates schon auf `site.yml` und `controlplane-1.yml`
    zeigten, die dort nicht mehr liegen: Semaphore fand das Playbook nicht (Stand 2026-10-19, Nachprüfung
    [0900b_NachpruefungRepoAufspaltung](../../capulus-core/09000_Hintergruende/0900b_NachpruefungRepoAufspaltung.md)).
  - **Schedules** (`cron`) sind self-healing: existiert der Name schon, wird der komplette Body per PUT neu gesetzt. Sie laufen in
    `SEMAPHORE_SCHEDULE_TIMEZONE` (Europe/Berlin), `0 6 * * *` feuert also ganzjährig um 06:00 Ortszeit.
  - **HTTPS ist Pflicht** für `semaphore_api_base`: Der TECH-Traefik leitet HTTP per 308 um, und `ansible.builtin.uri` folgt einem
    308 bei POST nicht („Status code was 308 and not [200, 204]“ beim Login), während GETs wie `/api/ping` still durch die
    Weiterleitung liefen. Das Zertifikat wird gegen die interne Root-CA im System-Vertrauensspeicher geprüft (installiert von der Rolle
    `journal_upload`), und der Hostname steht in der SAN-Liste des Zertifikats.
  - Semaphore hat einen **zweiten Ingress** (`semaphore-api.tech.homeserver`), weil die Rolle die REST-API ohne Browser-Session
    anspricht ([09004_HelmChartsTech](../../capulus-core/09000_Hintergruende/09004_HelmChartsTech.md)).

### wireguard_backup

Kernel-WireGuard über `wg-quick`, unabhängig von Tailscale (Userspace `tailscale0` samt Tailscales Koordinations- und
DERP-Servern). Er dient nur als Notzugang, falls die Tailscale-Control-Plane ausfällt ([05003_WireguardBackup](../../capulus-core/05000_Netzwerk/05003_WireguardBackup.md)).

- Tunnelnetz `/24` mit Platz für weitere vertrauenswürdige Geräte, aber **jeder Peer bekommt seine eigene `/32` in `AllowedIPs`**: Peers
  erreichen einander nicht, nur den Server.
- Das Server-Schlüsselpaar wird **einmal** erzeugt und wiederverwendet. Eine Neuerzeugung würde den öffentlichen Server-Key ändern und
  jeden bereits konfigurierten Peer stillschweigend brechen.
- In UFW wird **nur der UDP-Port** freigegeben, es gibt bewusst **keine** `FORWARD`-/NAT-Regeln (`PostUp`/`PostDown` fehlen absichtlich):
  Der Tunnel erreicht nur den Server selbst (SSH, kubectl, ArgoCD), er ist kein LAN-Subnet-Router wie die von Tailscale beworbene
  Route. Das lässt die UFW-Forward-Chain unangetastet, auf die k3s/Flannel angewiesen sind.
- Warum Port 51888 und nicht 443: [09002_AnsibleHostsUndPlaybooks](../../capulus-core/09000_Hintergruende/09002_AnsibleHostsUndPlaybooks.md#zugang-und-notfallzugang).

---

## Alarmierung

### alert_caller

Telefon-Alarm für eine **externe VM** (noch nicht ausgerollt, heute läuft der Caller als Pod, siehe [09004_HelmChartsTech](../../capulus-core/09000_Hintergruende/09004_HelmChartsTech.md#alert-caller)): systemd-Dienst `alert-caller` (Python, nur Standardbibliothek), der Alertmanager-Webhooks in einen Anruf per SIP verwandelt. `caller.py` liegt
im Chart `argocd/apps/tech/alert-caller/src/` und wird von der Rolle von dort kopiert (eine Quelle für beide Betriebsarten). Playbook `capulus-ansible/alert-caller.yml`, Inventar-Gruppe `alert_callers`, Make-Targets `alert-caller` und `alert-caller-check`.
Bedienung, Einrichtung und Testplan: [02019_TelefonAlarm](../../capulus-core/02000_Tech/02300_Benachrichtigung/02303_TelefonAlarm/index.md). Routing und Regeln: [09006_MonitoringUndAlerting](../../capulus-core/09000_Hintergruende/09006_MonitoringUndAlerting.md#telefon-alarm).

- **Playbook und Tailscale:** Die Overrides für Tailscale (`tailscale_hostname`, keine Subnetz-Route) stehen in `host_vars/alert-caller-vm`, **nicht** in `group_vars/alert_callers.yml`. Der `homeserver` kann als Fallback in der Gruppe stehen, und ein
  `tailscale_advertise_routes: ""` auf Gruppenebene würde ihm beim nächsten Lauf die Subnetz-Route nehmen.
- **`baresip` wird aus den Quellen gebaut** (`re` und `baresip` im selben Tag `alert_caller_baresip_version`, Installation nach `/opt/baresip`). Das Paket aus Ubuntu (1.1.0 in 26.04, getestet, und 1.0.0 in 22.04/24.04 mit demselben `libre`-Stand von 2021, nicht getestet) kann sich bei
  `sip.linphone.org` nicht anmelden: Der Flexisip-Server (2.6.1) schickt zwei `WWW-Authenticate`-Header, SHA-256 vor MD5. Die alte `libre` beherrscht nur MD5, verweigert die erste Challenge mit `ENOSYS`, und die Registrierung endet mit
  „Function not implemented“. `re` ab Version 4 kann SHA-256 (geprüft am 2026-10-11 mit v4.12.0: der Server antwortet auf einen erfundenen Benutzer mit `403 Forbidden`). Die Stempeldatei `/opt/baresip/.built-<hash aus Version und Modulliste>` macht den Build
  idempotent, Löschen erzwingt einen Neubau. `CMAKE_INSTALL_RPATH` ist nötig, sonst findet die Binärdatei `libbaresip.so` nur mit `LD_LIBRARY_PATH`. `-DMODULES` baut nur die benötigten Module.
- **`libre` und `baresip` werden gepatcht** (Listen `alert_caller_libre_patches` und `alert_caller_baresip_patches`, Dateien in `argocd/apps/tech/alert-caller/patches/`): `sips:`-Routen und SRTP-Suitenwechsel (ICE-Patches wurden getestet und wieder entfernt, siehe 60040). Begründungen und Messwerte: [09004_HelmChartsTech](../../capulus-core/09000_Hintergruende/09004_HelmChartsTech.md#alert-caller). Der Hash aller Patches fließt in die Stempeldatei ein, ein geänderter Patch löst einen Neubau aus. Die `git`-Aufgabe nutzt `force: true`, sonst bricht der zweite Lauf an den gepatchten Dateien ab. Die Rollenänderung ist nur syntaxgeprüft und gelintet, nicht neu auf einem Host ausgerollt. Der Caller wartet nach dem Abheben auf den Medienstart (`ICE_TIMEOUT`, `alert_caller_ice_timeout`).
- **Modulliste** (`templates/baresip-config.j2`) weicht von der Aufgabe ab, jeweils aus einem Testlauf:
  - `stdio` bleibt drin, aber nur mit einer **Pipe** als stdin. Mit `/dev/null` (Standard unter systemd) scheitert es mit `epoll_ctl: Operation not permitted`. Der Caller startet baresip deshalb mit `stdin=PIPE` und schreibt `/dial …` hinein.
    `-e "/dial …"` taugt nicht: Es wählt sofort beim Start, und vor der Registrierung kann das Medien-Socket keine Adressfamilie bestimmen (`stream: failed to create socket for media 'audio'`, `af=AF_UNSPEC`). Mit IP-Konten ohne Registrierung geht es, mit
    `sip.linphone.org` nicht. Erkannt wird die Registrierung an der Logzeile `{0/TLS/v4} 200 Registration successful` (baresip 4.12 schreibt `v4`, nicht `IPv4`, mit dem echten Konto gesehen), ihr Scheitern an `reg: … (prio 0): 403 …`.
  - `account` ist neu: Seit baresip 1.0 lädt dieses Modul die Datei `accounts`. Ohne es gibt es kein Konto (`could not find UA for sip:…`).
  - `account` steht **zuletzt**: Es legt die Konten beim Laden sofort an, `ice` und `srtp` müssen dann schon geladen sein, sonst `medianat not found: 'ice'`.
  - `auresamp` ist neu: In baresip 4 ist der Resampler ein eigenes Modul. Ohne es bleibt der Anruf **stumm**, weil die Quelle 16 kHz liefert und der Codec PCMU 8 kHz erwartet (RTP-Zähler dauerhaft `audio=0/0`, aufgezeichnete Datei still).
  - **STUN:** Der Server von Linphone (`stun.linphone.org`, oRTP 0.99) antwortet mit RFC-3489-Attributen, die libre ablehnt (`Protocol error [71]`). Der Standard ist deshalb `stun.cloudflare.com:3478` (`alert_caller_stun_server`).
  - `audio_alert` zeigt ebenfalls auf `aufile`, damit baresip auf der Maschine ohne Soundkarte keinen ALSA-Fehler beim Rufton wirft.
- **TLS:** `sip_verify_server yes` und `sip_cafile` (System-CA) prüfen das Zertifikat des Servers. Der `transport=tls` der Konto-Adresse gilt auch für den INVITE: baresip hängt ihn an die Ziel-URI (geprüft mit `transport=tcp`, Log
  `connecting to 'sip:…;transport=tcp'`), die Ziele in `CALL_TARGETS` brauchen ihn nicht.
- **Auflegen:** baresip 1.1 legt am Ende der Audiodatei auf, baresip 4.12 **nicht**. Der Caller legt deshalb selbst auf (Länge der Ansage plus 3 s nach der Annahme). `-t` ist nur die Obergrenze (`CALL_RING_TIMEOUT` + Länge + 5 s). Ein festes `-t 60` würde
  lange Ansagen abschneiden: Drei Alarme in dreifacher Wiederholung sind rund 50 s. Annahme und Ende erkennt der Caller an den Logzeilen `Call established` und `Call with … terminated`, einen fehlgeschlagenen Verbindungsaufbau an `ua_connect failed`. Bei einem baresip-Update prüfen, ob der Wortlaut gleich geblieben ist. Ein Ziel darf höchstens
  `CALL_RING_TIMEOUT` klingeln, dann kommt das nächste.
- **Geheimnisse:** Die Umgebungsdatei liegt `root:root` mit `0600`, `accounts` (mit Passwort) `root:alert-caller-cfg` mit `0640`. Der Dienst läuft als `DynamicUser` und liest `accounts` über `SupplementaryGroups=alert-caller-cfg`, `caller.py` kopiert beide Dateien beim
  Start nach `/run/alert-caller/baresip` (`RuntimeDirectory`), weil baresip in sein Konfigurationsverzeichnis schreibt. Die Gruppe darf **nicht** `alert-caller` heißen: `DynamicUser=` legt selbst eine Gruppe mit dem Namen der Unit an, eine gleichnamige statische Gruppe
  endet mit `status=217/USER` (`User or group with specified name already exists`). `LoadCredential=` wurde verworfen, weil es im Testcontainer nicht funktionierte (`/run/credentials/…` blieb leer), auf einem echten Host wäre es vermutlich gegangen. Das Passwort darf kein `;`, `"` oder Leerzeichen enthalten, die Kontozeile wird nicht maskiert (die Rolle prüft das).
- **Webhook:** Die Antwort kommt sofort, Synthese und Anruf laufen in eigenen Threads, weil Alertmanager Webhooks nach 10 s abbricht und erneut sendet. Ein Lock macht die Anrufe sequenziell. Der Port hat keine Authentifizierung, der Schutz ist wie beim `power_agent`
  die Netzgrenze: UFW lässt 9310 nur aus `alert_caller_webhook_sources` (Tailnet) durch.
- **Pause und Alarm-Gruppen:** Die Pause (`CALL_COOLDOWN`) gilt je `groupKey` und zieht 30 s Toleranz ab. Alertmanager wiederholt in Takten von `group_interval`, der Zeitstempel kann um Millisekunden vor dem Ablauf liegen, und der Anruf käme sonst erst
  eine Runde (5 min) später. Ein Alarm mit unbekanntem Fingerprint in der Gruppe hebt die Pause auf, sonst bliebe ein zweiter Ausfall bis zu 15 min stumm.
- **Watchdog:** Der Startzeitpunkt zählt als letzter Ping, nach einem Neustart des Callers hat der Cluster also 10 min Zeit. Pro Ausfall gibt es genau einen Anruf, ein neuer Watchdog setzt zurück. Der Ping an healthchecks.io wird nur weitergegeben, wenn ein Watchdog
  ankommt: Fällt der Cluster **oder** der Caller aus, bleibt der Ping aus.
- **Label-Fallback:** `ansage`, `grund`, `summary` und `kontext*` werden auch aus den Labels gelesen. `amtool alert add … summary="…"` legt sie als Labels an, nur `--annotation=` erzeugt Annotationen. So funktioniert der manuelle Test wie dokumentiert.
- **Statischer Modus für den Pi** (`alert_caller_static_announcement: true`, Gruppe `alert_caller_pi`): Der Caller spielt statt Piper die vorab erzeugte WAV `files/cluster-down.wav` ab (`STATIC_ANNOUNCEMENT`), denn `onnxruntime` und damit Piper gibt es für armv7l nicht. `/alert` antwortet in diesem Modus mit 404, weil jeder Alarm sonst die feste Ansage bekäme. `alert_caller_manage_firewall: false` lässt UFW unberührt (der Pi hat bisher keine UFW-Konfiguration aus Ansible, ein erstmaliges Einschalten wäre ein Risiko für den Kiosk), `alert_caller_build_jobs: 2` schont den Speicher beim Bauen von baresip. `alert_caller_hc_uuid` ist optional. Details und Ausrollen: [02019_TelefonAlarm](../../capulus-core/02000_Tech/02300_Benachrichtigung/02303_TelefonAlarm/index.md#notfall-caller-auf-dem-vereinsheim-pi-ausgerollt-anruf-vom-pi-noch-nicht-getestet).
- **Ohne Sprachsynthese:** Schlägt Piper fehl, spielt der Caller einen Warnton (`sox synth`). Ein Anruf ohne Text ist besser als keiner.
- **Firewall:** Die Rolle setzt UFW (SSH zuerst, dann `default deny incoming`, damit sich niemand aussperrt). Der RTP-Bereich in UFW, in `baresip-config.j2` und in der Oracle-Security-List muss derselbe sein.
- **Zugriffsschutz auf dem Pi:** `alert_caller_token` (aus `vault_alert_caller_token`, Standard leer) und `alert_caller_auth_mode` (`log` oder `enforce`) landen in `alert-caller.env` (`0600`). Die Rolle bricht ab, wenn der Modus `enforce` ohne Token gesetzt ist. Der Pi bekommt
  vom Alertmanager nur `/watchdog` und ist der Totmann bei einem Totalausfall des Clusters. Ist der Token im Modus `enforce` falsch, bleibt der Timer unberührt, und der Pi ruft nach `WATCHDOG_TIMEOUT` selbst an (ein lauter Fehler, kein stiller). Einführung und Rotation: [02019_TelefonAlarm](../../capulus-core/02000_Tech/02300_Benachrichtigung/02303_TelefonAlarm/index.md#zugriffsschutz-token).

## Sonstiges

### k3s: embedded etcd

Planung und Runbook: [0a00a_ControlplaneHaZweiServer](../../capulus-core/0a000_Planung/0a00a_ControlplaneHaZweiServer.md#ap3-etcd-und-server-join).

- **Zwei Mitglieder sind nicht ausfallsicherer als eins.** Die k3s-Doku verlangt eine ungerade Zahl Server. Fällt bei zwei Mitgliedern einer aus oder startet neu, hat der andere kein Quorum und die API ist weg, die Pods laufen weiter. Deshalb prüft `k3s_reboot_guard` vor jedem Neustart und Upgrade den Peer, und die Snapshots sind der Weg zurück.
- **Timeouts 500/5000 ms.** etcd empfiehlt Heartbeat etwa 0,5–1,5 × RTT und Election-Timeout mindestens 10 × RTT, beides auf allen Mitgliedern gleich. Über Tailscale mit DERP-Relay sind bis ca. 300 ms RTT realistisch. Die LAN-Defaults (100/1000 ms) würden bei ControlPlane-2 zu Leaderwechseln führen. Preis der größeren Werte: eine Leaderwahl dauert bis zu 5 s länger. Weil alle Mitglieder dieselben Werte brauchen, stehen sie schon jetzt in der Config.
- **Der Server-Token ist `server/token`**, nicht `node-token` (beide sind gleich, solange kein `agent-token` gesetzt ist). Die Rolle liest ihn zur Laufzeit vom Primärserver und legt die Config des Beitretenden mit `0600` ab. Im Dry-Run und im Diff wird die Datei mit `no_log` ausgeblendet.
- **Kein automatischer Neustart.** Wie bisher schreibt die Rolle nur die Config. `cluster-init` und `tls-san` wirken erst nach einem bewussten `systemctl restart k3s`. Dadurch ist der Zeitpunkt der Konvertierung eine Entscheidung im Wartungsfenster, auch wenn der tägliche Semaphore-Lauf die Config schon früher schreibt.
- **`k3s_version` ist in `group_vars/k3s_servers.yml` und `group_vars/k3s_agents.yml` festgeschrieben**, nicht in `all.yml`. Dort leer (`""` mit `auto_upgrade: true`) hieße „bei jedem Lauf die neueste Version im Channel“ und liefe auf den Servern auseinander. Ein Pin in `all.yml` gälte auch für `prod-vm` und `entw-vm`.
- **Taint `PreferNoSchedule`** statt `NoSchedule`: Die DaemonSets node-exporter und ServiceLB hätten sonst eigene Tolerations gebraucht, ohne node-exporter fehlen die Hardware-Metriken. Der weiche Taint ist nur ein Score-Malus, bei Platzmangel landen Pods trotzdem dort (Alarm in AP4). Ein `node-taint` in der Config wirkt nur bei der Registrierung, der neu beigetretene Node bekommt ihn deshalb sofort.
- **UFW:** `k3s_agent/tasks/ufw.yml` löscht die offene 6443-Regel. Auf controlplane-1 legt die Rolle `k3s` ihre Regeln mit Quelladresse davor an und importiert die Agent-Firewall erst danach, sonst könnten sich andere Server aussperren. 2379–2380 sind nur von den anderen Servern offen (`k3s_ufw_etcd_extra_peers` für ControlPlane-2).
- **Eigene `resolv.conf` für kubelet und CoreDNS.** Auf controlplane-1 lauteten die Nameserver bisher `1.1.1.1`, `8.8.8.8` und die IPv6-Adresse der Fritzbox, ohne den dnsmasq (die dnsmasq-Rolle läuft nur auf controlplane-0). Seit dem zweiten CoreDNS-Replikat (`dnsPolicy: Default`) hatten die beiden CoreDNS-Pods unterschiedliche Upstream-Listen (controlplane-0 mit dnsmasq, controlplane-1 ohne). Welche Namen der dnsmasq beantwortet, lässt sich aus dem Cluster heraus nicht verlässlich vorhersagen: Der Kurzname `ugreen-nas` (`address=` im dnsmasq) löst auf dem Host auf, aus einem Pod aber auch bei direkter Frage an `192.168.178.94` nicht (`NXDOMAIN`, getestet 2026-11-05). Die Ursache ist offen, im Cluster nutzt niemand den Kurznamen (Scrape-Ziele und NFS-Pfade verwenden die IP). `systemd-resolved` schreibt in `/run/systemd/resolve/resolv.conf` den dnsmasq (`DNS=`), die Gateway-Adresse (`FallbackDNS=`) und die Netplan-Nameserver. Das sind mehr als drei Einträge, Pods nehmen höchstens drei, kubelet meldete das bei jedem CoreDNS-Sync als `DNSConfigForming … Nameserver limits were exceeded` (angewendet wurde `192.168.178.94 1.1.1.1 8.8.8.8`). Mit `k3s_resolv_nameservers` schreibt die Rolle genau diese drei in `/etc/rancher/k3s/resolv.conf`, das Verhalten bleibt gleich und die Warnung entfällt. Der Pfad (`resolv-conf`) ist ein kubelet-Argument und wirkt erst nach einem Neustart von k3s, CoreDNS und andere Pods lesen die Datei beim Start. Nachteil: Die Datei folgt DHCP-Änderungen nicht mehr, die Nameserver stehen in der Rolle.
- **Nodename `controlplane-1` ist neu.** Nach dem Entfernen von `worker-0` registriert sich der Server unter neuem Namen. PVs mit Affinität auf `worker-0` wären verwaist, das Runbook verlangt dazu eine Inventur.

### k3s: Modus der Kubeconfig

- **`write-kubeconfig-mode: "0600"`.** `/etc/rancher/k3s/k3s.yaml` enthält ein Client-Zertifikat samt Schlüssel der Gruppe `system:masters` (cluster-admin). Mit `0644` machte ein Lesezugriff jeden lokalen Account
  oder jeden Container mit Host-Mount zum Cluster-Admin. Die Rolle kopiert die Datei außerdem für den Ansible-Benutzer nach `~/.kube/config` (Modus `0600`), und `/etc/environment` setzt `KUBECONFIG` darauf.
  Interaktiv und in Skripten läuft deshalb alles über diese Kopie oder über `sudo k3s kubectl`, nicht über die Systemdatei. `cluster-power-manager`, `nightly-worker-wake` und `power-agent` laufen als root.
- **Die Rolle startet k3s nicht neu.** k3s liest `config.yaml` und schreibt `k3s.yaml` nur beim Start. Eine Änderung des Modus über den Ansible-Lauf allein greift deshalb erst beim nächsten Neustart. Für die sofortige Wirkung
  das `chmod 0600` einmal von Hand setzen (und die Zeile in `config.yaml` angleichen, damit ein späterer Start nicht wieder `0644` schreibt), statt k3s dafür neu zu starten.
- **Wer sonst die Datei lesen muss,** braucht `sudo` oder eine eigene Kopie (`sudo install -m 0600 -o <user> /etc/rancher/k3s/k3s.yaml ~/.kube/config`). Eine Sicherungskopie der Datei darf nie weiter geöffnet sein als das Original.

### k3s: Templates `k3s-config.yaml.j2` und `audit-policy.yaml.j2`

- **`resolv-conf`.** Ubuntu stellt `/etc/resolv.conf` per `systemd-resolved` auf den Stub `127.0.0.53`, der aus dem Pod-Netz nicht erreichbar ist. CoreDNS bekäme damit keine Upstream-Server und könnte externe Namen (`github.com` usw.) nicht auflösen. Welche Datei stattdessen gilt, steht oben unter „Eigene `resolv.conf` für kubelet und CoreDNS“.
- **`secrets-encryption: true`** (Härtung Phase 4, [06002_SecurityHardeningRoadmap](../../capulus-core/06000_Sicherheit/06002_SecurityHardeningRoadmap.md), [0200c_SecretsEncryptionAuditLog](../02000_Tech/02200_Sicherheit/02204_SecretsEncryptionAuditLog/index.md)) verschlüsselt Secrets im k3s-Datastore selbst. Sealed Secrets schützt nur den Git-Zustand, ohne das Flag liegen entschlüsselte Secrets im Klartext auf der Platte. Die Zeile allein aktiviert nichts, weil k3s `config.yaml` nur beim Start liest. Erst ein bewusster `sudo systemctl restart k3s` mit vorherigem Backup und anschließendem `rotate-keys` (Ablauf in [0200c_SecretsEncryptionAuditLog](../02000_Tech/02200_Sicherheit/02204_SecretsEncryptionAuditLog/index.md)) setzt sie um.
- **Audit-Log des kube-apiservers** (Härtung Phase 4). Die Policy legt der Task „audit-policy für kube-apiserver templaten“ in `roles/k3s/tasks/main.yml` unter `/etc/rancher/k3s/audit-policy.yaml` ab. Die Aufbewahrung ist bewusst begrenzt (14 Tage, 5 Sicherungen, 100 MB je Datei): genug, um einen Vorfall nachzuvollziehen, ohne die lokale SSD unbegrenzt wachsen zu lassen.
- **Audit-Policy schlank statt „RequestResponse für alles“.** Ziel ist nachzuvollziehen, wer was wann geändert hat. Dafür reicht `Metadata` (Zeitstempel, Benutzer, Verb, Objekt, ohne Body), ein vollständiger Mitschnitt jedes `GET`/`LIST`/`WATCH` würde die SSD füllen. Die Regeln im Einzelnen:
  - Lesender Verkehr (`get`, `list`, `watch`) ist komplett ausgeschlossen: größter Log-Anteil, praktisch nie sicherheitsrelevant (Grafana, vmagent und ArgoCD fragen ständig ab).
  - Verkehr des Systems (`system:nodes`, ServiceAccounts in `kube-system`, Health-/Readiness-Checks, Discovery) ist Rauschen ohne Sicherheitswert.
  - Secrets und ConfigMaps nur auf `Metadata`, nicht `RequestResponse`: Sonst landeten die Secret-Inhalte im Audit-Log und hebelten die Verschlüsselung im Datastore aus.
  - RBAC-Änderungen (wer bekommt oder verliert Rechte) und `pods/exec`, `pods/attach`, `pods/portforward` (interaktiver Zugriff in Container) werden protokolliert.
  - Alles andere läuft als Auffangregel auf `Metadata`, das deckt auch künftige Änderungen an NetworkPolicies ([06003_NetworkPolicies](../../capulus-core/06000_Sicherheit/06003_NetworkPolicies.md)) ab, ohne je Ressourcentyp eine Regel zu brauchen.
- **Kubelet-Reserven** (`k3s_kubelet_memory_protection_enabled`). `system-reserved` und `kube-reserved` halten RAM für Betriebssystem, kubelet und containerd frei, damit Speicherdruck der Pods nicht `sshd` oder `tailscaled` trifft. Die `eviction-hard`-Schwelle liegt bewusst unter den 90 % des `resource_watchdog`: Der Kubelet räumt oder OOM-killt betroffene Pods, **bevor** der Watchdog reagiert, Kubernetes bekommt so zuerst die Chance zu einer geordneten Reaktion ([20020, Mehrschichtiger RAM-Schutz](../00000_Hardware/00100_Energie/00101_ClusterPowerManager/index.md#mehrschichtiger-ram-schutz)).

### cups_print_server

Macht einen USB-Drucker am Homeserver per CUPS im Heimnetz und Tailnet verfügbar (IPP/AirPrint für Handys und Tablets, IPP für Windows/Linux, Anleitung in
[00009_Printer](../00000_Hardware/00300_Server/00305_Printer/index.md)). Der **Name der Druckerwarteschlange** erscheint in CUPS-/IPP-URLs und darf deshalb keine Leerzeichen oder
Sonderzeichen enthalten. Der QPDL-Community-Treiber für die Samsung-Serie M2020/M2026 ist optional und wird gebaut. Die Warteschlange wird erst angelegt, sobald Device-URI und PPD
bekannt sind, dafür gibt es Debug-Tasks, die beides ermitteln.

### crowdsec

Die Reihenfolge ist zwingend ([02004_Crowdsec](../02000_Tech/02200_Sicherheit/02201_Crowdsec/index.md)): Zuerst wird CrowdSec (LAPI und Agent) installiert, den **Firewall-Bouncer** installiert die Rolle **erst danach**, wenn
CrowdSec läuft. LAN und Tailscale stehen auf der Whitelist, damit sich niemand selbst aussperrt.

- **Whitelist:** CrowdSec bringt eine Whitelist für die RFC1918-Bereiche mit, der CGNAT-Bereich von Tailscale (`100.64.0.0/10`) gehört nicht dazu und braucht einen eigenen Eintrag. Das LAN steht trotzdem ausdrücklich in `whitelist.yaml.j2`, statt sich auf den genauen Inhalt der mitgelieferten Datei zu verlassen.
- **Quellen:** SSH-Brute-Force erkennt CrowdSec aus dem systemd-Journal (`acquis-ssh.yaml.j2`, Unit `ssh.service`). Der Pfad des Traefik-Access-Logs (`crowdsec_traefik_log_glob`) hängt vom Log-Layout von k3s/containerd ab; nach dem Rollout prüfen, dass er wirklich auf eine Datei zeigt ([02004_Crowdsec, Traefik-Log verifizieren](../02000_Tech/02200_Sicherheit/02201_Crowdsec/index.md#traefik-log-verifizieren)).

### libvirt_host: Bridge-Netplan

Die übrigen Hintergründe zur Rolle stehen in [09002_AnsibleHostsUndPlaybooks](../../capulus-core/09000_Hintergruende/09002_AnsibleHostsUndPlaybooks.md#rolle-libvirt_host).

- `bridge-netplan.yaml.j2` ersetzt die direkte IP-Konfiguration auf `libvirt_host_bridge_interface` durch die Linux-Bridge `libvirt_host_bridge_name`, an die libvirt-VMs mit eigener, im LAN direkt erreichbarer IP angeschlossen werden ([0a008_MultiClusterEntwProdTech](../../capulus-core/0a000_Planung/0a008_MultiClusterEntwProdTech.md), Baustein 5). Die Host-IP wandert von der physischen NIC auf die Bridge, der Host bleibt unter derselben IP erreichbar, nur über ein anderes Interface.
- **`ra-overrides: use-dns: false`.** Der Router kündigt per Router Advertisement zwei zusätzliche IPv6-DNS-Server an. Zusammen mit den festen Servern wären das vier, das kubelet erlaubt drei und meldete jede Minute „Nameserver limits were exceeded“. Auf den Hosts steht dasselbe zusätzlich als systemd-Drop-in `/etc/systemd/network/10-netplan-br0.network.d/no-ra-dns.conf`.

### Installer und Prüfsummen (Incident 017)

Frühere Fassungen der Rollen luden Skripte und Archive ohne Prüfsumme und starteten sie als root: `get.k3s.io`, `get-helm-3` vom Branch `main`, `install.crowdsec.net`, den vmutils-Tarball und das Cloud-Image.
Ein Kompromiss der Auslieferung hätte Codeausführung auf den Control-Plane- und Worker-Hosts bedeutet. Die Änderungen wirken erst beim nächsten Lauf der jeweiligen Rolle, bestehende Installationen bleiben unberührt.

| Quelle | Rolle | Schutz | Wo gepflegt | Erneuern |
|---|---|---|---|---|
| k3s-Installer (Server und Agent) | `k3s`, `k3s_agent` | URL auf einen Commit von `k3s-io/k3s` plus `checksum:` | `k3s_installer_url`, `k3s_installer_sha256` in `group_vars/all.yml` (gemeinsam für beide Rollen) | `gh api 'repos/k3s-io/k3s/commits?path=install.sh&per_page=1' --jq '.[0].sha'`, dann `curl -sL https://raw.githubusercontent.com/k3s-io/k3s/<sha>/install.sh \| sha256sum` |
| Helm 3 | `k3s` | Tarball von `get.helm.sh`, Prüfsumme live aus `<Tarball>.sha256sum` | `k3s_helm_release` in `roles/k3s/defaults/main.yml`, Renovate öffnet den PR | nur die Version ändern (Renovate oder von Hand) |
| vmutils-Tarball | `vmagent` | `checksum:` je Architektur | `vmagent_sha256` in `roles/vmagent/defaults/main.yml` | bei einer neuen `vmagent_version`: Tarball laden, `sha256sum` bilden und eintragen |
| Ollama-Installationsskript | `ollama_pc` | Release-Tag plus `checksum:` | `ollama_pc_version`, `ollama_pc_install_script_sha256` in `roles/ollama_pc/defaults/main.yml` | `curl -sL https://raw.githubusercontent.com/ollama/ollama/v<version>/scripts/install.sh \| sha256sum` |
| Ubuntu-Cloud-Image | `libvirt_host` | datiertes Verzeichnis `release-<Datum>` plus `checksum:` | `libvirt_host_base_image_url`, `libvirt_host_base_image_sha256` in `roles/libvirt_host/defaults/main.yml` | Hash steht in `https://cloud-images.ubuntu.com/releases/resolute/release-<Datum>/SHA256SUMS` |
| Tailscale-APT-Schlüssel | `tailscale` | Fingerprint wird bei jedem Lauf geprüft | `tailscale_signing_key_fingerprint` in `roles/tailscale/defaults/main.yml` | `gpg --show-keys --with-colons --fingerprint <Datei>` (Zeile `fpr`) |
| CrowdSec-APT-Schlüssel | `crowdsec` | Schlüssel von `packagecloud.io`, Fingerprint wird bei jedem Lauf geprüft, Repository ohne Installationsskript | `crowdsec_repo_key_fingerprint` in `roles/crowdsec/defaults/main.yml` | wie Tailscale |

- **Der k3s-Installer ist auf den Commit gepinnt, der heute von `get.k3s.io` ausgeliefert wird** (`get.k3s.io` liefert den `install.sh` von `main`, SHA-256 identisch). Das Verhalten ändert sich also nicht. Das k3s-Binary bleibt kanalgesteuert (`k3s_channel: stable`, `auto_upgrade: true`), der Installer prüft es selbst gegen die Prüfsumme des Releases. Ein Pin auf ein Release-Tag wäre ein älterer Stand des Skripts gewesen.
- **Helm:** `helm_version` aus `group_vars/all.yml` hat keine Wirkung mehr. Statt bei jedem Lauf das neueste Helm zu holen, installiert die Rolle nur, wenn die installierte Version nicht `k3s_helm_release` entspricht (Version aus `helm version --short`). Die Prüfsumme kommt aus der Datei neben dem Tarball (`checksum: sha256:https://get.helm.sh/…sha256sum`): Das schützt vor beschädigten oder vertauschten Downloads, nicht vor einem manipulierten `get.helm.sh` (dort käme die passende Prüfsumme mit). Ein fester Hash im Repo wäre stärker, ließe sich aber nicht von Renovate pflegen (der PR änderte nur die Version, die Rolle bräche mit einem Prüfsummenfehler ab, ohne dass die CI das sieht).
- **Fingerprints sind Trust-on-first-use.** Weder Tailscale noch CrowdSec veröffentlichen die Fingerprints auf einer Seite, die sich als unabhängige Gegenprobe eignet. Gepinnt ist der Schlüssel, der am 2026-10-17 auf dem Homeserver installiert war und von APT akzeptiert wurde; der frisch geladene Schlüssel war byte-identisch (SHA-256 des Tailscale-Schlüsselbunds `3e03dacf…`, des CrowdSec-Schlüsselbunds `24a43f11…`). Rotiert ein Anbieter den Schlüssel (CrowdSec hat das schon einmal getan), bricht der nächste Lauf mit „Fingerprint weicht ab“ ab, und du hebst den Wert bewusst an, nachdem du die Ankündigung des Anbieters geprüft hast.
- **`gpg` auf den Hosts mit eigenem Verzeichnis.** Die Prüfung läuft mit `--homedir` auf einem temporären Verzeichnis, das danach verschwindet. Ohne das legt `gpg` als root ein `~/.gnupg` an.
- **Check-Lauf (`--check`) muss funktionieren.** Im Check-Modus überspringt Ansible `command` und `tempfile`; das Ergebnis von `tempfile` hat dann kein `path`, und die Fingerprint-Prüfung brach mit „object of type 'dict' has no attribute 'path'“ ab (so gefunden beim ersten Check-Lauf gegen den Homeserver). Deshalb laufen das temporäre GnuPG-Verzeichnis, das Lesen des Fingerprints und das Aufräumen mit `check_mode: false` (rein lesend bzw. nur ein Temp-Ordner), und Lesen und Prüfen entfallen nur, wenn der Schlüssel auf einem frischen Host im Check-Lauf noch gar nicht existiert. Dasselbe gilt für die Helm-Versionsabfrage (`check_mode: false`).
  Auch bestehende Tasks waren nicht check-fähig: Rein lesende `command`-Tasks, deren Ergebnis später in `set_fact`, `when` oder `debug` landet, brauchen `check_mode: false`, sonst fehlt `stdout` und der Folge-Task bricht ab (gefunden in `tailscale`: `tailscale status --json` wurde übersprungen, die Rolle hielt Tailscale für getrennt und scheiterte am `tempfile` des Auth-Key-Blocks). Betroffen waren `tailscale` (Status, Finalstatus, IP), `k3s` (Version, Node-Status, Helm-Version, System-Pods), `k3s_agent` (Version) und `crowdsec` (Bouncer-Liste). Der Auth-Key-Block der Rolle `tailscale` läuft im Check-Modus nicht.
  Noch nicht auf Check-Fähigkeit geprüft sind die übrigen Rollen. `unarchive` und das Setzen der Rechte laufen im Check-Modus nicht (die Quelldatei wird im Check-Lauf nicht heruntergeladen), der Download zeigt das ausstehende Update trotzdem als Änderung. Jede Änderung an diesen Tasks mit `--check` und ohne testen.
- **CrowdSec-Repository ohne Skript.** Die Rolle schreibt `/etc/apt/sources.list.d/crowdsec_crowdsec.list` selbst. Der Inhalt ist byte-identisch zu der Datei, die das Skript angelegt hatte (260 Byte, `deb` und `deb-src` mit `signed-by`). Auf dem Homeserver ändert sich dadurch nichts. Die frühere Bedingung „nur wenn `cscli` fehlt“ entfällt, die Schritte sind idempotent.
- **Nicht geändert:** `auto_upgrade: true` hält Pakete aus den APT-Repositories weiter aktuell, und `ansible.builtin.apt_repository` (in ansible-core 2.25 entfernt, die Warnung ist vorhanden) bleibt bis zu einer eigenen Umstellung auf `deb822_repository`.

### common: ArgoCD-NodePort in UFW

ArgoCD hat keinen NodePort mehr (`argocd_server_nodeport_enabled: false`, siehe [09003_ArgocdUndBootstrap](../../capulus-core/09000_Hintergruende/09003_ArgocdUndBootstrap.md#rolle-argocd)). Die Rolle `common` löscht deshalb die früheren
UFW-Freigaben für `30080` (LAN, Tailnet, WireGuard-Notzugang) und `30443`. Die Regeln hatten auch vorher nichts begrenzt, weil NodePort-Verkehr an UFW vorbeiläuft
([05005_PortUebersicht](../../capulus-core/05000_Netzwerk/05005_PortUebersicht.md)).

### ssh_hardening

- **Das Drop-in heißt `00-hardening.conf`, nicht `99-…`.** `sshd` übernimmt für jedes Schlüsselwort den **ersten** gefundenen Wert, und `Include /etc/ssh/sshd_config.d/*.conf` steht oben in der Hauptdatei. Die cloud-init-Datei
  `50-cloud-init.conf` setzt `PasswordAuthentication yes`. Ein Drop-in mit höherer Nummer würde übersteuert und nichts bewirken. Die Rolle prüft deshalb nach dem Ablegen mit `sshd -T`, ob die neuen Werte tatsächlich gelten
  (`passwordauthentication no`, `permitrootlogin no`, `allowagentforwarding no`), und bricht sonst ab.
- **Ablauf mit Selbstschutz:** Drop-in ablegen, `sshd -t`, `sshd -T` prüfen, dann `systemctl reload ssh`. Schlägt einer der Schritte fehl, entfernt die Rolle das Drop-in wieder und lädt **nicht** neu, damit ein späterer Neustart nicht
  mit einer kaputten Konfiguration anläuft. Nie `restart`: Ubuntu startet `sshd` per Socket-Aktivierung (`ssh.socket`), ein Reload behält laufende Sitzungen.
- **Dry-Run:** `sshd -t` und `sshd -T` laufen mit `check_mode: false`, weil beide nur lesen. Ohne das überspringt Ansible sie im `--check`-Lauf, und die Prüfung auf `passwordauthentication no` scheiterte fälschlich (Fund beim Dry-Run von `site.yml`, 2026-11-05). Im Dry-Run wird das Drop-in nicht geschrieben, `sshd -T` zeigt dann den alten Stand. Deshalb läuft die Prüfung der wirksamen Werte nur außerhalb des Dry-Runs (`when: not ansible_check_mode`).
- **Werte:** `PermitRootLogin no`, `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, `MaxAuthTries 4`, `LoginGraceTime 20`, `X11Forwarding no`, `AllowAgentForwarding no`, `AllowTcpForwarding no`. Vier statt drei Versuche, weil ein
  Agent mit mehreren Schlüsseln und die Standard-Identitäten schon drei Fehlversuche erzeugen können („Too many authentication failures“). `AllowTcpForwarding no` bricht `ssh -L`, `-D`, `ProxyJump` und VS-Code-Remote: Wer das braucht,
  setzt `ssh_hardening_allow_tcp_forwarding: true` in den `host_vars`.
- **Wer sich anmeldet:** Auf keinem Host liegt ein Schlüssel für `root`, und alle Dienste (Semaphore, `cluster-power-manager`, der n8n-Trigger, Ansible) melden sich als `ubuntu` per Schlüssel an. Die Vault-Dateien enthalten nur
  `become`-Passwörter (sudo). Die Härtung ändert nichts an der Schlüssel-Anmeldung.
- **Neue Hosts:** Den Schlüssel vor dem ersten Rollenlauf hinterlegen (`ssh-copy-id`, siehe [04003_Prerequisites](../04000_Betriebssystem/04003_Prerequisites.md)), sonst sperrt sich der Admin mit dem Rollenlauf selbst aus.
- **Aufgenommen sind** homeserver, controlplane-1, worker-1, prod-vm, entw-vm, die Kiosk-Pis (alarmmonitor, infotafel) über `banana-pi-kiosks.yml` und `xibo-kiosks.yml`, `ollama-pc` und die externe `alert-caller-vm` (Tag `ssh-hardening`, `make ssh-hardening`; ollama-pc fragt das sudo-Passwort ab). Auf dem Alarmmonitor stand
  zuvor `PermitRootLogin yes` und Passwort-Login in der Hauptdatei hinter dem `Include`: Das Drop-in gewinnt trotzdem, weil der `Include` oben steht. Der Alarmmonitor hängt nur am Tailnet und hat keinen LAN-Fallback, ein Reboot ist
  unzuverlässig ([banana_pi_kiosk](#banana_pi_kiosk-vereinsheim-alarmmonitor)). Ein Fehler hieße Besuch vor Ort: Änderungen dort immer mit Rollback-Timer und geöffneter zweiter Sitzung.
- **Schlüssel mit `command=` nie zum Testen aufrufen.** Der Schlüssel des `cluster-power-manager` ist auf den Workern fest auf `sudo poweroff` gesetzt, ein Testaufruf mit beliebigem Befehl fährt den Worker herunter
  ([00001_ClusterPowerManager](../00000_Hardware/00100_Energie/00101_ClusterPowerManager/index.md)). Den Dienstweg belegt man über „Accepted publickey“ im Journal bei einem natürlichen Lauf, nicht durch einen eigenen Aufruf.
- **Änderungen an `sshd` mit Netz:** Kopie von `/etc/ssh`, Rollback-Timer (`systemd-run --on-active=… sh -c 'rm -f …/00-hardening.conf && systemctl reload ssh'`), eine zweite Sitzung offen halten, in einer neuen testen, erst dann den Timer stoppen.

### Härtung aus dem Host-Audit vom 2026-11-14

- **`ssh_hardening` läuft auch auf `ollama-pc`.** Auf Desktop-Ubuntu fehlt `/etc/ssh/sshd_config.d/`, die Hauptdatei enthält aber das `Include`. Ohne Verzeichnis scheitert der `template`-Task mit „Destination directory does not exist“; die Rolle legt es deshalb an. `ssh_hardening_allow_tcp_forwarding` steht auf `true`, weil der Arbeitsplatz zuvor Tunnel erlaubte und die Härtung sie nicht ungefragt abschalten soll.
- **`ollama_pc`: Härtung nur mit Schutzbedingungen.** `010-pela-nopasswd` ist eine **leere** Datei in `/etc/sudoers.d`, die Ansible nicht angelegt hat; sie wird nur entfernt, wenn sie leer ist, damit eine später befüllte Datei nie ungefragt verschwindet. `rpcbind` wird nur abgeschaltet, wenn kein NFS eingebunden ist (NFSv3 braucht ihn, siehe [038](../../capulus-core/08000_Incidents/08100_Security/00026_038-unnoetige-netzwerkdienste-auf-den-hosts.md)); auf den Servern bleibt er deshalb an. Pakete werden mit `install_recommends: false` installiert, weil `rkhunter` sonst einen Mailserver nachzieht. Die Sperrliste (`dccp`, `sctp`, `rds`, `tipc`) gilt nur für den Arbeitsplatz, nicht für die k3s-Hosts. Die Entscheidung, ob TeamViewer laufen soll, bleibt beim Betreiber (`ollama_pc_disabled_services`, standardmäßig leer).
- **`k3s`: Snapshot-Kopie hängt den NAS-Mount selbst ein.** Am 2026-11-12 meldete `mount.nfs` eine Sekunde nach dem Boot „Network is unreachable“. Die fstab-Optionen `nofail,_netdev` lassen den Boot weiterlaufen, der Mount wurde danach aber nicht wiederholt, und jede 6-Stunden-Kopie auf control-plane-1 schlug mit „nicht eingebunden“ fehl. Das Skript versucht deshalb vor dem Fehlschlag einmal `mount <Mount-Punkt>` (45 s). `x-systemd.automount` wäre die systemd-Alternative, ändert aber das Verhalten der Prüfung `mountpoint -q` im Skript und wurde nicht gewählt.
- **`common` und `cups_print_server`: nur ungenutzte Dienste.** `ModemManager` und `cups-browsed` laufen auf Servern ohne Bedarf und werden abgeschaltet. CUPS, SANE (`saned` über `inetd`), Avahi und `rpcbind` bleiben bewusst, weil Geräte im Haus über den Homeserver drucken und scannen und die NAS-Mounts `vers=3` nutzen ([038](../../capulus-core/08000_Incidents/08100_Security/00026_038-unnoetige-netzwerkdienste-auf-den-hosts.md)). Nicht vorhandene Einheiten (`Could not find …`) werden übersprungen, damit die Rolle auf Hosts ohne diese Pakete nicht fehlschlägt.
- **Lint-Altlasten (ansible-lint 26.11, Profil `production`).** Drei Stellen wurden aus Lint-Gründen umgebaut, jeweils mit Absicht anders als der naheliegende Ansatz:
  - `k3s`: Der Task, der den Mount-Punkt der etcd-Snapshots anlegt, ist entfernt. `ansible.posix.mount` mit `state: mounted` legt ihn selbst an. Ein `mode:` am `file`-Task wäre falsch gewesen: Bei eingehängter NAS-Freigabe würde Ansible die Rechte des **NAS-Verzeichnisses** ändern.
  - `ollama_pc`: Die Prüfung `tailscale debug prefs | grep -q …` nutzt einen Here-String statt der Pipe (`bash`). Ein einfaches `set -o pipefail` hätte den Test gebrochen: `grep -q` beendet früh, `tailscale` bekommt `SIGPIPE`, und die Pipe meldet Fehler, obwohl `RouteAll` gesetzt ist.
  - `k3s-upgrade.yml`: Die Versionsprüfung läuft auf `k3s_primary` statt mit `run_once` auf allen Servern. Sie liest ohnehin nur `hostvars` aller Server, ein Host reicht.
- **`restic_backup`: aus bis zur Betreiberentscheidung.** Ziel (externes Laufwerk oder Objektspeicher) und Passwort bestimmt der Betreiber; die Rolle bricht bei `restic_backup_enabled: true` ohne Repository oder Passwort ab, statt ein Backup ohne Ziel anzulegen. Das Passwort liegt als `!vault`-Wert im Repo und als `0400`-Datei des Benutzers auf dem Host.

### vaultwarden_restore

Die Rolle stellt `db.sqlite3`, `rsa_key.pem`, Attachments und Sends aus der `vaultwarden-backup`-PVC (nachts vom Backup-CronJob auf
der NAS gefüllt) auf die `vaultwarden-data`-PVC zurück ([0201c_Vaultwarden](../../capulus-core/02000_Tech/02900_Admin/02903_Vaultwarden/index.md), [00002_NasBackup](../../capulus-core/00000_Hardware/00002_NasBackup.md)).

- **Sicherheitsgurt:** Ohne `-e force_restore=true` (Make: `make vaultwarden-restore FORCE_RESTORE=true`) bricht die Rolle sofort
  ab, statt versehentlich einen lebenden Tresor mit dem NAS-Backup zu überschreiben. Das Playbook ist aus demselben Grund **nicht** Teil
  von `site.yml`: Ein automatischer Lauf bei jedem Deploy könnte Live-Daten überschreiben.
- Der Hauptaccount samt aller Passwörter und des eigenen 2FA/TOTP ist danach automatisch wieder da, weil das alles Teil derselben
  SQLite-Datei ist. Ein separater „User anlegen“-Schritt ist nicht nötig.

### libvirt_host: Prüfungen im Dry-Run

Im Check-Mode führt `ansible.builtin.command` nichts aus, meldet aber `rc: 0` mit leerer Ausgabe. `virsh dominfo` galt damit für jede VM als erfolgreich, und `from_json` auf der leeren Ausgabe von `qemu-img info` ließ `make check` abbrechen. Beide Befehle sind rein lesend und laufen deshalb mit `check_mode: false`; die Warnung zum Backing-File prüft zusätzlich, ob die Ausgabe leer ist. Allgemein gilt: Lesende `command`-Tasks, deren Ergebnis spätere Bedingungen steuern, brauchen `check_mode: false`, sonst bewertet der Dry-Run einen erfundenen Erfolg.

### Review-Befunde vom 2026-11-15

- **Secrets nie über feste `/tmp`-Pfade oder `--diff`.** `cups_print_server` erzeugt das TLS-Schlüsselpaar in einem `tempfile`-Verzeichnis und räumt es im `always`-Zweig auf, der Schlüssel liegt mit `0600` unter `/etc/cups/ssl/` (cupsd liest ihn als root). Temp-Verzeichnis, `openssl` und Aufräumen laufen mit `check_mode: false`, weil `tempfile` im Dry-Run sonst kein Verzeichnis anlegt und die Folge-Tasks an der fehlenden `path` scheitern; die Kopien nach `/etc/cups/ssl/` bleiben im Dry-Run simuliert, die Schlüssel-Kopie läuft mit `diff: false`. `semaphore_secrets` reicht das Secret per `kubectl apply -f -` über `stdin` weiter statt über `/tmp/semaphore-bootstrap-secret.yaml`; ein älterer Lauf kann die Datei noch hinterlassen haben, die Rolle löscht sie. `slurp` von Schlüsseln und Tokens (`wireguard_backup`, `power_agent`) läuft mit `no_log`, Templates mit Secrets mit `diff: false`.
- **Release-Archiv ohne Variablen.** `.gitattributes` nimmt `group_vars/` und `host_vars/` per `export-ignore` aus `git archive`. Das Release-Asset enthielt sonst alle `!vault`-Blöcke und erlaubte einen Offline-Angriff auf das Vault-Passwort. Im Git-Repo selbst bleiben sie natürlich sichtbar.
- **`group_vars/all.yml` ist Klartext mit inline verschlüsselten Werten**, nicht als Ganzes verschlüsselt. `ansible-vault edit` funktioniert darauf nicht; `make vault-edit` öffnet die Datei im Editor, `make vault-encrypt-string NAME=<variable>` erzeugt einen `!vault`-Block. Die Klartextwerte sind unkritisch (IPs, Hostnamen, öffentlicher WireGuard-Schlüssel, Semaphore-Projekte).
- **`vaultwarden_restore` startet Vaultwarden immer wieder.** Ein fehlgeschlagener Restore-Job ließ das Deployment vorher auf 0 Replicas stehen. Jetzt skaliert ein `always`-Zweig zurück, der `rescue`-Zweig gibt die letzten 50 Zeilen des Job-Logs aus und lässt den Lauf trotzdem scheitern.
- **`restic_backup` initialisiert nur ein fehlendes Repository.** Vorher löste jeder Fehler von `restic cat config` (Netzwerk, falsches Passwort) ein `restic init` aus. Jetzt nur bei Exit-Code 10 oder „does not exist“/„Is there a repository …“, alles andere bricht ab.
- **argocd und k3s tolerieren nur bekannte Fälle.** Namespace-Labels nur „not found“ (Namespace legt ArgoCD erst später an), das Löschen der Alt-AppProjects nur eine fehlende CRD, das Warten auf die System-Pods nur „no matching resources“. Gewartet wird nur auf Pods auf bereiten Nodes und auf noch nicht zugeteilte Pods: Der Traefik-Pod auf einem ausgeschalteten Worker wird nie `Ready`, verbraucht das gesamte Timeout und lässt auch die nachfolgenden Pods als Zeitüberschreitung erscheinen. Die ApplicationSet-Prüfung wiederholt jetzt per `until`, bis kein `ErrorOccurred=True` mehr gemeldet wird.
- **UFW-Self-Heal in `site.yml` nur mit `common`/`ufw`.** Die Post-Tasks liefen mit `tags: [always]` bei jedem getaggten Lauf (z. B. `make dnsmasq`) und konnten dort UFW kurz abschalten. Jetzt Tags `common`, `base`, `ufw`.
- **`k3s_agent`: `ufw.yml` nur mit `k3s_agent_ufw_enable`.** Vorher legte die Rolle auch ohne den Schalter einen Teil der Regeln an.
- **Gemeinsame Werte an einer Stelle.** k8s-Voraussetzungen (Swap, Kernel-Module, sysctl) stehen in `roles/common/tasks/k8s_prerequisites.yml`, `k3s_agent` bindet die Datei per `import_role … tasks_from` ein. Das ntfy-Tripel kommt aus `homelab_ntfy_host/_ip/_topic`, die SSH-Werte des Power-Managers aus `group_vars/all.yml`, die Host-IPs in `dnsmasq.conf.j2` und den Semaphore-Inventories aus `hostvars` (die NAS bleibt fest, weil sie in den Semaphore-Inventories fehlt). Der Alias `worker-0` ist aus dnsmasq entfernt. Die Root-CA verteilt die Rolle [`homeserver_ca`](../02000_Tech/02200_Sicherheit/02203_HomeserverCa/index.md).
- **`semaphore_secrets` läuft nur noch als Abhängigkeit von `semaphore_bootstrap`** (Tag `semaphore-secrets`, `make semaphore` unverändert). Das Secret entsteht damit im dritten Play von `site.yml` statt direkt nach `argocd`; der Semaphore-Pod wartet so lange auf das Secret.
- **Verwaiste Semaphore-Projekte** löscht `semaphore_bootstrap` weiterhin, aber nur solange `semaphore_bootstrap_delete_orphan_projects` `true` ist. Mit `false` bleiben von Hand angelegte Projekte stehen.
- **`xibo_kiosk`: Display-Skript ohne Endlosschleife.** `xibosignage-display-mode.sh` kennt nur noch `once` und `par`; der Poll-Zweig und `xibo_kiosk_display_poll_seconds` wurden nie benutzt.
- **Stil (Punkt 25).** Task- und Handlernamen sind deutsch und kleingeschrieben, Begründungen aus den Templates stehen jetzt hier (k3s, crowdsec, vmagent, `worker_apt_update`, `libvirt_host`). Die gerenderten Dateien auf den Hosts ändern sich dadurch einmalig: Neustart von CrowdSec und vmagent, `netplan apply` auf worker-1 (`dns-fallback`) und auf Hosts mit `libvirt_host_configure_bridge: true` (`bridge-netplan`, Verbindung kann kurz abreißen), `config.yaml` und `audit-policy.yaml` von k3s ohne Neustart.
- **Offen:** Die Migrations-Tasks in `common`, `k3s_agent/ufw.yml`, `argocd`, `nightly_worker_wake` und `xibo_kiosk` bleiben, bis bestätigt ist, dass alle Hosts migriert sind.

### tailscale: Wiederholungen beim Paket-Server

`pkgs.tailscale.com` (CloudFront) setzt Verbindungen zeitweise zurück (`Connection reset by peer`, Lese-Timeout), über IPv4 wie IPv6, vom Homeserver wie vom Arbeitsrechner. Auch bei vorhandenem Schlüssel fragt `get_url` mit `force: false` den Server jedes Mal an, ob sich die Datei geändert hat, ein einzelner Abbruch ließ so ganze `make check`-Läufe scheitern. Schlüssel-Download, APT-Repository und Paketinstallation wiederholen deshalb bis zu fünfmal im Abstand von zehn Sekunden (`retries`/`until … is succeeded`). Die Prüfung des Schlüssel-Fingerprints danach bleibt unverändert.

### Konventionen der Linter-Konfiguration

Begründungen zu `.ansible-lint` und `.yamllint` stehen in [0900a_CiWorkflowsUndSkripte](../../capulus-core/09000_Hintergruende/0900a_CiWorkflowsUndSkripte.md#lint-konfiguration).
