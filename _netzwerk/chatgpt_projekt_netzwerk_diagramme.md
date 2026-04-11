# ChatGPT-Projekt: Diagramme (Mermaid) fuer Netzwerkanalyse

Stand: 2026-04-10
Bezug: `_netzwerk/chatgpt_projekt_netzwerk_uebersicht.md`

## 1. Aktueller Ist-Zustand (logisch)

```mermaid
flowchart LR
  INET[Internet / DSL] --> V167[DrayTek Vigor 167\nBridge/Modem]
  V167 --> UWAN[UCGF WAN\nPPPoE + VLAN 7]
  UWAN --> UCGF[UCGF\nGW 192.168.178.1]

  UCGF --> TR[LAN Trusted\n192.168.178.0/24]
  UCGF --> WG[WireGuard VPN\n192.168.250.0/24]

  TR --> AG1[AdGuard Primary\n192.168.178.11 (VM)]
  TR --> HA[Home Assistant\n192.168.178.12]
  HA --> AG2[AdGuard Secondary\n192.168.178.12 sync]
  TR --> QNAP[QNAP Infra\n192.168.178.10\nkein DNS-Master]

  UCGF --> SW[UniFi-Managed-Switching produktiv]
  SW --> SX[Netgear SX105\nQNAP + Laptop]

  WG --> DNS[DNS auf .11\nprivate_networks inkl. VPN]
```

## 2. Zielzustand DNS

```mermaid
flowchart LR
  CLIENTS[LAN + VPN Clients] --> AG1[AdGuard Primary .11]
  AG1 --> AG2[Sync zu AdGuard Secondary .12]
  AG1 --> RW[DNS-Rewrites *.home.leimnitz.de]
  AG2 --> FB[Fallback nur bei Primary-Ausfall]
```

## 3. Naechster Schritt

```mermaid
flowchart TD
  A[Health-Check fuer .11] --> B[Intelligentes DNS-Failover]
  B --> C[Monitoring/Alerting]
  C --> D[Wartung: Updates + Backup AdGuardHome.yaml]
```
