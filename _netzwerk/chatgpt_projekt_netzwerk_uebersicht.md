# ChatGPT-Projekt: Netzwerk-Uebersicht (aktueller Ist-Stand + naechste Schritte)

Stand dieser Zusammenfassung: 2026-04-10
Quellbasis: `_netzwerk/netzwerk_dokumentation.md`, `netzwerkdiagramm_vollstaendig.drawio`, `netzwerkdiagramm_physisch.drawio`, `netzwerkdiagramm_switchplan_unifi.drawio`

## 1. Kontext

UniFi-Netz mit produktivem PPPoE-WAN auf UCGF, produktivem UniFi-Switch-Aufbau und konsolidierter DNS-Architektur.
Netze:
- LAN: `192.168.178.0/24`
- WireGuard VPN: `192.168.250.0/24`

QNAP ist Infrastruktur-Host, aber nicht mehr DNS-Master. AdGuard laeuft zentral auf einer Ubuntu-VM (`.11`) und redundant auf Home Assistant (`.12`, synchronisiert).

## 2. Ist-Zustand (relevant)

### 2.1 WAN, Routing und Switching

- WAN: `DrayTek Vigor 167 (Bridge) -> UCGF WAN (PPPoE, VLAN 7)`
- FRITZ!Box ist nur noch Telefonie-Client an `UCGF Port 1`
- UniFi-Switches sind produktiv (Abstellraum, Gastzimmer, Wohnzimmer)
- SX1008 wurde durch SX105 ersetzt; am SX105 haengen nur QNAP und Laptop

### 2.2 DNS-Architektur

- AdGuard Primary: `192.168.178.11` (Ubuntu VM auf QNAP)
- AdGuard Secondary: `192.168.178.12` (Home Assistant, synchronisiert)
- QNAP-AdGuard auf `.10` ist gestoppt
- UniFi DNS ist fest gesetzt (kein Auto): LAN, WAN, VPN -> `.11`
- QNAP, HA und Netzwerk zeigen konsistent auf `.11`
- DNS-Rewrites fuer `*.home.leimnitz.de` liegen in AdGuard

### 2.3 DNS/VPN-Konfigurationsstatus

- AdGuard bindet auf `0.0.0.0:53`
- `private_networks` enthaelt `192.168.250.0/24`
- VPN-Clients erreichen DNS direkt und werden korrekt erkannt

## 3. Zielbild

- Stabiler DNS-Zugriff ueber Domainnamen im LAN und VPN
- Zentrale DNS-Instanz bleibt AdGuard auf `.11`
- `.12` bleibt synchronisierte Redundanzinstanz
- Keine Rueckkehr zu QNAP als DNS-Host
- Architektur bleibt providerunabhaengig (spaeter FTTH: `ONT -> UCGF`)

## 4. Offene Punkte

- Optional: DNS-Monitoring/Health-Check fuer intelligenteres Failover
- Optional: Sync-Intervall `.11 -> .12` weiter verkuerzen
- Langfristig: `.12` nur Fallback oder vollwertiger HA-Knoten
- Separat weiterhin offen: kontrollierte IPv6-Aktivierung (DHCPv6-PD/RA/AAAA)

## 5. Feste Vorgaben

- AdGuard `.11` bleibt zentrale Instanz
- `.12` bleibt synchronisierte Backup-Instanz
- UniFi WireGuard bleibt VPN-Loesung
- DNS-Rewrites bleiben in AdGuard
- Keine Rueckkehr zu QNAP als DNS-Host
- Keine unnoetige zusaetzliche Komplexitaet (kein externer Resolver noetig)

## 6. Naechster sinnvoller Schritt

- DNS-Failover verbessern (Health-Check statt statischem Secondary)
- Monitoring/Alerting einfuehren (z. B. DNS-Check auf `.11`)
- Regelmaessige Wartung etablieren:
  - Ubuntu- und AdGuard-Updates
  - Backup von `AdGuardHome.yaml`

## 7. Prompt-fertiger Projektblock

```text
Heimnetz-Kontext (Stand 2026-04-10):
- LAN 192.168.178.0/24, WireGuard VPN 192.168.250.0/24
- WAN: PPPoE auf UCGF ueber DrayTek Vigor 167 (Bridge), VLAN 7
- FRITZ!Box nur Telefonie-Client an UCGF Port 1
- UniFi-Switch-Aufbau produktiv
- DNS-Architektur:
  - Primary: AdGuard auf Ubuntu-VM 192.168.178.11
  - Secondary: AdGuard auf Home Assistant 192.168.178.12 (synchronisiert)
  - QNAP AdGuard 192.168.178.10 gestoppt
  - UniFi DNS fuer LAN/WAN/VPN fest auf .11
- DNS-Rewrites fuer *.home.leimnitz.de in AdGuard
- AdGuard: 0.0.0.0:53, private_networks inkl. 192.168.250.0/24
- VPN-Clients nutzen DNS direkt und werden korrekt erkannt

Bitte alle Vorschlaege ohne Rueckbau der DNS-Konsolidierung machen. Fokus jetzt: intelligentes DNS-Failover oder Monitoring/Alerting.
```
