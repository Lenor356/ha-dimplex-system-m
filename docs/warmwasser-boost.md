# Warmwasser-Boost: zwei Methoden

Der Boost-Schalter (`input_boolean.dimplex_warmwasser_boost`) lädt den Speicher einmalig auf eine
höhere Temperatur, zum Beispiel wenn außerhalb der üblichen Zeit geduscht wird. Welche Methode
er nutzt, legt `input_select.dimplex_warmwasser_boost_methode` fest.

| | Smart Grid (Standard) | Sollwert (ursprüngliche Methode) |
|---|---|---|
| Schreibt | Register 5167 = 11 („grün"), alle 30 s neu | Register 5047 (WW-Solltemperatur) |
| Ziel | WW-Maximaltemperatur, Register 5048 (am Display einstellen) | `input_number.dimplex_warmwasser_boost_temp` |
| Wirkt während einer Warmwasser-Sperre | ja | nein |
| Ende | Ladung fertig, keine Ladung nach 5 min, Schalter aus oder nach 2 h | ebenso |

## Warum Smart Grid

In der Ursprungsanlage ist im WPM ein Zeitprogramm „Warmwasser-Sperre" aktiv: Außerhalb der
üblichen Duschzeit am Abend hält der WPM den Speicher nur auf der Minimaltemperatur
(Register 5145, hier 42 °C). Das spart Energie, weil die meiste Zeit niemand duscht.

Während einer Sperre ignoriert der WPM den eingestellten Sollwert 5047. Der ursprüngliche Boost
hat deshalb in den Sperrzeiten nichts bewirkt: 5047 stand auf 60 °C, der aktive Sollwert
(Register 58) blieb bei 42 °C.

Eine Smart-Grid-Anforderung hebt eine programmierte Sperre dagegen auf (Dimplex WPM
Touch-Bedienungsanleitung). Bei „grün" lädt die Wärmepumpe auf die WW-Maximaltemperatur 5048.
Getestet am 18.10.2026 um 1 Uhr in einer Sperrzeit: Register 58 sprang von 42 auf 54,5 °C, die
Ladung startete nach rund einer Minute, der 2. Wärmeerzeuger (E10) und der Heizstab blieben aus.

Die Sperrzeiten bleiben dabei unverändert im WPM und lassen sich weiter am Display bearbeiten.

## Was man wissen muss

- **Der WPM setzt 5167 nach spätestens 60 s selbst auf 0 zurück.** Ein einzelner
  Schreibbefehl startet nur eine kurze Ladung. Das Skript `dimplex_warmwasser_boost_smartgrid`
  schreibt „grün" deshalb alle 30 s neu, solange der Boost an ist. Bricht Home Assistant ab
  (Neustart, Absturz), fällt der WPM nach einer Minute von selbst auf normal zurück.
- **Vorlauf und Rücklauf an der Wärmepumpe steigen beim Laden auf 50–60 °C.** Das ist bei
  jeder Warmwasser-Ladung so, nicht nur beim Boost: Die Heizungspumpe M13 ist dann aus, das
  heiße Wasser geht nur durch den Speicher. In die Fußbodenheizung gelangt es nicht.
- **„Grün" hebt auch den Heizungs-Sollwert an**, im Test um 2 K. Für einen Boost von einer
  bis zwei Stunden ist das unerheblich.
- **Die Wärmepumpe lädt nur, wenn der Speicher um ihre Hysterese unter dem Ziel liegt.** Im
  Test startete bei 50,6 °C und Ziel 54,5 °C keine Ladung, stattdessen heizte die WP wegen
  der Anhebung durch „grün" das Haus. Deshalb beendet `Boost Ziel erreicht` den Boost nach
  5 min, wenn bis dahin keine Warmwasser-Anforderung kam, und sonst, sobald die Anforderung
  wieder ausgeht.
- **Ziel ist 5048, nicht die Boost-Temperatur.** 5048 wird nur gelesen und im Dashboard als
  „Boost-Ziel" angezeigt. Ändern am Display des WPM.
- Ohne Warmwasser-Sperre im WPM bringt Smart Grid gegenüber der Sollwert-Methode nur einen
  Unterschied: Das Ziel kommt aus 5048 statt aus dem Helfer. Wer keine Sperrzeiten nutzt, kann
  bei „Sollwert" bleiben.

## Verworfen: Thermische Desinfektion

Die Desinfektion des WPM läuft nur nach festem Wochenplan, lässt sich nicht spontan starten
und heizt über Flanschheizung oder 2. Wärmeerzeuger, also elektrisch. Für einen spontanen
Boost ist sie ungeeignet.

## Quellen

- Dimplex Wiki: [Modbus TCP – Energiemanagementsysteme Anbindung](https://dimplex.atlassian.net/wiki/spaces/DW/pages/3399811073/Modbus+TCP+-+Energiemanagementsysteme+Anbindung)
  (5167, 5048, 5145)
- Dimplex Wiki: [Modbus TCP – Zeitprogramm Warmwasser Sperre](https://dimplex.atlassian.net/wiki/spaces/DW/pages/3340959978/Modbus+TCP+-+Zeitprogramm+Warmwasser+Sperre)
- [WPM Touch Bedienungsanweisung](https://www.dimplex.eu/sites/g/files/emiian586/files/2024-04/WPM_Touch_LA35TBS.pdf)
  (Warmwasser-Sperre, Smart Grid, Thermische Desinfektion)
