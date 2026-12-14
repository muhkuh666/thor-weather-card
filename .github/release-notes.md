## 🇬🇧 Thor Weather Card v1.14.0 – comprehensive forecast

- **No more "fine weather" while it's raining:** new default forecast model *Zambretti + observations*. Zambretti only looks at air pressure – a rising barometer after a low reads as "fine" even while it is still raining or foggy. The card now corrects it with your rain gauge (rain now / last 3 h), dew-point spread (fog, drizzle, winter low stratus), wind and the forecast. The panel shows the pure Zambretti letter for comparison and explains *why* („Warum diese Prognose?“)
- **New panel "Comprehensive forecast":** weather model via Open-Meteo (default DWD ICON – ICON-D2 2 km for the next 2 days), **corrected with your station**: temperature bias from the last 24 h, rain and fog nowcast from your sensors
  - Today / Night / Tomorrow / Day after at a glance, 48 h chart (corrected vs. raw model, rain + probability), next 7 days with sunshine hours
  - Without a weather entity, frost warning, water balance and the hybrid model use this forecast automatically
- Options: `forecast_model` (hybrid / zambretti / simple), `openmeteo`, `openmeteo_model`, `show_om_forecast` – all in the visual editor
- Privacy: the location is rounded to ~1 km; switch off with `openmeteo: false`

## 🇩🇪 Thor Weather Card v1.14.0 – umfassende Prognose

- **Kein „Schönes Wetter“ mehr bei Dauerregen:** neues Standard-Prognosemodell *Zambretti + Messwerte*. Zambretti schaut nur auf den Luftdruck – steigt er nach einem Tief, heißt das „schön“, auch wenn es noch regnet oder neblig ist. Die Karte korrigiert jetzt mit Regenmesser (Regen jetzt / letzte 3 h), Taupunkt-Abstand (Nebel, Niesel, winterlicher Hochnebel), Wind und Vorhersage. Zum Vergleich wird der reine Zambretti-Buchstabe weiter angezeigt, dazu „Warum diese Prognose?“
- **Neues Panel „Umfassende Prognose“:** Wettermodell über Open-Meteo (Standard DWD ICON – ICON-D2 mit 2 km für die nächsten 2 Tage), **mit deiner Station korrigiert**: Temperatur-Abweichung der letzten 24 h, Regen- und Nebel-Nowcast aus deinen Sensoren
  - Heute / Nacht / Morgen / Übermorgen auf einen Blick, 48-h-Diagramm (korrigiert vs. Modell roh, Regen + Wahrscheinlichkeit), nächste 7 Tage mit Sonnenstunden
  - Ohne Wetter-Entität nutzen Frostwarnung, Wasserbilanz und das Hybrid-Modell automatisch diese Vorhersage
- Optionen: `forecast_model` (hybrid / zambretti / simple), `openmeteo`, `openmeteo_model`, `show_om_forecast` – alle im visuellen Editor
- Datenschutz: der Standort wird auf ~1 km gerundet; abschaltbar mit `openmeteo: false`

**Installieren / aktualisieren · Install / update:** HACS → *Thor Weather Card* → aktualisieren, danach Browser neu laden (Strg+F5).

☕ Gefällt dir die Karte? / Like the card? → [Buy Me a Coffee](https://buymeacoffee.com/muhkuh666)
