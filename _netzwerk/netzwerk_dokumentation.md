# Netzwerkdokumentation - Ist-Zustand mit UCGF, VLAN-Segmentierung und stabilem internem IPv6-DNS

Stand: 2026-06-05

## 1. Kontext

- UniFi Cloud Gateway Fiber (UCGF) ist produktiver Router, Gateway, DHCP-, WLAN- und Firewall-Knoten.
- WAN laeuft ueber Telekom VDSL mit `PPPoE` auf der UCGF; vorgelagert arbeitet ein `DrayTek Vigor 167` als Bridge/Modem.
- VLAN-Tagging fuer den WAN-Zugang liegt auf der UCGF bei `VLAN 7`.
- FRITZ!Box `4690` arbeitet im Trusted-LAN unter `192.168.178.2` nur noch als Telefonie-System, DECT-Basis und Client hinter UniFi.
- Die FRITZ!Box ist weder Router noch DHCP-Instanz noch Teil der WLAN-Infrastruktur.
- Aktive interne Netze:
  - Trusted / Intern: `192.168.178.0/24`, `VLAN 1`, Gateway `192.168.178.1`
  - IoT: `10.10.20.0/24`, `VLAN 20`, Gateway `10.10.20.1`
  - Guest: `10.10.30.0/24`, `VLAN 30`, Gateway `10.10.30.1`
  - WireGuard VPN: `192.168.250.0/24`
- DNS-Primary ist AdGuard auf der Ubuntu-VM auf QNAP unter `192.168.178.11`.
- DNS-Secondary ist AdGuard auf Home Assistant unter `192.168.178.12`.
- Interne Clients sollen DNS ueber AdGuard erhalten, nicht ueber UCGF-interne Resolver oder externe DNS-Server.
- Telekom IPv6 Prefix Delegation funktioniert; globale `2003:f3:...`-Praefixe koennen sich nach Reboot oder WAN-Neuaufbau aendern.
- Fuer das Trusted-LAN ist deshalb zusaetzlich eine stabile ULA definiert: `fd8b:178:178::/64`.
- Zigbee2MQTT nutzt den SLZB-06P10 unter `192.168.178.62` (PoE, aktuell bewusst im Trusted-Netz).

## 2. Logische Topologie

```text
Internet / Telekom VDSL
-> DrayTek Vigor 167 (Bridge / Modem)
-> UCGF WAN (PPPoE-Client, VLAN 7)
-> UCGF Trusted Gateway 192.168.178.1 + fd8b:178:178::1/64
-> UniFi-Managed-Switching / AP-Uplinks
-> Virtuelle Netze und SSIDs
   - Trusted / Default   192.168.178.0/24   + ULA fd8b:178:178::/64
   - IoT / VLAN 20       10.10.20.0/24
   - Guest / VLAN 30     10.10.30.0/24

Seitenspur:
UCGF Port 1 -> FRITZ!Box 4690 (`192.168.178.2`, Telefonie / DECT / Client im Trusted-LAN)

VPN:
UniFi WireGuard -> VPN-Clients im Netz 192.168.250.0/24
```

## 3. Netze und Adressierung

| Netz | IPv4 | IPv6 / ULA | Gateway | Zweck |
| --- | --- | --- | --- | --- |
| Trusted / Default | `192.168.178.0/24` | `fd8b:178:178::/64` | `192.168.178.1`, `fd8b:178:178::1` | Hauptnetz fuer Benutzergeraete, Drucker, Scanner, Medien und Infrastruktur |
| IoT | `10.10.20.0/24` | Provider-Prefix via DHCPv6-PD/RA moeglich, aber keine festen DNS-Ziele aus globalen Telekom-Praefixen | `10.10.20.1` | Echo, Echo Show, WLED, ESPHome, Roborock, L900 und weitere Smart-Home-Geraete |
| Guest | `10.10.30.0/24` | Provider-Prefix via DHCPv6-PD/RA moeglich | `10.10.30.1` | reines Gastnetz |
| WireGuard VPN | `192.168.250.0/24` | derzeit keine separate stabile ULA dokumentiert | UniFi WireGuard | VPN-Clients mit Zugriff auf interne Dienste |
| WAN (aktiv) | PPPoE | globale Telekom-IPv4/IPv6 dynamisch | UCGF WAN | Internetzugang ueber DrayTek-Bridge, VLAN `7` auf UniFi-WAN |

## 4. Infrastruktur und feste Dienste

| Komponente | IPv4 | IPv6 / ULA | Rolle |
| --- | --- | --- | --- |
| UCGF | `192.168.178.1` | `fd8b:178:178::1/64` auf `br0` | Router / DHCP / VLAN-Gateway / Firewall / PPPoE-WAN |
| DrayTek Vigor 167 | n/a (Bridge) | n/a | DSL-Modem/Bridge vor UCGF |
| FRITZ!Box 4690 | `192.168.178.2` | keine feste interne Dokumentationsadresse gepflegt | Telefonie-System / DECT-Basis / Client im Trusted-LAN; nicht Router, nicht DHCP, nicht WLAN-Infrastruktur |
| QNAP NAS | `192.168.178.10` | keine produktive DNS-Rolle | Infrastruktur-Host fuer VM / Docker / Reverse Proxy; InfluxDB 2 auf TCP `8086` |
| Ubuntu VM (QNAP) | `192.168.178.11` | `fd8b:178:178::11/64` | AdGuard Primary (zentrale DNS-Instanz) |
| Home Assistant | `192.168.178.12` | `fd8b:178:178:0:6e1f:f7ff:fe1b:69c5/64` | Automation + AdGuard Secondary (synchronisierte Backup-Instanz) |
| SLZB-06P10 | `192.168.178.62` | n/a | Zigbee-Adapter fuer Zigbee2MQTT (PoE, aktuell nicht in IoT verschoben) |
| UniFi APs | bekannte Infrastrukturadressen im Trusted-Netz | Provider-Prefix / Management je nach Interface | WLAN-Infrastruktur |

Hinweise:

- QNAP-AdGuard auf `.10` ist gestoppt und bleibt ausser Betrieb.
- InfluxDB `2.9.1` laeuft auf dem QNAP als Docker-Container `influxdb2` und ist nur im Trusted-LAN unter `192.168.178.10:8086` gebunden.
- Persistente InfluxDB-2-Daten und Migrationsartefakte liegen unter `/share/Container/influxdb2/`; die versionierte Compose-Datei liegt im Repository unter `_netzwerk/qnap/influxdb2/compose.yaml`.
- Migrationsstand `2026-09-06`: Der gepruefte v1-Datenbestand ist vollstaendig in InfluxDB `2.9.1` importiert. Home Assistant und Grafana nutzen produktiv die v1-Kompatibilitaetsschnittstelle auf dem QNAP; die alte lokale InfluxDB-1-App ist als zeitlich begrenzter Rueckfallweg gestoppt, aber noch installiert.
- DNS-Rewrites fuer `*.home.leimnitz.de` werden in AdGuard gepflegt.
- Auf der Ubuntu-VM `.11` laeuft zusaetzlich der periodische Cloudflare-Updater fuer den oeffentlichen `AAAA`-Record von `wg.leimnitz.de`.
- Home Assistant nutzt bewusst nicht `fd8b:178:178::12`; diese Adresse ist dort nicht vorhanden.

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
- FRITZ!Box 4690 (`192.168.178.2`, Telefonie / DECT)

### Guest

- keine festen Haushaltsgeraete
- nur Besuchergeraete

## 7. Firewall, DNS und Betriebsmodell

### Aktive Kernregeln

- `Allow Trusted to IoT` ist aktiv (stateful; Rueckverkehr wird automatisch zugelassen).
- `Allow IoT to DNS` ist aktiv fuer das IPv4-Objekt `ADGUARD_DNS` mit `192.168.178.11` und `192.168.178.12` auf Port `53` TCP/UDP.
- `Allow IoT to DNS` ist separat fuer das IPv6-Objekt `ADGUARD_DNS_V6` aufgebaut; produktiver Primary ist `fd8b:178:178::11`, die HA-ULA wird erst nach erfolgreichem DNS-Test dauerhaft aufgenommen.
- `Allow IoT to Home Assistant` ist aktiv (aktuell noch breit als `ANY` auf Ziel `192.168.178.12` umgesetzt; Port-Haertung offen).
- `Block IoT to Trusted (Rest)` ist aktiv (Minimalprinzip fuer IoT -> Intern).
- `Allow HA to Roborock UDP 58866` ist aktiv.
- `Allow HA to Roborock TCP 58867` ist aktiv.

### Segmentierungsstatus und Betriebsentscheidung

- Die IoT-Zone ist produktiv von Intern getrennt; keine Rueckkehr in ein unsegmentiertes Netz.
- VLAN-/RA-Leak ueber den Pfad zum SX105 war Ursache dafuer, dass Windows zeitweise fremde VLAN-Praefixe wie `f901` und `f902` gesehen hat; dieser Fehler ist behoben.
- Der Port vom UniFi-Switch zum SX105 ist bewusst ein reiner `Access Trusted`-Port.
- Auf dem SX105 werden keine VLAN-Trunks gefahren; `Native VLAN: Trusted`, alle getaggten VLANs blockiert.
- Der entscheidende Stabilitaetsfix fuer den laufenden IoT-Betrieb war die aktivierte Option fuer automatischen Rueckverkehr auf erlaubten Flows.
- Das zuletzt beobachtete Zigbee2MQTT-Problem war ein Adapter-/Session-Thema und kein VLAN-/Firewall-Problem.
- Der SLZB-Adapter bleibt vorerst bewusst im Trusted-Netz, um Stabilitaet waehrend des laufenden Betriebs zu priorisieren.

### WAN-, DNS- und DDNS-Modell

- PPPoE laeuft auf der UCGF.
- VLAN-Tagging fuer den WAN-Zugang ist auf UniFi auf `VLAN 7` gesetzt.
- DrayTek Vigor 167 arbeitet ohne eigenes VLAN-Tagging als Bridge.
- `home.leimnitz.de` bleibt als Bestands-/Reverse-Proxy-Name bewusst `IPv4-only`.
- Der `A`-Record zeigt auf die WAN-IPv4 der UCGF.
- Fuer `home.leimnitz.de` gibt es aktuell bewusst keinen `AAAA`-Record, solange WireGuard auf der UCGF laeuft.
- `wg.leimnitz.de` ist der getrennte oeffentliche WireGuard-Endpunktname.
- Fuer `wg.leimnitz.de` existieren in Cloudflare ein `A`- und ein `AAAA`-Record im Modus `DNS only`.
- Der `AAAA`-Record von `wg.leimnitz.de` wird auf der Ubuntu-/AdGuard-VM `.11` per Script und `systemd`-Timer gepflegt.
- Das Script liest die aktuelle globale IPv6 der VM, extrahiert daraus das aktuelle Telekom-/Trusted-Praefix und setzt in Cloudflare gezielt `<Praefix>::1` als Ziel fuer die UCGF-/WireGuard-Erreichbarkeit.
- Keine oeffentliche IPv6-Freigabe fuer QNAP, Home Assistant, AdGuard oder NGINX.
- NGINX bleibt zentraler Reverse Proxy.
- WAN-IPv6-DNS in UniFi sollte auf automatisch bleiben; die zentrale Client-DNS-Steuerung erfolgt in den LAN-/VLAN-Netzen.
- Telekom IPv6-PD funktioniert produktiv, aber globale Prefixe koennen sich bei Reboot oder WAN-Neuaufbau aendern.

### Cloudflare-AAAA-Update fuer WireGuard

Zweck:

- Der oeffentliche WireGuard-Endpunkt bleibt unter `wg.leimnitz.de` stabil erreichbar, obwohl sich das globale Telekom-IPv6-Praefix aendern darf.
- `home.leimnitz.de` bleibt davon getrennt und weiterhin bewusst ohne `AAAA`-Record.

Abhaengigkeiten:

- Ausfuehrungsort ist die Ubuntu-/AdGuard-VM `192.168.178.11`.
- Cloudflare-API-Token mit mindestens `DNS Edit` fuer die Zone `leimnitz.de`.
- Cloudflare-Zone `leimnitz.de` mit vorhandenem `AAAA`-Record fuer `wg.leimnitz.de`.
- Auf der VM sind `curl`, `jq`, `iproute2` und `systemd` verfuegbar.

Eingaenge / Parameter:

- Token-Datei auf der VM: `/etc/cloudflare-wg.env`
- Relevante Parameter: `CF_TOKEN`, `ZONE_NAME=leimnitz.de`, `RECORD_NAME=wg.leimnitz.de`, `IFACE=ens3`
- Script-Pfad: `/usr/local/sbin/update-cloudflare-wg-aaaa.sh`
- Timer/Service: `cf-wg-aaaa.timer` und `cf-wg-aaaa.service`

Ausgaben / Nebenwirkungen:

- Der Cloudflare-`AAAA`-Record von `wg.leimnitz.de` wird bei Bedarf auf die aus dem aktuellen Praefix berechnete UCGF-Adresse `<Praefix>::1` aktualisiert.
- Keine Aenderung am internen DNS-Modell mit ULA-Adressen.
- Keine Aenderung an `home.leimnitz.de`; dieser Name bleibt oeffentlich `IPv4-only`.
- Logausgaben landen ueber `logger` im Journal der VM.

Betriebsmodell:

- Beim Start liest das Script die globale IPv6 der VM auf `ens3`.
- Daraus werden die ersten vier Hextets als aktuelles Provider-/Trusted-Praefix abgeleitet.
- Als Ziel wird daraus `::1` gebildet, also die oeffentlich erreichbare UCGF-/WireGuard-IPv6 innerhalb des aktuellen Praefixes.
- Der Timer startet nach Boot und anschliessend periodisch alle `10` Minuten.
- Wenn sich das Ziel nicht geaendert hat, beendet sich das Script ohne Cloudflare-Update.

Troubleshooting:

- Wenn kein globales IPv6 auf `ens3` gefunden wird, bricht das Script ohne Update ab.
- Wenn Zone oder Record in Cloudflare fehlen, bleibt der bestehende DNS-Stand unveraendert und das Journal zeigt den Fehler.
- Wenn `wg.leimnitz.de` auf einen alten Wert zeigt, zuerst `journalctl -u cf-wg-aaaa.service -n 50` auf der VM pruefen.
- Bei Interface-Aenderungen auf der VM muss `IFACE` in `/etc/cloudflare-wg.env` angepasst werden.

### DNS-Details fuer LAN, VLANs und VPN

- DNS-Primary IPv4 ist `192.168.178.11`.
- DNS-Secondary IPv4 ist `192.168.178.12`.
- Stabile interne IPv6-DNS-Ziele werden ueber ULA verteilt, nicht ueber dynamische Telekom-IPv6-Adressen.
- UCGF Trusted ULA-Gateway ist `fd8b:178:178::1/64`.
- AdGuard Primary VM hat die statische ULA `fd8b:178:178::11/64`.
- Home Assistant hat die stabile EUI-64-ULA `fd8b:178:178:0:6e1f:f7ff:fe1b:69c5/64`.
- Home Assistant laeuft dafuer mit `ipv6 addr_gen_mode: eui64` und `ipv6 privacy: disabled`.
- AdGuard auf Home Assistant musste nach der neuen IPv6-Adresse neu gestartet werden.
- Ziel-DNS fuer interne Clients ist:
  - `192.168.178.11`
  - `192.168.178.12`
  - `fd8b:178:178::11`
  - `fd8b:178:178:0:6e1f:f7ff:fe1b:69c5`
- WireGuard-Clients aus `192.168.250.0/24` erreichen den internen DNS weiterhin direkt; `private_networks` enthaelt das VPN-Netz.

### Wichtige Betriebsregeln

- Keine dynamischen Telekom-IPv6-Adressen als DNS-Ziel verteilen oder in Firewall-Objekten dauerhaft eintragen.
- Keine `2003:f3:...`-Adressen fuer AdGuard dauerhaft in UniFi-Objekten pflegen.
- `fd8b:178:178::11` ist der produktive Primary IPv6-DNS.
- Home Assistant darf nicht als `fd8b:178:178::12` dokumentiert oder konfiguriert werden.
- VLAN-uebergreifendes `mDNS` wird nicht als zuverlaessige Grundlage eingeplant.
- Lokal integrierte IoT-Geraete arbeiten mit festen DHCP-Reservations und bei Bedarf nachgezogenen Ziel-IPs in Apps und Integrationen.
- Keine Rueckkehr zu QNAP als DNS-Host auf Port `53`.

## 8. Physischer Ist-Zustand

- Die physische Grundstruktur aus UCGF, eingebauten UniFi-Switches und den drei U7-AP-Pfaden ist produktiv.
- WAN-Pfad ist `DrayTek Vigor 167 (Bridge) -> UCGF WAN`.
- FRITZ!Box 4690 ist an `UCGF Port 1` fuer Telefonie und DECT angebunden, nicht mehr als Internet-Upstream.
- Der UniFi-Switch-Ausbau ist produktiv; aktuelle Feinarbeit betrifft DNS-Haertung, Portprofile und die saubere IPv6-/ULA-Verteilung.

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
- Der Uplink zum SX105 bleibt ein reiner Trusted-Access-Port; keine VLAN-Trunks ueber SX105.

### Porthinweis zur aktuellen Lage

- `UCGF Port 1` ist aktuell durch die FRITZ!Box 4690 (`192.168.178.2`) belegt.
- Der Portplan fuer Backbone/Uplinks muss bei weiteren Optimierungen laufend mit den real belegten UCGF-Ports abgeglichen werden.

### Planungsregel fuer Portprofile

- `Trunk / Backbone`: `Trusted + IoT + Guest`
- `Access Trusted`: nur `192.168.178.0/24`
- `Access IoT`: nur `10.10.20.0/24`
- `SX105-Uplink`: `Access Trusted`, keine getaggten VLANs

## 10. Architekturhinweise

- Das Trusted-LAN-Subnetz wurde bei der Migration und auch bei der VLAN-Einfuehrung nicht geaendert.
- Providerunabhaengigkeit bleibt Zielbild: aktuell PPPoE via DSL/DrayTek, spaeter FTTH via ONT.
- Es sollen keine Produktiv-Clients direkt am WAN-Uebergabepunkt betrieben werden.
- Apps wie WLED muessen nach einem echten VLAN-Umzug auf die neue feste IoT-IP zeigen.
- Home Assistant kennt die migrierten IoT-Geraete wieder und Alexa steuert diese Geraete weiterhin ueber Home Assistant.
- Die interne DNS-Architektur ist absichtlich vom oeffentlichen Telekom-IPv6-Praefix entkoppelt.

## 11. Zielbild

### Aktuelles Zielbild fuer internes DNS

- UCGF bleibt zentrales internes Gateway und zentrale Policy-Instanz fuer Segmentierung und Firewall.
- FRITZ!Box 4690 bleibt nur noch Telefonie- und DECT-Komponente im LAN.
- DNS-Primary bleibt AdGuard auf der VM unter `.11` und `fd8b:178:178::11`.
- DNS-Secondary bleibt AdGuard auf Home Assistant unter `.12`; die stabile HA-ULA ist vorbereitet und wird nach erfolgreichem DNS-Test final als IPv6-DNS ausgerollt.
- Home Assistant `.12` bleibt stabile Steuerinstanz fuer IoT und Smart Home.
- `Smallnet` bleibt die eine Trusted-SSID.
- `smallnet-iot` bleibt die eine IoT-SSID.
- `Guest` bleibt das Gastnetz.
- `smallnet-5g` soll mittelfristig entfallen.
- Stabilitaet und nachvollziehbare interne DNS-Pfade haben Vorrang vor parallelen Umbauten.

### Naechster sinnvoller Schritt

1. HA-AdGuard IPv6-DNS final testen:

   ```powershell
   nslookup google.com fd8b:178:178:0:6e1f:f7ff:fe1b:69c5
   ```

2. Wenn erfolgreich, in UniFi `ADGUARD_DNS_V6` auf beide stabilen ULA-Ziele setzen:

   ```text
   fd8b:178:178::11
   fd8b:178:178:0:6e1f:f7ff:fe1b:69c5
   ```

3. Danach in Trusted und IoT als IPv6-DNS verteilen:

   ```text
   fd8b:178:178::11
   fd8b:178:178:0:6e1f:f7ff:fe1b:69c5
   ```

4. Clients erneuern und pruefen:

   ```powershell
   ipconfig /release6
   ipconfig /renew6
   ipconfig /flushdns
   ipconfig /all
   ```

5. Erwarteter DNS-Stand auf Clients:

   ```text
   192.168.178.11
   192.168.178.12
   fd8b:178:178::11
   fd8b:178:178:0:6e1f:f7ff:fe1b:69c5
   ```

### Zielbild fuer FTTH

- `ONT -> UCGF` direkt
- DrayTek Vigor 167 entfaellt in diesem Zielbild
- FRITZ!Box bleibt optional nur fuer Telefonie als interner Client; aktuell ist dies die FRITZ!Box 4690 unter `192.168.178.2`

## 12. Migrationsnotiz (2026-05-08)

- WAN-Cutover auf PPPoE ueber DrayTek-Bridge bleibt stabil.
- Switch-Ausbau auf UniFi-Hardware ist produktiv.
- DNS bleibt auf dedizierter VM `.11` und Home Assistant `.12` konsolidiert.
- QNAP-AdGuard `.10` bleibt deaktiviert.
- IPv6-PD von Telekom funktioniert produktiv.
- Trusted nutzt zusaetzlich die stabile ULA `fd8b:178:178::/64`.
- UCGF fuehrt `fd8b:178:178::1/64` auf `br0` ueber ein idempotentes systemd-Script mit Timer.
- Home Assistant wurde auf `ipv6 addr_gen_mode: eui64` und `ipv6 privacy: disabled` gesetzt.
- Home Assistant nutzt damit stabil `fd8b:178:178:0:6e1f:f7ff:fe1b:69c5/64`.
- AdGuard auf Home Assistant musste nach der neuen IPv6-Adresse neu gestartet werden.
- UniFi-Objekte fuer DNS werden getrennt nach IPv4 und IPv6 gepflegt.
- Der SX105-Pfad wurde auf reinen Trusted-Access korrigiert; der vorherige VLAN-/RA-Leak ist behoben.

## 13. Migrationsnotiz (2026-05-28)

- Oeffentliche WireGuard-Erreichbarkeit ist DNS-seitig jetzt sauber von `home.leimnitz.de` getrennt.
- `home.leimnitz.de` bleibt Reverse-Proxy-/Bestandsname ohne `AAAA`-Record.
- `wg.leimnitz.de` ist als eigener Cloudflare-Endpunkt fuer WireGuard dokumentiert.
- Auf der Ubuntu-/AdGuard-VM `.11` laeuft ein periodischer Cloudflare-`AAAA`-Updater fuer `wg.leimnitz.de`.
- Der Updater berechnet aus der aktuellen globalen IPv6 der VM das aktuelle WAN-/WireGuard-Ziel `<Praefix>::1` und patcht nur bei echter Aenderung.

## 14. Migrationsnotiz (2026-06-05)

- Die bisherige FRITZ!Box `7590 AX` ist ausser Betrieb und als Rueckfallgeraet eingelagert.
- Produktiv im Trusted-LAN arbeitet jetzt die FRITZ!Box `4690` unter `192.168.178.2`.
- Die Rolle der FRITZ!Box bleibt unveraendert: Telefonie-System, DECT-Basis und Client im Trusted-LAN.
- Die FRITZ!Box uebernimmt weiterhin weder Routing noch DHCP noch WLAN-Infrastruktur.

## 15. Offene Punkte

- Pruefen, ob HA-AdGuard nach Neustart wirklich ueber IPv6 DNS antwortet:

  ```powershell
  nslookup google.com fd8b:178:178:0:6e1f:f7ff:fe1b:69c5
  ```

- Erst wenn dieser Test erfolgreich ist:
  - HA-ULA in `ADGUARD_DNS_V6` aufnehmen
  - HA-ULA zusaetzlich als IPv6-DNS in Trusted und IoT verteilen
- IoT-Client testen:
  - bekommt er nur das IoT-Praefix, keine fremden VLAN-Praefixe
  - funktioniert DNS zu `fd8b:178:178::11` und spaeter ggf. auch zur HA-ULA
- Firewall spaeter haerten:
  - `Allow IoT to Home Assistant` ist aktuell noch breit
  - Logging spaeter aktivieren und auf notwendige Ports reduzieren
- Nach UniFi-Firmware-Updates pruefen, ob systemd-Service und Timer auf der UCGF weiterhin vorhanden sind.

## 16. Validierungscheckliste

- PPPoE-WAN ist verbunden und zeigt eine oeffentliche IPv4.
- `Smallnet` haengt im Trusted-Netz `192.168.178.0/24`.
- `smallnet-iot` haengt im IoT-Netz `10.10.20.0/24`.
- `Guest` haengt im Gastnetz `10.10.30.0/24`.
- FRITZ!Box 4690 ist unter `192.168.178.2` im Trusted-LAN erreichbar.
- Trusted-Gateway `192.168.178.1` und `fd8b:178:178::1` sind erreichbar.
- IoT-Geraete erhalten `10.10.20.x` und sind in Home Assistant erreichbar.
- IoT-Clients erhalten keine fremden VLAN-IPv6-Praefixe mehr.
- Intern -> IoT funktioniert inkl. stateful Rueckverkehr stabil.
- IoT -> Intern ist nur fuer DNS und Home Assistant freigegeben.
- DNS-Primary IPv4 `192.168.178.11` antwortet.
- DNS-Secondary IPv4 `192.168.178.12` antwortet.
- DNS-Primary IPv6 `fd8b:178:178::11` antwortet.
- HA-ULA `fd8b:178:178:0:6e1f:f7ff:fe1b:69c5` antwortet nach Add-on-Neustart ebenfalls auf DNS, bevor sie breit ausgerollt wird.
- Clients zeigen nach dem finalen Rollout die vier DNS-Ziele `.11`, `.12`, `fd8b:178:178::11` und die HA-ULA.
- DNS-Rewrites `*.home.leimnitz.de` funktionieren im LAN und im VPN.
- `home.leimnitz.de` bleibt oeffentlich IPv4-only und hat keinen `AAAA`-Record.
- `wg.leimnitz.de` liefert oeffentlich weiterhin den `A`-Record der UCGF-WAN-IPv4.
- `wg.leimnitz.de` liefert oeffentlich einen `AAAA`-Record auf die aktuelle UCGF-/WireGuard-IPv6 `<Praefix>::1`.
- Der Cloudflare-Updater auf der Ubuntu-/AdGuard-VM `.11` laeuft nach Boot und periodisch weiter.
- WireGuard-Clients aus `192.168.250.0/24` werden in AdGuard korrekt erkannt.

## 17. Neustart- / Reboot-Checkliste

### Nach UCGF-Reboot

Auf der UCGF pruefen:

```bash
ip -6 addr show dev br0 | grep fd8b
ip -6 route show | grep fd8b
systemctl status add-trusted-ula.service
systemctl list-timers | grep add-trusted-ula
```

Erwartung:

```text
inet6 fd8b:178:178::1/64 scope global
fd8b:178:178::/64 dev br0
add-trusted-ula.timer aktiv
```

Falls `fd8b` fehlt:

```bash
systemctl restart add-trusted-ula.service
```

Falls UniFi `br0` nach Provisioning wieder ueberschreibt, setzt der Timer die Adresse periodisch und idempotent erneut.

### UCGF-Persistenz-Konfiguration

- Script: `/data/scripts/add-trusted-ula.sh`
- Service: `/etc/systemd/system/add-trusted-ula.service`
- Timer: `/etc/systemd/system/add-trusted-ula.timer`

Das Script setzt:

```bash
ip -6 addr add fd8b:178:178::1/64 dev br0
```

nur dann, wenn die Adresse fehlt.

### Nach HA-Reboot

Auf Home Assistant pruefen:

```bash
ha network info
```

Erwartung bei `enp0s20f0u4`:

```text
addr_gen_mode: eui64
ip6_privacy: disabled
fd8b:178:178:0:6e1f:f7ff:fe1b:69c5/64
```

Dann von Windows testen:

```powershell
ping -6 fd8b:178:178:0:6e1f:f7ff:fe1b:69c5
nslookup google.com fd8b:178:178:0:6e1f:f7ff:fe1b:69c5
```

Falls Ping geht, aber DNS nicht:

```text
Home Assistant -> Add-ons -> AdGuard Home -> Neu starten
```

Danach erneut:

```powershell
nslookup google.com fd8b:178:178:0:6e1f:f7ff:fe1b:69c5
```

### Nach Telekom-Praefixwechsel

Das ist normal. Alte `2003:f3:...`-Adressen koennen mit `PreferredLifetime 0` noch eine Weile sichtbar sein.

Wichtig ist nur:

```text
fd8b:178:178::1 auf UCGF bleibt aktiv
fd8b:178:178::11 auf AdGuard VM bleibt aktiv
fd8b:178:178:0:6e1f:f7ff:fe1b:69c5 auf Home Assistant bleibt aktiv
Clients bekommen DNS ueber fd8b-Adressen
```

Telekom-IPv6-Praefixe duerfen wechseln; die interne DNS-Architektur haengt nicht mehr daran.

Zusaetzlich fuer den oeffentlichen WireGuard-Endpunkt pruefen:

```bash
systemctl status cf-wg-aaaa.timer
journalctl -u cf-wg-aaaa.service -n 50
dig AAAA wg.leimnitz.de @1.1.1.1 +short
```

Erwartung:

```text
Timer aktiv
letzter Lauf ohne API-Fehler
wg.leimnitz.de zeigt auf die aktuelle UCGF-/WireGuard-IPv6 <Praefix>::1
```
