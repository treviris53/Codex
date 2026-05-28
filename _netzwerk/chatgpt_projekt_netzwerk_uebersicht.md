# ChatGPT-Projekt: Netzwerk-Uebersicht (kompakter, uebertragbarer Stand)

Stand dieser Zusammenfassung: 2026-05-28
Quellbasis: `_netzwerk/netzwerk_dokumentation.md`

## 1. Kontext

UniFi-basiertes Heimnetz mit UCGF als zentralem Gateway.
Segmentierung in Zonen:

- Intern (`192.168.178.0/24`) fuer Clients, Home Assistant und Infrastruktur
- IoT (`10.10.20.0/24`) fuer Smart-Home-Geraete
- DNS ueber AdGuard `.11` und `.12`
- Oeffentlicher WireGuard-Endpunkt getrennt als `wg.leimnitz.de` mit Cloudflare-`A`+`AAAA`
- Home Assistant (`.12`) als zentrale Steuerinstanz
- Zigbee2MQTT mit SLZB-06P10 (`192.168.178.62`, PoE, aktuell im Intern-Netz)

## 2. Ziel

Saubere Segmentierung nach Trust-Level:

- IoT isolieren (kein generischer Zugriff auf Intern)
- Intern -> IoT vollstaendig moeglich (Steuerung, Debug)
- HA als zentraler Broker fuer IoT
- Minimalprinzip fuer IoT -> Intern
- Stabilitaet vor maximaler Haertung

## 3. Bisher entschieden

- IoT ist produktiv in eine eigene Zone verschoben.
- Firewall-Logik:
  - Intern -> IoT erlaubt (stateful)
  - IoT -> DNS erlaubt (`.11`, `.12`)
  - IoT -> HA erlaubt (`.12`)
  - IoT -> Rest Intern blockiert
- Rueckverkehr auf erlaubten Flows ist aktiv (entscheidender Stabilitaetsfix).
- Zigbee2MQTT-Thema war Adapter-/Session-bedingt und kein Netzwerkproblem.
- SLZB verbleibt aktuell im Intern-Netz, um Stabilitaet zu priorisieren.
- `home.leimnitz.de` bleibt oeffentlich bewusst `IPv4-only`.
- `wg.leimnitz.de` ist der getrennte WireGuard-Endpunktname; der `AAAA`-Record wird auf der AdGuard-VM `.11` per Cloudflare-Update-Job nachgefuehrt.

## 4. Offene Punkte

- HA-Regel noch zu breit (`ANY` statt gezielter Ports)
- keine finale Einschraenkung fuer IoT -> Internet
- DNS-Enforcement fuer IoT noch nicht final
- SLZB langfristig ggf. in IoT verschieben (Architekturentscheidung)
- kein aktives Monitoring/Logging fuer gezielte Drops

## 5. Feste Vorgaben

- UCGF bleibt zentrale Policy-Instanz.
- AdGuard `.11` bleibt Primary DNS.
- AdGuard `.11` uebernimmt zusaetzlich den Cloudflare-AAAA-Update-Job fuer `wg.leimnitz.de`.
- HA `.12` muss stabil erreichbar bleiben.
- keine Rueckkehr zu unsegmentiertem Netz.
- keine unnoetige Komplexitaet / keine parallelen Umbauten.
- Stabilitaet hat Vorrang vor Haertung.

## 6. Naechster sinnvoller Schritt

Aktuell: 3 Tage Stabilitaetsbeobachtung.

Danach (falls stabil):

1. HA-Kommunikation portbasiert einschraenken.
2. Optional DNS fuer IoT auf AdGuard erzwingen.
3. Optional IoT -> Internet reduzieren.
4. Logging fuer geblockte Verbindungen aktivieren (Feintuning).
