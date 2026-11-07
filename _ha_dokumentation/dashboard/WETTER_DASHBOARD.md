# Wetter-Dashboard

## Zweck

`dashboards/wetter_dashboard.yaml` ist das operator-orientierte Wetter-Dashboard
für DWD-Daten der Station Hamburg-Fuhlsbüttel.

Das Dashboard trennt:

- schnelle Wetterlage
- Radar-Lagebild
- tiefe DWD-Kennzahlen und Diagnose

Damit bleibt die Startansicht kompakt, während Detaildaten und Diagnose nicht
mehr in einer langen Einzelansicht untergehen.

## Datenbasis

Autoritative Wetterquelle ist:

- `weather.hamburg_fu`

Verwendete DWD-Sensoren umfassen unter anderem:

- `sensor.hamburg_fu_wetterzustand`
- `sensor.hamburg_fu_temperatur`
- `sensor.hamburg_fu_tx_heute`
- `sensor.hamburg_fu_tn_heute`
- `sensor.hamburg_fu_temp_next12h_max`
- `sensor.hamburg_fu_temp_next12h_min`
- `sensor.hamburg_fu_luftfeuchtigkeit`
- `sensor.hamburg_fu_absolute_luftfeuchtigkeit`
- `sensor.hamburg_fu_taupunkt`
- `sensor.hamburg_fu_druck`
- `sensor.hamburg_fu_niederschlag`
- `sensor.hamburg_fu_niederschlagswahrscheinlichkeit`
- `sensor.hamburg_fu_precip_probability_next1h`
- `sensor.hamburg_fu_precip_sum_24h`
- `sensor.hamburg_fu_windgeschwindigkeit`
- `sensor.hamburg_fu_windboen`
- `sensor.hamburg_fu_windrichtung`
- `sensor.hamburg_fu_windrose`
- `sensor.hamburg_fu_beaufort`
- `sensor.hamburg_fu_sichtweite`
- `sensor.hamburg_fu_bewolkungsgrad`
- `sensor.hamburg_fu_nebelwahrscheinlichkeit`
- `sensor.hamburg_fu_sonneneinstrahlung`
- `sensor.hamburg_fu_sonnenscheindauer`
- `sensor.hamburg_fu_vorhersagezeit_local`
- `sensor.hamburg_wandsbek_aktuelle_warnstufe`
- `sensor.hamburg_wandsbek_vorwarnstufe`

Radar-Karten:

- `camera.controlroom_regenradar_40km_precipitation` für 40 km
- `camera.controlroom_regenradar_250km_precipitation` für 250 km

## Informationsarchitektur

### Aktuell

`Aktuell` ist die primäre Entscheidungsansicht.

Sie zeigt:

- Schnellnavigation zu Radar und DWD-Details
- Button `Vorhersage` für den Wetterdialog mit Tages- und Stundenprognose
- Hero-Karte mit aktueller Temperatur, Wetterzustand und Tages-Spanne
- eigene Hinweiszeile mit `Tagesfokus`, `Warnlage` und `DWD-Datenstand`
- Risiko-Scan mit Gauges fuer Regen, Boeen und Sichtweite
- kompaktes Schnellbild fuer Regen, Wind, Luft, Sicht und Sonne
- Stunden-Forecast für die nächsten Stunden
- verbreiterten Trendbereich für Einordnung, Mehrtages-Trend und Temperaturverlauf

### Radar

`Radar` ist das Niederschlags-Lagebild.

Sie zeigt:

- lokales Radar 40 km
- regionales Radar 250 km
- textliche Radar-Einordnung für die lokale Regenlage
- flankierende Niederschlags- und Sicht-Kennzahlen

### DWD Details

`DWD-Details` ist die Fach- und Diagnoseansicht.

Sie ordnet die Detaildaten in ruhigen, breiten Doppelzeilen:

- `Thermik und Atmosphäre`
- `Verlauf und Wind`
- `Niederschlag und Strahlung`
- `Astronomie`

Damit bleibt die Startansicht frei von Rohdaten-Überladung.
Die `horizon-card` steht in einer eigenen breiten Astronomie-Sektion und wird nicht mehr zwischen Kennzahlen eingequetscht.

## Bedienfluss

Empfohlener Ablauf:

1. `Aktuell` für schnelle Lageeinschätzung nutzen. Der Standard-Button
   `Vorhersage` (`type: button`) öffnet über `more-info` den eingebauten
   Wetterdialog für `weather.hamburg_fu`. Dort lässt sich zwischen `Täglich`
   und `Stündlich` wechseln.
2. Für das Mehrtagesdiagramm in `Aktuell` zu `Einordnung und Trend` scrollen.
3. Bei Niederschlagslage in `Radar` wechseln.
4. Bei Analyse oder Plausibilisierung in `DWD-Details` wechseln.

## Abhaengigkeiten

- DWD Weather Integration für `weather.hamburg_fu`, DWD-Sensoren und Radar-Kameras
- `custom:button-card`
- Enhanced Weather Chart Card (`custom:weather-chart-card-ha`, Marketplace)
  für das Mehrtagesdiagramm in `Einordnung und Trend`
- `custom:horizon-card`

## Inputs / Parameter

Das Dashboard setzt keine eigenen Runtime-Parameter und keine zweite
Entscheidungslogik.

Formatierungen im Dashboard beschraenken sich auf:

- Anzeigeverdichtung
- Einheiten-/Label-Aufbereitung
- Navigation zwischen Views
- visuelle Hervorhebung auffälliger Wetterlagen anhand vorhandener DWD-Werte
- badge-gestützte Schnellorientierung in Übersichts- und Detailbereichen

## Outputs / Side Effects

- keine Hardware-Steuerung
- keine Service-Calls
- keine Script-Ausführung

Das Dashboard ist reine Visualisierung und Navigation.

## Migration Note

Mit Version `2.0.0` wurde die bisherige lange Einzelansicht in drei klar getrennte
Views ueberfuehrt:

- `Aktuell`
- `Radar`
- `DWD Details`

Zusätzlich wurde der hardcodierte Demo-Platzhalter bei den Radar-Karten entfernt,
sodass wieder die echten Kamera-Feeds angezeigt werden.

Mit Version `2.1.0` kamen hinzu:

- Schnellnavigation in der Startansicht
- `Tagesfokus` als lesbare Kompaktzusammenfassung
- visuelle Zustandspriorisierung für Regen, Wind, Luft, Sicht und Sonne

Mit Version `2.2.0` kamen hinzu:

- dynamische `Warnlage` in der Startansicht
- Risiko-Scan mit Gauges für Regen, Böen und Sichtweite
- Badge-Orientierung in Übersicht, Radar und DWD-Detailsektionen
- textliche Radar-Einordnung für schnellere Niederschlagsbewertung

Mit der nachfolgenden Layout-Korrektur wurden ausserdem:

- `Einordnung`, Mehrtages-Trend und Temperaturverlauf in der Übersicht zu einem gemeinsamen Grid gebündelt
- die problematischen Zeit-Entitäten aus `Sonne und Astronomie` entfernt
- `Sonne und Astronomie` als sauberes Zweier-Layout aus Kennzahlen und Horizon-Karte geordnet

Mit der nachfolgenden Layout-Optimierung wurden ausserdem:

- der Trendbereich in `Aktuell` auf breitere Darstellung umgestellt
- `Sonne und Astronomie` als überbreite Vollsektion angelegt
- der missverständliche Wetterbericht-Block auf einen klaren DWD-Datenstand reduziert

Mit der aktuellen Detail-Anpassung wurden ausserdem:

- die Hinweistexte in `Aktuell` zu einer gemeinsamen breiten Zeile gebündelt
- `Einordnung und Trend` in `Aktuell` als Vollbreiten-Bereich statt als gequetschtes Teilraster ausgeführt
- `DWD-Details` in ruhige Vollbreiten-Blöcke mit konsistenten 2-Spalten-Paaren umgebaut
- `Temperatur` mit `Atmosphäre`, `Temperatur-Verlauf` mit `Wind` sowie `Niederschlag` mit `Strahlung` neu gruppiert
- `Astronomie` als eigene breite Sektion unterhalb der Messkarten angeordnet
- sichtbare UI-Bezeichnungen konsequent auf deutsche Schreibweise mit Umlauten umgestellt

Mit der nachfolgenden Warnstufen-Erweiterung wurden ausserdem:

- in `Aktuell` eine kompakte Sektion `Warnstufen` direkt auf dem Einstiegsscreen ergänzt
- `sensor.hamburg_wandsbek_aktuelle_warnstufe` und `sensor.hamburg_wandsbek_vorwarnstufe` als farbcodierte Karten ergänzt
- eine numerische Farbzuordnung umgesetzt: `0` grün, `1` gelb, `2` orange, `>=3` rot, `unknown/unavailable` grau
- Zusatzinfos `warning_count` und `last_update` als Kartenuntertext eingeblendet

Mit der nachfolgenden Warntext-Erweiterung wurden ausserdem:

- in beiden Warnkarten eine dynamische Grundtext-Zeile aktiviert
- bevorzugt werden vorhandene Textattribute wie `warning_1_headline`, `warning_1_event`, `warning_1_description`, `headline`, `event`, `description` angezeigt
- bei aktiver Warnung ohne Textattribute erscheint der Fallback `Warnung aktiv, Grundtext nicht verfuegbar`
- ohne aktive Warnung erscheint der Fallback `Keine aktive Warnung`
- lange Warntexte werden in den Karten gezielt umbrochen (`overflow-wrap`, `word-break`)
- `more-info` ist sowohl auf Tap als auch Hold gesetzt, um jederzeit die volle Entitaetsmeldung zu oeffnen
- die Kartentexte auf ein kompaktes Kurzformat verdichtet: Kurztitel, Kernsatz, Update-Zeit
- die Vollversion der Warnmeldung bleibt ausschliesslich im `more-info` erhalten

Am 7. November 2026 wurde die nicht mehr gepflegte Weather Chart Card
(`custom:weather-chart-card`) durch die Enhanced Weather Chart Card von
`w4mhi` ersetzt. Die neue Karte übernimmt die bisherigen Anzeige- und
Vorhersageeinstellungen für `weather.hamburg_fu`. Ein leerer Titel blendet
die Standardüberschrift `Weather` aus. Der Button `Vorhersage` verwendet
weiterhin den eingebauten Wetterdialog und benötigt keine Custom Card.

## Troubleshooting

- Wenn Radar-Karten leer bleiben, Existenz und Verfügbarkeit von
  `camera.controlroom_regenradar_40km_precipitation` und
  `camera.controlroom_regenradar_250km_precipitation` pruefen.
- Wenn einzelne KPI-Karten `-` zeigen, zuerst die zugrunde liegenden DWD-Sensoren
  in Entwicklerwerkzeugen pruefen.
- Wenn der DWD-Datenstand leer oder veraltet wirkt, DWD-Integration und
  Stationsdaten auf Aktualisierung pruefen.
- Wenn Custom Cards nicht rendern, Marketplace- und Frontend-Ressourcen für
  `button-card`, `weather-chart-card-ha` und `horizon-card` prüfen.
- Wenn der Wetterdialog keine Vorhersage zeigt, `weather.hamburg_fu` und die
  DWD-Integration prüfen.

## Validierung

- YAML mit `D:\Codex\.venv\Scripts\yamllint.cmd`
- Dashboard-Datei gegen `configuration.yaml` referenziert
- Keine bestehenden `entity_id` umbenannt
- Keine neuen Hardware- oder Script-Pfade eingeführt
- In `Aktuell` den Button `Vorhersage` und das Mehrtagesdiagramm separat prüfen.
