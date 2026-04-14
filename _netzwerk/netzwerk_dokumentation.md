# Netzwerkdokumentation - Ist-Zustand nach PPPoE-Cutover, UniFi-Switch-Ausbau, DNS-Konsolidierung und IoT-Segmentierung

Stand: 2026-04-14

## 1. Kontext

- Produktiv- und Vertrauensnetz bleibt `192.168.178.0/24`.
- UniFi Cloud Gateway Fiber (UCGF) uebernimmt Routing, DHCP, WLAN-Zuordnung, zonenbasierte Firewall und den aktiven WAN-PPPoE-Client.
- DrayTek Vigor 167 arbeitet als Modem/Bridge vor der UCGF (kein eigenes VLAN-Tagging auf dem Modem).
- FRITZ!Box 7590 AX ist nicht mehr WAN-Upstream, sondern als Client an `UCGF Port 1` fuer Telefonie eingebunden.
- UniFi WireGuard VPN ist aktiv im Netz `192.168.250.0/24`.
- DNS wurde von QNAP-Containerbetrieb auf dedizierte VM konsolidiert.
- Home Assistant auf `.12` bleibt zentrale Steuerinstanz fuer Smart-Home-Automation.
- Zigbee2MQTT nutzt den SLZB-06P10 unter `192.168.178.62` (PoE, aktuell Trusted-Netz).

## 2. Logische Topologie

```text
Internet / DSL
-> DrayTek Vigor 167 (Bridge / Modem)
-> UCGF WAN (PPPoE-Client, VLAN 7 auf UniFi-WAN)
-> UCGF LAN / Gateway 192.168.178.1
-> UniFi-Managed-Switching (produktiver Stand) / AP-Uplinks
-> Virtuelle Netze und SSIDs
   - Trusted / Default   192.168.178.0/24
   - IoT / VLAN 20       10.10.20.0/24
   - Guest / VLAN 30     10.10.30.0/24

Seitenspur:
UCGF Port 1 -> FRITZ!Box 7590 AX (Client-Modus fuer Telefonie-Dienste)

VPN:
UniFi WireGuard -> VPN-Clients im Netz 192.168.250.0/24
```

## 3. Netze und Adressierung

| Netz | Subnetz | Gateway | Zweck |
| --- | --- | --- | --- |
| Trusted / Default | `192.168.178.0/24` | `192.168.178.1` | Hauptnetz fuer Benutzergeraete, Drucker, Scanner, Medien, Infrastruktur |
| IoT | `10.10.20.0/24` | `10.10.20.1` | Echo, Echo Show, WLED, ESPHome, Roborock, L900 und weitere Smart-Home-Geraete |
| Guest | `10.10.30.0/24` | `10.10.30.1` | reines Gastnetz |
| WireGuard VPN | `192.168.250.0/24` | UniFi WireGuard | VPN-Clients mit Zugriff auf interne Dienste |
| WAN (aktiv) | PPPoE | UCGF WAN | Internetzugang ueber DrayTek-Bridge, VLAN `7` auf UniFi-WAN |

## 4. Infrastruktur und feste Dienste

| Komponente | IP-Adresse | Rolle |
| --- | --- | --- |
| UCGF | `192.168.178.1` | Router / DHCP / VLAN-Gateway / Firewall / PPPoE-WAN |
| DrayTek Vigor 167 | n/a (Bridge) | DSL-Modem/Bridge vor UCGF |
| FRITZ!Box 7590 AX | DHCP-Client im Trusted-LAN | Telefonie-Server, nicht mehr WAN-Upstream |
| QNAP NAS | `192.168.178.10` | Infrastruktur-Host (VM/Docker/Reverse Proxy), kein aktiver DNS-Master |
| Ubuntu VM (QNAP) | `192.168.178.11` | AdGuard Primary (zentrale DNS-Instanz) |
| Home Assistant | `192.168.178.12` | Automation + AdGuard Secondary (synchronisierte Backup-Instanz) |
| SLZB-06P10 | `192.168.178.62` | Zigbee-Adapter fuer Zigbee2MQTT (PoE, aktuell nicht in IoT verschoben) |
| UniFi APs | bekannte Infrastrukturadressen im Trusted-Netz | WLAN-Infrastruktur |

Hinweise:

- QNAP-AdGuard auf `.10` ist gestoppt.
- DNS-Rewrites fuer `*.home.leimnitz.de` werden in AdGuard gepflegt.

## 5. SSID- und Rollenmodell

### Smallnet

- Netz: `Trusted / Default`
- Frequenzbaender: `2.4 GHz`, `5 GHz`, `6 GHz`
- Sicherheit: `WPA2/WPA3`
- Zweck: Benutzergeraete, Drucker, Scanner, Teufel Radio, MagentaTV und weitere vertrauenswuerdige Endgeraete
- `MLO` ist bewusst deaktiviert, weil damit in der Praxis Instabilitaeten aufgetreten sind

### smallnet-iot

- Netz: `IoT`
- Frequenzbaender: `2.4 GHz`
- Sicherheit: `WPA2`
- Zweck: Smart-Home- und Assistant-Geraete
- bewusst ohne Roaming- und WiFi-7-Experimente

### Guest

- Netz: `Guest`
- Frequenzbaender: `2.4 GHz`, `5 GHz`
- Sicherheit: `WPA2/WPA3`
- Zweck: Besuchergeraete

### smallnet-5g

- nicht mehr Teil des Zielbilds
- nur noch als Uebergangs- / Legacy-SSID betrachten, solange sie noch existiert

## 6. Aktuelle Geraetezuordnung

### IoT

- Echo Bad
- Echo Gast
- Echo Wohn
- Echo-Show
- esphome-web-e37ea4
- L900
- roborock-vacuum-a288
- wled-WLED
- wled-WLED-SoundReactive (beide Instanzen)

### Trusted

- EPSON-ES-580W
- HP Pro 9022e
- Galaxy-Tab-S6-Lite
- iPad
- MagentaTV
- S24-Ultra (beide Geraete)
- Tab-S10-Ultra
- Teufel RADIO 3SIXTY
- FRITZ!Box 7590 AX (Telefonie-Client)

### Guest

- keine festen Haushaltsgeraete
- nur Besuchergeraete

## 7. Firewall, DNS und Betriebsmodell

### Aktive Kernregeln

- `Allow Trusted to IoT` ist aktiv (stateful; Rueckverkehr wird automatisch zugelassen).
- `Allow IoT to DNS` ist aktiv fuer AdGuard auf `.11` und `.12`.
- `Allow IoT to HA` ist aktiv (aktuell noch breit als `ANY` umgesetzt; Port-Haertung offen).
- `Block IoT to Trusted (Rest)` ist aktiv (Minimalprinzip fuer IoT -> Intern).
- `Allow HA to Roborock UDP 58866` ist aktiv.
- `Allow HA to Roborock TCP 58867` ist aktiv.

### Segmentierungsstatus und Betriebsentscheidung

- Die IoT-Zone ist produktiv von Intern getrennt; keine Rueckkehr in ein unsegmentiertes Netz.
- Der entscheidende Stabilitaetsfix war die aktivierte Option fuer automatischen Rueckverkehr auf erlaubten Flows.
- Das zuletzt beobachtete Zigbee2MQTT-Problem war ein Adapter-/Session-Thema und kein VLAN-/Firewall-Problem.
- Der SLZB-Adapter bleibt vorerst bewusst im Trusted-Netz, um Stabilitaet waehrend des laufenden Betriebs zu priorisieren.

### WAN-, DNS- und DDNS-Modell

- PPPoE laeuft auf der UCGF.
- VLAN-Tagging fuer den WAN-Zugang ist auf UniFi auf `VLAN 7` gesetzt.
- DrayTek Vigor 167 arbeitet ohne eigenes VLAN-Tagging als Bridge.
- Cloudflare DynDNS wird direkt aus UniFi aktualisiert (`home.leimnitz.de`).
- NGINX bleibt zentraler Reverse Proxy.
- AdGuard Primary ist `192.168.178.11`.
- AdGuard Secondary ist `192.168.178.12` (synchronisierte Backup-Instanz).
- UniFi DNS ist fest gesetzt (kein Auto): LAN, WAN und WireGuard VPN zeigen auf `.11`.

### DNS-Details fuer LAN und VPN

- AdGuard lauscht auf `0.0.0.0:53`.
- `private_networks` enthaelt auch `192.168.250.0/24`.
- WireGuard-Clients erreichen DNS direkt und werden korrekt erkannt.

### Wichtige Betriebsregeln

- VLAN-uebergreifendes `mDNS` wird nicht als zuverlaessige Grundlage eingeplant.
- Lokal integrierte IoT-Geraete arbeiten mit festen DHCP-Reservations und bei Bedarf nachgezogenen Ziel-IPs in Apps und Integrationen.
- IPv6 ist derzeit bewusst deaktiviert (kein Mischbetrieb, kontrollierte spaetere Aktivierung).
- Keine Rueckkehr zu QNAP als DNS-Host auf Port 53.

## 8. Physischer Ist-Zustand

- Die physische Grundstruktur aus UCGF, eingebauten UniFi-Switches und den drei U7-AP-Pfaden ist produktiv.
- WAN-Pfad wurde auf `DrayTek Vigor 167 (Bridge) -> UCGF WAN` umgestellt.
- FRITZ!Box ist an `UCGF Port 1` fuer Telefonie angebunden, nicht mehr als Internet-Upstream.
- Der zuvor geplante UniFi-Switch-Ausbau ist umgesetzt; naechste Schritte sind jetzt Feintuning, Portprofil-Haertung und IPv6.

## 9. Produktiver UniFi-Switch-Aufbau

Der UniFi-Switch-Aufbau ist produktiv umgesetzt. Basis blieb das in `netzwerkdiagramm_switchplan_unifi.drawio` hinterlegte Design; Abweichungen sind als Betriebsrealitaet zu dokumentieren.

### Aktive Komponenten laut aktuellem Topology-Stand

- UniFi Switch Flex 2.5G (Abstellraum)
- UniFi Switch Flex 2.5G (Gastzimmer)
- UniFi Switch Flex 2.5G 8 PoE (Wohnzimmer)
- Netgear SX105 als 10G-Insel im Gastzimmer
- U7 Pro Schlafzimmer direkt im Backbone-Pfad

### Gastzimmer-Segment (aktueller Stand)

- Der fruehere SX1008 ist ersetzt durch SX105.
- Am SX105 haengen nur QNAP und Laptop.
- Weitere Gastzimmer-Geraete haengen am USW Flex 2.5 oder im WLAN.

### Porthinweis zur aktuellen Lage

- `UCGF Port 1` ist aktuell durch die FRITZ!Box (Telefonie-Client) belegt.
- Der Portplan fuer Backbone/Uplinks muss bei weiteren Optimierungen laufend mit den real belegten UCGF-Ports abgeglichen werden.

### Planungsregel fuer Portprofile

- `Trunk / Backbone`: `Trusted + IoT + Guest`
- `Access Trusted`: nur `192.168.178.0/24`
- `Access IoT`: nur `10.10.20.0/24`

## 10. Architekturhinweise

- Das Trusted-LAN-Subnetz wurde bei der Migration und auch bei der VLAN-Einfuehrung nicht geaendert.
- Providerunabhaengigkeit ist Zielbild: aktuell PPPoE via DSL/DrayTek, spaeter FTTH via ONT.
- Es sollen keine Produktiv-Clients direkt am WAN-Uebergabepunkt betrieben werden.
- Apps wie WLED muessen nach einem echten VLAN-Umzug auf die neue feste IoT-IP zeigen.
- Home Assistant kennt die migrierten IoT-Geraete wieder und Alexa steuert diese Geraete weiterhin ueber Home Assistant.

## 11. Zielbild

### Aktuelles Zielbild nach DNS-Konsolidierung

- UCGF bleibt zentrales internes Gateway.
- UCGF bleibt zentrale Policy-Instanz fuer Segmentierung und Firewall.
- FRITZ!Box bleibt nur noch Telefonie-Komponente im LAN.
- DNS-Primary ist AdGuard auf VM `.11`.
- DNS-Secondary bleibt auf `.12` als synchronisierte Backup-Instanz.
- Home Assistant `.12` bleibt stabil erreichbar und zentrale Broker-/Steuerinstanz fuer IoT.
- `Smallnet` bleibt die eine Trusted-SSID.
- `smallnet-iot` bleibt die eine IoT-SSID.
- `Guest` bleibt das Gastnetz.
- `smallnet-5g` soll mittelfristig entfallen.
- Stabilitaet hat Vorrang vor maximaler Haertung und vor parallelen Umbauten.

### Naechster Ausbauschritt

- zuerst 3 Tage Stabilitaetsbeobachtung ohne weitere strukturelle Eingriffe
- danach HA-Kommunikation von IoT nach `.12` portbasiert einschraenken (statt `ANY`)
- optional DNS-Enforcement fuer IoT (nur AdGuard `.11` und `.12` erlauben)
- optional IoT -> Internet gezielt reduzieren
- Logging fuer geblockte Verbindungen aktivieren (Feintuning/Diagnose)
- kontrollierte IPv6-Aktivierung als separater, spaeterer Schritt

### Zielbild fuer FTTH

- `ONT -> UCGF` direkt
- DrayTek Vigor 167 entfaellt in diesem Zielbild
- FRITZ!Box bleibt optional nur fuer Telefonie als interner Client

## 12. Migrationsnotiz (2026-04-14)

- WAN-Cutover auf PPPoE ueber DrayTek-Bridge bleibt stabil.
- Switch-Ausbau auf UniFi-Hardware ist produktiv.
- DNS wurde auf dedizierte VM migriert: Primary `.11`, Secondary `.12`.
- QNAP-AdGuard `.10` wurde deaktiviert.
- UniFi DNS fuer LAN/WAN/VPN zeigt konsistent auf `.11`.
- IoT-Zone ist produktiv getrennt; Intern -> IoT ist erlaubt, IoT -> Intern ist auf Ausnahmen reduziert.
- Firewall-Rueckverkehr auf erlaubten Flows ist aktiv und war entscheidend fuer den stabilen Betrieb.
- Zigbee2MQTT-Ausfallursache war Adapter-/Session-bezogen, nicht netzwerkseitig.

## 13. Offene Punkte

- IoT -> HA ist aktuell zu breit gefasst (`ANY` statt zielgerichteter Ports).
- DNS-Enforcement fuer IoT ist noch nicht final (potenziell noch alternative Resolver erreichbar).
- IoT -> Internet ist noch nicht auf ein minimales Zielset reduziert.
- Logging/Monitoring fuer gezielte Firewall-Drops ist noch nicht aktiv.
- Architekturentscheidung offen: SLZB-06P10 langfristig ins IoT-Netz verschieben oder bewusst in Trusted belassen.
- IPv6 derzeit nicht funktionsfaehig (noch kein Prefix auf WAN).
- UniFi IPv6-Konfiguration (DHCPv6-PD + LAN-RA) steht weiterhin aus.

## 14. Validierungscheckliste

- PPPoE-WAN ist verbunden und zeigt eine oeffentliche IPv4.
- `Smallnet` haengt im Trusted-Netz `192.168.178.0/24`.
- `smallnet-iot` haengt im IoT-Netz `10.10.20.0/24`.
- `Guest` haengt im Gastnetz `10.10.30.0/24`.
- IoT-Geraete erhalten `10.10.20.x` und sind in Home Assistant erreichbar.
- Intern -> IoT funktioniert inkl. stateful Rueckverkehr stabil.
- IoT -> Intern ist nur fuer DNS (`.11`, `.12`) und HA (`.12`) freigegeben.
- Alexa steuert die ueber Home Assistant freigegebenen Geraete weiterhin.
- Roborock arbeitet lokal in Home Assistant und faellt nicht auf die Cloud-API zurueck.
- Zigbee2MQTT mit SLZB-06P10 (`192.168.178.62`) arbeitet stabil ueber den aktuellen Trusted-Pfad.
- DNS fuer LAN/WAN/WireGuard zeigt konsistent auf `192.168.178.11`.
- DNS-Rewrites `*.home.leimnitz.de` funktionieren im LAN und im VPN.
- WireGuard-Clients aus `192.168.250.0/24` werden in AdGuard korrekt erkannt.
- Cloudflare-DynDNS fuer `home.leimnitz.de` wird aus UniFi aktualisiert.
