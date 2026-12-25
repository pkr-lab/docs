# Netzdienste — DNS im Cluster

Dienste rund um die Namensauflösung: Pi-hole filtert Werbung und Tracking auf DNS-Ebene, die CoreDNS-Erweiterung macht die interne Zone `*.homeserver` für Pods auflösbar. Das Gesamtbild der DNS-Kette steht in [05001_DnsArchitecture](../../05000_Netzwerk/05001_DnsArchitecture.md), die Tier-Konvention in [05006_DomainTiers](../../05000_Netzwerk/05006_DomainTiers.md).

---

## Einträge

| Eintrag | Inhalt |
|---|---|
| [02b01_Pihole](02b01_Pihole/index.md) | Pi-hole — netzwerkweites Werbeblocking als Upstream von dnsmasq |
| [02b02_CorednsCustom](02b02_CorednsCustom/index.md) | CoreDNS-Erweiterung — `*.homeserver` im Cluster auflösen |
