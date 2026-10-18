# Änderungen

## 1.01 – 18.10.2026

- **Warmwasser-Boost wahlweise über Smart Grid.** Neue Boost-Methode „Smart Grid": hält
  Register 5167 auf „grün" und hebt damit auch eine Warmwasser-Sperre aus dem
  WPM-Zeitprogramm auf. Ziel ist die WW-Maximaltemperatur (Register 5048). Die ursprüngliche
  Methode („Sollwert", Register 5047) bleibt wählbar.
  Hintergrund: [`docs/warmwasser-boost.md`](docs/warmwasser-boost.md)
- Boost endet jetzt, sobald die Wärmepumpe mit dem Laden fertig ist, oder nach 5 min, wenn
  sie gar nicht lädt (Speicher noch innerhalb ihrer Hysterese). Vorher lief er immer 2 h.
- Neue Sensoren: WW-Maximaltemperatur (5048) und WW-Minimaltemperatur (5145).
  Smart-Grid-Register 5167 wird alle 61 s statt alle 311 s gelesen.
- Neuer Helfer `input_select.dimplex_warmwasser_boost_methode`.
- Dashboard, Ansicht Warmwasser: Boost-Methode, Smart-Grid-Status, Boost-Ziel.

## 1.0 – 03.10.2026

- Erste Veröffentlichung.
