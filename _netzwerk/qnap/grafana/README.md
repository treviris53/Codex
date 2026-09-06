# Grafana auf Home Assistant

## Zweck

Dieses Verzeichnis versioniert importierbare Grafana-Dashboards fuer die
Home-Assistant-Zeitreihen in InfluxDB auf dem QNAP.

## Dashboard

`dashboards/home_assistant_overview.json` stellt folgende Bereiche dar:

- QNAP CPU, Arbeitsspeicher und Temperaturen
- WAN-Latenz
- aktuelle Steckdosenleistung und Energiezaehler
- Balkonwetter
- Netzwerk-Clients

## Abhaengigkeiten

- Grafana App `13.0.1` oder neuer
- InfluxDB-Datenquelle `influxdb`
- Datenbank `home_assistant`
- Measurement `state`
- numerisches Feld `value`
- Home-Assistant-Entity-ID als Tag `entity_id` ohne Domain-Praefix

Beim Import muss die Eingabe `DS_INFLUXDB` der vorhandenen Datenquelle
`influxdb` zugeordnet werden.

## Validierung

- JSON syntaktisch pruefen
- Dashboard ohne Importwarnung laden
- Zeitraum `Letzte 24 Stunden` pruefen
- Alle Panels auf Daten und korrekte Einheiten pruefen
- Datenquelle darf keine Schreibrechte benoetigen

## Fehlerbehebung

Leere Panels deuten meist auf eine abweichende Entity-ID, einen Zeitraum ohne
Daten oder eine fehlende Zuordnung der Datenquelle hin. Die InfluxQL-Abfragen
verwenden bewusst die v1-Kompatibilitaetsschnittstelle der InfluxDB-2-Instanz.
