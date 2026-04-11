# Netzwerkdokumentation - Ist-Zustand nach PPPoE-Cutover, UniFi-Switch-Ausbau und DNS-Konsolidierung

Stand: 2026-04-10

## 1. Kontext

- Produktiv- und Vertrauensnetz bleibt `192.168.178.0/24`.
- UniFi Cloud Gateway Fiber (UCGF) uebernimmt Routing, DHCP, WLAN-Zuordnung, zonenbasierte Firewall und den aktiven WAN-PPPoE-Client.
- DrayTek Vigor 167 arbeitet als Modem/Bridge vor der UCGF (kein eigenes VLAN-Tagging auf dem Modem).
- FRITZ!Box 7590 AX ist nicht mehr WAN-Upstream, sondern als Client an `UCGF Port 1` fuer Telefonie eingebunden.
- UniFi WireGuard VPN ist aktiv im Netz `192.168.250.0/24`.
- DNS wurde von QNAP-Containerbetrieb auf dedizierte VM konsolidiert.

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

- `Allow IoT to QNAP DNS` (Legacy-Name; DNS-Ziel im Betrieb auf neue AdGuard-Primary umgestellt)
- `Allow Trusted to IoT`
- `Allow HA to Roborock UDP 58866`
- `Allow HA to Roborock TCP 58867`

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
- FRITZ!Box bleibt nur noch Telefonie-Komponente im LAN.
- DNS-Primary ist AdGuard auf VM `.11`.
- DNS-Secondary bleibt auf `.12` als synchronisierte Backup-Instanz.
- `Smallnet` bleibt die eine Trusted-SSID.
- `smallnet-iot` bleibt die eine IoT-SSID.
- `Guest` bleibt das Gastnetz.
- `smallnet-5g` soll mittelfristig entfallen.

### Naechster Ausbauschritt

- kontrollierte IPv6-Aktivierung als sauberes Dual-Stack-Design
- DNS-Failover verbessern (Health-Check statt rein statischer Secondary)
- Monitoring fuer DNS-Primary und Sync-Zustand etablieren
- stabile VLAN-Fuehrung fuer kabelgebundene Segmente verifizieren und absichern

### Zielbild fuer FTTH

- `ONT -> UCGF` direkt
- DrayTek Vigor 167 entfaellt in diesem Zielbild
- FRITZ!Box bleibt optional nur fuer Telefonie als interner Client

## 12. Migrationsnotiz (2026-04-10)

- WAN-Cutover auf PPPoE ueber DrayTek-Bridge bleibt stabil.
- Switch-Ausbau auf UniFi-Hardware ist produktiv.
- DNS wurde auf dedizierte VM migriert: Primary `.11`, Secondary `.12`.
- QNAP-AdGuard `.10` wurde deaktiviert.
- UniFi DNS fuer LAN/WAN/VPN zeigt konsistent auf `.11`.

## 13. Offene Punkte

- IPv6 derzeit nicht funktionsfaehig (noch kein Prefix auf WAN).
- UniFi IPv6-Konfiguration (DHCPv6-PD + LAN-RA) steht aus.
- Cloudflare AAAA-DynDNS derzeit noch nicht sinnvoll nutzbar.
- Optional: DNS-Monitoring/Health-Check fuer intelligentes Failover.
- Optional: Sync-Intervall `.11 -> .12` weiter verkuerzen.
- Langfristig: Entscheidung, ob `.12` reiner Fallback bleibt oder vollwertiger HA-Knoten wird.

## 14. Validierungscheckliste

- PPPoE-WAN ist verbunden und zeigt eine oeffentliche IPv4.
- `Smallnet` haengt im Trusted-Netz `192.168.178.0/24`.
- `smallnet-iot` haengt im IoT-Netz `10.10.20.0/24`.
- `Guest` haengt im Gastnetz `10.10.30.0/24`.
- IoT-Geraete erhalten `10.10.20.x` und sind in Home Assistant erreichbar.
- Alexa steuert die ueber Home Assistant freigegebenen Geraete weiterhin.
- Roborock arbeitet lokal in Home Assistant und faellt nicht auf die Cloud-API zurueck.
- DNS fuer LAN/WAN/WireGuard zeigt konsistent auf `192.168.178.11`.
- DNS-Rewrites `*.home.leimnitz.de` funktionieren im LAN und im VPN.
- WireGuard-Clients aus `192.168.250.0/24` werden in AdGuard korrekt erkannt.
- Cloudflare-DynDNS fuer `home.leimnitz.de` wird aus UniFi aktualisiert.
