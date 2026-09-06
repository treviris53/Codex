# InfluxDB 2 auf QNAP

## Zweck

Der QNAP unter `192.168.178.10` betreibt InfluxDB `2.9.1` als langfristiges
Ziel fuer Home-Assistant-Zeitreihendaten. Der Dienst ersetzt nach einem
kontrollierten Cutover die nicht mehr im App-Store angebotene lokale
InfluxDB-1-App. Der produktive Cutover wurde am `2026-09-06` abgeschlossen.

## Laufzeit und Speicher

- Container: `influxdb2`
- Image: `influxdb:2.9.1` (bewusst fest angeheftet)
- Adresse: `http://192.168.178.10:8086`
- Organisation: `home`
- Bucket: `home_assistant`
- Retention: `17520h` (zwei Jahre, entsprechend dem v1-Bestand)
- Persistente Daten: `/share/Container/influxdb2/data`
- Konfiguration: `/share/Container/influxdb2/config`
- Secrets: `/share/Container/influxdb2/secrets`
- Migrationsdateien: `/share/Container/influxdb2/migration`

Secrets werden nicht im Repository gespeichert. Home Assistant und Grafana
verwenden getrennte Zugangsdaten fuer die InfluxDB-1-Kompatibilitaetsschnittstelle.
Home Assistant besitzt Lese- und Schreibrechte, Grafana nur Leserechte auf den
Bucket.

## Betrieb

Auf dem QNAP liegt Docker unter:

```sh
/share/ZFS530_DATA/.qpkg/container-station/usr/bin/.libs/docker
```

Status und Logs:

```sh
cd /share/Container/influxdb2
/share/ZFS530_DATA/.qpkg/container-station/usr/bin/.libs/docker compose ps
/share/ZFS530_DATA/.qpkg/container-station/usr/bin/.libs/docker logs --tail 100 influxdb2
```

Start und Stopp:

```sh
cd /share/Container/influxdb2
/share/ZFS530_DATA/.qpkg/container-station/usr/bin/.libs/docker compose up -d
/share/ZFS530_DATA/.qpkg/container-station/usr/bin/.libs/docker compose stop
```

## Wartungsfenster

Home Assistant verwendet `max_retries: 360`. Die Einstellung ist fuer etwa
zwei Stunden fluechtige Wiederholungsversuche ausgelegt. Bei geplanter QNAP-Wartung darf
Home Assistant in diesem Zeitraum nicht neu gestartet und die InfluxDB-
Integration nicht neu geladen werden. Nach der Wartung muessen Verbindung,
Fehlerprotokoll und der neueste Messzeitpunkt kontrolliert werden.

Der RAM-Puffer ist kein persistenter Queue-Ersatz. Ein gleichzeitiger
Home-Assistant-Ausfall kann weiterhin Datenluecken verursachen.

## Migration und Rueckfall

- Der vollstaendige v1-Line-Protocol-Export und der Delta-Export bleiben waehrend
  der Beobachtungsphase erhalten.
- Die lokale InfluxDB-1-App ist gestoppt, aber waehrend der Beobachtungsphase
  noch nicht deinstalliert.
- Home Assistant und Grafana verwenden produktiv `192.168.178.10:8086`.
- Grafana hat aktuell keine Dashboards; die Datenquelle wurde mit 50 gefundenen
  Measurements erfolgreich getestet.
- Bei Fehlern wird Home Assistant auf die bisherige v1-Verbindung
  zurueckgestellt und die alte App erneut gestartet.

## Validierung

- Containerstatus `healthy`
- Port `192.168.178.10:8086` aus dem Trusted-LAN erreichbar
- Importfehlerdatei leer
- Historischer Vollimport und Delta-Import wurden ohne Importfehler abgeschlossen
- Historische Daten reichen bis `2024-12-20` zurueck
- Grafana-Datenquelle meldet 50 Measurements und eine funktionierende Verbindung
- Nach Cutover erscheinen laufend neue Messpunkte im Ziel-Bucket
- Alte InfluxDB-1-App ist gestoppt und Home Assistant schreibt dennoch weiter
