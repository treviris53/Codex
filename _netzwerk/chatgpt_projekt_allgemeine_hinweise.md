# ChatGPT-Projekt: Allgemeine Hinweise und Leitplanken

Stand: 2026-04-10
Geltungsbereich: Planung, Migration, Betrieb und Dokumentation des Heimnetzprojekts

## 1. Ziel und Arbeitsstil

- Ziel ist ein stabiler, nachvollziehbarer und schrittweiser Uebergang zur FTTH-Zielarchitektur bei gleichzeitig stabilem LAN/VPN-DNS.
- Veraenderungen bevorzugt in kleinen, rueckrollbaren Schritten planen.
- Zuerst Stabilitaet und Erreichbarkeit sichern, dann optimieren.
- Vorschlaege sollen praxisnah sein und mit vorhandener Hardware/Topologie kompatibel bleiben.

## 2. Verbindliche Rahmenbedingungen

- UCGF ist die zentrale Routing-/Policy-Instanz fuer interne Netze.
- Interne Segmentierung bleibt erhalten:
  - Trusted: `192.168.178.0/24`
  - IoT: `10.10.20.0/24`
  - Guest: `10.10.30.0/24`
  - WireGuard VPN: `192.168.250.0/24`
- Zentraler DNS-Primary ist `192.168.178.11` (AdGuard auf Ubuntu-VM).
- DNS-Secondary ist `192.168.178.12` (AdGuard auf Home Assistant, synchronisiert).
- Keine Rueckkehr zu QNAP als DNS-Host auf Port 53.
- Home Assistant muss waehrend Migrationen funktional bleiben.
- Keine unkontrollierten Grossumbauten in einem Schritt.

## 3. Sicherheits- und Betriebsprinzipien

- Segmentierung nach Vertrauen/Funktion statt nach Zufall oder nur nach Raum.
- Minimalprinzip bei Firewall-Freigaben: nur notwendige Kommunikation erlauben.
- Uebergangsregeln klar als temporaer kennzeichnen und spaeter gezielt reduzieren.
- mDNS nicht als alleinige Grundlage fuer VLAN-uebergreifende Erreichbarkeit einplanen.
- Lokale Integrationen mit stabilen DHCP-Reservations/festen Ziel-IPs absichern.

## 4. Migrationsgrundsaetze

- Jede Phase braucht: Ziel, Validierungskriterien, Rollback-Option.
- Reihenfolge bevorzugen:
  1. Vorbereitung/Parameterklaerung
  2. Technische Umstellung
  3. Funktionsvalidierung
  4. Stabilitaetsbeobachtung
  5. Dokumentationsupdate
- Bei WAN-Umstellungen zuerst Internet/DNS/HA pruefen, dann Komfortthemen.

## 5. Umgang mit Unsicherheiten

- Fehlende Provider-Parameter (PPPoE, VLAN-ID, IPv6) immer explizit als offene Abhaengigkeit nennen.
- Keine Annahmen zu produktiven Zugangsdaten ohne Kennzeichnung treffen.
- Bei Widerspruechen zwischen Quellen den aktuellsten Stand priorisieren und Konflikt benennen.

## 6. Qualitaetsanspruch an Vorschlaege

- Vorschlaege muessen enthalten: Risikoabschaetzung, Ausfallauswirkung, Rueckfallpfad, Testliste vor/nach Umstellung.
- Keine Empfehlungen, die ohne Not interne IP-Struktur aufbrechen.
- Keine Empfehlungen, die Home-Assistant- oder DNS-Abhaengigkeiten ignorieren.

## 7. Erwartetes Antwortformat (fuer weitere Chats)

- Kurzfazit in 3-6 Punkten.
- Danach Schrittplan mit klarer Reihenfolge.
- Pro Schritt: Zweck, Aktion, Pruefung, Rollback.
- Zum Schluss: offene Punkte/Entscheidungen als nummerierte Liste.

## 8. Dokumentationsdisziplin

- Nach jeder relevanten Architekturentscheidung muessen Textdoku und Diagramme synchronisiert werden.
- Uebergangszustaende (Legacy-SSID, temporaere Firewallregeln, Zwischenrouter) explizit markieren.
- Datumsstempel fuer neue Planungsstaende setzen.

## 9. Nicht-Ziele (zur Eingrenzung)

- Keine parallelen Grossmigrationen (z. B. WAN, VLAN-Haertung und IPv6-Hardening gleichzeitig), wenn vermeidbar.
- Keine unnoetigen Hardwarewechsel ausserhalb des Migrationspfads.
- Keine Aenderungen nur aus "Best Practice" ohne messbaren Nutzen im konkreten Setup.

## 10. Projekt-Merksatz

- "Stabil zuerst, dann sauber segmentieren, dann haerten."
